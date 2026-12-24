# ReentrantReadWriteLock 与 StampedLock 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**——实现即考点。必须覆盖核心字段/状态机（RRWL 的 AQS `state` 位拆分与 `HoldCounter` 族、StampedLock 的 `state` 版本位模型）、关键方法流程（`tryAcquireShared`/`fullTryAcquireShared`/`tryOptimisticRead`/`validate`）、CAS/队列路径、公平策略与锁转换细节。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`ReadWriteStampedDemo`，编译连跑 3 次输出逐字一致；并发段用 `CountDownLatch` 对齐，不制造死锁）。文中源码坐标以 **OpenJDK 8u / JDK 11** 为基线；**JDK 25（JDK-8352971）把 RRWL 的 `Sync` 从 `AbstractQueuedSynchronizer` 改为 `AbstractQueuedLongSynchronizer`、`SHARED_SHIFT` 由 16 变 32、上限由 65535 变 `Integer.MAX_VALUE`**，逐处给版本限定。
> 第一原理：**读读不互斥是共享状态换来的，不是靠多把锁**——RRWL 把 AQS 单个 `state` 按位拆成"读计数 + 写重入数"，让读锁走 `acquireShared` 传播唤醒、写锁走独占路径；StampedLock 更进一步，把"版本号"塞进 `state`，用 `tryOptimisticRead` + `validate` 做**无锁读**、以事后校验代替事前互斥。两者都从"一个原子状态位 + 一套队列"长出全部语义。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道读读共享、读写互斥、写写互斥；会写 `readLock()/writeLock()` 与 `try/finally` 释放；知道 StampedLock 三种模式与 stamp 要校验 |
| **P6（中级）** | 讲清 `SHARED_SHIFT=16` 位拆分、`HoldCounter`/`firstReader`/`cachedHoldCounter`、公平/非公平 `readerShouldBlock`、锁降级合法与升级不合法、Condition 只属写锁、乐观读 `validate` 失败升级悲观读 |
| **P7+（高级/架构）** | 打通 `fullTryAcquireShared` 逐行、StampedLock 的 `WBIT`/`SBITS`/`ORIGIN` 版本位模型与读屏障、不基于 AQS 的队列设计、模式转换、JDK 25 的 AQLS 改造、与 AQS/CAS/JMM/死锁/虚拟线程的体系联动和选型口径 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把读写锁背成"两把锁"）
- 第二层 4 题平均 < 7 分 → 会用 API、不懂状态位与队列
- 第三层 5 题偏低 → 不会按源码归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 15 题降级实战）→ 有无真实并发治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 读写锁基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 状态位与队列机制扎实，P6 水平 |
| 141+ | 源码逐行 + 乐观读正确性 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 读写锁解决什么痛点？三种互斥关系是什么？【P5】**
- 高分回答：因为**多数场景是"读多写少"，而独占锁让本可并行的读也串行化**，`ReadWriteLock` 把访问分成读/写两种模式：**读读共享**（不互斥）、**读写互斥**、**写写互斥**；一个线程持写锁时可再获读锁（重入豁免），反之不行。`ReentrantReadWriteLock`（**@since 1.5，JDK 5**）实现 `ReadWriteLock`，提供可重入的 `ReadLock`/`WriteLock` 两个视图、可选公平策略、锁降级与监控方法（`getReadLockCount()`/`isWriteLocked()`/`getWriteHoldCount()`/`getReadHoldCount()`）。证据层：Oracle JDK 7 `ReentrantReadWriteLock` 类文档列出 Acquisition order / Reentrancy / Lock downgrading / Interruption / Condition support / Instrumentation 六段语义；实测（`ReadWriteStampedDemo` ① 段）`持写锁: isWriteLocked=true getWriteHoldCount=1`、`写锁内加读锁: getReadHoldCount=1`。边界：读写锁**不是"读不加锁"**——读锁仍要 CAS 改共享计数、仍要入 AQS 队列；"读多写少"才有收益，写密集时额外的位拆分与 ThreadLocal 记账反而更慢；类文档也说明非公平模式"normally have higher throughput than a fair lock"。反直觉点：**读锁是共享模式但不是"零成本"**——每次 `readLock().lock()` 都要维护每线程持有数（第 5 题的 `HoldCounter`），高读并发下这块 ThreadLocal 记账与单个 `state` 的 CAS 会成为热点；把它当"免费并发"就会在压测里错判瓶颈。
- 评分：❌ 只答"读读不互斥" 3 / ⭕ 知三关系、说清重入与公平 6 / ✅ 三互斥 + 重入豁免 + JDK 5 归属 + 类文档六语义 + 实测 + 共享非零成本 10

**2. RRWL 与 StampedLock 的定位差异是什么？分别在哪版引入？【P5】**
- 高分回答：因为**两者都想优化读多写少，但取舍点不同**：`ReentrantReadWriteLock`（JDK 5）基于 **AQS**，可重入、支持 `Condition`（仅写锁）、支持公平策略，读锁是**悲观**的——即便没有写者，读也要 CAS 改共享计数；`StampedLock`（**JDK 8，@since 1.8**，JEP 155 umbrella 的子任务 "Add StampedLock"，Oracle《Concurrency Utilities Enhancements in Java SE 8》把它列为 `java.util.concurrent.locks` 新增类）**不基于 AQS**、不实现 `Lock`/`ReadWriteLock` 接口（但提供 `asReadLock()`/`asWriteLock()`/`asReadWriteLock()` 视图）、**不可重入**、不支持 `Condition`，返回 **long stamp** 作为凭证，多出**乐观读**模式：`tryOptimisticRead()` 不加锁、读完用 `validate(stamp)` 校验期间是否有写锁介入，失败再升级 `readLock()`。证据层：StampedLock 类文档列三种模式（writing / reading / optimistic reading）与"methods that conditionally provide conversions across the three modes"；实测（⑥ 段）`持写锁时 tryWriteLock 再入=0`、`读 stamp 转写=true`、`asReadWriteLock 视图=true`。边界：StampedLock **不是 RRWL 的替代品**——不可重入、无 Condition、无公平策略、API 全靠 stamp 且 unlock 传错 stamp 会出 `IllegalMonitorStateException`；RRWL 的读锁/写锁都支持 `lockInterruptibly()`，StampedLock 的 `readLock()`/`writeLock()` 不响应中断但有 `readLockInterruptibly()`/`writeLockInterruptibly()` 变体。反直觉点：**StampedLock 的"更快"来自"读路径连 CAS 都不做"，而不是队列更高效**——乐观读期间完全不写共享状态，只在 `validate` 读一次 `state`；代价是读到的可能是"新 x + 旧 y"这种跨时刻的不一致数据，必须靠校验与重读兜住（第 9、14 题）。
- 评分：❌ 只答"StampedLock 更快" 3 / ⭕ 知乐观读、说清不可重入/无 Condition 6 / ✅ 双版本 + JEP 155 子任务 + 三模式 + stamp/视图 + 中断边界 + "快在免 CAS" 10

**3. StampedLock 的三种访问模式与 stamp 怎么用？【P5】**
- 高分回答：因为**"读"有两种可信度、而写必须独占**，StampedLock 给出三条路径：**写模式** `writeLock()` 返回非零 stamp、`unlockWrite(stamp)` 释放；**悲观读模式** `readLock()` 返回 stamp、`unlockRead(stamp)` 释放，与写互斥、与其它读共享；**乐观读模式** `tryOptimisticRead()` 返回"观察 stamp"（**若已持有写锁则返回 0**），它**不是锁**、不阻塞、不写状态，读完业务字段后必须 `validate(stamp)`，返回 false 就说明期间有写锁介入、此前读出的值不可信，需升级为 `readLock()` 重读。类文档对 `validate` 的定义是 "Returns true if the lock has not been exclusively acquired since issuance of the given stamp"。`unlock(stamp)` 是与模式无关的通用释放，模式转换用 `tryConvertToReadLock`/`tryConvertToWriteLock`/`tryConvertToOptimisticRead`。实测（⑤ 段）：`乐观 stamp 非零=true / 读到 x=1.0 y=2.0`，写锁介入后 `validate=false`，升级重读得 `x=10.0 y=20.0`。边界：stamp **只在本次锁状态匹配时有效**，不能跨方法/跨线程当令牌长期保存；`tryOptimisticRead()` 返回 0 表示"当前被独占锁定"，不要拿 0 去 `validate` 后当成功；`readLock()`/`writeLock()` 阻塞版本**不响应中断**。反直觉点：**stamp 不是"锁的句柄"，而是"state 的版本号快照"**——`validate` 比的是版本位（第 8 题的 `SBITS`），所以同一线程自己加写锁再改数据，之前拿的乐观 stamp 也会失效（实测 ⑤ 段正是用这个确定性手法验证），不需要另一个线程参与。
- 评分：❌ 只答"读/写/乐观读" 3 / ⭕ 知 stamp 要 validate、说清 0 与通用 unlock 6 / ✅ 三模式 + Javadoc 定义 + 升级重读 + 转换方法 + 实测 + stamp 是版本快照 10

