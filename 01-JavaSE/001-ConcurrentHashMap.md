# ConcurrentHashMap 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（实现即考点，须考到核心字段、状态机、关键方法逐行流程、CAS/加锁路径）
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 CHM 是并发安全的 Map、能说不允许 null、单次操作原子、与 HashMap/Hashtable 的表面区别 |
| **P6（中级）** | 讲清 JDK7 Segment → JDK8 CAS + synchronized 锁桶头的演进、Node 状态位、putVal 主流程、get 无锁可见性、sizeCtl 语义、8/6/64 树化阈值、弱一致迭代 |
| **P7+（高级/架构）** | 打通 Unsafe 三件套、CounterCell 伪共享、transfer 协助扩容、ReservationNode 与递归重入、与 synchronized 锁升级 / AQS / LongAdder / 虚拟线程的体系对照，能做源码级选型与并发治理 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 CHM 当"加了锁的 HashMap"）
- 第二层 4 题平均 < 7 分 → 仅停在会用、不懂实现
- 第三层 5 题偏低 → 源码认知不足，上限 P6
- 第四层实战题（尤其第 16、17 题）→ 有无真实并发治理经验的分水岭
- 第五层 → 区分是否具备底层体系视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 并发基础薄弱 |
| 62~100 | 八股背诵到位，缺源码与实战，初级 |
| 101~140 | 源码扎实、有实战，P6 水平 |
| 141+ | 源码级 + 体系联动 + 生产治理，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 定位辨析：ConcurrentHashMap 在 JUC 中处于什么位置？它和 HashMap / Hashtable 是什么关系？【P5】**
- 高分回答：`java.util.concurrent.ConcurrentHashMap` 由 **JDK 5（JSR-166，Doug Lea）** 引入，是**独立实现的高并发哈希映射**，实现 `ConcurrentMap` 接口。它与 HashMap 没有继承关系，更不是"给 HashMap 加锁"——HashMap 无并发控制、允许 null、fail-fast；Hashtable 是 JDK 1.0 遗留类，全表一把 `synchronized`、并发度恒为 1；CHM 的定位就是替代后两者在高并发场景下的位置。JDK 7 用**分段锁**，JDK 8 整体重写为 **CAS + synchronized 锁桶头**。一个常被忽略的边界：它不允许 null，且迭代器是弱一致的——这两条恰恰是"为并发读让步"的代价，也是它与 HashMap 最本质的语义差异，而非缺陷。反直觉点：因为 CHM 把「读永不阻塞」作为设计目标，所以必须放弃 null 值与强一致迭代这两项 HashMap 的便利——并发能力的提升是以 API 语义收窄换来的。
- 评分：❌ 认为"就是线程安全的 HashMap" 3 / ⭕ 知独立实现说不清演进 6 / ✅ 独立实现 + 版本演进 + 语义代价 10

**2. 设计取舍：为什么 ConcurrentHashMap 不允许 null 的 key 或 value？【P6】**
- 高分回答：`ConcurrentHashMap.putVal`（OpenJDK 8u）第一行就是 `if (key == null || value == null) throw new NullPointerException();`，`computeIfAbsent` 等路径同样拒绝。根因是**歧义**：`get(key)` 返回 null 时，无法区分"key 不存在"与"key 存在但值是 null"。HashMap 是单线程语义，可以用 `containsKey` 二次确认；但并发下 `containsKey` 与 `get` 之间该 key 可能被其他线程插入或删除，二次确认本身不可靠，会引入无法察觉的竞态。Doug Lea 的设计取舍是"宁可在 API 边界拒绝，也不让调用方写出看似正确实则竞态的代码"，Hashtable 同理。反直觉点在于：**正因为它允许并发读，才比 HashMap 更不能容忍 null**；这不是保守，而是消除一类无法通过调用顺序弥补的不确定性。
- 评分：❌ 只答"会抛 NPE"或"规定如此" 3 / ⭕ 知歧义但说不清二次确认为什么不够 6 / ✅ 源码第一行 + 歧义链 + 并发下二次确认失效 + 设计取舍 10

**3. 安全边界：说"CHM 线程安全"具体指什么？哪些操作仍然不安全？【P6】**
- 高分回答：线程安全指**每个单次操作**是原子的、且写对读有 happens-before 可见性：`get` / `put` / `putIfAbsent` / `remove(k,v)` / `replace` / `computeIfAbsent` 等由 CAS 或桶锁保护；内部靠 `Node.val` / `Node.next` 的 volatile 与 `Unsafe` 的 volatile 读写实现，不需要全局锁。但**复合操作不原子**：`containsKey` 后再 `put`、`get` 后修改再 `put`、`if (size() < N) put(...)` 都存在检查与执行之间的竞态，必须用 `putIfAbsent` / `compute` / 外部锁收敛成单次原子操作。此外 `size()` / `isEmpty()` 是 `baseCount + Σ CounterCell.value` 的**近似值**（求和期间无锁），`containsValue()` 则是弱一致的布尔遍历结果、**不是估算值**；`mappingCount()` 才返回 long（JDK 8 新增，避免大表超过 `Integer.MAX_VALUE` 时被截断）。边界：需要精确全局不变量或强一致遍历时，CHM 不能替代外部同步。反直觉点：因为原子性只覆盖单次调用，所以把两个原子方法串起来并不会得到原子组合，`size()` 这类近似读更不能充当条件判断——边界感比记 API 更重要。
- 评分：❌ 认为"用了 CHM 就全安全" 3 / ⭕ 知单次原子但答不出 size 与复合操作 6 / ✅ 原子边界 + 复合竞态 + 估算语义 + mappingCount 10

### 第二层：核心机制【区分中级水平】

