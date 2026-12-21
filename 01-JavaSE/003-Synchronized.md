# synchronized 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（实现即考点，须考到核心字段、状态机、关键方法流程、CAS/加锁路径）
> 共 **16 题 / 满分 160**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。
> synchronized 是"人人用过、追问到底层就露怯"的终极考点。核心两条线：**语义层**（原子性/可见性/有序性 + 三种用法）+ **实现层**（对象头 Mark Word + 监视器锁 + 锁升级）。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 synchronized 加锁、能说三种用法（方法/代码块/静态方法）、知道可重入 |
| **P6（中级）** | 讲清对象头 Mark Word、monitor、锁升级（偏向→轻量→重量）、与 volatile/Lock 的区别 |
| **P7+（高级/架构）** | 打通锁升级细节与自旋、锁消除/锁粗化、JIT 优化、与 AQS/CAS 的底层对比、虚拟线程 pin 问题 |

### 打分汇总规则
- 第一层 2 题平均 < 6 分 → **基础不合格**
- 第二层 3 题平均 < 7 分 → 仅停在会用、不懂原理
- 第三层 3 题偏低 → 不懂对象头与锁升级，上限 P6
- 第四层实战题（尤其第 11 题）→ 有无真实并发治理经验的分水岭
- 第五层 → 区分是否具备架构/底层视野

### 总分评级表（满分 160）

| 总分 | 评级 |
| --- | --- |
| < 50 | 并发基础薄弱 |
| 50~80 | 八股背诵到位，缺底层与实战，初级 |
| 81~112 | 理论扎实、有实战，P6 水平 |
| 113+ | 底层+源码+生产治理，P7+ 潜力 |

## 二、5 层 16 题

### 第一层：概念辨析【门槛题】

**1. synchronized 能保证什么？它和 volatile 的区别是什么？【P5】**
- 高分回答：synchronized 保证**原子性、可见性、有序性**三特性俱全；volatile 只保证**可见性 + 有序性**，**不保证原子性**（`i++` 是"读-改-写"三步，多线程下丢更新）。可见性由 monitor 语义提供：解锁前把工作内存中的变量刷回主存、加锁时从主存重新读（对应 JMM 的监视器锁规则：解锁 happens-before 后续对同一锁的加锁）；原子性靠互斥让临界区整体执行；有序性是 as-if-serial 下临界区内**允许重排**但对外表现像串行。volatile 的可见性靠 `lock` 前缀指令触发缓存失效与写回，有序性靠 StoreStore/LoadLoad/LoadStore/StoreLoad 四种内存屏障禁止跨越屏障的重排序（与 #20 JMM 联动）。边界：synchronized 的"有序性"不是禁止重排，而是 **monitor acquire/release 建立的 happens-before + 互斥**共同造成的结果，且只对抢同一把锁的线程成立——临界区外不加锁的读不受保护，这正是 DCL 不加 volatile 仍会出问题的根因（第 11 题）。反直觉点：**有序性的准确含义是"monitor 的 acquire/release 建立 happens-before"**——它只对**抢同一把锁的线程**保证临界区内的重排不会泄露出去；既不禁止临界区**内部**的指令重排，也保护不了**临界区外不加锁的读**（DCL 的第一次检查 `if (instance == null)` 正是后者，所以仍需 volatile）。"synchronized 能禁止重排"和"synchronized 保证有序"都是把 happens-before 错读成屏障的说法。
- 评分：❌ 以为 volatile 也能保证原子性、说不清 synchronized 如何保证可见性 3 / ⭕ 知道三特性但说不清原理 6 / ✅ 三特性 + volatile 能力边界 + 监视器锁规则 + 有序性非禁重排 10

**2. synchronized 三种用法？锁对象分别是什么？【P5】**
- 高分回答：因为 monitor 绑定在对象上（Mark Word → ObjectMonitor），所以锁对象的归属直接决定互斥范围：①**实例方法**锁 `this`（当前实例）；②**静态方法**锁当前类的 `Class` 对象（类锁）；③**同步代码块**锁括号里指定的对象 `synchronized(obj)`。字节码层差异：同步代码块编译成显式的 `monitorenter` / `monitorexit`；同步方法靠方法 `access_flags` 里的 `ACC_SYNCHRONIZED`（0x0020），由 JVM 在方法调用/返回时隐式获取释放。互斥边界：实例锁与类锁是**两把不同的锁**，互不互斥；不同实例的实例锁也互不互斥；同一实例的所有 synchronized 实例方法共享一把 this 锁。边界：`synchronized(SomeClass.class)` 与静态 synchronized 方法锁的是同一个 Class 对象，会互斥；`synchronized(this)` 在继承/代理场景可能锁到非预期对象。反直觉点：**"同步方法"和"同步块"的锁可以完全相同，但字节码实现路径完全不同**——一个靠标志位、一个靠指令，这决定了异常表处理与多个 `monitorexit` 的存在（第 3 题）。
- 评分：❌ 以为静态方法和实例方法用同一把锁、以为不同实例会互斥 3 / ⭕ 知道三种但说不清锁对象 6 / ✅ 三种 + 锁对象 + 字节码差异 + 互斥边界 10

### 第二层：核心机制【区分中级水平】