### 第二层：核心机制【区分中级水平】

**4. RRWL 怎么用一个 AQS `state` 同时表达读计数与写重入？上限是多少？【P7】**
- 高分回答：因为**共享与独占要在一个原子变量上做 CAS**，JDK 8u/11 的 `ReentrantReadWriteLock.Sync extends AbstractQueuedSynchronizer` 把 32 位 `int state` 逻辑拆成"两个 unsigned short"：**高 16 位为共享（读）总持有数、低 16 位为独占（写）重入数**，读写锁分别走 `acquireShared`/`acquire` 两条 AQS 路径。证据层（**源码节选 · `java.util.concurrent.locks.ReentrantReadWriteLock.Sync`，OpenJDK 8u / JDK 11，静态常量定义**）：
```java
static final int SHARED_SHIFT   = 16;
static final int SHARED_UNIT    = (1 << SHARED_SHIFT);
static final int MAX_COUNT      = (1 << SHARED_SHIFT) - 1;
static final int EXCLUSIVE_MASK = (1 << SHARED_SHIFT) - 1;

/** Returns the number of shared holds represented in count. */
static int sharedCount(int c)    { return c >>> SHARED_SHIFT; }
/** Returns the number of exclusive holds represented in count. */
static int exclusiveCount(int c) { return c & EXCLUSIVE_MASK; }
```
即 `SHARED_UNIT=65536`、`MAX_COUNT=EXCLUSIVE_MASK=65535`：读锁 +1 就是 `state += 65536`，写重入 +1 就是 `state += 1`，互不干扰。实测（④ 段）：`成功重入=65535 次，第 65536 次抛=Error/Maximum lock count exceeded`、`全部释放后 getReadLockCount=0`。边界：**JDK 25（JDK-8352971，JBS: Fix Version 25，Resolved In Build b18）** 改为 `extends AbstractQueuedLongSynchronizer`、`SHARED_SHIFT=32`、`long SHARED_UNIT=(1L<<32)`、`MAX_COUNT=Integer.MAX_VALUE`、`sharedCount(long)`，即"两个 signed int 打包进 long"，外部 API 不变；所以 65535 上限**只在 JDK 5–24 成立**，答 P7 必须给版本限定；超限时 `fullTryAcquireShared` 抛的是 **`Error`**，不是 `RuntimeException`。反直觉点：**"读写两个计数"并没有两个字段**——全靠位运算与一个 CAS，因此一次 CAS 就能原子地"加一个读者"而不影响写重入数；但也正因只有 16 位，JDK 24 及以前读/写重入各有 65535 的硬顶，虚拟线程海量并发场景里这不是纯理论问题（第 18 题）。
- 评分：❌ 只答"高低 16 位" 3 / ⭕ 知常量、说清上限与版本 6 / ✅ 位布局 + 常量实数 + 源码坐标 + 65535 实测 + JDK 25 AQLS 改造 + Error 而非异常 10

**5. `tryAcquire`/`tryAcquireShared`/`fullTryAcquireShared` 逐行讲一遍，`HoldCounter` 族解决什么？【P7】**
- 高分回答：因为**"总读计数"在 state 里、"每线程读了几把"却必须单独记**（否则 `unlock` 不知道减谁的重入），RRWL 在 AQS 之外加了 `HoldCounter { int count; final long tid }`、`ThreadLocalHoldCounter readHolds`、以及 `firstReader`/`firstReaderHoldCount`、`cachedHoldCounter` 三个快速路径。**写锁** `tryAcquire(int acquires)`：`c=getState()`、`w=exclusiveCount(c)`；`c != 0` 时若 `w == 0`（有读者）或 `current != getExclusiveOwnerThread()`（写锁是别人的）直接 `false`；`w + acquires > MAX_COUNT` 抛 `Error("Maximum lock count exceeded")`；否则 `setState(c + acquires)` 并置独占所有者。**读锁** `tryAcquireShared(int unused)`：若 `exclusiveCount(c) != 0 && getExclusiveOwnerThread() != current` 返回 `-1`（**这个"不是自己"的豁免就是锁降级入口**）；`r = sharedCount(c)`，`!readerShouldBlock() && r < MAX_COUNT && CAS(c, c + SHARED_UNIT)` 成功则更新 `firstReader`/`cachedHoldCounter`/`readHolds` 并返回 1；否则进 **`fullTryAcquireShared(current)`** 自旋处理 CAS 失败与**重入读**（`rh.count == 0` 表示非重入且被阻塞策略拦下时返回 -1）。释放侧 `tryReleaseShared` 用 `compareAndSetState(c, c - SHARED_UNIT)`，只有减到 0 才返回 true 让 AQS `doReleaseShared` 唤醒后续（可能唤醒等待的写者）。证据层：方法坐标为 `java.util.concurrent.locks.ReentrantReadWriteLock.Sync.tryAcquire/tryAcquireShared/fullTryAcquireShared/tryReleaseShared`（OpenJDK 8u）；`ThreadLocalHoldCounter.initialValue()` 返回新 `HoldCounter`。边界：JDK 25 改 AQLS 后这些方法的 `int` 参数与 `state` 变 `long`（`tryAcquire(long)`、`tryAcquireShared(long)`），返回值语义不变；`@ReservedStackAccess` 标注的是栈溢出预留区考量，不影响流程。反直觉点：**`cachedHoldCounter` 只是"最近一个释放读锁的线程"的缓存**——它用 `tid` 比对而非 ThreadLocal 查找，让"一个线程反复读"的常见场景免于 ThreadLocal 访问；把 `HoldCounter` 讲成"读锁计数就是 state 高位"会漏掉这层每线程记账，也答不出为什么读锁 `getReadHoldCount()` 能按线程给数。
- 评分：❌ 只答"CAS 改 state" 3 / ⭕ 知两方法、说清 HoldCounter 6 / ✅ 两路径逐行 + 所有者豁免 + fullTry 自旋 + HoldCounter 族三快路 + doReleaseShared + JDK 25 签名 10

**6. 公平/非公平策略差在哪？非公平模式怎么防写者饥饿？【P6】**
- 高分回答：因为**读锁是共享传播唤醒，新到的读者容易"插队"把等待的写者一直挡住**，策略由 `FairSync`/`NonfairSync` 覆写两个钩子注入：`FairSync` 的 `readerShouldBlock()` 与 `writerShouldBlock()` 都返回 `hasQueuedPredecessors()`（AQS 队列里有前驱就阻塞，近似到达顺序）；`NonfairSync` 的 `writerShouldBlock()` 恒 `false`（写者可抢），而 `readerShouldBlock()` 返回 **`apparentlyFirstQueuedIsExclusive()`**——若队列头看起来是独占（写）节点，就让新读者去排队，避免持续读流把写者饿死。证据层：类文档（JDK 7）写明非公平模式"does not impose a reader or writer preference ordering"、"normally have higher throughput than a fair lock"，公平模式下"a thread that tries to acquire a fair read lock (non-reentrantly) will block if ... there is a waiting writer thread"；实测（③ 段）`公平实例 isFair=true / 默认实例 isFair=false`。边界：`ReadLock.tryLock()`/`WriteLock.tryLock()` **不遵守公平设置**（类文档明确），只要可获取就成功；公平只影响"阻塞式获取"；`apparentlyFirstQueuedIsExclusive()` 是**启发式**（"apparently"），不是严格保证。反直觉点：**非公平模式并不是"完全不防饥饿"**——它专门给读者加了一个 `apparentlyFirstQueuedIsExclusive()` 闸门，用一点吞吐换写者不被无限推迟；把"非公平 = 谁抢到算谁的"讲绝，就解释不了为什么 `NonfairSync` 还要单独覆写 `readerShouldBlock()`。
- 评分：❌ 只答"公平按排队" 3 / ⭕ 知两 Sync、说清 readerShouldBlock 6 / ✅ 双钩子 + apparentlyFirstQueuedIsExclusive + 启发式 + tryLock 不受公平 + 实测 + 吞吐/饥饿权衡 10