**4. 演进辨析：JDK 7 和 JDK 8 的 ConcurrentHashMap 实现有什么不同？为什么改？【P6】**
- 高分回答：JDK 7 是 **`Segment[]` 分段锁**：`Segment extends ReentrantLock`，默认 16 段（`concurrencyLevel`，向上取 2 的幂且运行期不可变），每段持有独立 `HashEntry[]`，定位需两次哈希；`size()` 先乐观地不加锁求和两次，`modCount` 不一致才锁住全部段。JDK 8 取消 `Segment`，改为 **`Node[] table` + CAS 空桶插入 + `synchronized` 锁桶头**，锁粒度从"段"降到"单个桶"，并引入红黑树（`TreeBin`）、`ForwardingNode` 协助扩容、`CounterCell` 分段计数；`concurrencyLevel` 仅保留为初始容量提示。改动原因是固定段数把并发度钉死、Segment 对象与额外数组有内存开销、size 逻辑复杂。反直觉点：**JDK 8 反而用回了 JVM 内置的 `synchronized`**——在单桶粒度下临界区极短，经 JDK 6 锁升级优化后它比 ReentrantLock 更省对象开销，性能不输（与 #19 锁升级联动）。
- 评分：❌ 只知"JDK8 不用分段锁" 3 / ⭕ 知两种结构说不清动机 6 / ✅ 结构 + 粒度 + 计数/扩容/树化 + 换回 synchronized 的原因 10

**5. 数据结构：JDK 8 的底层结构是什么？Node 的 hash 字段有哪些特殊取值？【P7】**
- 高分回答：主体是 `volatile Node<K,V>[] table`，`Node` 字段为 `final int hash; final K key; volatile V val; volatile Node<K,V> next;`（key/hash 不可变、val/next volatile 保证可见性）。桶头节点的 `hash` 兼作**状态位**：`hash >= 0` 为普通链表节点；`MOVED = -1` 是 `ForwardingNode`（扩容迁移占位，持有 `nextTable`）；`TREEBIN = -2` 是 `TreeBin`（红黑树桶的代理节点，自身不存 key/value，内部维护 root、first 链表与基于 `lockState` 的轻量读写状态）；`RESERVED = -3` 是 `ReservationNode`（`computeIfAbsent` 映射函数计算期间的占位）；`HASH_BITS = 0x7fffffff`。`TreeNode` 继承 `Node`，但树操作由 `TreeBin` 统一管理。反直觉点：`(n-1) & hash` 的结果**永远在 [0, n-1]、本来就是非负**（符号位被 `n-1` 掩掉），hash 为负并不影响桶定位；`& HASH_BITS` 的真实原因是**桶头 `hash` 字段被当作状态位**——普通节点若保留负号，会在 `putVal` 的 `fh >= 0` 分支里被误判成 MOVED / TREEBIN / RESERVED。所以这一步是在为状态编码让出负数值域，不是为了下标安全。
- 评分：❌ 只答"数组+链表+红黑树" 3 / ⭕ 知状态位说不全 6 / ✅ 全部常量 + Node 字段 volatile + 状态位让位原因（非下标安全） 10

**6. 源码流程：逐行讲清 putVal 的流程，以及 synchronized 块里为什么要二次校验。【P7】**
- 高分回答：

> 源码节选 · `java.util.concurrent.ConcurrentHashMap.putVal`（OpenJDK 8u，允许节选省略，关键行见下方注释）

```java
final V putVal(K key, V value, boolean onlyIfAbsent) {
    if (key == null || value == null) throw new NullPointerException();
    int hash = spread(key.hashCode());
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<K,V>(hash, key, value, null)))
                break;
        }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);
        else {
            int binCount = 0;
            V oldVal = null;
            synchronized (f) {
                if (tabAt(tab, i) == f) { ... }   // 链表尾插 / TreeBin.putTreeVal，内部 ++binCount
            }
            if (binCount != 0) {
                if (binCount >= TREEIFY_THRESHOLD) treeifyBin(tab, i);
                if (oldVal != null) return oldVal;
                break;
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
```

  流程：① null 检查；② `spread()` 扰动；③ `table` 未初始化则 `initTable()`（CAS 抢 `sizeCtl=-1`）；④ `tabAt` 定位桶，空桶用 `casTabAt` 无锁插入；⑤ 桶头 `hash == MOVED` 说明在扩容，调 `helpTransfer` 协助；⑥ 否则 `synchronized(f)` 锁桶头，块内第一句是 `if (tabAt(tab, i) == f)` **二次校验**——因为从定位桶到加锁之间桶头可能已被扩容迁移或删除替换，所以不二次校验就会往一条已脱离 table 的旧链表写入；`fh >= 0` 走链表尾插并累计 `binCount`，`f instanceof TreeBin` 走 `putTreeVal`；⑦ 出锁后 `binCount >= 8`（已有 8 个节点、插入第 9 个）触发 `treeifyBin`；⑧ `addCount(1L, binCount)` 计数并检查扩容。反直觉点：**CAS 无锁路径只覆盖"空桶"这一最常见情况**，稍有冲突就退化为锁桶头——这是"乐观优先、冲突再锁"的混合策略，不是纯 CAS 容器。
- 评分：❌ 流程说不清 3 / ⭕ 知大体但答不出二次校验与 MOVED 分支 6 / ✅ 全分支 + 二次校验动机 + addCount/树化收尾 10