**3. synchronized 的底层实现原理？monitorenter/monitorexit 是什么？【P6】**
- 高分回答：同步代码块编译为 `monitorenter`（进入时）与 `monitorexit`（正常退出），**编译器会为异常路径额外生成 monitorexit**，所以 `javap` 里一个同步块常对应多个 `monitorexit` 指令，保证异常也能释放锁。每个 Java 对象关联一个 **monitor（ObjectMonitor，HotSpot C++ 实现）**：enter 时尝试成为 `_owner`、计数器 `_recursions` +1（可重入），exit 时 -1、归零才真正释放并唤醒等待者。同步方法则是 `ACC_SYNCHRONIZED` 标志，调用时 JVM 隐式 `enter`、`areturn`/异常返回时隐式 `exit`。因为锁状态记在对象头的 **Mark Word**（第 5 题），所以"锁的是哪个对象"直接决定 Mark Word 里那份状态被谁改——这也是第 2 题锁对象归属为何重要的底层原因。边界：monitor 是 JVM 层概念，`java.lang.Object` 的 `wait/notify` 也是基于它的 WaitSet（第 15 题），与 JUC 的 `Condition`（AQS 条件队列）不是一套东西（与 #22 联动）。反直觉点：**synchronized 不是"字节码里的一段加锁代码"，而是"对象头状态 + JVM 解释器/ JIT 插入的 enter/exit 协作"**——同一份 Java 代码在偏向/轻量/重量三态下走的是完全不同的机器路径（第 6 题）。
- 评分：❌ 以为 synchronized 是纯关键字无字节码体现、不知有多个 monitorexit 3 / ⭕ 知道 monitor 但细节模糊 6 / ✅ 双指令 + 异常路径多 exit + ACC_SYNCHRONIZED + monitor 计数器 10

**4. synchronized 是可重入锁吗？为什么要有可重入？【P6】**
- 高分回答：是**可重入锁**。monitor 维护 `_owner`（持有线程）与 `_recursions`（重入计数），同一线程再次进入只 +1、退出 -1，归零才真释放。必要性：子类重写 synchronized 方法时调 `super.method()`、或同一对象多个 synchronized 方法互相调用、或递归加锁——若不可重入，第二次 enter 会被自己持有的锁挡住，形成**自我死锁**。HotSpot 的 `ObjectMonitor::enter` 里先判 `_owner == Self` 则 `_recursions++` 直接返回，正是这条路径。边界：重入计数只在**同一把锁**（同一个对象/Mark Word 对应的 monitor）上累加，换锁对象互不相干；`wait()` 会**释放锁并清零重入计数**（唤醒后重新竞争并恢复到原重入层数），这是 `wait` 与 `LockSupport.park` 的关键差别（与 #10、#22 LockSupport permit 联动）。反直觉点：可重入性让"锁的释放"变成**计数归零**而非一次 exit，所以异常路径多生成的 `monitorexit` 与 finally 里的手工释放都不必担心"提前放锁"——但写 `ReentrantLock` 时忘记 `unlock()` 就没有这层保护。
- 评分：❌ 以为重复加锁会死锁、说不清计数器作用 3 / ⭕ 知道可重入说不清实现 6 / ✅ 计数器 + _owner 判据 + 必要性场景 + wait 清零边界 10

**5. 对象头 Mark Word 是什么？synchronized 锁信息存在哪？【P6】**
- 高分回答：HotSpot 对象头含 **Mark Word** + Klass Pointer（数组还多 4 字节长度）。64 位下 Mark Word 占 **8 字节**，内容随锁状态**动态复用位域**：无锁（normal）态完整布局为 `unused:25 | hash:31 | unused_gap:1 | age:4 | biased_lock:1 | lock:2`（合计 64 位 / 8 字节，`lock:2 = 01`），即 **64 位下 identity hashcode 是 31 位**；25 位是 **32 位布局**（`hash:25 | age:4 | biased:1 | lock:2`）的数字，不能混用；偏向锁存偏向线程 ID（54 位）+ epoch（2 位）+ 年龄 + `01`；轻量级锁存**指向栈中 Lock Record 的指针**（62 位）+ `00`；重量级锁存**指向 ObjectMonitor 的指针**（62 位）+ `10`；GC 标记态为 `11`。因为锁状态就记在每个对象自己的 Mark Word 里，JVM 不需要全局锁表，且不同对象的锁可以完全并行升级；**升级的本质就是 CAS 替换 Mark Word 的内容**（偏向用 CAS 写线程 ID，轻量用 CAS 把 Mark Word 换成 Lock Record 指针，重量则把 Mark Word 指向 ObjectMonitor）。边界：hashCode 一旦被计算（identity hash），偏向锁就**不能再用**（位域冲突，需撤销），这是 `System.identityHashCode(obj)` 会连带影响锁优化的冷门点。反直觉点：**"锁"不是一个附加在对象上的结构，而是对象头 8 字节里随状态改写的一段位模式**——所以"锁信息存在全局表"是错的，也解释了为什么锁升级"只升不降"——但要注意**这不是位信息丢失**：轻量级锁 unlock 会把 Lock Record 里保存的 displaced header **CAS 原样写回** Mark Word，重量级锁的 `ObjectMonitor` 也保存了 `_header`、释放时恢复，hashcode/分代年龄都不会丢。"只升不降"指的是对象在竞争过程中**不会退回偏向/无锁路径**这一状态流转规则，而非内容不可还原。
- 评分：❌ 以为锁信息存在某个全局表、不知 Mark Word 布局随锁升级变化 3 / ⭕ 知道 Mark Word 说不清动态布局 6 / ✅ 8 字节 + 64 位 normal 态 31 位 hash + 各态位布局 + 升级即 CAS 改写 + displaced header 还原 + hashcode 冲突边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**6. 锁升级（锁膨胀）的完整过程？为什么要锁升级？【P6】**
- 高分回答：JDK 6 后四种状态、级别由低到高：**无锁(01) → 偏向锁(01+偏向位) → 轻量级锁(00) → 重量级锁(10)，对单个对象只升不降**（类级别有批量重偏向/批量撤销，第 14 题）。①偏向锁：无真实竞争，CAS 把线程 ID 写进 Mark Word，同一线程再进入零成本（只比对线程 ID + epoch）。②轻量级锁：第二个线程来竞争（或有 hashcode 计算等破坏偏向的条件），撤销偏向，线程在栈帧建 **Lock Record** 存原 Mark Word 副本，CAS 把对象 Mark Word 换成指向 Lock Record 的指针；失败者**自适应自旋**循环 CAS。③重量级锁：自旋仍失败/竞争加剧，膨胀为 `ObjectMonitor`，Mark Word 指向它，未获锁线程 park 阻塞，涉及用户态↔内核态切换。动机来自实测统计：**绝大多数同步块无竞争或仅线程交替执行**，用偏向/轻量避免每次都走 OS 互斥量。边界：偏向锁自 **JDK 15（JEP 374）默认禁用并 deprecated，JDK 18（JDK-8256425）obsolete 并移除实现，JDK 19（JDK-8268573）清理过期参数**（第 8 题），所以现代 JDK 上"无竞争 → 直接轻量锁"才是实际路径，"偏向"更多是历史与源码考察价值。反直觉点：**升级的触发者是"竞争者"而不是"持有者"**，且每一级都是"先乐观 CAS、失败再升"——这套"乐观优先、冲突再升级"的哲学与 CHM 的空桶 CAS → 锁桶头完全同构（与 #16 CHM 联动）。
- 评分：❌ 以为 synchronized 一直是重量级锁、升级顺序说反、以为能降级 3 / ⭕ 知道三级说不清升级条件 6 / ✅ 四态 + 各级触发条件 + Mark Word 改写 + 动机 + JDK15/18/19 废弃边界 10