**7. 锁降级为什么合法、升级为什么不合法？Condition 为什么只属于写锁？【P6】**
- 高分回答：因为**读锁共享而写锁独占，状态转换的方向性由"是否可能形成环"决定**：**降级**（先持写锁 → 再获读锁 → 释放写锁）合法，靠第 5 题 `tryAcquireShared` 里 `getExclusiveOwnerThread() == current` 的豁免——写锁持有者本来就能读，先拿读锁再放写锁中间无"没有保护"的空窗，缓存更新后立刻以读锁使用数据是安全的（JDK 7 类文档 `CachedData` 示例正是这个写法）。**升级**（持读锁 → 拿写锁）不可能：读锁可被多个线程持有，每个都等别人释放读锁才能写，直接成环，类文档原话 "If a reader tries to acquire the write lock it will never succeed"。**Condition** 只由写锁提供：`WriteLock.newCondition()` 返回 AQS `ConditionObject`，`await()` 时把**全部**读写持有状态释放并在 `tryAcquire` 里重建（`getState()` 存的是"等待前的持有数"）；`ReadLock.newCondition()` 直接抛 `UnsupportedOperationException`（共享模式下"释放全部读持有"没有确定语义）。实测（①②③ 段）：`写锁内加读锁: getReadHoldCount=1` → `释放写锁后 isWriteLocked=false getReadHoldCount=1`；`持读锁时 tryLock 写=false`；`读锁 newCondition 抛=UnsupportedOperationException`、`写锁 Condition await/signal 完成=true`。边界：降级要在**释放写锁之前**先拿读锁，顺序反了就有窗口；读锁升级要用"先释放读锁、再抢写锁、重检状态"的写法（类文档 `CachedData` 也是这么做的）。反直觉点：**"锁降级"不是把锁的强度调低，而是"再加一把读锁后释放写锁"**——整个过程持有数从"写 1"变成"写 1 + 读 1"再变成"读 1"，`state` 的高低位同时有值过；把它理解成状态位翻转，就答不出为什么 `getWriteHoldCount()` 与 `getReadHoldCount()` 会短暂同时非零。
- 评分：❌ 只答"能降级不能升级" 3 / ⭕ 知豁免与 Condition、说清空窗 6 / ✅ 所有者豁免 + 成环根因 + Condition 重建语义 + 实测 + try* 验证 + 顺序要求 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. StampedLock 的 `state` 位模型是什么？`WBIT`/`SBITS`/`ORIGIN` 各管什么？【P7】**
- 高分回答：因为**乐观读要"不写状态就能事后判断有没有写过"**，StampedLock 把 `volatile long state` 设计成"**读计数 + 写位 + 版本号**"：`WBIT = 1L << 7 = 128` 是写锁位；`RBITS = WBIT - 1 = 127`（低 7 位）记读者数；`RFULL = RBITS - 1 = 126` 是读者溢出阈值（超过则把额外读者记到 `readerOverflow` 的 `int` 字段）；`ABITS = RBITS | WBIT = 255`；`SBITS = ~RBITS = -128`（**注意与 `ABITS` 有重叠**）只保留高位版本部分；`ORIGIN = WBIT << 1 = 256` 是版本号起点，每次成功获取写锁 `state += WBIT`、释放再加一次 `WBIT`，于是**版本号随写锁轮次单调变化**，`stamp & SBITS` 就是版本快照。证据层（**源码节选 · `java.util.concurrent.locks.StampedLock`，OpenJDK 8u，`tryOptimisticRead` / `validate`**）：
```java
public long tryOptimisticRead() {
    long s;
    return (((s = state) & WBIT) == 0L) ? (s & SBITS) : 0L;
}

public boolean validate(long stamp) {
    U.loadFence();
    return (stamp & SBITS) == (state & SBITS);
}
```
即"无写锁时返回版本 stamp、有写锁时返回 0"，`validate` 先加**读屏障**（`U.loadFence()`，防止读重排到校验之前）再比版本；JDK 9+ 的 VarHandle 化实现把屏障改为 `VarHandle` 的 acquire 语义，逻辑不变。边界：低 7 位读者计数上限 126，溢出走 `readerOverflow`（不是异常）；`SBITS` 与 `ABITS` 重叠是刻意的位复用，别按"互斥位段"去推；`state` 是 long 但 **JDK 25 的 JDK-8352971 改的是 RRWL 的 AQLS 化，不是 StampedLock 的位模型**。反直觉点：**"版本"不是单独字段，而是写锁位本身反复累加的副产物**——`ORIGIN=256` 起步、每次写锁周期加两次 `WBIT`，所以只要发生过写，`(state & SBITS)` 必变；`validate` 不需要记录"谁写过"，一次版本号比较就判定整段乐观读期间有没有写锁介入。
- 评分：❌ 只答"有个版本号" 3 / ⭕ 知 WBIT/SBITS、说清 ORIGIN 与屏障 6 / ✅ 完整常量实数 + 位布局 + 版本累加 + 源码坐标 + loadFence + 溢出/重叠边界 10

**9. 乐观读为什么可能读到不一致数据？`validate` 该放在哪？【P7】**
- 高分回答：因为**乐观读期间没有任何互斥，写线程可以在读 x 与读 y 之间改掉其中一个**，所以拿到的是"新 x + 旧 y"这种**跨时刻**的组合——**JLS 17.7 明确把非 volatile 的 long/double 一次写当作两个 32 位写处理**（字撕裂风险客观存在，只有 volatile long/double 才保证原子，《JMM》第 15 题），但乐观读的真正风险仍是两个字段之间的**跨时刻不一致**，而非单个字段被拆半截。正确写法必须把 `validate` 放在**业务字段都读进局部变量之后**：`long stamp = sl.tryOptimisticRead(); double cx=x, cy=y; if (!sl.validate(stamp)) { long rs=sl.readLock(); try { cx=x; cy=y; } finally { sl.unlockRead(rs); } } return Math.sqrt(cx*cx+cy*cy);`（StampedLock 类文档的距离计算示例）。因为 `validate` 校验的是"从拿 stamp 到现在有没有写锁介入"，提前校验等于什么也没保；校验失败时**此前读出的局部变量一律作废**，重新在悲观读锁下取一次。实测（⑤ 段）：`乐观 stamp 非零=true / 读到 x=1.0 y=2.0` → 自己加写锁改成 10.0/20.0 → `写锁介入后 validate=false` → `升级重读后 x=10.0 y=20.0 / 距离=22.360679774997898`。边界：读操作必须**只读局部变量**，不能在乐观读段里做有副作用或不可重入的动作；若业务本身要求"读到的必须是最新的"，乐观读不适用（它天然允许读到旧但自洽的一组值）；`validate` 的读屏障只保证顺序，不提供互斥。反直觉点：**`validate` 失败不是"数据错了要修数据"，而是"这段读的结果整组丢弃重来"**——它像一次乐观事务的提交校验（`tryOptimisticRead` ≈ 开事务、`validate` ≈ 验版本、`readLock` 重读 ≈ 降级为悲观路径）；把它当"读完之后再检查一遍数据对不对"，就会漏掉"读的过程中被打断"这一核心风险。
- 评分：❌ 只答"要 validate" 3 / ⭕ 知放最后、说清跨时刻不一致 6 / ✅ 跨时刻根因 + 局部变量快照 + validate 位置 + 失败重读 + 实测 + 屏障非互斥 + 乐观事务类比 10