**7. 散列细节：spread() 做了什么？和 HashMap 的 hash() 差在哪，为什么？【P6】**
- 高分回答：`static final int spread(int h) { return (h ^ (h >>> 16)) & HASH_BITS; }`，`HASH_BITS = 0x7fffffff`。前半段与 HashMap 的 `hash()`（`(h = key.hashCode()) ^ (h >>> 16)`）同为**高位扰动**：让 hashCode 的高 16 位参与低位桶定位（`(n-1)&hash` 只取低位），减少容量较小时的聚集。差别在末尾的 `& 0x7fffffff`：HashMap 无状态位需求，负 hash 不影响 `(n-1)&hash` 定位；CHM 必须把 `hash` 的负值域完整留给 `MOVED(-1)` / `TREEBIN(-2)` / `RESERVED(-3)`，所以强制清零符号位。反直觉点：这一步**不是为了散列更均匀，而是为桶状态编码让出负数值域**——同一个扰动公式，因架构约束多走一步，是典型的"实现反向约束 API 语义"。
- 评分：❌ 只背"高低位异或" 3 / ⭕ 知 HASH_BITS 说不清为什么 6 / ✅ 扰动动机 + 状态位让位 + 与 HashMap 对照 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. 状态机：sizeCtl 一个字段承担了哪几种语义？初始化和扩容怎么用它？【P7】**
- 高分回答：`private transient volatile int sizeCtl` 靠**符号**区分四种语义：① `= 0` 默认值，table 未初始化；② `> 0` 且 table 未初始化时表示**初始容量**，table 已初始化后表示**扩容阈值**（约 `0.75n`）；③ `= -1` 表示某线程正在 `initTable()`（`U.compareAndSwapInt(this, SIZECTL, sc, -1)` 抢初始化权，抢不到的线程 `Thread.yield()` 自旋等待）；④ `< -1` 表示**正在扩容**，值由 `resizeStamp(n) << RESIZE_STAMP_SHIFT` 与参与线程数组合而成（`RESIZE_STAMP_SHIFT = 16`），每增加一个协助线程加 1、退出减 1，最后一个线程据此判定收尾。`addCount` / `tryPresize` / `transfer` / `helpTransfer` 都围绕它做 CAS。因为初始化与扩容都需要一个无锁协调点，所以 JDK 8 才把四种语义压进同一个 volatile int、靠符号区分，避免额外状态对象带来的可见性与内存开销。反直觉点：一个 int 同时是"容量、阈值、初始化锁、扩容线程计数器"，没有任何单独的状态枚举字段——这是 JDK 8 CHM 最容易被误读、也最能照出是否真读过源码的字段。
- 评分：❌ 只答"扩容阈值" 3 / ⭕ 知两三态说不清编码 6 / ✅ 四态 + CAS 抢初始化 + resizeStamp 移位 + 线程记账 10

**9. 可见性：get 为什么可以不加锁？扩容期间读到迁移中的桶怎么办？【P7】**
- 高分回答：`get` 全程不加锁：`tabAt(tab, i)` 底层是 `U.getObjectVolatile(tab, ((long)i << ASHIFT) + ABASE)`，对**数组元素**施加 volatile 读；`Node.val` 与 `Node.next` 本身声明为 `volatile`，所以一次 put 的 volatile 写 happens-before 后续该链上的读（与 #20 JMM 联动）。链表节点直接比对 `e.hash == hash && (ek == key || key.equals(ek))` 后返回 `e.val`；桶头是 `TreeBin`（`hash == TREEBIN`）则走 `find()`，若写锁被占用会退化为沿 `first` 链表线性查找；桶头是 `ForwardingNode`（`hash == MOVED`）则 `ForwardingNode.find()` **转到 `nextTable` 上继续查**。反直觉点：扩容期间 `get` 既不阻塞也不报错，读到占位节点就自动去新表找——"读永远不等待写"，这与 #39 ZGC 读屏障自愈是同款设计思想，只是落在 JDK 库层而非 JVM 层。
- 评分：❌ 只答"val 是 volatile" 3 / ⭕ 知无锁读说不清 ForwardingNode 转发 6 / ✅ Unsafe volatile 读 + 三类桶头处理 + 不等待语义 10

**10. 计数与伪共享：size 是怎么统计的？CounterCell 为什么要做缓存行填充？【P7】**
- 高分回答：`addCount(long x, int check)` 先尝试 CAS 更新单个 `baseCount`；高并发下 CAS 失败则用 `CounterCell[]` 分段，槽位由 `ThreadLocalRandom.getProbe()` 选定，失败时扩容 counterCells 或换槽重试。`CounterCell` 只有一个 `volatile long value`，类上标注 `@sun.misc.Contended`，由 JVM 在对象布局时插入填充使相邻 Cell 不落在同一缓存行（典型缓存行 64 字节；给用户类加 `@Contended` 才需要 `-XX:-RestrictContended` 关掉限制，JDK 内置的 `CounterCell` 本来就不受限、不需要参数），避免不同 CPU 核写不同槽却互相使对方缓存行失效——即**伪共享**（与 #21 `@Contended` / LongAdder 同源，`LongAdder` 本质就是把这套思路抽成独立类）。`size()` 返回 `baseCount + Σ CounterCell.value` 的 **int 近似值**（求和过程无全局锁），`mappingCount()` 返回 long。反直觉点：CHM 为写吞吐**主动放弃了精确 size**——精确计数需要一个全局 CAS 点或锁，恰恰会把它刚打散的争用重新聚回来。
- 评分：❌ 以为 size() 精确 3 / ⭕ 知 baseCount+Cell 说不清伪共享 6 / ✅ addCount 路径 + @Contended + 近似语义 + LongAdder 同源 10