**7. 轻量级锁的自旋是什么？自旋会不会一直转？【P6】**
- 高分回答：轻量级锁 CAS 失败时线程**不立即阻塞，而是循环 CAS 重试（自旋）**，因为持有者通常很快释放，自旋可省下线程挂起/唤醒的系统调用开销；自旋消耗 CPU，故 JDK 6 起改为**自适应自旋**：次数/时间由前一次在**同一锁**上的自旋成功率动态决定——刚成功过则允许更多次，很少成功则减少甚至跳过直接膨胀。膨胀后进入 `ObjectMonitor` 还会经历一轮 `TrySpin`/`Knob_SpinBefore` 之类的短自旋再 park，所以"自旋"其实横跨轻量与重量两阶段。边界：单核 CPU 上自旋无意义（持有者没机会运行），JVM 会直接跳过；自旋不是锁状态之外的"第五态"，只是升级路径上的等待策略。反直觉点：**自旋是"用 CPU 换延迟"的亏本买卖在某些场景被主动选择**，所以自适应自旋的存在恰恰说明 JVM 承认"自旋不总是更快"——那种"自旋一定比阻塞好"的说法经不起追问。
- 评分：❌ 以为自旋无上限、不知自适应自旋 3 / ⭕ 知道自旋不知自适应 6 / ✅ 目的 + 自适应判据 + 膨胀前短自旋 + 单核边界 10

**8. 偏向锁为什么在 JDK 15 后被废弃/默认关闭？【P7】**
- 高分回答：偏向锁为"同一线程反复进入"设计，收益来自跳过 CAS；但现代应用大量使用并发集合、线程池 worker 交替访问同一锁，**真实无竞争且单线程独占的场景变少**，收益下降。成本侧：偏向撤销（revoke）需要 **safepoint（全局安全点）** 暂停所有线程并改动对象头 Mark Word，批量撤销（第 14 题）逻辑复杂、增加 JVM 维护负担，在大型应用里 safepoint 成本越来越贵。故时间轴是三步：**JDK 15（JEP 374）默认禁用 `-XX:+UseBiasedLocking` 并标记 deprecated；JDK 18（JDK-8256425 "Obsolete Biased Locking in JDK 18"）将其 obsolete 并移除实现；JDK 19（JDK-8268573）清理过期参数**。本机实测可验证：JDK 17 对 `-XX:+UseBiasedLocking` 提示 "deprecated in version 15.0"，JDK 21/24 直接报 `Unrecognized VM option 'UseBiasedLocking'`，所以"JDK 24 才移除"是错的；`JDK-8231632` 是 `HttpURLConnection::usingProxy` 的修复单，与偏向锁无关。过渡期手动打开也只对 **JDK 15–17** 成立（18 是 obsolete 告警但忽略，19+ 不识别）。边界：废弃的是"偏向锁这个优化"，不是锁升级机制本身；轻量/重量与自适应自旋、锁消除/粗化都还在。反直觉点：**"优化被删掉"往往不是因为它变慢了，而是因为维护它的全局成本（safepoint）超过了收益**——这是 JVM 演进里反复出现的判据，也是判断候选人是否跟进版本而非背八股的分水岭。
- 评分：❌ 以为偏向锁永远最优、不知已被废弃 3 / ⭕ 知道废弃说不清原因 6 / ✅ 收益下降 + safepoint 撤销成本 + JEP 374 / JDK18 / JDK19 三步 + 保留机制边界 10

### 第四层：实战应用【照妖镜区】