**10. StampedLock 的队列、不可重入与中断策略是什么？【P7】**
- 高分回答：因为**要同时支持"无锁乐观读、共享悲观读、独占写"并允许模式转换**，StampedLock 没有复用 AQS，而是自己维护一个 **CLH 变体的等待节点队列**（`static final class WNode`，含 `prev`/`next`/`cowait`/`thread`/`status`/`mode`，`RMODE=0`/`WMODE=1`），配合 `state` 的 CAS、短自旋与 `LockSupport.park`，读节点在队首被唤醒后还会**级联唤醒**后续读节点（cowait 链），保证读读共享能成批放行。三条硬约束：**① 不可重入** —— 同一线程持写锁再 `writeLock()` 会自锁，持读锁再 `readLock()` 也不允许（写/读 stamp 不记录持有线程）；**② 不响应中断** —— `readLock()`/`writeLock()` 不抛 `InterruptedException`，需要 `readLockInterruptibly()`/`writeLockInterruptibly()` 或带超时的 `tryReadLock(long, TimeUnit)`；实现中通过 `wasInterrupted` 标志在返回前 `Thread.currentThread().interrupt()` 恢复中断标志（属实现行为、非类文档原话）；**③ 无 Condition、无公平策略**。实测（⑥ 段）：`持写锁时 tryWriteLock 再入=0（0 表示失败，未自锁） / tryOptimisticRead=0（写锁期间为 0）`——用非阻塞 `try*` 验证重入限制，才不会把示例写成死锁。边界：JDK 14 的 AQS 整体重写（JDK-8229442，《AQS》第 18 题）**不影响 StampedLock 的内核**，但 JDK 21u 起 StampedLock 与 AQLS/AQS 的队列清理代码有共同维护（如 JDK-8386085 的 `cleanQueue` 活锁修复同时改到 `StampedLock.java`），别把"共享过 bug 修复"说成"基于 AQS"；`tryWriteLock()` 返回 0 表示失败而非抛异常。反直觉点：**"不可重入"是乐观读设计的必然代价**——stamp 只是 `state` 的版本快照，不含线程身份与持有计数，因此既没法判断"是不是自己又进来了"，也没法在 `await` 时释放并重建全部持有；想要可重入、Condition、公平策略就得回到 RRWL，这三者与"免 CAS 读"不可兼得。
- 评分：❌ 只答"不可重入" 3 / ⭕ 知队列与中断、说清与 AQS 无关 6 / ✅ CLH 变体 + RMODE/WMODE + 级联唤醒 + 三硬约束 + 实测 + JDK 14/21u 边界 + "快照不含身份" 10

**11. `tryConvertTo*` 与 `as*Lock` 视图解决什么问题？【P7】**
- 高分回答：因为**stamp 既是凭证又是"当前模式的快照"**，StampedLock 可以让调用方在**不释放再重抢**的前提下原子地换模式：`tryConvertToWriteLock(stamp)` 在 stamp 匹配时按当前模式就地转换（已是写锁则原样返回；持读锁且无其它读者时升为写并返回写 stamp；乐观读 stamp 无写锁介入也能升），失败返回 0；同类还有 `tryConvertToReadLock`/`tryConvertToOptimisticRead`。`asReadLock()`/`asWriteLock()`/`asReadWriteLock()` 返回普通 `Lock`/`ReadWriteLock` 视图，把 `lock()` 映射到 `readLock()` 等，便于塞进只认 `Lock` 接口的旧 API（但**视图拿不到 stamp**，只能用 `tryUnlockRead()`/`tryUnlockWrite()` 无 stamp 释放）。证据层：StampedLock 类文档列出 `tryConvertToOptimisticRead`/`tryConvertToReadLock`/`tryConvertToWriteLock` 三个方法与三个 `as*` 视图；Javadoc 的 `moveIfAtOrigin` 示例正是 `readLock()` → `tryConvertToWriteLock(stamp)` → 失败则 `unlockRead` + `writeLock()` 的升级范式。实测（⑥ 段）：`读 stamp 转写=true / isWriteLocked=true`、`asReadWriteLock 视图=true`。边界：**转换成功与否由当前 `state` 决定**——有其它读者时读转写必失败返回 0，此时调用方必须自己走"释放读锁 + 重抢写锁"，否则会漏掉条件竞争；视图方法不提供公平策略与 Condition；`tryConvertToWriteLock` 返回的新 stamp 要用于后续 `unlockWrite`，旧 stamp 作废。反直觉点：**"升级"在 StampedLock 里是可能的，在 RRWL 里不可能**（第 7 题）——因为 StampedLock 的转换是"原子比对 stamp 后改一次 `state`"，不形成"多个读者互相等"的环；把 RRWL 的升级禁令直接搬过来，就会错过 Javadoc 里 `tryConvertToWriteLock` 这条正规升级路径。
- 评分：❌ 只答"能转模式" 3 / ⭕ 知三方法、说清失败返回 0 6 / ✅ 原子比对 stamp + 三方法 + 视图与无 stamp 释放 + 实测 + 升级范式 + 与 RRWL 划界 10

**12. 这两把锁的内存可见性靠什么？与 JMM、AQS、CAS 怎么对上？【P7】**
- 高分回答：因为**锁的语义本质是"释放 → 获取"的 happens-before 边**，两者凭据不同：**RRWL** 直接复用 AQS：`volatile int state` 的读-改-写（CAS 加减 `SHARED_UNIT` 或写重入数）构成 volatile 写/读，`tryRelease`/`tryReleaseShared` 写 `state` → `doReleaseShared`/`unparkSuccessor` 唤醒 → 后继 `tryAcquireShared` 读 `state`，与《JMM》第 3 题的 volatile 规则、AQS 的 `getState`/`setState`/`compareAndSetState` 同源；**StampedLock** 用 `volatile long state` 的 CAS 与 `U.loadFence()`/`VarHandle` 的 acquire 屏障：`validate` 里的读屏障保证"业务字段的读"不会重排到校验之前，写锁释放时 `state += WBIT` 的版本推进对后续 `readLock` 的获取者可见。证据层：StampedLock 的 `validate` 源码（第 8 题节选）先 `U.loadFence()` 再比版本；RRWL 的 `state` 就是 AQS 的 `volatile int`（《AQS》第 1 题 `state`/`head`/`tail` 三件套）。边界：**乐观读本身不建立互斥型 hb 边**——它靠"版本校验 + 读屏障"保证"若期间无写则读到的是某一自洽版本"，所以业务字段不必 volatile（写法正确时由 stamp 协议覆盖），但**多字段一致性仍要 `validate` 兜住**；`readerOverflow`、`HoldCounter` 这些辅助字段的可见性依赖对 `state` 的 CAS 与 ThreadLocal 语义。反直觉点：**乐观读是"用一次版本比较换来一段免 volatile 业务字段"**——不是 JMM 放宽了，而是把可见性判断从"每次读都同步"改成"读完后统一验一次版本"；以为"乐观读不做同步所以字段必须 volatile"或反过来"写了 validate 就什么都不用管"，都漏了读屏障与多字段一致性这层。
- 评分：❌ 只答"volatile 保证可见性" 3 / ⭕ 知 state/CAS、说清 validate 屏障 6 / ✅ 两条 hb 链 + AQS 同源 + loadFence/acquire + 源码坐标 + 乐观读非互斥 hb + 多字段边界 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `ReadWriteStampedDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次输出逐字一致**；并发段用 `CountDownLatch` 对齐，不制造死锁）
> 六问：① ① 段的 `getReadHoldCount`/`isWriteLocked` 轨迹为什么能证明锁降级无空窗？② ② 段为什么用 `tryLock` 而不是 `lock` 验证升级？③ `Condition` 为什么只有写锁能提供？④ ④ 段 65535 这个数字从哪来、换成 JDK 25 会怎样？⑤ ⑤ 段 `validate=false` 为什么不需要第二个线程？⑥ ⑥ 段 `tryWriteLock()` 返回 0 说明了什么？

```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantReadWriteLock;
import java.util.concurrent.locks.StampedLock;

/**
 * ReentrantReadWriteLock 与 StampedLock 机制演示（JDK 11 可编译运行）。
 *
 * 源码型示例：全部为自定义代码，演示 AQS state 高低 16 位语义的对外现象
 * （锁降级、升级不可行、65535 重入上限、Condition 归属）、公平策略开关，
 * 以及 StampedLock 的乐观读 validate 失败→升级悲观读、不可重入、模式转换。
 *
 * 输出全确定性：不依赖 GC 与调度时序；并发段用 CountDownLatch 对齐起点；
 * 不制造死锁（升级与不可重入都用非阻塞 try* 验证）。
 */
public class ReadWriteStampedDemo {

    static double x = 1.0, y = 2.0;
    static final StampedLock SL = new StampedLock();