**11. 并发扩容：扩容时其他线程在干什么？transfer 与 ForwardingNode 怎么配合？【P7】**
- 高分回答：**发起扩容的只有两处**：`addCount` 达阈值，以及 `tryPresize`（8u 中调用点仅 `putAll` 与 `treeifyBin`——后者在 `table.length < 64` 时改走扩容）。**构造函数不调用 `tryPresize`**，只把算好的初始容量写进 `sizeCtl`；`putVal` 遇 `MOVED` 调 `helpTransfer` 是**加入已在进行的扩容**（要求 `nextTable != null`），不是发起扩容。`transfer(tab, nextTab)` 把旧表按 `stride` 分段（`stride` 最小 `MIN_TRANSFER_STRIDE = 16`，按 `(n >>> 3) / NCPU` 估算），每个参与线程**通过 CAS 把 `transferIndex` 从 nextIndex 改成 nextBound 来领一段区间**；`sizeCtl` 只记录正在扩容的线程数（进入加 1、退出减 1），不负责分任务。领到区间后逐桶迁移：链表按 `hash & n` 拆成**低位链与高位链**（同 #15 HashMap JDK8 扩容拆分思路），分别放到新表 `i` 与 `i + n`；每搬完一个桶就在旧表该位置放入 `ForwardingNode`（`hash = MOVED`，持有 `nextTable`）。其他线程 `putVal` 撞到 `MOVED` 时不是等待，而是通过上述 `helpTransfer` 加入搬运；读线程则由 `ForwardingNode.find()` 转去新表。最后一个退出 `transfer` 的线程依据 `sizeCtl` 的线程计数做 `finish` 收尾并设新阈值。反直觉点：**扩容不是 STW、也不是单线程后台任务，而是业务线程"顺手帮忙搬"**，搬运工作可由多个写线程分摊；但这不构成"写线程越多扩容越快"的性能结论，没有 benchmark 依据。
- 评分：❌ 只答"多线程协助扩容" 3 / ⭕ 知协助说不清 stride/ForwardingNode 6 / ✅ 触发点（仅 addCount/tryPresize）+ transferIndex 分段 + stride + 高低位拆分 + 读写分流 + sizeCtl 记账 10

**12. 树化：8 / 6 / 64 三个数字分别是什么？为什么到 8 不直接树化？【P6】**
- 高分回答：`TREEIFY_THRESHOLD = 8`（`putVal` 里判断 `binCount >= 8`，而 `binCount` 统计的是**插入前的已有节点数**，所以实际是桶里已有 8 个节点、插入第 9 个时才调 `treeifyBin`，即"超过 8"）、`UNTREEIFY_THRESHOLD = 6`（`transfer` 拆桶时源码是 `lc <= UNTREEIFY_THRESHOLD`，即 **≤ 6** 退化为链表，不是"少于 6"）、`MIN_TREEIFY_CAPACITY = 64`（`treeifyBin` 先检查 `table.length < 64` 则 `tryPresize` 扩容翻倍而**不树化**）。原因是容量小时冲突主要源于桶位不足，扩容能把链拆到高低两位，比建红黑树更划算且开销更低；只有容量已达 64 且链长超过 8，才认定为哈希分布问题并转成 `TreeBin`。8 与 6 之间的滞回（hysteresis）防止在阈值附近反复树化/退化抖动。边界：`TreeBin` 自身 `hash = TREEBIN(-2)` 不存键值，只是桶的代理；其 `find` 在写锁竞争时退化沿 `first` 链表查找。反直觉点：**"链表到 8 就变红黑树"是错的**——先扩容，扩容到 64 以上才真树化；这与 #15 HashMap 的树化判断同源，但 CHM 的 `TreeBin` 还要额外承担并发读写状态。
- 评分：❌ 答"到 8 就树化" 3 / ⭕ 知三个数说不清先后顺序 6 / ✅ 先扩容后树化 + 滞回 + TreeBin 代理语义 10

### 第四层：实战应用【照妖镜区】

**13. 原子方法：computeIfAbsent 原子吗？在映射函数里递归更新同一个 CHM 会怎样？【P7】**
- 高分回答：`computeIfAbsent` 把"判空 + 计算 + 放入"合并为**单次原子操作**：JDK 8 用 `ReservationNode`（`hash = RESERVED = -3`）在桶里占位，再对桶头加 `synchronized` 执行映射函数；JDK 9 起 `putVal` 遇到 `ReservationNode` 会直接抛 `IllegalStateException("Recursive update")`，明确禁止递归重入（8u 无此检测，同样写法会卡死；`ReservationNode` 本身 JDK 8 就有）。实测（OpenJDK 11）：

> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main）

```java
import java.util.concurrent.ConcurrentHashMap;

/** computeIfAbsent 的原子性与递归重入限制（Java 9+ 抛 IllegalStateException）。 */
public class CHMComputeDemo {
    public static void main(String[] args) {
        ConcurrentHashMap<String, Integer> m = new ConcurrentHashMap<>();

        // ① 单次原子：computeIfAbsent 把「判空 + 计算 + 放入」合成一次原子操作
        Integer v = m.computeIfAbsent("k", key -> 42);
        System.out.println("computeIfAbsent: " + v);

        // ② 映射函数里递归更新同一个 CHM：Java 9+ 明确抛 IllegalStateException
        ConcurrentHashMap<String, String> rec = new ConcurrentHashMap<>();
        try {
            rec.computeIfAbsent("A", k -> rec.computeIfAbsent("A", k2 -> "v"));
        } catch (IllegalStateException e) {
            System.out.println("递归重入被拒: " + e.getClass().getSimpleName()
                    + " / " + e.getMessage());
        }
    }
}
```

  实测输出：`computeIfAbsent: 42`、`递归重入被拒: IllegalStateException / Recursive update`。修复方式是把递归展开成循环，或先算完结果再 `put`。反直觉点：它之所以原子，恰恰是靠"占坑 + 阻塞/拒绝其他更新"，因此**映射函数里做远程调用或重计算会长时间占住桶**，反而制造并发瓶颈——原子性 ≠ 可以随便往里塞慢逻辑。