**9. synchronized 和 ReentrantLock 的区别？如何选型？【P6】**
- 高分回答：因为 synchronized 是 JVM 内置语义而 ReentrantLock 是 Java 层 AQS 实现，所以能力边界完全不同，按维度给结论——**实现层次**：synchronized 是 JVM 内置（Mark Word + ObjectMonitor + 锁升级）；ReentrantLock 是 Java API 层，内部 **Sync 继承 AQS**，用 `volatile int state` 记重入次数 + CLH 队列 + `LockSupport.park/unpark`。**释放**：synchronized 异常也自动释放；ReentrantLock 必须 `try/finally` 手工 `unlock()`。**可中断**：synchronized 等待锁不可中断；ReentrantLock 有 `lockInterruptibly()`。**超时**：synchronized 无；ReentrantLock 有 `tryLock(timeout)`。**公平性**：synchronized 非公平；ReentrantLock 可构造公平锁（`hasQueuedPredecessors()` 判排队）。**条件队列**：synchronized 只有对象的一个 WaitSet（`wait/notify`）；ReentrantLock 可 `newCondition()` 多个（与 #22 联动）。**性能**：现代 JDK synchronized 经锁升级/自旋/锁消除后已很接近，简单场景优先 synchronized（不易写错、自动释放）；需要高级能力才用 ReentrantLock。边界：**虚拟线程场景下两者不对称**——JDK 24 之前 synchronized 内阻塞会 pin 载体线程，ReentrantLock 不会（第 13 题），这是 JDK 21 高并发 I/O 里选 Lock 的硬理由，而非性能。反直觉点："ReentrantLock 更快"是 JDK 5/6 时代的老结论，**今天更该按"能力维度"而非"性能"选型**。
- 评分：❌ 以为 ReentrantLock 性能一定更好、忘了解锁放 finally 3 / ⭕ 知道差异说不清场景 6 / ✅ 七维度逐项 + 按需求选型 + 性能认知 + 虚拟线程边界 10

**10. wait/notify 为什么必须在 synchronized 里调用？sleep 和 wait 区别？【P6】**
- 高分回答：`wait()` 会**释放锁**并把线程放入 ObjectMonitor 的 **WaitSet**，前提是线程持有该对象的 monitor（对应第 4 题的 `_owner`）；不在同步块调用会抛 `IllegalMonitorStateException`。必须持锁的根因是**竞态**："检查条件 → 不满足则 wait → 被 notify 唤醒"这三步必须在同一把锁的临界区内，否则检查完到 wait 之间条件可能已被别的线程改掉并发出通知，造成**丢失信号**（与 #22 的 `LockSupport` permit 不丢信号形成对照）。`notify()` 把 WaitSet 中一个线程移到 EntryList/cxq 重新抢锁，`notifyAll()` 全部移入。对比 sleep：① `sleep` 是 `Thread` 静态方法、`wait` 是 `Object` 方法；② **sleep 不释放锁、wait 释放**；③ sleep 到时自醒、wait 需 notify/notifyAll 或超时；④ sleep 随处可调、wait 须同步块；⑤ `wait` 响应中断抛 `InterruptedException`，`sleep` 同样抛，但二者唤醒原因不同。边界：被唤醒不等于条件成立（虚假唤醒，第 16 题），且 `notify` 后线程**仍需重新抢锁**才能从 wait 返回。反直觉点：**wait/notify 绑定在 Object 上而不是 Thread 上**，是因为 monitor 属于对象（Mark Word → ObjectMonitor），所以"唤醒哪个线程"由对象的 WaitSet 决定，而不是由线程 ID 指定——这是它与 `LockSupport.unpark(thread)` 精准唤醒的根本差异（与 #22 联动）。
- 评分：❌ wait/sleep 释放锁说反 3 / ⭕ 知道在同步块说不清原因 6 / ✅ 释放锁 + WaitSet 竞态原因 + 五点对比 + 精准唤醒边界 10

**11.【综合代码题】读下面实测通过的代码，回答四问。【P7】**

> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；演示性同步用 `CountDownLatch` 对齐，可重复运行）