    public static void main(String[] args) throws Exception {
        ReentrantReadWriteLock rwl = new ReentrantReadWriteLock();
        ReentrantReadWriteLock.ReadLock r = rwl.readLock();
        ReentrantReadWriteLock.WriteLock w = rwl.writeLock();

        System.out.println("① RRWL 锁降级（写→读→释放写），全程无空窗：");
        w.lock();
        System.out.println("  持写锁: isWriteLocked=" + rwl.isWriteLocked()
                + " getWriteHoldCount=" + rwl.getWriteHoldCount());
        r.lock();                                     // 写锁持有者可豁免读写互斥
        System.out.println("  写锁内加读锁: getReadHoldCount=" + rwl.getReadHoldCount());
        w.unlock();                                   // 降级完成：仍持读锁
        System.out.println("  释放写锁后: isWriteLocked=" + rwl.isWriteLocked()
                + " getReadHoldCount=" + rwl.getReadHoldCount());
        r.unlock();
        System.out.println("  释放读锁后: getReadLockCount=" + rwl.getReadLockCount());

        System.out.println("② 读→写升级不可行（非阻塞验证，不制造死锁）：");
        r.lock();
        boolean upgraded = w.tryLock(30, TimeUnit.MILLISECONDS);
        System.out.println("  持读锁时 tryLock 写=" + upgraded + " / 用 try* 而非 lock 才不会自锁");
        r.unlock();
        System.out.println("  释放读锁后 tryLock 写=" + w.tryLock() + "，随即 unlock");
        w.unlock();

        System.out.println("③ Condition 只属于写锁，公平策略可开关：");
        try { r.newCondition(); System.out.println("  读锁 newCondition 成功（不应出现）"); }
        catch (UnsupportedOperationException e) {
            System.out.println("  读锁 newCondition 抛=" + e.getClass().getSimpleName());
        }
        Condition cond = w.newCondition();
        CountDownLatch entered = new CountDownLatch(1);
        Thread waiter = new Thread(() -> {
            w.lock();
            try { entered.countDown(); cond.await(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            finally { w.unlock(); }
        }, "cond-waiter");
        waiter.setDaemon(true);
        waiter.start();
        entered.await();
        w.lock();
        try { cond.signal(); } finally { w.unlock(); }
        waiter.join(3000);
        System.out.println("  写锁 Condition await/signal 完成=" + !waiter.isAlive()
                + " / 公平实例 isFair=" + new ReentrantReadWriteLock(true).isFair()
                + " / 默认实例 isFair=" + rwl.isFair());

        System.out.println("④ 65535 重入上限（JDK 5~24 的 int 高低 16 位口径）：");
        int holds = 0;
        String cap = "";
        try {
            for (int i = 0; i < 70000; i++) { r.lock(); holds++; }
        } catch (Error e) {
            cap = e.getClass().getSimpleName() + "/" + e.getMessage();
        }
        System.out.println("  成功重入=" + holds + " 次，第 " + (holds + 1) + " 次抛=" + cap);
        for (int i = 0; i < holds; i++) r.unlock();
        System.out.println("  全部释放后 getReadLockCount=" + rwl.getReadLockCount());

        System.out.println("⑤ StampedLock 乐观读：validate 失败→升级悲观读：");
        long stamp = SL.tryOptimisticRead();
        double cx = x, cy = y;
        System.out.println("  乐观 stamp 非零=" + (stamp != 0L) + " / 读到 x=" + cx + " y=" + cy);
        long ws = SL.writeLock();
        try { x = 10.0; y = 20.0; } finally { SL.unlockWrite(ws); }
        boolean valid = SL.validate(stamp);
        System.out.println("  写锁介入后 validate=" + valid);
        if (!valid) {
            long rs = SL.readLock();
            try { cx = x; cy = y; } finally { SL.unlockRead(rs); }
        }
        System.out.println("  升级重读后 x=" + cx + " y=" + cy + " / 距离=" + Math.sqrt(cx * cx + cy * cy));

        System.out.println("⑥ StampedLock 不可重入与模式转换：");
        long s1 = SL.writeLock();
        System.out.println("  持写锁时 tryWriteLock 再入=" + SL.tryWriteLock() + "（0 表示失败，未自锁）"
                + " / tryOptimisticRead=" + SL.tryOptimisticRead() + "（写锁期间为 0）");
        SL.unlockWrite(s1);
        long rs = SL.readLock();
        long converted = SL.tryConvertToWriteLock(rs);
        System.out.println("  读 stamp 转写=" + (converted != 0L) + " / isWriteLocked=" + SL.isWriteLocked());
        if (converted != 0L) SL.unlockWrite(converted); else SL.unlockRead(rs);
        System.out.println("  释放后 getReadLockCount=" + SL.getReadLockCount()
                + " / asReadWriteLock 视图=" + (SL.asReadWriteLock() != null));
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致）：`① 持写锁: isWriteLocked=true getWriteHoldCount=1` → `写锁内加读锁: getReadHoldCount=1` → `释放写锁后: isWriteLocked=false getReadHoldCount=1` → `释放读锁后: getReadLockCount=0`；`② 持读锁时 tryLock 写=false / 用 try* 而非 lock 才不会自锁`、`释放读锁后 tryLock 写=true，随即 unlock`；`③ 读锁 newCondition 抛=UnsupportedOperationException`、`写锁 Condition await/signal 完成=true / 公平实例 isFair=true / 默认实例 isFair=false`；`④ 成功重入=65535 次，第 65536 次抛=Error/Maximum lock count exceeded`、`全部释放后 getReadLockCount=0`；`⑤ 乐观 stamp 非零=true / 读到 x=1.0 y=2.0`、`写锁介入后 validate=false`、`升级重读后 x=10.0 y=20.0 / 距离=22.360679774997898`；`⑥ 持写锁时 tryWriteLock 再入=0（0 表示失败，未自锁） / tryOptimisticRead=0（写锁期间为 0）`、`读 stamp 转写=true / isWriteLocked=true`、`释放后 getReadLockCount=0 / asReadWriteLock 视图=true`。逐问归因：① 写锁持有者被 `tryAcquireShared` 的 `getExclusiveOwnerThread() == current` 豁免（第 5、7 题），故"写 1 → 写 1+读 1 → 读 1"全程始终有一把锁在手，`state` 高低位同时非零过，正是 Javadoc `CachedData` 的降级范式；② 升级会成环（多个读者互等），若用阻塞 `lock()` 主线程直接自锁，改用带超时的 `tryLock` 才能拿到确定性的 `false`，这是"未验证代码不进文档"与"示例不制造死锁"的取舍；③ 共享模式没有"释放全部持有并在 tryAcquire 重建"的确定语义，写锁独占才有 `ConditionObject`（第 7 题），`entered.await()` + `cond.signal()` 用 `CountDownLatch` 对齐保证输出确定；④ `MAX_COUNT=(1<<16)-1=65535`（第 4 题），超限抛的是 `Error`；**JDK 25 起 `SHARED_SHIFT=32`、`MAX_COUNT=Integer.MAX_VALUE` 且改 AQLS**，这段代码在 25 上要循环 21 亿次才会触发，故④ 段标题特意标注"JDK 5\~24 口径"；⑤ `validate` 比的是 `stamp & SBITS` 与 `state & SBITS` 的**版本号**（第 8、9 题），同一线程自己加写锁也会 `state += WBIT` 推高版本，因此无需第二个线程即可得到确定性的 `false`，失败后升级 `readLock()` 重读得到自洽的 `10.0/20.0`；⑥ `tryWriteLock()` 返回 0 是"当前模式不可转换/已持有写锁"的非阻塞失败信号，证明 StampedLock **不可重入**且不抛异常，同时 `tryOptimisticRead()` 在写锁期间按 `(((s = state) & WBIT) == 0L) ? (s & SBITS) : 0L` 返回 0（第 3、8、10 题）；`tryConvertToWriteLock` 读转写成功、`asReadWriteLock()` 视图可用（第 11 题）。边界：本例**没有**验证并发写竞争下的乐观读（`validate` 的失败由主线程自己制造）、也没有跑 JDK 25 的 AQLS 版本；`65535` 与 `22.360679774997898` 属于本机/JDK 11 的确定性结果，换平台仍成立（前者是常量、后者是 `Math.sqrt(500)` 的标准值），但"第 65536 次"的表述只适用于 JDK 5\~24。反直觉点：**六段输出里没有任何死锁、异常失控或竞态浮动，却把"状态位 → 队列 → 版本校验"整条主线证明完了**——面试官给一段全确定性的示例，考的是能否把每个数字归到 `SHARED_UNIT`、`MAX_COUNT`、`WBIT`、`SBITS` 与 `ORIGIN`，而不是找 `OutOfMemoryError`；能同时说清"降级时 state 高低位短暂同时非零"与"validate 不需要第二个线程"，才与背 API 的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清降级与 validate 6 / ✅ 六问全对 + 实测输出逐条归因 + 65535 的 JDK 25 边界 + 版本位解释 + 不制造死锁的取舍 10

**14. 乐观读的正确写法与适用场景是什么？什么时候不该用？【P6】**
- 高分回答：因为**乐观读以"事后校验"换"事前不互斥"**，正确写法有四条硬要求：**①** `long stamp = tryOptimisticRead()` 后把所有共享字段读进**局部变量**；**②** 在这些读之后才 `validate(stamp)`；**③** 失败则升级 `readLock()` 重读、`finally` 里 `unlockRead`；**④** 乐观段内不做副作用、不可重入动作，只算纯函数结果（StampedLock 类文档 `distance()` 示例：读 x/y、验 stamp、算 `Math.sqrt`）。适用：**读多写少、读的是少量字段、允许读到"旧但自洽"的一组值、且读逻辑可安全重跑**（如坐标点、缓存快照、统计读数）。不该用：读逻辑有外部副作用（发消息、扣减、落日志）、要求强一致最新值、共享状态是复杂对象图（多个不变量难以一次校验）、或写比例高导致 `validate` 频繁失败（反复升级悲观读反而比直接 `readLock()` 更贵）。实测（⑤ 段）：一次 `validate=false` 后升级重读即得到自洽结果，距离 `22.360679774997898`。边界：`tryOptimisticRead()` 返回 0 表示**当前有写锁**，可直接走悲观读分支；`tryConvertToOptimisticRead` 可在持有读/写 stamp 时降级为观察 stamp；`validate` 的读屏障只管顺序，不给互斥。反直觉点：**乐观读的"快"有个隐藏开关：写频率**——写越频繁，`validate` 失败率越高、升级重读越多，性能曲线会从"远快于 RRWL"掉到"比 RRWL 更慢"；把它当无条件更优的读锁替换，压测时最容易翻车。
- 评分：❌ 只答"读多写少用" 3 / ⭕ 知四步写法、说清失败率 6 / ✅ 四硬要求 + Javadoc 距离示例 + 适用/不适用维度 + 实测 + 返回 0 分支 + 写频率开关 10

**15. 锁降级在缓存更新里怎么写？写饥饿又怎么治理？【P6】**
- 高分回答：因为**"检查缓存 → 失效则重算 → 使用数据"这三步之间必须不留窗口**，JDK 7 类文档 `CachedData` 给出范式：`readLock().lock()` 查 `volatile boolean cacheValid`；失效则**先 `readLock().unlock()`**（升级不合法，第 7 题），再 `writeLock().lock()`，`try` 里**重检状态**（另一个写者可能已更新），重算后 **`readLock().lock()` 拿读锁**，最后 `finally { writeLock().unlock(); }` 完成降级；随后在 `try { use(data); } finally { readLock().unlock(); }` 里安全使用。写饥饿治理：**①** 用公平构造 `new ReentrantReadWriteLock(true)`，让 `hasQueuedPredecessors()` 挡住插队读者；**②** 非公平模式下 `NonfairSync.readerShouldBlock()` 已是 `apparentlyFirstQueuedIsExclusive()`（第 6 题），多数场景够用；**③** 架构侧缩短读锁临界区、按 key 分片（类似 `ConcurrentHashMap` 分桶思路）、或改 `StampedLock` 乐观读让读根本不占共享计数。实测（①②③ 段）：降级轨迹、`tryLock` 升级失败、`公平实例 isFair=true / 默认实例 isFair=false`。边界：公平模式吞吐更低（类文档明说非公平"normally have higher throughput"）；`tryLock()` 不遵守公平设置；降级必须"先拿读锁再放写锁"，顺序反了就有窗口；`cacheValid` 用 volatile 是因为跨越了不同锁域的读取。反直觉点：**降级不是为了"少加锁"，而是为了"不出现无锁窗口"**——写锁释放瞬间若其它写者抢入改数据，刚重算完的使用方就会读到别人的中间态；先拿读锁把写者挡在外面再放写锁，才是这段范式的真实意图。
- 评分：❌ 只答"用完锁降级" 3 / ⭕ 知 CachedData 范式、说清重检 6 / ✅ 完整降级顺序 + 重检原因 + 三档饥饿治理 + 实测 + 公平吞吐代价 + "无锁窗口"本质 10

**16. synchronized / ReentrantLock / RRWL / StampedLock / CAS / 虚拟线程怎么选？【P7】**
- 高分回答：因为**六种方案差在"互斥粒度、可重入/条件队列、读并发、载体成本"四个维度**，对比必须给维度：**① synchronized** —— 最简、可重入、有 monitor 与 `wait/notify`，锁升级与偏向锁演进见《synchronized》；JDK 21 起 synchronized 内阻塞会 **pin** 虚拟线程（JEP 491 在 24 消除），且不支持公平/超时/可中断。**② ReentrantLock** —— AQS 独占、可重入、可公平、可中断、`newCondition()`、`tryLock` 超时；锁竞争激烈时比 monitor 可控。**③ RRWL** —— 读读共享、可重入、仅写锁有 Condition、支持降级与公平；适合读多写少且需要重入/条件队列。**④ StampedLock** —— 免 CAS 乐观读、不可重入、无 Condition/公平、API 全靠 stamp；适合读极多写极少且读逻辑可重跑。**⑤ CAS/原子类** —— 单变量无锁，无队列无阻塞，但只适合一个状态的更新（《CAS 与原子类》）；**⑥ 虚拟线程** —— 不是锁，是执行载体：把阻塞 I/O 的同步写法重新规模化，但**不减少共享状态竞争**，临界区仍要上述锁之一。决策次序：先问"共享状态是不是只有一个变量"（是 → CAS/原子类）→ 再问"读多写少且要不要重入/条件"（要 → RRWL，不要且可重跑 → StampedLock）→ 再问"要不要公平/超时/可中断"（要 → ReentrantLock）→ 默认 synchronized。边界：JEP 491（JDK 24）消除 synchronized pin 后，"虚拟线程里必须换 ReentrantLock"这条旧经验失效（《虚拟线程与结构化并发》第 6 题）；`StampedLock` 不实现 `Lock` 接口，只认 `Lock` 的旧 API 要用 `as*Lock` 视图（第 11 题）。反直觉点：**"换把更快的锁"通常解决不了锁竞争**——吞吐瓶颈多半是临界区太大或共享状态划分不合理；虚拟线程把线程成本降到近乎零后，锁竞争反而可能成为新的主瓶颈，这六个选项的取舍点从来不是"哪个锁最快"，而是"哪套语义与共享状态的形状匹配"。
- 评分：❌ 只给一句结论 3 / ⭕ 能列工具、说清维度 6 / ✅ 四维度对比 + 决策次序 + pin/JEP 491 边界 + as*Lock 视图 + "瓶颈非锁" 10

**17. 线上出现"读锁把写者饿死"/"stamp 用错"，怎么排查与归因？【P7】**
- 高分回答：因为**两类问题的证据链完全不同**，先按症状分：**写者长期 BLOCKED / WAITING** → 看线程栈与 `ReentrantReadWriteLock` 的监控方法（`public` 的 `getReadLockCount()`/`isWriteLocked()`、`protected` 的 `getQueuedWriterThreads()`/`getQueuedReaderThreads()`、`hasQueuedPredecessors()` 相关、类文档称这些方法"designed for monitoring system state, not for synchronization control"）；若读锁临界区里有阻塞 I/O 或长循环，就是读流持续挡写；再核公平策略（`isFair()`）与 `tryLock()` 绕过公平的可能（第 6、15 题）。**stamp 类问题** → `unlock*` 传错/过期 stamp 会抛 `IllegalMonitorStateException`（`unlock(stamp)` 只在 state 匹配时生效）；`tryOptimisticRead()` 拿到 0 还继续读、`validate` 位置提前、失败后没重读，表现为**偶发脏数据而非异常**，只能靠代码审计 + 回归用例（第 9、14 题）。工具链：`jstack`/`jcmd Thread.print`、`ThreadMXBean` 检测死锁（`findDeadlockedThreads` 只认 monitor/ownable synchronizers，**StampedLock 不在 ownable synchronizers 体系**，《死锁》第 6 题）、JFR 锁事件、压测看写延迟 P99。边界：`StampedLock` 不可重入且 `readLock()` 不响应中断，"线程卡住"未必是死锁，也可能是重入自锁或中断被忽略（第 10 题）；公平模式降吞吐但能挡插队读者，切换要压测。反直觉点：**stamp 用错大多不抛异常、只是偶尔读到旧数据**——与"锁没释放"那种立刻暴露的故障不同，它属于"静默的正确性缺陷"；把排查重心全放在线程栈与死锁检测上，会漏掉最难复现的那一类。
- 评分：❌ 只答"看 jstack" 3 / ⭕ 能分两类证据链、说清监控方法 6 / ✅ 双链排查 + 监控方法口径 + IllegalMonitorStateException + ownable 体系边界 + 工具链 + 静默缺陷 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把两把锁的版本演进串成一条线，标出 JEP 与改动。【P7】**
- 高分回答：**因为这两把锁的后续改动分别落在 AQS 父类、VarHandle 内部化与位宽上、而对外读写语义始终未变，所以**版本线要按"位拆分 → 乐观读 → 队列重写 → 扩位"串：主线是「**JDK 5 立 AQS 位拆分 → JDK 8 引入免 CAS 乐观读 → JDK 14 AQS 重写 → JDK 25 扩位**」：**JDK 5** `ReentrantReadWriteLock`（@since 1.5）与 AQS、ReentrantLock 同期进入 JUC，`Sync extends AbstractQueuedSynchronizer`、`SHARED_SHIFT=16`、上限 65535；**JDK 6** 引入 `AbstractQueuedLongSynchronizer`（@since 1.6，《AQS》第 18 题），为后来的扩位埋下伏笔；**JDK 8** `StampedLock`（@since 1.8，JEP 155 umbrella 子任务 "Add StampedLock"）与 `CompletableFuture`、`LongAdder` 同期交付，三种模式 + 模式转换；**JDK 9（JEP 193/266）** VarHandle 化让 StampedLock 的屏障/CAS 实现随之调整（`U.loadFence()` → VarHandle acquire 语义），对外 API 不变；**JDK 14（JDK-8229442）** AQS 与锁类整体重写（`Node` 状态模型换成 `status` 位、`waitStatus` 五态退场），**RRWL 仍基于 AQS、StampedLock 仍不基于 AQS**；**JDK 25（JDK-8352971，JBS: Fix Version 25，Resolved In Build b18）** RRWL 的 `Sync` 改 `extends AbstractQueuedLongSynchronizer`、`SHARED_SHIFT=32`、`MAX_COUNT=Integer.MAX_VALUE`、`tryAcquire(long)` 等签名改 long，外部 API 不变；**JDK 21u 起** StampedLock 与 AQLS/AQS 的队列清理代码共同维护（如 JDK-8386085 活锁修复）。边界：JEP 155 是 umbrella 而非 StampedLock 专属 JEP；JDK 25 扩位**不改变**读写互斥语义与锁降级；AQS 的 JDK 14 重写也不改变 RRWL 的 `tryAcquireShared` 流程骨架（只是底层队列实现换了）。反直觉点：**这套演进里真正改变"怎么答 65535"的是 JDK 25 的一次 enhancement（P4 优先级），而不是任何一次 JEP 级重构**——JDK 14 重写 AQS 时 RRWL 的 16 位拆分原样保留；能按"哪次改动落在哪个字段/父类"给版本线，比按发布版背新特性更能判 P7+。
- 评分：❌ 只答 JDK 5/8 引入 3 / ⭕ 知四五个节点、分清形态 6 / ✅ 完整演进线 + JEP/issue 编号 + AQLS 伏笔 + 14/25 两次改动区分 + 内核未变 + umbrella 口径 10

**19. 把两把锁与 AQS、CAS、JMM、死锁、synchronized、线程池、虚拟线程、CHM 串成体系。【P7】**
- 高分回答：**因为两把锁的全部语义都从"一个原子状态位 + 一套队列"长出，而线程、屏障、死锁定级与替代方案又在别的组件里，所以**联动要按"状态位 ↔ 底座"串：主线是「**一个原子状态位 + 一套队列，长出两种读并发策略**」：① **《AQS》** —— RRWL 的 `Sync` 就是 AQS 子类，读走 `acquireShared`/`doReleaseShared` 传播唤醒、写走 `acquire` 独占，`state` 高低位拆分是 AQS "state 语义由子类定义"的教科书用例；JDK 14 重写（JDK-8229442）换的是 `Node` 状态模型，JDK 25 换的是父类 AQLS。② **《CAS 与原子类》** —— `compareAndSetState` 加减 `SHARED_UNIT`、StampedLock 的 `state` CAS 与 `WBIT` 累加，与 `AtomicInteger`/VarHandle 排序模式同源；`@Contended` 用于**共享热点字段**（如 `Striped64.Cell`、`CHM.CounterCell`），`HoldCounter` 由 `ThreadLocal` 持有、不涉及伪共享。③ **《JMM》** —— volatile `state` 读写建立 hb 边，`validate` 的读屏障是"免互斥一致性"的凭据（第 12 题）。④ **《死锁》** —— 读→写升级成环是**锁顺序死锁**的一种；`ThreadMXBean.findDeadlockedThreads()` 只覆盖 monitor 与 ownable synchronizers，**StampedLock 不在其内**（第 17 题）；降级不释放干净造成的窗口则属正确性问题而非死锁。⑤ **《synchronized》** —— monitor 的 `_EntryList`/`_cxq` 与 AQS CLH 是两套队列；偏向锁 JDK 15 禁用/18 obsolete 移除，与 RRWL 的公平策略演进互相独立。⑥ **《线程池》** —— 锁竞争发生在 `ThreadPoolExecutor` 的 worker 线程上，读锁临界区里的阻塞 I/O 会连带拖垮 `ctl`/队列处理。⑦ **《虚拟线程与结构化并发》** —— JDK 21 起 synchronized 内阻塞 pin（JEP 491 在 24 消除）；RRWL/StampedLock 的 `park` 走 AQS/`LockSupport` 路径，虚拟线程上**仍是卸载而非 pin**，但虚拟线程海量并发会把 65535 重入上限从理论值变成可触及边界（第 18 题）。⑧ **《ConcurrentHashMap》** —— 读多写少场景常与 `computeIfAbsent`/`ForwardingNode` 的 CAS 路径互为替代，CHM 用**桶 + CAS（冲突时对桶头 `synchronized(f)`）**、RRWL 用共享计数，是"读并发"两条不同实现路线。统一取舍：**这两把锁管"一个共享对象的读写语义"，其余指南管"状态怎么同步、队列怎么排、线程从哪来、失败怎么定级"**。反直觉点：**RRWL 与 CHM 是 JDK 里"读并发"的两条独立答案**——一条把并发度编码进 AQS 的位拆分，一条把并发度编码进桶与 CAS；把它们都归成"分段锁思想"会同时错在 JDK 7→8 的 CHM 演进（《ConcurrentHashMap》第 18 题）和 RRWL 的共享传播机制上。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清状态位 6 / ✅ 八点联动 + 统一取舍 + 14/25 版本硬联动 + ownable 边界 + pin 区分 + "两条读并发路线" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**类名 + 版本 + 实现坐标 + 语义**"四元组做统一判据，四类最典型：① **版本错配** —— "65535 上限是 Java 一直如此"（实为 JDK 5–24 的 `SHARED_SHIFT=16`，JDK 25 起 `Integer.MAX_VALUE`）、"StampedLock 是 JDK 5 的"（实为 JDK 8）、"偏向锁移除导致 RRWL 重写"（JEP 374/491 属 monitor/虚拟线程线）；判据是核 `@since`、JEP Fix Version 与 issue 编号。② **归属错配** —— "StampedLock 基于 AQS"（不基于，自有 CLH 变体队列）、"读锁也有 Condition"（`UnsupportedOperationException`）、"乐观读是无锁所以字段必须 volatile"（靠 stamp 协议与 `loadFence`）、"`tryConvertToWriteLock` 在 RRWL 里也有"（RRWL 升级不可能）；判据是回类文档与源码坐标。③ **数值/形态错配** —— "`SHARED_UNIT=65535`"（实为 65536，`MAX_COUNT` 才是 65535）、"`WBIT=1`"（实为 128，`ORIGIN=256`）、"超限抛 RuntimeException"（实为 `Error("Maximum lock count exceeded")`）、"`tryOptimisticRead` 失败抛异常"（返回 0）；判据是常量定义与实测 ④ 段。④ **同版误并** —— 把 JEP 155 的 `CompletableFuture`/`LongAdder`、JDK 14 的 AQS 重写、JDK 25 的 RRWL 扩位都算进"StampedLock 的演进"（同期/同 umbrella 但不同组件）；判据是"这条改动是否落在 `ReentrantReadWriteLock.Sync` 或 `StampedLock` 的字段/方法上"。设计口径：**状态台账（版本/父类/常量）+ 读多写少才用共享 + 降级顺序与重检 + 乐观读局部变量快照与失败重读 + 临界区最小化**，五条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 25）；`as*Lock` 视图不改变底层不可重入语义。反直觉点：**这四类错误没有一类是"API 用错"，全是"版本、组件归属、常量数值记混"**——面试官追问读写锁时真正照妖的从来不是能不能写 `tryOptimisticRead`，而是能不能把 `SHARED_UNIT`/`MAX_COUNT`/`WBIT`/`SBITS` 与它们各自的版本钉死；能给出"核 @since/Fix Version + 回源码坐标 + 看改动落在哪个类"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + @since/Fix Version + 常量实数 + 设计五口径 + 数据截止 + "错在版本非 API" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 读写锁痛点与三互斥 | P5 |  |  |
| 概念 | 2 | RRWL vs StampedLock 定位 | P5 |  |  |
| 概念 | 3 | 三模式与 stamp | P5 |  |  |
| 机制 | 4 | state 高低位拆分与上限 | P7 |  |  |
| 机制 | 5 | tryAcquireShared 逐行与 HoldCounter | P7 |  |  |
| 机制 | 6 | 公平/非公平策略 | P6 |  |  |
| 机制 | 7 | 降级/升级/Condition | P6 |  |  |
| 底层 | 8 | StampedLock 版本位模型 | P7 |  |  |
| 底层 | 9 | 乐观读一致性与 validate | P7 |  |  |
| 底层 | 10 | 队列/不可重入/中断 | P7 |  |  |
| 底层 | 11 | tryConvertTo* 与视图 | P7 |  |  |
| 底层 | 12 | JMM 可见性凭据 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 乐观读写法与适用 | P6 |  |  |
| 实战 | 15 | 降级实战与写饥饿 | P6 |  |  |
| 实战 | 16 | 六方案选型维度 | P7 |  |  |
| 实战 | 17 | 线上排查归因 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP/issue | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 4、5、8、9、13、18、19 题——最能区分"会用 API"和"懂状态位、版本校验、65535 版本边界与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 读写锁是"两把独立的锁" | ❌ RRWL 用一个 AQS state 位拆分承载两种模式，读走 acquireShared、写走 acquire |
| 读读共享等于读不加锁 | ❌ 读锁仍要 CAS 改共享计数并维护每线程 HoldCounter；写密集时位拆分与 ThreadLocal 记账反而更慢 |
| RRWL 是 JDK 8 才有的 | ❌ @since 1.5(JDK 5)；StampedLock 才是 @since 1.8(JDK 8, JEP 155 子任务) |
| StampedLock 是 RRWL 的替代品 | ❌ 不可重入、无 Condition、无公平策略、不实现 Lock/ReadWriteLock；stamp 传错会抛 IllegalMonitorStateException |
| SHARED_UNIT=65535 | ❌ SHARED_UNIT=1<<16=65536；MAX_COUNT=EXCLUSIVE_MASK=(1<<16)-1=65535 |
| 65535 上限是 Java 一直如此 | ❌ 只对 JDK 5–24 的 16 位拆分成立；JDK 25(JDK-8352971) 改 AQLS、SHARED_SHIFT=32、MAX_COUNT=Integer.MAX_VALUE |
| 重入超限抛 RuntimeException | ❌ fullTryAcquireShared 抛 Error("Maximum lock count exceeded")，实测第 65536 次读锁重入触发 |
| HoldCounter 就是 state 高位 | ❌ state 高位是总读计数；HoldCounter/readHolds/firstReader/cachedHoldCounter 记每线程重入数 |
| 锁降级是"把锁调弱" | ❌ 先加读锁再放写锁，state 高低位短暂同时非零；靠 tryAcquireShared 的独占所有者豁免 |
| 读锁能升级成写锁 | ❌ RRWL 成环不可能(Javadoc: will never succeed)；StampedLock 可用 tryConvertToWriteLock 原子转换 |
| 读锁有 Condition | ❌ ReadLock.newCondition() 抛 UnsupportedOperationException；只有写锁独占才有 ConditionObject |
| 公平模式吞吐更高 | ❌ 类文档：非公平 normally have higher throughput；tryLock() 两种模式都不遵守公平设置 |
| 非公平模式完全不防写饥饿 | ❌ NonfairSync.readerShouldBlock() 用 apparentlyFirstQueuedIsExclusive() 挡插队读者（启发式） |
| StampedLock 基于 AQS | ❌ 自有 CLH 变体队列(RMODE/WMODE) + CAS + 短自旋；JDK 14 的 AQS 重写不影响其内核 |
| 乐观读是一种轻量读锁 | ❌ 不是锁、不写状态；tryOptimisticRead 返回版本 stamp 或 0(写锁期间)，读完必须 validate |
| validate 放在读字段之前 | ❌ 必须放在所有共享字段读进局部变量之后；失败则整组作废、升级 readLock 重读 |
| 乐观读会读到"半截"字段 | ❌ JLS 17.7 允许非 volatile long/double 字撕裂（volatile 才原子）；17.6 只管相邻字段/数组元素互不干扰；乐观读真正风险是"新 x + 旧 y"跨时刻不一致 |
| validate 失败需要别的线程 | ❌ 比的是 SBITS 版本位，同一线程自己加写锁推进 state 版本也会失败（实测 ⑤ 段） |
| WBIT=1 / ORIGIN=128 | ❌ WBIT=1L<<7=128、RBITS=127、RFULL=126、SBITS=~RBITS=-128、ORIGIN=WBIT<<1=256 |
| SBITS 与 ABITS 是互斥位段 | ❌ 刻意重叠；读者数超过 RFULL 溢出到 readerOverflow 字段，不抛异常 |
| StampedLock 可重入 | ❌ stamp 只是 state 版本快照、不含线程身份与持有计数；持写锁再 tryWriteLock 返回 0 |
| readLock()/writeLock() 响应中断 | ❌ 不响应；需 readLockInterruptibly/writeLockInterruptibly 或带超时的 try* 变体 |
| tryOptimisticRead 失败会抛异常 | ❌ 返回 0；转换/try* 类方法也多以 0 表失败而非异常 |
| 乐观读不做同步所以业务字段必须 volatile | ❌ 由 stamp 协议 + U.loadFence()/VarHandle acquire 屏障覆盖；但多字段一致性仍靠 validate |
| 写越频繁乐观读越快 | ❌ validate 失败率随写频率升高，反复升级悲观读可能比直接 readLock 更慢 |
| 虚拟线程里必须换 ReentrantLock | ❌ JEP 491(JDK 24) 已消除 synchronized pin；RRWL/StampedLock 的 park 走 LockSupport 卸载而非 pin |
| ThreadMXBean 能检测 StampedLock 死锁 | ❌ findDeadlockedThreads 只覆盖 monitor 与 ownable synchronizers；StampedLock 不在其内 |
| JEP 155 是 StampedLock 专属 JEP | ❌ 155 是 "Concurrency updates (jsr166e)" umbrella，同期还有 CompletableFuture/LongAdder/CHM v8 |
| JDK 14 重写 AQS 时改了 16 位拆分 | ❌ JDK-8229442 换的是 Node/status 状态模型；16 位拆分到 JDK 25 才由 JDK-8352971 扩位 |

---

> 考察逻辑：这是"一个状态位长出两种读并发"的题，**第一原理**是读读不互斥是共享状态换来的，不是靠多把锁——RRWL 把 AQS 单个 state 按位拆成"读计数 + 写重入数"，让读锁走 acquireShared 传播唤醒、写锁走独占路径；StampedLock 更进一步把版本号塞进 state，用 tryOptimisticRead + validate 做无锁读、以事后校验代替事前互斥。两者都从"一个原子状态位 + 一套队列"长出全部语义。
> 三互斥与共享成本 → 双版本定位 → 三模式与 stamp → state 高低位与 65535 → tryAcquireShared 逐行与 HoldCounter → 公平策略 → 降级/升级/Condition → WBIT/SBITS/ORIGIN → validate 一致性 → 队列与不可重入 → 模式转换 → JMM 凭据 → 综合代码六问 → 乐观读写法 → 降级实战与写饥饿 → 六方案选型 → 线上归因 → 版本演进 → 八指南体系联动 → 四类张冠李戴判据。
> 最能照妖的是 SHARED_UNIT=65536 而非 65535、65535 只到 JDK 24、独占所有者豁免支撑降级、Condition 只属写锁、validate 必须放在读之后、stamp 是版本快照不含线程身份、StampedLock 不基于 AQS——讲通就是 P6+；再能讲清 fullTryAcquireShared 自旋与 HoldCounter 三快路、WBIT 累加推版本与 loadFence、JDK 14/25 两次改动分别落在哪个类、"RRWL 与 CHM 是两条独立读并发路线"的体系划界，就是 P7+ 架构视角。