- 评分：❌ 只答"原子" 3 / ⭕ 知原子但不知重入限制 6 / ✅ ReservationNode + 版本差异 + 实测结果 + 占位代价 10

**14. 选型：把 CHM 与 HashMap / Hashtable / Collections.synchronizedMap / ConcurrentSkipListMap 按维度对比。【P6】**
- 高分回答：按维度给结论——**锁粒度**：HashMap 无；Hashtable 与 `synchronizedMap` 全表一把锁（并发度 1，且包装器迭代时仍需手动 `synchronized(map)`）；CHM 空桶 CAS、冲突锁单桶、读不锁；`ConcurrentSkipListMap` 无锁跳表。**null**：HashMap 允许；Hashtable、CHM、`ConcurrentSkipListMap` 均不允许（CHM 见第 2 题）；`Collections.synchronizedMap` **不检查 null**，它只是把 `put` / `get` 委托给底层 map，是否允许完全由被包装的 map 决定——包装 HashMap 就允许 null。**迭代器**：HashMap fail-fast（modCount 检查点，可能抛 `ConcurrentModificationException`）；CHM 弱一致（不抛）；`synchronizedMap` 需外部同步才安全。**有序性**：只有 `ConcurrentSkipListMap` 有序（O(log n)），CHM 无序（O(1) 均摊）。**size 精度**：HashMap/Hashtable 精确（单线程/全局锁），CHM 近似。**适用**：读多写少高并发用 CHM；要求有序用 SkipListMap；单线程用 HashMap；Hashtable 与 synchronizedMap 仅遗留兼容。因为锁粒度、null 容忍度、迭代一致性三者互相制约，所以不存在「全面更好」的 Map，选型只能按维度对照业务约束。反直觉点：CHM **并非处处优于** Hashtable——需要精确全局快照、强一致遍历或跨多个 key 的不变量时，反而要回到外部锁，CHM 的单桶原子性帮不上忙。
- 评分：❌ 只答"CHM 性能好" 3 / ⭕ 知差异但不给维度 6 / ✅ 五维度逐项 + 选型 + CHM 不适用场景 10

**15. 迭代语义：为什么 CHM 的迭代器不抛 ConcurrentModificationException？弱一致意味着什么？【P6】**
- 高分回答：迭代器（`KeySetView` / `values` / `entrySet` 及各视图的 iterator）基于**弱一致**：构造时持有当前 `table` 引用，遍历中若桶是 `ForwardingNode` 会转到 `nextTable`，因此不抛异常、不保证反映构造时刻或之后的所有修改，但保证"不会崩、不会死循环、每个元素最多见一次"。这与 #17 的 fail-fast 形成对照：HashMap 靠 `modCount` 在检查点做 best-effort 检测，CHM 认为在高并发下抛一个时灵时不灵的异常毫无价值，不如让遍历总能完成；一致性责任交还调用方。配套：`ConcurrentHashMap.newKeySet()` 可直接当并发 Set 用，视图本身也是可写的（`KeySetView.add` 走 `putVal`）。反直觉点：**"不抛异常"不等于"一致"**——用迭代器结果做汇总统计时，漏读/重读是允许的，这类需求应改用 `mappingCount` 之外的显式快照或外部同步。
- 评分：❌ 以为不抛=一致 3 / ⭕ 知弱一致说不清实现 6 / ✅ 弱一致定义 + ForwardingNode 转表 + 与 fail-fast 对照 + 责任归属 10

**16.【综合代码题】读下面实测通过的代码，回答四问。【P7】**

> 自定义示例（已沙盒 `javac` 实测通过；竞态为偶发行为，8 线程 + `CountDownLatch` 对齐起点 + 循环放大，需多次运行观察差异）

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

/** 综合演示：null 禁用、复合操作竞态、弱一致迭代器、原子方法修复。
 *  竞态为偶发行为，用 8 线程 + CountDownLatch 对齐起点 + 循环放大，需多次运行观察差异。 */
public class CHMComprehensiveDemo {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, AtomicInteger> map = new ConcurrentHashMap<>();

        // ① 不允许 null：放开下面一行即抛 NullPointerException
        // map.put("k", null);