```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicBoolean;

/** 综合代码题：DCL 的 volatile 修复、字符串字面量锁的跨代码共享、wait 的 while 重校验范式。
 *  可重复运行，输出稳定；演示性同步用 CountDownLatch 对齐。 */
public class SynchronizedComprehensiveDemo {
    private static final String LOCK_LITERAL = "lock";   // 与字面量 "lock" 是同一常量池对象

    // 场景A：无 volatile 的 DCL（重排序窗口在并发下才暴露）
    static class UnsafeSingleton {
        private static UnsafeSingleton instance;
        private final int v;
        private UnsafeSingleton() { v = 42; }
        static UnsafeSingleton getInstance() {
            if (instance == null) {
                synchronized (UnsafeSingleton.class) {
                    if (instance == null) instance = new UnsafeSingleton();
                }
            }
            return instance;
        }
        int value() { return v; }
    }

    // 场景A'：加 volatile 后禁止 2/3 步重排序
    static class SafeSingleton {
        private static volatile SafeSingleton instance;
        private final int v;
        private SafeSingleton() { v = 42; }
        static SafeSingleton getInstance() {
            if (instance == null) {
                synchronized (SafeSingleton.class) {
                    if (instance == null) instance = new SafeSingleton();
                }
            }
            return instance;
        }
        int value() { return v; }
    }

    // 场景C：条件等待必须用 while 重校验
    static class BoundedBuffer {
        private final Object lock = new Object();
        private int n = 0;
        void produce() throws InterruptedException {
            synchronized (lock) {
                while (n >= 1) lock.wait();      // 换成 if 在 notifyAll 下会越界
                n++;
                lock.notifyAll();
            }
        }
        void consume() throws InterruptedException {
            synchronized (lock) {
                while (n <= 0) lock.wait();
                n--;
                lock.notifyAll();
            }
        }
        int size() { synchronized (lock) { return n; } }
    }

    public static void main(String[] args) throws Exception {
        System.out.println("A 无volatile: " + UnsafeSingleton.getInstance().value()
                + "（单线程运行看不出重排序问题）");
        System.out.println("A' 加volatile: " + SafeSingleton.getInstance().value());

        // 场景B：两段毫不相干的代码锁同一字符串字面量 → 意外互斥
        AtomicBoolean aReleased = new AtomicBoolean(false);
        CountDownLatch aEntered = new CountDownLatch(1);
        Thread a = new Thread(() -> {
            synchronized ("lock") {
                aEntered.countDown();
                try { Thread.sleep(200); }
                catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                aReleased.set(true);
                System.out.println("B段 A 持锁结束");
            }
        });
        Thread b = new Thread(() -> {
            try { aEntered.await(); }
            catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            synchronized (LOCK_LITERAL) {
                System.out.println("B段 B 进入时 A 已释放=" + aReleased.get()
                        + "（证明锁的是同一常量池对象）");
            }
        });
        a.start(); b.start(); a.join(); b.join();

        BoundedBuffer buf = new BoundedBuffer();
        Thread p = new Thread(() -> {
            for (int i = 0; i < 3; i++) {
                try { buf.produce(); }
                catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            }
        });
        Thread c = new Thread(() -> {
            for (int i = 0; i < 3; i++) {
                try { buf.consume(); }
                catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            }
        });
        p.start(); c.start(); p.join(); c.join();
        System.out.println("C while 重校验后 size=" + buf.size());
    }
}
```

  四问：① A 段无 volatile 的 DCL 有什么隐患？为什么单线程运行看不出来？② B 段为什么两段不相干的代码会互斥？③ A' 的 volatile 具体禁止了什么？④ C 段把 while 换成 if 会怎样？
- 高分回答：实测输出（`javac` 编译 + 多次运行稳定）：`A 无volatile: 42（单线程运行看不出重排序问题）`、`A' 加volatile: 42`、`B段 A 持锁结束`、`B段 B 进入时 A 已释放=true（证明锁的是同一常量池对象）`、`C while 重校验后 size=0`。① `new UnsafeSingleton()` 是 1 分配内存 → 2 初始化对象（写 `v=42`）→ 3 把引用赋给 `instance` 三步；**synchronized 不禁止临界区内的重排序**（第 1 题），2、3 可重排，线程 T1 执行到 3 但 2 未完时 T2 在**同步块外的第一次检查**看到 `instance != null`，直接返回未初始化完成的对象，`value()` 可能读到 0 或使用到半初始化状态。单线程/低并发下窗口极小，实测输出恒为 42，所以"跑一遍没问题"完全不能证明安全。② 字符串字面量 `"lock"` 与 `static final String LOCK_LITERAL = "lock"` 都指向**常量池/intern 后的同一个 String 对象**（编译期常量折叠），两段毫不相干的代码等于锁同一把锁，造成意外互斥甚至死锁；`Integer.valueOf(1)` 在 `-128~127` 缓存范围内同理。修法是 `private static final Object LOCK = new Object();`。③ volatile 写前插入 StoreStore、写后插入 **StoreLoad 全屏障**，禁止"引用赋值"重排到"初始化"之前，并保证写完后其他线程能看到最新值（与 #20 JMM 联动）。④ `notifyAll()` 唤醒多个等待者或发生虚假唤醒时（第 16 题），`if` 只校验一次就往下走，`n` 会被越界修改；`while` 每次唤醒重校验，实测 3 生产/3 消费后 `size=0`，说明容量约束未被破坏。反直觉点：**四段代码里最危险的 A 段，实测却永远正确**——并发 bug 的不可复现性恰恰是它最难排查的原因，所以只能靠 JMM 规则推导，不能靠跑一次验收。
- 评分：❌ 两处以上隐患看不出 3 / ⭕ 只看出 DCL 与锁共享之一 6 / ✅ 四问全对 + 实测输出 + 三步重排推演 + volatile 屏障 + while 范式 10

### 第五层：开放深潜【P7+ 区分度】

**12. JIT 对 synchronized 有哪些优化？锁消除、锁粗化是什么？【P7】**
- 高分回答：**锁消除（Lock Elimination）**由**逃逸分析**（`-XX:+DoEscapeAnalysis`，JDK 6u23 起默认开启，JDK 8 中默认开启）驱动：JIT 证明某对象不会逃逸出当前线程/方法（如方法内局部 `StringBuffer`），则其上所有 `monitorenter/exit` 在编译后的本地代码里被直接删掉，因为不存在跨线程竞争。**锁粗化（Lock Coarsening）**：若一连串连续操作对同一对象反复加锁解锁（典型是循环体内 `synchronized`），JIT 把锁范围**合并扩大到整个序列之外**，减少加解锁次数；HotSpot 还有 `-XX:+EliminateLocks` 相关优化与嵌套锁合并。加上第 6 题的锁升级、第 7 题自适应自旋，synchronized 在现代 JDK 多数场景已接近甚至优于 ReentrantLock（第 9 题）。边界：逃逸分析是**JIT 层（C2）**的编译期优化，解释执行与 C1 阶段不生效；且一旦对象被发布到其他线程（存入字段/集合/静态变量），优化立即失效。反直觉点：**"代码里写了 synchronized"不等于"运行时真的加了锁"**——所以拿 JMH 微基准测 synchronized 开销时，若对象未逃逸，测到的可能是被消除后的 0 成本，结论完全失真（与 #35 JIT/逃逸分析联动）。
- 评分：❌ 不知锁优化 3 / ⭕ 知道锁升级不知消除/粗化 6 / ✅ 逃逸分析 + 消除 + 粗化 + C2/发布边界 + 基准失真 10