        // ② 复合操作「检查再放入」不是原子的：单条 put 原子，containsKey + put 组合不原子
        int threads = 8;
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(threads);
        AtomicInteger overwritten = new AtomicInteger();
        for (int t = 0; t < threads; t++) {
            new Thread(() -> {
                try {
                    start.await();
                    for (int i = 0; i < 1000; i++) {
                        if (!map.containsKey("hot")) {
                            map.put("hot", new AtomicInteger(1));
                        } else {
                            overwritten.incrementAndGet();
                        }
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    done.countDown();
                }
            }).start();
        }
        start.countDown();
        done.await();
        System.out.println("containsKey-put 竞态: hot=" + map.get("hot")
                + " 走 else 次数=" + overwritten.get());

        // ③ 原子方法修复：putIfAbsent 把「判空 + 放入」合成单次原子操作
        ConcurrentHashMap<String, AtomicInteger> fixed = new ConcurrentHashMap<>();
        fixed.putIfAbsent("hot", new AtomicInteger(1));
        System.out.println("putIfAbsent 修复: hot=" + fixed.get("hot"));

        // ④ 弱一致迭代器：遍历期间写入不抛 ConcurrentModificationException
        ConcurrentHashMap<String, Integer> chm = new ConcurrentHashMap<>();
        chm.put("a", 1);
        for (Map.Entry<String, Integer> e : chm.entrySet()) {
            chm.put("b", 2);   // HashMap 在此处会抛 CME，CHM 不会
        }
        System.out.println("弱一致遍历后: " + chm);
    }
}
```

  四问：① 放开 `map.put("k", null)` 会怎样？② ② 段输出说明什么、竞态在哪？③ 为什么 `putIfAbsent` 能修？④ ④ 段为何不抛 CME？
- 高分回答：① 抛 `NullPointerException`，源于 `putVal` 首行检查（第 2 题），且 `ConcurrentHashMap<String, AtomicInteger>` 的 value 类型并不能绕过它。② 典型实测输出 `containsKey-put 竞态: hot=1 走 else 次数=7999`，偶发 7998（两个线程同时判定"不存在"各 put 一次）；8 线程 × 1000 次，绝大多数循环走 else：说明 `containsKey` 与 `put` 之间存在窗口，多线程都可能判定"不存在"随后互相覆盖——单条 `put` 原子救不了组合操作；此处因 value 相同而看不出损失，换成"首次初始化带不同状态的对象"就会静默丢数据。③ `putIfAbsent` 对同一桶用 `synchronized(f)` 把"判空 + 放入"包成一次原子操作（源码里 `onlyIfAbsent` 分支），等价于把竞态窗口收进临界区。④ 迭代器弱一致：遍历期间写入不触发 `modCount` 检查、不抛 CME，输出 `{a=1, b=2}` 允许但不保证看到 b。反直觉点：因为并发容器只保证单次操作原子，所以四段代码里真正不安全的恰恰是写法最自然的 ② 段；容器线程安全不等于业务逻辑线程安全。工程结论：**"并发容器 + 非原子复合逻辑"仍是不安全**，选型时要区分"容器线程安全"与"业务逻辑线程安全"。
- 评分：❌ 四问看不出 3 / ⭕ 答出 2~3 问 6 / ✅ 四问全对 + 实测输出 + 静默丢数据推演 10

**17.【综合场景题】高并发缓存/计数场景，怎么用 CHM？逐一列出隐患并给出修复方式。【P7】**
- 高分回答：选型链：① 缓存值用 `CHM<K, LongAdder>` 而非 `CHM<K, AtomicInteger>`——`LongAdder` 分段 Cell 把单 key 的计数争用打散（与 #10 CounterCell 同源，#21 联动）；② 懒加载用 `computeIfAbsent`，但映射函数必须**轻量且无递归/无远程调用**（第 13 题的占位代价），重计算应先算完再 `putIfAbsent`；③ **绝不能用 `map.size() < 上限` 做准入限流**——`size()` 是近似值，且判断与 `put` 非原子，并发下必然超卖；应改用独立 `AtomicLong` / `Semaphore`（与 #38 虚拟线程限流联动）；④ 批量导入后遍历统计时，弱一致迭代器允许漏读，需要精确口径就外部同步或维护独立计数；⑤ 与虚拟线程配合时，CHM 的 `synchronized` 锁桶头临界区极短且内部不阻塞 I/O，**不会 pin 载体线程**（与 #19/#38 联动），这是它比"在同步块里做远程调用"安全得多的原因。因为 `size()` 返回的是无锁近似值，所以「判断 + 放入」的窗口无法靠 CHM 自身收敛，必须外挂独立的原子计数或信号量。反直觉点：最容易出事的不是容器本身，而是把 `size()`、`containsKey()` 这类"看起来像读"的方法拼进业务条件——它们返回的是**弱一致视图**，组合起来就成了竞态温床。
- 评分：❌ 只答"直接用 CHM 就行" 3 / ⭕ 列出 1~2 处隐患 6 / ✅ 选型链 + 三处以上隐患 + 跨指南联动 10

### 第五层：开放深潜【P7+ 区分度】

**18. 源码级：JDK 7 的 Segment 结构长什么样？它为什么被放弃？【P6】**
- 高分回答：`Segment<K,V> extends ReentrantLock implements Serializable`，内部持有 `transient volatile HashEntry<K,V>[] table`、`transient volatile int count`、`transient int modCount`、`transient int threshold`、`final float loadFactor`；`HashEntry` 的 `hash/key` final、`value/next` volatile。`ConcurrentHashMap` 持有 `final Segment<K,V>[] segments`，长度由 `concurrencyLevel`（默认 `DEFAULT_CONCURRENCY_LEVEL = 16`）向上取 2 的幂，**构造后不可变**；`segmentShift` / `segmentMask` 用于第一次哈希定位段，第二次哈希定位段内桶；`put` 调 `Segment.put` 走 `tryLock` / `lock`；`size()` 先不加锁求和两次，靠各段 `modCount` 总和不变判定成功，否则依次锁住全部段再求和。因为段数组构造后不可变，所以提高并发度只能增加段数，而段数又带来内存与 size 悲观路径成本，JDK 8 才改为锁单桶。被放弃的四点：并发度被构造参数钉死；粒度仍是"一段多桶"，同一段内不同桶互相阻塞；Segment 对象 + 段内数组 + ReentrantLock（AQS 队列）内存开销大；size 逻辑复杂且悲观路径会全表加锁。反直觉点：**"分段锁"名字听着比"锁单桶"更先进，实际是固定并发度的妥协**——JDK 8 把它换成"CAS + 更细粒度的 JVM 内置锁"，同时删掉了整套 AQS 依赖（与 #22 联动）。
- 评分：❌ 只答"分段锁" 3 / ⭕ 知结构说不清淘汰原因 6 / ✅ 字段 + 两次哈希 + size 悲观路径 + 四点淘汰原因 10

**19. 源码级：tabAt / casTabAt / setTabAt 三件套做了什么？为什么必须用 Unsafe？【P7】**
- 高分回答：三者定义在 `java.util.concurrent.ConcurrentHashMap`（OpenJDK 8u）：`tabAt(tab, i)` 用 `U.getObjectVolatile(tab, ((long)i << ASHIFT) + ABASE)`；`casTabAt` 用 `U.compareAndSwapObject(tab, offset, null, node)`；`setTabAt` 用 `U.putObjectVolatile`。`ABASE = U.arrayBaseOffset(Node[].class)`，`ASHIFT = 31 - Integer.numberOfLeadingZeros(U.arrayIndexScale(Node[].class))`（对象引用 scale 常为 4 或 8，取决于压缩指针），偏移量统一按 `((long)i << ASHIFT) + ABASE` 计算。根因：Java **无法对数组元素单独声明 volatile**，`Node[]` 的元素读写默认只是普通读写，无法提供跨线程的 happens-before；要"按元素"施加 volatile 读、volatile 写、CAS 三种语义，只能下沉到 `Unsafe`（8u 是 `sun.misc.Unsafe`，JDK 9 起改为 `jdk.internal.misc.Unsafe`）。**CHM 至今没有改用 `VarHandle`**：JDK 11、21、24 里仍是 Unsafe，只是方法随版本换名——8u 用 `getObjectVolatile` / `compareAndSwapObject` / `putObjectVolatile`，JDK 11 改为 `getObjectAcquire` / `compareAndSetObject` / `putObjectRelease`，JDK 21 起进一步改为 `getReferenceAcquire` / `compareAndSetReference` / `putReferenceRelease`（与 #20 JMM volatile 语义联动；`VarHandle` 是 JDK 9 为其他场景提供的通用替代方案，CHM 未采用）。反直觉点：CHM 的"无锁读"**底层仍然是 volatile 语义**，不是什么免内存屏障的黑魔法——只是 JVM 没给数组元素 volatile 语法，逼得实现必须走到 Unsafe 这一层；而且换名背后是 JDK 9 内存模型（JEP 188 / VarHandle 时代）把"acquire/release"语义显式化的结果，不是换实现。
- 评分：❌ 不知三件套 3 / ⭕ 知名说不清偏移与 volatile 需求 6 / ✅ 三个 Unsafe 调用 + ABASE/ASHIFT + 数组元素 volatile 缺口 + Unsafe 方法名版本流转（未迁 VarHandle） 10

**20. 体系联动：把 CHM 与 synchronized 锁升级、AQS、LongAdder、虚拟线程串起来讲，并说出版本流转。【P7】**
- 高分回答：**与 #19 synchronized**——JDK 8 用 `synchronized(f)` 锁桶头，临界区极短，正好吃到偏向/轻量/重量锁升级与自适应自旋的收益，且不需要额外锁对象；**与 #22 AQS**——JDK 7 的 Segment 继承 `ReentrantLock`（AQS 独占实现），JDK 8 弃用它换回 synchronized，是"同一作者在不同粒度下对两套锁实现重新选型"的活样本；**与 #21 CAS/原子类**——`casTabAt`、`compareAndSetState` 同源于 CPU `lock cmpxchg`，`CounterCell` 与 `LongAdder` 更是同一套分段 + `@Contended` 填充；**与 #15 HashMap**——`(n-1)&hash`、高低位拆分、8/6/64、红黑树全部同源，差别只在状态位与并发控制；**与 #38 虚拟线程 / #19 pin**——锁桶头内不做阻塞 I/O，不会钉住载体线程，而把远程调用放进 `computeIfAbsent` 映射函数则会长期占桶，是另一种形态的"阻塞放大"。版本流转：JDK 5 引入（JSR-166）；JDK 7 分段锁成熟；**JDK 8 结构性重写**（CAS + synchronized + 红黑树 + ForwardingNode + CounterCell，`mappingCount()` 亦在此时加入）；`compute` 系列（含 `computeIfAbsent`）、`ReservationNode`、`KeySetView` / `newKeySet()` **都是 JDK 8 就有的**（8u 源码里已在）；**JDK 9 新增的只是递归更新检测**（JDK-8062841，抛 `IllegalStateException: Recursive update`，8u 无此检测会卡死）；`Unsafe` 也未迁往 `VarHandle`，只是方法名在 11/21 两度更换；JDK 8 之后**再无结构性重写**。反直觉点：CHM 是 JDK 并发演进的"活化石"——Doug Lea 在 JDK 7 选 AQS、JDK 8 换回 synchronized，恰恰证明锁升级优化后 JVM 内置锁在细粒度下已不输 ReentrantLock。
- 评分：❌ 说不清联动 3 / ⭕ 能连 2~3 条 6 / ✅ 五条联动 + 版本流转 + 换回 synchronized 的判据 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 定位与演进 | P5 |  |  |
| 概念 | 2 | 不允许 null | P6 |  |  |
| 概念 | 3 | 线程安全边界 | P6 |  |  |
| 机制 | 4 | JDK7 vs JDK8 | P6 |  |  |
| 机制 | 5 | 数据结构与状态位 | P7 |  |  |
| 机制 | 6 | putVal 逐行流程 | P7 |  |  |
| 机制 | 7 | spread 与 HashMap hash | P6 |  |  |
| 底层 | 8 | sizeCtl 状态机 | P7 |  |  |
| 底层 | 9 | get 无锁可见性 | P7 |  |  |
| 底层 | 10 | CounterCell 与伪共享 | P7 |  |  |
| 底层 | 11 | 协助扩容 | P7 |  |  |
| 底层 | 12 | 树化 8/6/64 | P6 |  |  |
| 实战 | 13 | computeIfAbsent 原子性 | P7 |  |  |
| 实战 | 14 | 多维对比选型 | P6 |  |  |
| 实战 | 15 | 弱一致迭代器 | P6 |  |  |
| 实战 | 16 | 综合代码题 | P7 |  |  |
| 实战 | 17 | 综合场景题 | P7 |  |  |
| 开放 | 18 | JDK7 Segment 源码 | P6 |  |  |
| 开放 | 19 | Unsafe 三件套 | P7 |  |  |
| 开放 | 20 | 体系联动与版本 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 6、8、11、16、17 题——最能区分"会用并发容器"和"懂并发实现与治理"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| CHM 是给 HashMap 加了锁 | ❌ 独立实现，JDK 5 (JSR-166) 引入，JDK 7 分段锁，JDK 8 整体重写为 CAS + synchronized 锁桶头 |
| 不允许 null 是保守设计 | ❌ get 返回 null 有歧义，并发下 containsKey 二次确认不可靠；putVal 首行即抛 NPE |
| 用了 CHM 就全程线程安全 | ❌ 单次操作原子，复合操作（containsKey+put、size 判断后 put）仍竞态，要用 putIfAbsent/compute 或外部锁 |
| size() 返回精确值 | ❌ baseCount + Σ CounterCell.value 的 int 近似值；mappingCount() 才返回 long（JDK 8） |
| JDK8 用 ReentrantLock 锁桶 | ❌ 用 synchronized 锁桶头，细粒度下经锁升级不输 AQS 锁且更省对象 |
| hash 只是散列值 | ❌ 负值域被状态位占用：MOVED=-1、TREEBIN=-2、RESERVED=-3，故 spread 要 & HASH_BITS(0x7fffffff) |
| 空桶也走 synchronized | ❌ 空桶用 casTabAt 无锁插入，只有冲突才锁桶头；"乐观优先、冲突再锁" |
| synchronized 块里不必再校验 | ❌ 首句 `if (tabAt(tab,i)==f)` 二次校验，防止加锁前桶头被扩容/删除替换后往旧链表写 |
| sizeCtl 只是扩容阈值 | ❌ 四态：0 默认 / >0 容量或阈值 / -1 初始化中 / <-1 扩容中且编码参与线程数（RESIZE_STAMP_SHIFT=16） |
| get 加锁或扩容时读会阻塞 | ❌ tabAt 用 Unsafe volatile 读，val/next 皆 volatile；遇 ForwardingNode.find 转 nextTable，读永不等待写 |
| 链表到 8 就变红黑树 | ❌ binCount >= 8 发生在插入第 9 个节点时（超过 8）；treeifyBin 先看容量，< MIN_TREEIFY_CAPACITY=64 则 tryPresize 扩容；退化是 lc <= 6，即 ≤6 而非"少于 6" |
| TreeBin 存键值 | ❌ TreeBin 是代理节点（hash=-2），内部维护 root/first 与 lockState，find 写锁竞争时退化沿 first 线性查 |
| 扩容是后台单线程/STW | ❌ transfer 通过 CAS 改 transferIndex 领区间（stride 最小 16）；业务线程遇 MOVED 调 helpTransfer 只是加入已在进行的扩容，sizeCtl 只记线程数不分任务 |
| CounterCell 只是数组分段 | ❌ @sun.misc.Contended 填充缓存行防伪共享，与 LongAdder/@Contended 同源 |
| computeIfAbsent 里可以随便写 | ❌ RESERVED=-3 占坑 + 锁桶，慢逻辑长期占桶；JDK 9+ 递归重入抛 IllegalStateException: Recursive update |
| 弱一致 = 一致 | ❌ 不抛 ConcurrentModificationException，但允许漏读/重读；与 HashMap fail-fast 是对立设计取舍 |
| 遍历中 put 会抛 CME | ❌ CHM 视图与迭代器弱一致，遍历期间写入正常运行（HashMap 才会抛） |
| map.size() < 上限 可限流 | ❌ size 是近似值且判断与 put 非原子，并发下超卖；用 AtomicLong/Semaphore |
| 数组元素能声明 volatile | ❌ Java 无此语法；8u 靠 sun.misc.Unsafe（getObjectVolatile/compareAndSwapObject/putObjectVolatile），JDK 9+ 换 jdk.internal.misc.Unsafe 且方法改名（11: getObjectAcquire/compareAndSetObject/putObjectRelease；21+: getReferenceAcquire/compareAndSetReference/putReferenceRelease），CHM 至今未改用 VarHandle |
| CHM 处处优于 Hashtable | ❌ 需要精确全局快照、强一致遍历或跨 key 不变量时，反而要外部锁 |
| 虚拟线程下 CHM 会 pin | ❌ 锁桶头临界区极短且不阻塞 I/O，不钉住载体线程；把远程调用塞进 computeIfAbsent 映射函数才是问题 |

---

> 考察逻辑：这是并发容器的**源码型核心题**，**第一原理**是「空桶 CAS 无锁插入 + 冲突时 synchronized 锁单个桶头 + 桶头 hash 负值域编码状态」，全部实现细节都从这条推出：因为要状态位所以 spread 必须 & HASH_BITS；因为锁粒度是桶所以 get 能靠 volatile 完全不锁；因为要写吞吐所以放弃精确 size 改用 CounterCell；因为扩容不能 STW 所以 ForwardingNode 让读转发、helpTransfer 让写协助。
> 定位与 null 边界 → JDK7→8 演进 → Node 状态位 → putVal 逐行 → spread → sizeCtl → get 无锁 → CounterCell → 协助扩容 → 树化 → computeIfAbsent → 多维选型 → 弱一致 → 综合代码/场景 → Segment 源码 → Unsafe 三件套 → 体系联动。
> 最能照妖的是 putVal 二次校验、sizeCtl 四态、ForwardingNode 读写分流、computeIfAbsent 占位代价、size() 限流超卖——讲通就是 P6+；再能讲清 Unsafe 数组元素 volatile 缺口、CounterCell 伪共享、换回 synchronized 的判据与虚拟线程 pin 边界，就是 P7+ 体系视角。