**13. synchronized 在虚拟线程（Java 21）下有什么问题？如何演进？【P7】**
- 高分回答：虚拟线程遇阻塞 I/O 会**卸载（unmount）**释放载体线程（carrier thread）给其他虚拟线程用；但在 **synchronized 块/方法内阻塞会被"钉住"（pin）**——因为 monitor 的持有者是平台线程语义，JVM 无法在保持 ObjectMonitor 所有权的同时把虚拟线程栈搬走。结果是**载体线程池（默认大小 ≈ CPU 核数的 ForkJoinPool）被 pin 占满**，虚拟线程调度失效，吞吐塌回平台线程水平。JDK 21 的规避手段是用 `ReentrantLock`（AQS 的 park/unpark 可卸载）替代 synchronized，或用 `java.util.concurrent` 里的并发结构（与 #16 CHM 锁桶头临界区极短不 pin 的边界对照）。**JDK 24（JEP 491：Synchronize Virtual Threads without Pinning）** 改造了 ObjectMonitor，使 synchronized 内阻塞也能卸载，pin 限制消除。边界：pin 只在"synchronized 内发生**阻塞**"时触发，纯 CPU 计算或短临界区不构成问题；`Object.wait()` 在 JDK 21 同样会 pin（JDK 24 一并解决）。反直觉点：**JDK 21 虚拟线程的最大敌人不是锁竞争，而是"锁里做 I/O"这种写法**——它让"每请求一个虚拟线程"的架构悄悄退化，且从监控上只看到载体线程忙、看不出 pin 原因（与 #38 虚拟线程、#19 锁升级联动）。
- 评分：❌ 不知 pin 问题 3 / ⭕ 知道有问题说不清机制 6 / ✅ 钉住机制 + 载体线程池 + ReentrantLock 规避 + JEP 491 + 阻塞边界 10

**14. 批量重偏向（Bulk Rebias）与批量撤销（Bulk Revoke）是什么？为了解决偏向锁的什么性能缺陷？【P7】**
- 高分回答：偏向锁假设"锁只被一个线程访问"，第二个线程来竞争就要**撤销偏向（revoke）**并升级为轻量级锁；撤销需 **safepoint（全局安全点）** 暂停线程、改动 Mark Word，单个撤销成本很高。JVM 为每个 Klass 维护偏向撤销计数：达 **`BiasedLockingBulkRebiasThreshold = 20`** 触发**批量重偏向**——推进该类的 **epoch（偏向纪元，Mark Word 里 2 位）**，让存活对象可以重新偏向新线程而**不必逐个撤销**；再达 **`BiasedLockingBulkRevokeThreshold = 40`** 触发**批量撤销**——整类禁用偏向，后续对象直接进入轻量级锁。这两个机制是"单对象只升不降"之外的**类级批量刷新**：前者看似"偏向回退"，实则是换线程重偏向，不违反单对象升级路径。因为补偿逻辑复杂、safepoint 成本随应用规模上升，它们正是第 8 题偏向锁在 JDK 15 deprecated、JDK 18 obsolete 并移除、JDK 19 清理参数的重要动因。边界：阈值是 HotSpot 产品级默认值，可用 `-XX:BiasedLockingBulkRebiasThreshold` / `-XX:BiasedLockingBulkRevokeThreshold` 调整；JDK 15 后偏向默认关闭、JDK 18 后实现已移除，这些机制在生产上不再触发，但仍是源码级考察点。反直觉点：**"批量重偏向"不是把锁降级回偏向态，而是用 epoch 让整类对象一次性"换主人"**——同一个 20/40 计数按类而非按对象统计，这是它容易被误读成"锁升级可回退"的原因。
- 评分：❌ 以为偏向锁撤销是免费的、把批量重偏向当成锁升级回退、不知道与废弃的关系 3 / ⭕ 知道名字但说不清阈值与动机 6 / ✅ 撤销成本 + 20/40 阈值 + 类级 epoch + 单对象/类级区分 + 与废弃关联 10

**15. ObjectMonitor 的核心结构是什么？cxq、EntryList、WaitSet 分别是什么？竞争加锁的完整链路？【P7】**
- 高分回答：升级到重量级锁后 Mark Word（`10`）指向 HotSpot C++ 的 **ObjectMonitor**。核心字段：`_owner`（持锁线程）、`_recursions`（重入数）、`_count`、**`cxq`（ContentionList，抢锁失败新入队的栈式/头插队列）**、**`EntryList`（准备再次竞争锁的候选列表）**、**`WaitSet`（调用 `wait()` 挂起的线程集合，双向循环链表）**。抢锁链路：`ObjectMonitor::enter` 先 CAS `_owner` 或判重入，失败则短自旋（`TrySpin`），仍失败把自己包装成 `ObjectWaiter` 入 **cxq** 并 `park`；`exit` 时按 `QMode` 策略（**以 JDK 8 HotSpot 为准，默认 `QMode=0`**；它属 `Knob_QMode` 一类内部调试参数，默认值与实现随版本有变化，不当稳定语义）在 EntryList 为空时**把 cxq 整体搬入 EntryList**，再唤醒一个（`ExitSuspendEquivalent`/`unpark`）去重新 CAS 抢锁，故 **synchronized 是非公平的**（新来线程可直接 CAS 插队）。`wait()` 把当前线程加入 WaitSet 并**释放锁（保存重入计数）**，`notify()` 按策略把 WaitSet 一个节点移到 cxq 或 EntryList，`notifyAll()` 全部移入。边界：这些线程在 JVM 内部队列里 `park` 阻塞、涉及系统调用（"重量"的来源），与 AQS 的 **CLH 队列"自旋 + 前驱 SIGNAL 信号"**风格不同，但"排队 + 非公平抢占"思想一致（与 #22 联动）；也没有 AQS 那种 `state` 变量，`_recursions` 与 `_owner` 才是重入依据。反直觉点：**cxq 与 EntryList 不是两个"等待池"，而是同一批线程的"新入队区"与"待唤醒候选区"**——默认 QMode 下先搬再唤醒，所以"被唤醒的顺序"并不等于"入 cxq 的顺序"，这也是解释 synchronized 非公平性的源码级证据。
- 评分：❌ 把 cxq 和 EntryList 混为一谈、以为 synchronized 也有类似 AQS 的 state 变量、说不清 wait() 的线程为何不在 EntryList 里 3 / ⭕ 知道有队列但分不清三者 6 / ✅ 三队列 + QMode 搬移链路 + 非公平成因 + 与 AQS 对比 + park 开销 10

**16. 什么是"虚假唤醒"（Spurious Wakeup）？为什么 wait() 必须写在 while 循环里而不是 if 里？【P7】**
- 高分回答：**虚假唤醒**指线程在没有被 `notify/notifyAll`、也没有被中断或超时的情况下从 `wait()` 返回。它源自 OS/线程库层（pthread condvar、Linux futex）的实现特征：底层条件变量允许无明确信号时返回（为容忍信号中断、内核唤醒合并等），JVM 的 `Object.wait` 沿用该语义、**不在 Java 层屏蔽**。因此"被唤醒 ≠ 条件成立"：除虚假唤醒外，还可能是 `notifyAll` 唤醒多个等待者、或另一个消费者已抢先消费了资源。若写 `if (条件不成立) wait()`，唤醒后直接往下执行就可能越界；正确范式是 `while (条件不成立) { wait(); }` 每次重校验，`ArrayBlockingQueue`、`LinkedBlockingQueue` 的 `notEmpty/notFull` 与 `Condition.await` 全部照此实现（与 #22 Condition 联动）。实测（第 11 题 C 段）：3 生产/3 消费在 `notifyAll` 下用 while 得 `size=0`，改成 if 会破坏 `n>=1` 的容量约束。边界：**虚假唤醒与中断是两回事**——中断抛 `InterruptedException` 且有明确中断标志；在 `synchronized` 之外调 `wait` 抛 `IllegalMonitorStateException`（第 10 题）。反直觉点：**while 循环不是"防御性编程的洁癖，而是条件变量语义的强制要求"**——JDK 自己在 `AbstractQueuedSynchronizer.ConditionObject.await` 里也是 `while (!isOnSyncQueue(node)) { LockSupport.park(this); ... }`，两个体系不约而同用了同一个范式。
- 评分：❌ 用 if 且说不出原因、以为只有 notifyAll 才需要 while、把虚假唤醒和中断混淆 3 / ⭕ 知道用 while 但只答"防止多个被唤醒" 6 / ✅ 定义 + pthread/futex 底层来源 + while 重校验 + AQS 同款范式 + 与中断区分 10

## 三、面试打分记录表（满分 160）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 三特性+vs volatile | P5 |  |  |
| 概念 | 2 | 三种用法+锁对象 | P5 |  |  |
| 机制 | 3 | monitorenter/exit | P6 |  |  |
| 机制 | 4 | 可重入+计数器 | P6 |  |  |
| 机制 | 5 | 对象头 Mark Word | P6 |  |  |
| 底层 | 6 | 锁升级全过程 | P6 |  |  |
| 底层 | 7 | 自旋+自适应 | P6 |  |  |
| 底层 | 8 | 偏向锁废弃 | P7 |  |  |
| 实战 | 9 | vs ReentrantLock 选型 | P6 |  |  |
| 实战 | 10 | wait/notify+sleep | P6 |  |  |
| 实战 | 11 | 综合代码题(DCL+锁共享+while) | P7 |  |  |
| 开放 | 12 | 锁消除/粗化 | P7 |  |  |
| 开放 | 13 | 虚拟线程 pin | P7 |  |  |
| 开放 | 14 | 批量重偏向/批量撤销 | P7 |  |  |
| 开放 | 15 | ObjectMonitor 三队列 | P7 |  |  |
| 开放 | 16 | 虚假唤醒+while | P7 |  |  |
| **合计** |  |  |  | **/160** |  |

**关键拉分项**：第 6 题（锁升级全过程）、第 11 题（DCL 重排序 + 锁对象共享 + while 范式）、第 13 题（虚拟线程 pin）、第 15 题（ObjectMonitor 三队列）——最能区分"会用"和"真懂底层"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| volatile 也能保证原子性 | ❌ volatile 只保证可见+有序，原子性靠 synchronized/锁；i++ 读改写三步仍丢更新 |
| synchronized 的有序性=禁止重排 | ❌ 靠 monitor acquire/release 建立 happens-before，只对抢同一把锁的线程有效；不禁临界区内部重排，也保护不了临界区外不加锁读（DCL 第一次检查） |
| 静态方法和实例方法用同一把锁 | ❌ 类锁(Class对象) vs 实例锁(this)，互不互斥；不同实例的实例锁也互不互斥 |
| 同步方法与同步块字节码一样 | ❌ 方法走 ACC_SYNCHRONIZED(0x0020) 标志位；块走 monitorenter/monitorexit 且异常路径多 exit |
| 锁信息存在全局表 | ❌ 存在对象头 Mark Word（64位 8 字节），位布局随锁状态动态复用；64位 normal 态 hash 是 31 位，25 位是 32 位布局 |
| 升级即降级也能随意来回 | ❌ 单对象只升不降；类级别有批量重偏向/批量撤销（阈值 20/40），二者不矛盾。只升不降不是位信息丢失：unlock 把 displaced header / ObjectMonitor._header 原样写回 |
| synchronized 一直是重量级锁 | ❌ JDK6 后无锁/偏向/轻量/重量四态，多数场景非重量级；Mark Word 末位 01/01/00/10 |
| 自旋没有上限 | ❌ 自适应自旋按同一锁的历史成功率动态调整，超时膨胀；单核直接跳过 |
| 偏向锁永远最优 | ❌ JDK15(JEP 374) 默认禁用/deprecated、JDK18(JDK-8256425) obsolete 并移除实现、JDK19(JDK-8268573) 清理过期参数；safepoint 撤销成本超过收益；JDK21/24 对 -XX:+UseBiasedLocking 直接报 Unrecognized VM option |
| 锁升级触发者是持有者 | ❌ 由竞争者撤销/膨胀；"乐观 CAS 优先、冲突再升级"与 CHM 空桶 CAS→锁桶头同构 |
| ReentrantLock 性能一定更好 | ❌ 现代 JDK synchronized 已很接近；按可中断/超时/公平/多 Condition 维度选型 |
| wait 不释放锁 / sleep 释放锁 | ❌ 说反了：wait 释放并进 WaitSet、sleep 不释放锁；wait 须在同步块否则 IllegalMonitorStateException |
| wait/notify 绑定在 Thread 上 | ❌ 绑定在 Object 的 monitor WaitSet；与 LockSupport.unpark(thread) 精准唤醒是两套机制 |
| synchronized 能禁止重排序 | ❌ 不禁止临界区内重排，DCL 仍需 volatile（写后 StoreLoad 全屏障） |
| 跑一遍没问题就说明并发安全 | ❌ 重排序窗口极小、单线程/低并发恒正确，只能靠 JMM 规则推导；实测 A 段恒为 42 不代表安全 |
| 锁字符串/包装常量没问题 | ❌ 字面量与编译期常量指向同一常量池/intern 对象，Integer.valueOf(-128~127) 走缓存；应私有 final Object 锁 |
| 虚拟线程下 synchronized 无副作用 | ❌ synchronized/wait 内阻塞会 pin 载体线程，JDK24 (JEP 491) 才解决；JDK21 用 ReentrantLock 规避 |
| 代码写了 synchronized 就真加锁 | ❌ C2 逃逸分析可做锁消除、连续加解锁可做锁粗化；对象一发布即失效，微基准可能测到 0 成本 |
| 锁升级只升不降 = 偏向永远回不去 | ❌ 单对象只升不降；类级别批量重偏向推进 epoch 换主人，不是降级回退 |
| 批量重偏向/撤销按对象计数 | ❌ 按 Klass 计数，阈值 BiasedLockingBulkRebiasThreshold=20 / BulkRevokeThreshold=40 |
| cxq 和 EntryList 是一回事 | ❌ cxq 抢锁失败新入队(头插)、EntryList 待唤醒候选、WaitSet 是 wait() 挂起；以 JDK 8 HotSpot 为准默认 QMode=0 先搬 cxq 再唤醒一个，内部参数随版本有变化 |
| synchronized 有类似 AQS 的 state | ❌ 重入靠 ObjectMonitor 的 _owner + _recursions；队列 JVM 内部 park，与 CLH 自旋+前驱信号风格不同 |
| wait 被唤醒就一定条件成立 | ❌ 存在虚假唤醒(pthread condvar/futex 语义)，且 notifyAll 会竞争；必须 while 重校验，Condition.await 同款范式 |
| 虚假唤醒就是中断 | ❌ 中断抛 InterruptedException 且有中断标志；虚假唤醒无任何信号，二者成因不同 |

---

> 考察逻辑：这是并发的**源码型终极入口题**，**第一原理**是 monitor + 对象头 Mark Word，从"锁状态存在对象头、随状态动态改写位域"自然推出**锁升级**（无锁→偏向→轻量→重量），也解释了为什么 synchronized 的有序性不等于禁止重排、为什么锁对象归属决定一切。
> 三特性与 volatile 边界 → 三种用法 → monitorenter/monitorexit → 可重入计数器 → Mark Word 位布局 → 锁升级四态 → 自适应自旋 → 偏向锁废弃 → 与 ReentrantLock 七维选型 → wait/notify 与 WaitSet → 综合代码题(DCL/锁共享/while) → 锁消除/粗化 → 虚拟线程 pin → 批量重偏向/撤销 → ObjectMonitor 三队列 → 虚假唤醒。
> 最能照妖的是锁升级全过程、DCL 重排序联动、锁对象共享隐患、ObjectMonitor 三队列——讲通就是 P6+；再能讲清偏向锁 deprecated→obsolete→移除的 JDK 15/18/19 演进与 safepoint 判据、批量重偏向的类级 epoch、锁消除与微基准失真、虚拟线程 pin 与 JEP 491 演进，就是 P7+ 架构视角。