# ThreadLocal 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**——实现即考点。必须覆盖核心字段/状态机（`Thread.threadLocals`、`ThreadLocalMap.table`、`Entry` 弱引用 key）、关键方法流程（`set`/`get`/`remove`/`expungeStaleEntry`/`cleanSomeSlots`/`replaceStaleEntry`）、开放定址法路径、清理时机与泄漏链细节。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`ThreadLocalDemo`，**①②③④ 段与 ⑤ 段结构性字段编译连跑 3 次逐字一致**；⑤ 段的"初始槽位"是**作者环境取值**、换 JDK/示例顺序会变，不当作通用承诺（第 13 题 ⑥）；并发段用 `CountDownLatch` 对齐，**用 `Reference.clear()` 确定性模拟弱引用 key 被 GC 清空，不依赖 `System.gc()` 是否发生**；运行需 `--add-opens java.base/java.lang=ALL-UNNAMED`，**JDK 16+（JEP 396）必需、JDK 9–15 仅警告**）。文中源码坐标以 **OpenJDK 8u / JDK 11** 为基线；JDK 21 虚拟线程、JEP 429/506 ScopedValue 等演进逐处标版本限定。
> 第一原理：**值不存在 ThreadLocal 里，而是挂在 Thread 自己的 `ThreadLocalMap` 上**——因为 Map 随线程走、ThreadLocal 只是查表的弱引用 key，所以天然线程隔离、无需加锁；但也正因为 Map 的生命周期等于线程，而线程池里的线程被复用，于是"不 remove 会串号"和"key 被回收后 value 仍被强引用"两个坑同源：**清理责任从 JVM 转到了使用者**。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 ThreadLocal 是"线程私有变量"、与 synchronized 的"用时间换空间 vs 用空间换时间"取舍；会 `set`/`get`/`remove`；知道 `withInitial`、线程池必须 `finally remove` |
| **P6（中级）** | 讲清 `Thread.threadLocals` → `ThreadLocalMap` → `Entry(WeakReference key, Object value)` 三层结构、弱引用 key 的泄漏链、`InheritableThreadLocal` 只在创建时复制、启发式清理是"顺带"而非后台线程、虚拟线程下 ThreadLocal 成本 |
| **P7+（高级/架构）** | 打通 `set`/`get`/`remove` 逐行流程、`HASH_INCREMENT` 与开放定址法、`expungeStaleEntry` 核心原语 + `cleanSomeSlots`/`replaceStaleEntry`/`rehash` 三种触发/扩展路径、JDK 21 的 `allowSetThreadLocals` 撤回与 `jdk.traceVirtualThreadLocals`、ScopedValue 版本线、体系联动与上下文传递选型 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 ThreadLocal 当成"Map<Thread, T>"）
- 第二层 4 题平均 < 7 分 → 会用 API、不懂弱引用与探测链
- 第三层 5 题偏低 → 不会按源码归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 14 题线上排查）→ 有无真实并发上下文治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 线程上下文基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 弱引用与清理机制扎实，P6 水平 |
| 141+ | 源码逐行 + 泄漏归因 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. ThreadLocal 解决什么问题？和"加锁保护共享变量"差在哪？【P5】**
- 高分回答：因为**有些状态天然属于"这次执行"而不是"这个对象"**（用户身份、traceId、事务连接、日期格式化器），层层传参又污染签名，所以需要"同一段代码在不同线程看到不同值"的隐式上下文；`ThreadLocal`（**JDK 1.2 引入**，JEP 506 的 Motivation 明确写 "thread-local variables, introduced in Java 1.2"）就是**给每个线程一份独立副本**。与加锁的差别：synchronized/volatile 是**多个线程共享一份数据、用互斥或可见性规则协调**（用时间换空间）；ThreadLocal 是**每线程一份、根本不共享**（用空间换时间），因此天然线程安全、无锁、无竞争。实测（`ThreadLocalDemo` ① 段）：`worker-A 读到=ctx-worker-A / withInitial=default`、`worker-B 读到=ctx-worker-B`、`main 未 set 时读到=null`。证据层：同一 `static final ThreadLocal<String> CTX` 被三个线程访问，读到的值来自各自的 `ThreadLocalMap`，不是同一份 `String`。边界：ThreadLocal **不解决"共享对象的复合不变量"**（跨两个变量的 CAS 或转账仍需锁/CAS，《CAS 与原子类》第 8 题）；每线程一份副本在线程数极多时是**内存成本**，不是免费午餐（第 12 题虚拟线程）。反直觉点：**`ThreadLocal` 对象本身通常是 `static final`，只存在一个；"每线程一份"的是 value，不是 ThreadLocal 实例**——把它讲成"每个线程有一个 ThreadLocal 对象"就会推不出弱引用 key 的意义，也解释不了为什么静态声明反而能减少泄漏面。
- 评分：❌ 只答"线程私有变量" 3 / ⭕ 知空间换时间、说清与锁的边界 6 / ✅ 上下文动机 + 双版本 + 时间/空间取舍 + 实测 + 共享不变量边界 + 静态 key 语义 10

**2. `set`/`get`/`remove`/`withInitial` 的语义各是什么？【P5】**
- 高分回答：因为**Map 是懒创建、而 get 必须给出"没 set 过"的答案**，四个 API 分两层：**`set(T)`** 取当前线程 `t`，`getMap(t)` 拿 `t.threadLocals`，非空则 `map.set(this, value)`，为空则 `createMap(t, value)` 首次建 Map；**`get()`** 同样先取 Map，命中 `getEntry(this)` 就返回 `e.value`，未命中或 Map 为空则走 `setInitialValue()`——它调 `initialValue()`（默认返回 `null`）拿初值、建/写 Map 并返回；**`remove()`** 调 `map.remove(this)` 摘掉该 key 的 Entry；**`withInitial(Supplier)`**（**JDK 8**）返回 `SuppliedThreadLocal` 子类，把 `initialValue()` 委托给 supplier。实测（① 段）：`withInitial=default` 三线程都拿到同一个默认值（每线程各调一次 supplier）；② 段 `任务4 读到=null` 是 `remove()` 后普通 ThreadLocal 的 `get()` 重新走到 `initialValue()` 默认 null 的结果。边界：`withInitial` 的 supplier **每个线程可能各执行一次**、不要把有副作用或返回共享可变对象的逻辑放进去；`remove()` 后 `get()` 会**重新初始化**（有 withInitial 时再给默认值），不是永久为 null；`set(null)` 与"没 set"在 `get()` 返回值上不可区分（Entry 存在但 value 为 null）。反直觉点：**`get()` 是有副作用的读**——未命中时会创建 Entry 并写 Map，所以"只读一下上下文"也可能把 Map 撑起来；`withInitial` 的大默认值对象在海量线程下会成倍放大内存，这与第 12 题虚拟线程的成本账直接相连。
- 评分：❌ 只答 set/get 3 / ⭕ 知四方法、说清懒创建与重新初始化 6 / ✅ 四 API 逐层 + 源码坐标 + 实测 + supplier 每线程一次 + get 有副作用 10

**3. Thread、ThreadLocal、ThreadLocalMap、Entry 四者是什么关系？【P5】**
- 高分回答：因为**"隔离"必须由线程自身持有存储来保证**，结构是：`Thread` 有 `ThreadLocal.ThreadLocalMap threadLocals = null`（另有 `inheritableThreadLocals`）；`ThreadLocalMap` 是 `ThreadLocal` 的静态内部类，**不实现 `Map` 接口**；内部 `Entry[] table`，`Entry extends WeakReference<ThreadLocal<?>>`，`Object value` 是**强引用**；`ThreadLocal` 实例本身只是 key，另带 `threadLocalHashCode`。所以引用链是 `Thread(强) → ThreadLocalMap(强) → Entry[](强) → Entry(强) → key:WeakReference → ThreadLocal 对象` 与 `Entry.value(强) → 业务对象`。证据层（**源码节选 · `java.lang.Thread` / `java.lang.ThreadLocal`，OpenJDK 8u**）：
```java
// java.lang.Thread
ThreadLocal.ThreadLocalMap threadLocals = null;
ThreadLocal.ThreadLocalMap inheritableThreadLocals = null;

// java.lang.ThreadLocal.ThreadLocalMap
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;
    Entry(ThreadLocal<?> k, Object v) { super(k); value = v; }
}
```
实测（④ 段）：反射取到 `table 长度=16`、手动 clear 后 `key=null value=byte[]`——正是"key 弱、value 强"的可核验形态。边界：**Map 不挂在 ThreadLocal 上**（否则 ThreadLocal 被回收时所有线程的副本一起消失，也谈不上 key 弱引用）；`ThreadLocalMap` 是包/类内可见的实现类，不是 `java.util.Map`；`Thread` 还有 `inheritableThreadLocals` 第二个 Map（第 10 题）。反直觉点：**"ThreadLocal 内存泄漏"漏的不是 ThreadLocal 对象**——ThreadLocal 被 GC 正常回收；漏的是 `Entry.value` 指向的业务对象，且只要线程活着、`table` 里那条 Entry 还在，它就一直可达（第 7 题）。
- 评分：❌ 只答"每个线程有个 Map" 3 / ⭕ 知四者与弱引用 key、说清引用链 6 / ✅ 四者关系 + 源码节选 + 强/弱引用链 + 实测 + Map 不挂 TL 上 + "漏的不是 TL" 10

### 第二层：核心机制【区分中级水平】

**4. `ThreadLocalMap` 怎么散列、怎么解决冲突？`HASH_INCREMENT` 是什么？【P7】**
- 高分回答：因为**每个线程的 ThreadLocal 数量通常很少、且要求查表极快**，`ThreadLocalMap` 用**开放定址法（线性探测）**而非 `HashMap` 的链地址法：`table` 长度恒为 2 的幂，索引 `i = key.threadLocalHashCode & (table.length - 1)`；冲突时 `nextIndex(i, len)` 向后找下一个 `null` 槽，`prevIndex` 向前回绕，整个表是**环形**的。`threadLocalHashCode` 由 `nextHashCode.getAndAdd(HASH_INCREMENT)` 生成，`HASH_INCREMENT = 0x61c88647 = 1640531527`，是 **`2^32 × (3−√5)/2 ≈ 1640531527`**，恰为 Knuth 常数 `0x9E3779B9`（= `2^32 × (√5−1)/2 ≈ 2654435769`）的 **2³² 补数**，同属**与黄金比例相关的乘法散列**增量；源码注释原话是 "turns implicit sequential thread-local IDs into near-optimally spread multiplicative hash values for power-of-two-sized tables"，让连续创建的 ThreadLocal 在 2 的幂表上分布均匀。初始容量 **`INITIAL_CAPACITY = 16`**，阈值 `threshold = len * 2 / 3`，扩容 `resize()` 翻倍并 rehash（先 `expungeStaleEntries()` 全表清理，装不下再扩）。实测（⑤ 段）：`相邻 ThreadLocal 的 hash 差=1640531527 / 1640531527 / HASH_INCREMENT=1640531527`、`table 长度=16 / 三者的初始槽位=13,4,11（作者环境取值，另一台 JDK 11.0.2 实测为 11,2,9）`、`无链表结构（Entry 无 next 字段）=true`。边界：`Entry` 无 `next` 字段，所以**删除一条 Entry 不能只置空槽位**——会截断后续线性探测链，必须 `expungeStaleEntry` 做"清理 + 后继 rehash 搬迁"（第 8 题）；黄金分割散列只保证均匀、不保证无冲突；`& (len-1)` 依赖容量是 2 的幂。反直觉点：**`HASH_INCREMENT` 不是随便的魔数，也不是 ThreadLocal 的 hashCode()**——它是 `AtomicInteger` 全局累加器给每个新实例发的一个构造期固定的 ID；源码注释 "Starts at zero" 说明**每次进程都从 0 起步**，但到某几个实例创建时**此前已消耗的序号**会随类初始化顺序（JDK 内部类、示例 static 字段、前面段落的局部 ThreadLocal）与示例写法变化；同一进程内相邻实例的差值恒为 `1640531527`（实测可验），这正是 P7 会追的"为什么分布这么均匀"。
- 评分：❌ 只答"哈希冲突" 3 / ⭕ 知线性探测、说清魔数 6 / ✅ 开放定址 + 环形索引 + 黄金分割实数 + 扩容阈值 + 源码坐标 + 实测 + "删除不能只置空" 10

**5. `ThreadLocalMap.set` 与 `replaceStaleEntry` 逐行讲一遍。【P7】**
- 高分回答：因为**探测链上可能混着"key 已被回收"的 stale entry**，`set(key, value)` 不能简单覆盖：`int i = key.threadLocalHashCode & (len-1)`；循环取 `Entry e = tab[i]`，`k = e.get()`；**命中 `k == key`** 直接 `e.value = value` 返回；**`k == null`** 说明撞上 stale entry，调 `replaceStaleEntry(key, value, i)` 后返回；`e == null` 则 `tab[i] = new Entry(key, value)`、`++size`，随后 `if (!cleanSomeSlots(i, sz) && sz >= threshold) rehash()`。`replaceStaleEntry` 先向 `prevIndex` 回溯找**最靠前的 stale 槽** `slotToExpunge`，再向 `nextIndex` 前扫：若找到 `k == key` 就交换槽位、`expungeStaleEntry(slotToExpunge)` 清理并搬迁；扫到 `null` 则把新 Entry 放进原 `staleSlot`，最后 `expungeStaleEntry` + `cleanSomeSlots`。证据层：方法坐标 `java.lang.ThreadLocal.ThreadLocalMap.set` / `replaceStaleEntry` / `nextIndex` / `prevIndex` / `cleanSomeSlots` / `rehash`（OpenJDK 8u）；`set` 结尾的 `!cleanSomeSlots(...) && sz >= threshold` 说明**没清出空位才扩容**。边界：`cleanSomeSlots` 是**启发式 O(logN) 轮询**（`n >>>= 1`），发现脏 Entry 会把 `n` 重置为 `len` 并调 `expungeStaleEntry`，但**不保证覆盖全表**（实测 ④ 段 `另一次 set 触发启发式清理后 stale value 仍在=true`）；`rehash()` 先 `expungeStaleEntries()` 全表清，再判 `size >= threshold - threshold/4` 才 `resize()`。反直觉点：**`set` 是"顺便做清理"的主要入口，不是纯写操作**——一次写可能连带摘掉多条 stale entry、搬迁若干正常 Entry，甚至触发扩容；把它和 `HashMap.putVal` 的"定位 → 覆盖/插尾"类比，就会漏掉 `slotToExpunge` 回溯与"清理优先于扩容"这两层设计。
- 评分：❌ 只答"CAS 或覆盖" 3 / ⭕ 知三分支、说清 replaceStaleEntry 6 / ✅ 逐行 + 方法坐标 + slotToExpunge + cleanSomeSlots 边界 + rehash 次序 + 实测 + "写即清理" 10

**6. `getEntry` / `getEntryAfterMiss` / `setInitialValue` 的读路径是什么？【P7】**
- 高分回答：因为**线性探测下"首槽没命中"不等于"不存在"**，`getEntry(key)` 先算 `i = key.threadLocalHashCode & (table.length-1)`，若 `e != null && e.get() == key` 直接返回；否则进 `getEntryAfterMiss(key, i, e)` 沿 `nextIndex` 循环：`k == key` 返回；`k == null` 调 `expungeStaleEntry(i)`（**顺带清理并把后续 Entry rehash 到更靠前的空槽**）；直到 `e == null` 返回 null。`ThreadLocal.get()` 的完整路径：`map = getMap(t)`；命中即 `e.value`；未命中或 Map 为空则 `setInitialValue()` → `initialValue()` → `createMap` 或 `map.set(this, value)`。实测（④ 段）：`key 已清空后调 remove()，stale value 仍在=true`，但 `再调 get() 后已清掉=true（getEntryAfterMiss → expungeStaleEntry）`——读路径才是那条确定清掉 stale entry 的路径。边界：`expungeStaleEntry` 会把 `e.value = null`、`tab[staleSlot] = null`，并对后续非 null Entry 重算 `h = k.threadLocalHashCode & (len-1)`，`h != i` 时搬迁，**这是开放定址法删除的必需步骤**；`getEntryAfterMiss` 返回的"null"会被 `get()` 当作未初始化，触发 `setInitialValue`。反直觉点：**`get()` 也可能清掉别人留下的泄漏值**——它沿探测链走时会 `expungeStaleEntry`，所以 JDK 文档说的"get/set/remove 顺带清理"不是一句安慰，而是有确定路径的；但覆盖哪些槽位仍取决于哈希落点，不能当作"后台定时清理"（第 8 题）。
- 评分：❌ 只答"算下标取值" 3 / ⭕ 知 getEntryAfterMiss、说清 expunge 6 / ✅ 完整读路径 + 方法坐标 + 搬迁细节 + setInitialValue + 实测 + "get 能清泄漏" 10

**7. key 为什么是弱引用？泄漏链到底怎么形成的？【P6】**
- 高分回答：因为**若 key 是强引用，只要线程活着，整个 `ThreadLocal` 对象就永远无法回收**（即便业务代码早已不用它）；改成 `WeakReference<ThreadLocal<?>>` 后，外部强引用消失时 GC 可以回收 key，Entry 的 `get()` 变 null，JDK 才有机会在后续访问中把它当 stale entry 清掉。但**value 必须是强引用**（否则用户刚 set 的值可能被 GC 拿走），于是泄漏链形成：`Thread(池化长期存活) → ThreadLocalMap → Entry[] → Entry → value(强) → 业务对象`，而 key 已被清空。触发条件是**线程复用 + 未 remove + 之后没有恰好走到该槽的探测/清理**：静态 `static final` ThreadLocal 时 key 永不回收，泄漏表现为"每线程一份大对象随线程常驻"；局部 ThreadLocal 时表现为 `key=null` 的 stale entry。实测（④ 段）：`手动 clear 的 Entry: key=null value=byte[]（value 字段仍强引用业务对象）`，且 `另一次 set 触发启发式清理后 stale value 仍在=true`。证据层：引用链与《垃圾判定与引用类型》第 6 题的四级可达性一致；`Thread` 对象本身是 GC Roots 相关的存活对象（《垃圾判定与引用类型》第 2 题）。边界：**弱引用 key 不是"泄漏的原因"，而是"减少泄漏的折中"**——真正原因是 value 强引用 + 线程长期存活 + 清理不保证；把 key 换成强引用只会更糟。`InheritableThreadLocal` 同理。反直觉点：**"ThreadLocal 用弱引用所以不会泄漏"是最常见的反向结论**——弱引用恰恰制造了 `key=null` 的 stale entry；能兜住它的只有 `try/finally remove()`，以及"在 key 还活着时 remove"（实测 `key 已清空后调 remove()，stale value 仍在=true`，因为 `remove` 靠 `e.get() == key` 定位 Entry，key 没了就找不到）。
- 评分：❌ 只答"弱引用导致泄漏" 3 / ⭕ 知引用链、说清弱引用是折中 6 / ✅ 弱引用动机 + 完整泄漏链 + 静态/局部两种表现 + 实测 + 与引用类型指南对齐 + "key 活着时 remove" 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. JDK 有哪几种清理路径？为什么说清理是"顺带"的？【P7】**
- 高分回答：因为**没有后台线程定期扫 `ThreadLocalMap`**，清理只能挂在普通操作上，更严谨的划分是**一个核心原语 + 三种触发/扩展路径**（`cleanSomeSlots` 是 `set`/`replaceStaleEntry` 调用的辅助、`getEntryAfterMiss` 与 `remove` 命中也会调 `expungeStaleEntry`，不算独立入口）：**核心原语 `expungeStaleEntry(staleSlot)`** —— 把该槽 value/Entry 置 null，向后扫到第一个 null 槽，遇 `k == null` 顺手清，遇 `k != null` 重算 `h` 并搬迁到更靠前空槽（**修复探测链**），返回停下的槽位；**② `cleanSomeSlots(i, sz)`** —— 启发式：`n = size`，每轮 `n >>>= 1`，扫 `i = nextIndex(i, len)`，发现 stale 则 `n = len` 并 `expungeStaleEntry`，无脏 Entry 时 O(logN) 快速结束；**③ `replaceStaleEntry`** —— `set` 撞上 stale 时回溯 `slotToExpunge` 并清理；**④ `rehash()` → `expungeStaleEntries()`** —— 全表扫描清理后再决定是否 `resize()`。另外 `getEntryAfterMiss`（第 6 题）与 `remove()` 命中时也会调 `expungeStaleEntry`。实测（④ 段）：`另一次 set 触发启发式清理后 stale value 仍在=true（cleanSomeSlots 是 O(logN) 轮询、不保证覆盖所有槽位）`，而 `再调 get() 后已清掉=true`。边界：`cleanSomeSlots` 的"发现脏就放大扫描"是启发式而非保证；`expungeStaleEntries` 只在 `rehash` 时全表跑，而 `rehash` 又受 `threshold` 触发；线程若此后再也不访问这个 Map（池里空闲、或只访问无关槽位），stale value 就一直留着。反直觉点：**JDK 确实"有防护"，但防护强度是 best-effort 而非 guaranteed**——这跟集合 fail-fast 的 `modCount` 是同一种"尽力而为"工程取舍（《Fail-Fast》第 10 题）；面试里说"JDK 会自动清理所以不用 remove"，用实测 ④ 段一句话就能反驳。
- 评分：❌ 只答"get/set 会清理" 3 / ⭕ 能列三四种、说清启发式 6 / ✅ 四路径 + expunge 搬迁细节 + O(logN) 实测 + rehash 次序 + best-effort 定性 10

**9. `remove()` 逐行讲一遍，为什么"key 已清空后 remove"清不掉？【P7】**
- 高分回答：因为 `remove()` 的**定位条件和 `get()` 不一样**：`ThreadLocal.remove()` → `if (m != null) m.remove(this)`；`ThreadLocalMap.remove(key)` 算 `i = key.threadLocalHashCode & (len-1)`，沿 `nextIndex` 扫 `Entry e = tab[i]`，**只有 `e.get() == key` 时**才 `e.clear()` → `expungeStaleEntry(i)` → return；扫到 `e == null` 就直接结束。它**不走 `getEntryAfterMiss`**，所以遇到 `key == null` 的 stale entry 只会"路过"，不会清理。实测（④ 段）：先 `Reference.clear()` 模拟 key 被 GC 清空，`另一次 set 触发启发式清理后 stale value 仍在=true`，`key 已清空后调 remove()，stale value 仍在=true（remove 靠 e.get()==key 定位，key 没了就找不到）`，而 `再调 get() 后已清掉=true（getEntryAfterMiss → expungeStaleEntry）`。边界：`remove()` 命中时会 `expungeStaleEntry` 连带清掉整段探测链上的其它 stale entry，因此正常用法（`finally` 里在 ThreadLocal 仍被静态强引用时 remove）非常有效；`remove()` 之后 `get()` 会重新 `setInitialValue`（第 2 题）；`withInitial` 的 supplier 可能再跑一次。反直觉点：**"出了泄漏再补一次 remove"是救不了已失效 key 的**——必须在 ThreadLocal 还活着时成对写 `set` / `finally remove`；这条结论把"为什么规约要写成 try/finally"从编码习惯变成了源码级必然，也是第 16 题规约的依据。
- 评分：❌ 只答"remove 删掉值" 3 / ⭕ 知 e.get()==key、说清与 get 路径差别 6 / ✅ 逐行 + 不走 getEntryAfterMiss + 三处实测 + 命中时连带清理 + 重新初始化 + 规约必然性 10

**10. `InheritableThreadLocal` 怎么传值？为什么线程池里失效？【P7】**
- 高分回答：因为**父子传值是通过"线程构造时复制父 Map"实现的**，不是运行时动态查找：`Thread` 有 `inheritableThreadLocals`，构造 `Thread` 时（JDK 8/11 的 `init` 路径）若父线程的 `inheritableThreadLocals != null`，则 `ThreadLocal.createInheritedMap(parentMap)` 逐个调 `childValue(parentValue)`（默认直接返回父值，可覆写做深拷贝/转换）生成子 Map。于是一次性快照：**池化 worker 的"父"是创建它的那条线程、且只在创建时复制一次**，之后父线程改值、或提交任务时设置上下文，worker 都不会重传。实测（③ 段）：`新建子线程读到=parent-1`、`父改值后新建子线程读到=parent-2`、`池 worker 首读=parent-2（创建时父值=parent-2）`、`父改成 parent-3 后同一 worker 再读=parent-2（池化不重传）`。边界：`InheritableThreadLocal` 同样有弱引用 key/value 强引用的泄漏面；`childValue` 默认浅拷贝，父子共享同一个可变 value 对象时仍会互相看到修改；`ThreadPoolExecutor` 的 worker 是**延迟创建**（首次提交任务时），所以"创建时的父值"取决于首次提交那一刻（这是示例里特意在父值设好后再建专用池的原因）。工程替代：阿里 **TTL（TransmittableThreadLocal）** 用"提交时抓快照 / 执行前回放 / 执行后清理"补池化传值，或直接用显式参数。反直觉点：**InheritableThreadLocal 的"继承"发生在 `new Thread()` 那一刻，不是 `start()`、更不是"任务执行时"**——把线程池当"父子线程"用，等于期待一个只在对象构造时执行的钩子重复发生；这解释了为什么几乎所有线程池上下文方案都要在**任务边界**而非**线程边界**做文章。
- 评分：❌ 只答"子线程能继承" 3 / ⭕ 知创建时复制、说清池化失效 6 / ✅ createInheritedMap + childValue + 四段实测 + 延迟创建边界 + 浅拷贝 + TTL/显式参数 10

**11. ThreadLocal 与 JMM、GC Roots、引用类型怎么对上？【P7】**
- 高分回答：因为**ThreadLocal 的"线程安全"来自不共享，而不是内存屏障**：值存在每线程自己的 `threadLocals` 里，只被该线程访问，JMM 的 happens-before / volatile 规则根本不参与（《JMM》第 3 题 8 条规则无一条为此设计）；跨线程传递（InheritableThreadLocal）的可见性由**线程 `start()` 的 happens-before** 保证——构造期复制发生在 `start()` 之前，父线程此前的写对子线程可见。GC 侧：存活的 `Thread` 对象是 GC Roots 相关的可达起点（`Thread` → `threadLocals` → `table` → `Entry`，《垃圾判定与引用类型》第 2 题）；`Entry extends WeakReference` 的 key 属于**弱引用**（第 6 题四级可达性），value 是强引用，所以 `key=null` 的 Entry 是"弱引用已清、强引用仍在"的混合体，清理靠 `expungeStaleEntry` **惰性**进行（同指南 `WeakHashMap`/`ThreadLocalMap` 的惰性清理口径）。实测（④ 段）：`key=null value=byte[]` 与 `再调 get() 后已清掉=true` 正是"惰性清理"的可观察形态。边界：**ThreadLocal 不给业务对象提供任何可见性保证**——若把同一个可变对象 set 进两个线程的 ThreadLocal（如 `childValue` 浅拷贝），那就是真共享，仍需 volatile/锁；`ReferenceQueue` 并未被 `ThreadLocalMap` 使用（它靠 `e.get() == null` 判定 stale，不是入队回调），这是与 `WeakHashMap` 的实现差别。反直觉点：**"线程封闭（thread confinement）"是 JMM 里最便宜的安全发布**——不需要 volatile、不需要 final 域语义，因为压根没有第二个线程能读到；但一旦用 `InheritableThreadLocal` 传同一个对象，这层免费保证立刻失效，很多人正是在这里踩到"以为还是线程私有"的坑。
- 评分：❌ 只答"线程安全" 3 / ⭕ 知不共享、说清弱引用与惰性清理 6 / ✅ 线程封闭 vs hb + start() 语义 + GC Roots 链 + 无 ReferenceQueue + 实测 + 浅拷贝失效 10

**12. 虚拟线程下 ThreadLocal 有什么成本？ScopedValue 是什么定位？【P7】**
- 高分回答：因为**虚拟线程可以有百万级、每个都自带一份 `threadLocals`**，ThreadLocal 的"用空间换时间"在虚拟线程上被放大：**JEP 444**（JDK 21 正式）明确写 "because virtual threads can be very numerous, use thread locals only after careful consideration"，并给出 `jdk.traceVirtualThreadLocals=true` 在虚拟线程 set 任意 ThreadLocal 时打栈轨迹以辅助迁移；JDK 为虚拟线程**移除了 `java.base` 里大量 ThreadLocal 用法**以降低百万线程的内存足迹。版本细节：JEP 425（19）/436（20）预览版有 `Thread.Builder.allowSetThreadLocals(boolean)` 可创建"不支持 thread locals"的虚拟线程，**JEP 444 正式版删掉该开关**并规定虚拟线程**总是支持** ThreadLocal 与 InheritableThreadLocal（为了兼容既有库）。**ScopedValue** 是替代选项：JEP 429（20 孵化）→ 446（21 预览）→ 464（22）/481（23）/487（24）→ **JEP 506（JDK 25 正式）**，共享**不可变**数据给被调用者与子线程；JEP 506 专门区分 lexical scope（程序文本 `{}` 可静态识别）与 **dynamic scope**，明确 ScopedValue 的绑定属**由 `where(...).run(...)` 代码结构界定的动态作用域**——绑定只在 `run`/`call` 直接或间接调用的方法执行期间可读、返回即销毁、自动清理，时空成本更低；JEP 506 的 Non-Goals 明确**不要求迁移、也不废弃 ThreadLocal**。边界：虚拟线程**不池化**（每线程只跑一个任务），所以"线程池串号"问题消失，但"每线程一份大对象"的内存成本更突出；ScopedValue 是**不可变 + 作用域绑定**，不适合需要 `set` 中途改写的可变上下文；结构化并发 JEP 505（25 仍预览）与 ScopedValue 常配合。反直觉点：**虚拟线程让 ThreadLocal 的一个坑消失、另一个坑放大**——没有池化复用就没了串号与"随线程常驻"的泄漏，但百万份 Entry/value 直接变成堆压力；JEP 444 一边保证"一定支持 ThreadLocal"（兼容性），一边加诊断属性劝你少用，这种看似矛盾的组合正是 P7 要讲清的取舍。
- 评分：❌ 只答"虚拟线程也支持 ThreadLocal" 3 / ⭕ 知成本与 ScopedValue、说清版本 6 / ✅ JEP 444 原文 + trace 属性 + allowSetThreadLocals 撤回 + JEP 506 完整版本线 + 不可变/作用域边界 + "一坑消失一坑放大" 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `ThreadLocalDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次：①②③④ 段与 ⑤ 段结构性字段逐字一致，⑤ 段初始槽位为作者环境取值**；运行需 `--add-opens java.base/java.lang=ALL-UNNAMED`，JDK 16+ 必需）
> 六问：① ① 段为什么同一个 `static final CTX` 在三线程读出不同值？② ② 段任务2 没 set 为什么读到 `user-A`，任务4 又为什么是 `null`？③ ③ 段为什么"父改成 parent-3 后同一 worker 再读"仍是 `parent-2`？④ ④ 段为什么用 `Reference.clear()` 而不是 `System.gc()`，且 `get()` 能清掉而 `remove()` 清不掉？⑤ ⑤ 段的 `1640531527` 与"初始槽位"说明什么？⑥ 本例哪些数字是"本例/JDK 11 取值"，换环境不该硬复现？

```java
import java.lang.ref.Reference;
import java.lang.reflect.Array;
import java.lang.reflect.Field;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

/**
 * ThreadLocal 机制演示（JDK 11 可编译运行）。
 *
 * 源码型示例：全部为自定义代码，用反射观察 Thread.threadLocals / ThreadLocalMap.table，
 * 演示线程隔离、withInitial、线程池复用下的串号与 finally remove、InheritableThreadLocal
 * 的继承时机、弱引用 key + 强引用 value 的 stale entry（用 Reference.clear() 确定性模拟
 * key 被 GC 清空，不依赖 System.gc()）、HASH_INCREMENT 与开放定址法线性探测。
 *
 * 输出全确定性：并发段用 CountDownLatch 对齐，线程用具名 Thread，不做计时/GC 依赖断言。
 * 运行需 --add-opens java.base/java.lang=ALL-UNNAMED：JDK 16+（JEP 396 强封装）必须，
 * JDK 9–15 仅多出 illegal reflective access 的 stderr 警告、不影响断言结果。
 */
public class ThreadLocalDemo {

    static final ThreadLocal<String> CTX = new ThreadLocal<>();
    static final ThreadLocal<String> WITH_INIT = ThreadLocal.withInitial(() -> "default");
    static final InheritableThreadLocal<String> INHERIT = new InheritableThreadLocal<>();

    public static void main(String[] args) throws Exception {
        System.out.println("① 线程隔离：同一 ThreadLocal，各线程读自己的 Map：");
        CountDownLatch gate = new CountDownLatch(1);
        CountDownLatch aPrinted = new CountDownLatch(1);
        Runnable r = () -> {
            String name = Thread.currentThread().getName();
            try {
                gate.await();
                if (name.endsWith("worker-B")) aPrinted.await();
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            CTX.set("ctx-" + name);
            System.out.println("  " + name + " 读到=" + CTX.get() + " / withInitial=" + WITH_INIT.get());
            if (name.endsWith("worker-A")) aPrinted.countDown();
        };
        Thread t1 = new Thread(r, "worker-A"), t2 = new Thread(r, "worker-B");
        t1.start(); t2.start(); gate.countDown();
        t1.join(); t2.join();
        System.out.println("  main 未 set 时读到=" + CTX.get() + "（null 表示 ThreadLocalMap 尚未建立）");

        System.out.println("② 线程池复用：不 remove 会串号，finally remove 才干净：");
        ExecutorService pool = Executors.newSingleThreadExecutor(rx -> new Thread(rx, "pool-worker"));
        pool.submit(() -> CTX.set("user-A")).get(5, TimeUnit.SECONDS);                 // 故意不 remove
        System.out.println("  任务2 未 set 却读到=" + pool.submit(CTX::get).get(5, TimeUnit.SECONDS));
        pool.submit(() -> {
            CTX.set("user-B");
            try { System.out.println("  任务3 使用=" + CTX.get()); }
            finally { CTX.remove(); }
        }).get(5, TimeUnit.SECONDS);
        System.out.println("  任务4 读到=" + pool.submit(CTX::get).get(5, TimeUnit.SECONDS));

        System.out.println("③ InheritableThreadLocal：只在线程创建时复制父值：");
        INHERIT.set("parent-1");
        System.out.println("  新建子线程读到=" + newChildGet("child-1"));
        INHERIT.set("parent-2");
        System.out.println("  父改值后新建子线程读到=" + newChildGet("child-2"));
        // 专用池：父值为 parent-2 时创建 worker，父随后改成 parent-3，worker 不再重传
        ExecutorService inheritPool = Executors.newSingleThreadExecutor(rx -> new Thread(rx, "inherit-worker"));
        System.out.println("  池 worker 首读=" + inheritPool.submit(INHERIT::get).get(5, TimeUnit.SECONDS)
                + "（创建时父值=parent-2）");
        INHERIT.set("parent-3");
        System.out.println("  父改成 parent-3 后同一 worker 再读="
                + inheritPool.submit(INHERIT::get).get(5, TimeUnit.SECONDS) + "（池化不重传）");
        inheritPool.shutdownNow();
        pool.shutdownNow();

        System.out.println("④ 弱引用 key + 强引用 value：确定性模拟 stale entry：");
        Object[] stale = inspectStale();
        System.out.println("  table 长度=" + stale[0] + " / 手动 clear 的 Entry: key=" + stale[1]
                + " value=" + stale[2] + "（value 字段仍强引用业务对象）");
        System.out.println("  另一次 set 触发启发式清理后 stale value 仍在=" + stale[3]
                + "（cleanSomeSlots 是 O(logN) 轮询、不保证覆盖所有槽位）");
        System.out.println("  key 已清空后调 remove()，stale value 仍在=" + stale[4]
                + "（remove 靠 e.get()==key 定位，key 没了就找不到）");
        System.out.println("  再调 get() 后已清掉=" + stale[5] + "（getEntryAfterMiss → expungeStaleEntry）");

        System.out.println("⑤ HASH_INCREMENT 与开放定址法线性探测：");
        Field hc = ThreadLocal.class.getDeclaredField("threadLocalHashCode");
        hc.setAccessible(true);
        ThreadLocal<Integer> a = new ThreadLocal<>(), b = new ThreadLocal<>(), c = new ThreadLocal<>();
        int ha = (int) hc.get(a), hb = (int) hc.get(b), hc3 = (int) hc.get(c);
        System.out.println("  相邻 ThreadLocal 的 hash 差=" + (hb - ha) + " / " + (hc3 - hb)
                + " / HASH_INCREMENT=" + 0x61c88647);
        a.set(1); b.set(2); c.set(3);
        Object table = getTable(Thread.currentThread());
        System.out.println("  table 长度=" + Array.getLength(table)
                + " / 三者的初始槽位=" + (ha & (Array.getLength(table) - 1)) + ","
                + (hb & (Array.getLength(table) - 1)) + "," + (hc3 & (Array.getLength(table) - 1))
                + " / 实际占用槽位数=" + countEntries(table)
                + " / 无链表结构（Entry 无 next 字段）=" + hasNoNextField());
        a.remove(); b.remove(); c.remove();
    }

    /** 新建线程读 INHERIT，用 join 保证输出确定 */
    static String newChildGet(String name) throws InterruptedException {
        final String[] out = new String[1];
        Thread t = new Thread(() -> out[0] = String.valueOf(INHERIT.get()), name);
        t.start(); t.join();
        return out[0];
    }

    /** 取当前线程的 ThreadLocalMap.table（反射） */
    static Object getTable(Thread t) throws Exception {
        Field f = Thread.class.getDeclaredField("threadLocals");
        f.setAccessible(true);
        Object map = f.get(t);
        Field tf = map.getClass().getDeclaredField("table");
        tf.setAccessible(true);
        return tf.get(map);
    }

    /** 制造一个局部 ThreadLocal、手动 clear 其弱引用 key、观察 value 与 remove 的效果 */
    static Object[] inspectStale() throws Exception {
        ThreadLocal<byte[]> local = new ThreadLocal<>();
        local.set(new byte[1024]);                       // value 是强引用
        Object table = getTable(Thread.currentThread());
        int len = Array.getLength(table);
        int slot = -1;
        for (int i = 0; i < len; i++) {
            Object e = Array.get(table, i);
            if (e != null && ((Reference<?>) e).get() == local) { slot = i; break; }
        }
        Object entry = Array.get(table, slot);
        Field vf = entry.getClass().getDeclaredField("value");
        vf.setAccessible(true);
        String before = vf.get(entry) == null ? "null" : vf.get(entry).getClass().getSimpleName();
        ((Reference<?>) entry).clear();                  // 确定性模拟 GC 清空弱引用 key
        String keyAfter = ((Reference<?>) entry).get() == null ? "null" : "非null";
        String valueAfter = vf.get(entry) == null ? "null" : vf.get(entry).getClass().getSimpleName();
        // 用另一个 ThreadLocal 触发 set -> replaceStaleEntry / expungeStaleEntry
        ThreadLocal<String> trigger = new ThreadLocal<>();
        trigger.set("trigger");
        Object table2 = getTable(Thread.currentThread());
        boolean cleaned = true;
        for (int i = 0; i < Array.getLength(table2); i++) {
            Object e = Array.get(table2, i);
            if (e != null) {
                Field f2 = e.getClass().getDeclaredField("value");
                f2.setAccessible(true);
                Object v = f2.get(e);
                if (v instanceof byte[]) { cleaned = false; break; }
            }
        }
        boolean stillStale = !cleaned;
        local.remove();                                  // key 已清空，remove 靠 e.get()==key 定位，清不掉；清掉靠下一行 get() → getEntryAfterMiss → expungeStaleEntry
        Object table3 = getTable(Thread.currentThread());
        boolean cleanedAfterRemove = true;
        for (int i = 0; i < Array.getLength(table3); i++) {
            Object e = Array.get(table3, i);
            if (e != null) {
                Field f3 = e.getClass().getDeclaredField("value");
                f3.setAccessible(true);
                if (f3.get(e) instanceof byte[]) { cleanedAfterRemove = false; break; }
            }
        }
        boolean removeIneffective = !cleanedAfterRemove;
        local.get();                                     // getEntry -> getEntryAfterMiss 会 expungeStaleEntry
        Object table4 = getTable(Thread.currentThread());
        boolean cleanedAfterGet = true;
        for (int i = 0; i < Array.getLength(table4); i++) {
            Object e = Array.get(table4, i);
            if (e != null) {
                Field f4 = e.getClass().getDeclaredField("value");
                f4.setAccessible(true);
                if (f4.get(e) instanceof byte[]) { cleanedAfterGet = false; break; }
            }
        }
        trigger.remove();
        // 返回顺序：len, keyAfter, valueAfter, stillStale, removeIneffective, cleanedAfterGet
        return new Object[]{len, keyAfter, valueAfter, stillStale, removeIneffective, cleanedAfterGet};
    }

    static int countEntries(Object table) {
        int n = 0;
        for (int i = 0; i < Array.getLength(table); i++) if (Array.get(table, i) != null) n++;
        return n;
    }

    static boolean hasNoNextField() {
        try {
            Class<?> e = Class.forName("java.lang.ThreadLocal$ThreadLocalMap$Entry");
            e.getDeclaredField("next");
            return false;
        } catch (NoSuchFieldException ex) { return true; }
        catch (ClassNotFoundException ex) { return false; }
    }
}
```

- 高分回答：实测输出（**①②③④ 段与 ⑤ 段结构性字段连跑 3 次逐字一致**；⑤ 段初始槽位为作者环境取值）：`① worker-A 读到=ctx-worker-A / withInitial=default`、`worker-B 读到=ctx-worker-B / withInitial=default`、`main 未 set 时读到=null`；`② 任务2 未 set 却读到=user-A`、`任务3 使用=user-B`、`任务4 读到=null`；`③ 新建子线程读到=parent-1`、`父改值后新建子线程读到=parent-2`、`池 worker 首读=parent-2（创建时父值=parent-2）`、`父改成 parent-3 后同一 worker 再读=parent-2（池化不重传）`；`④ table 长度=16 / 手动 clear 的 Entry: key=null value=byte[]`、`另一次 set 触发启发式清理后 stale value 仍在=true`、`key 已清空后调 remove()，stale value 仍在=true`、`再调 get() 后已清掉=true`；`⑤ 相邻 ThreadLocal 的 hash 差=1640531527 / 1640531527 / HASH_INCREMENT=1640531527`、`table 长度=16 / 实际占用槽位数=7 / 无链表结构（Entry 无 next 字段）=true`；**作者环境**另有 `三者的初始槽位=13,4,11`，另一台 JDK 11.0.2 上同代码连跑 3 次得到 **`11,2,9`**（各差 2，正是 a/b/c 此前消耗的 ThreadLocal 序号差），其余输出全部逐字一致。逐问归因：① `CTX` 是唯一 key，值挂在各自 `Thread.threadLocals` 的 `table` 上，`worker-A`/`worker-B` 用 `CountDownLatch` 对齐后各 set 各读；`WITH_INIT` 的 `default` 由 `withInitial` 的 `SuppliedThreadLocal.initialValue()` 每线程各给一份；main 没 set 过，`get()` 走 `setInitialValue()` 建 Map 并返回默认 null（第 1、2、3 题）。② `Executors.newSingleThreadExecutor` 只有一条 `pool-worker`，线程复用使任务2 的 `get()` 命中任务1 留下的 Entry，故读到 `user-A`——这是**数据串号**，比内存泄漏更早暴露；任务3 用 `try/finally CTX.remove()`，任务4 的 `get()` 未命中 → `initialValue()` 默认 null（第 7、9、16 题）。③ 复制发生在 `new Thread()` 构造期（`createInheritedMap` + `childValue`），专用池的 worker 在父值为 `parent-2` 时创建，之后父改 `parent-3` 不会重传；池化复用的是同一条 worker（第 10 题）。④ `System.gc()` 只是建议、是否发生与时机不确定，而 `Reference.clear()` 是**确定性**模拟"GC 清空弱引用 key"，符合"示例代码不依赖 GC 时机"的验证标准；清理后 `trigger.set()` 只触发 `cleanSomeSlots` 的 O(logN) 轮询，没扫到该槽所以 stale value 仍在；`remove()` 靠 `e.get() == key` 定位，key 已 null 就找不到、直接返回；`get()` 走 `getEntryAfterMiss` → `expungeStaleEntry` 才清掉（第 8、9 题）。⑤ `1640531527 = 0x61c88647` 是 `HASH_INCREMENT`，`13,4,11`（或另一环境的 `11,2,9`）是三个实例 `threadLocalHashCode & (16-1)` 的初始槽位，属**作者环境取值**、由创建 a/b/c 前已消耗的序号决定；`1640531527` 的恒定差值与 `Entry` 无 `next` 字段才是结构事实，证明**开放定址法线性探测**而非链地址（第 4、5 题）。⑥ `table 长度=16`（`INITIAL_CAPACITY`）、`1640531527`（常量）、`key=null`/`value=byte[]` 是结构事实；**`13,4,11` 与 `实际占用槽位数=7` 属本例/JDK 11 的累积取值**——前者随**此前已消耗的 ThreadLocal 序号**变化（每次进程起点固定为 0，但 JDK 内部类、static 字段与前面段落会先消耗若干序号）、后者随前面段落留下的 Entry 数变化，换 JDK 或改示例顺序都可能变，故文中只做性质断言不算浮点/数值契约；用户核对环境实测 `11,2,9 / 实际占用槽位数=7 / table 长度=16 / Entry 无 next 字段=true` 与本文差异仅在初始槽位，正是这一边界的实证。边界：本例**没有**跑真实 GC 泄漏、没有验证百万虚拟线程的内存成本、也没有测 TTL；④ 段用反射进入 `java.lang` 在 **JDK 16+（JEP 396）** 必须 `--add-opens`，JDK 9–15 否则只多出 illegal reflective access 的 stderr 警告、不影响断言。反直觉点：**六段输出里没有一次 `System.gc()`、没有死锁、除 ⑤ 段初始槽位这一环境取值外没有浮动数值，却把"弱引用 key → stale entry → 惰性清理 → 必须 finally remove"整条主线证明完了**——面试官给一段近乎全确定性的示例（唯一浮动项是 ⑤ 段初始槽位），考的是能否把每个现象归到 `threadLocals`/`table`/`Entry`/`HASH_INCREMENT`/`expungeStaleEntry`，而不是找异常栈；能同时说清"串号先于泄漏出现"与"key 没了 remove 也救不回来"，才与背八股的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清弱引用与 remove 6 / ✅ 六问全对 + 实测输出逐条归因 + clear 替代 gc 的取舍 + get/remove 路径分野 + 环境取值边界 10

**14. 线上"串号 / 内存泄漏"怎么排查与归因？【P7】**
- 高分回答：因为**两种症状的证据链完全不同**，先按现象分：**数据串号（A 用户看到 B 用户上下文）** → 查线程池/Web 容器 worker 是否复用、上下文是否 `try/finally remove`、异步提交/回调线程是否切换（TTL 快照有没有回放）；用日志埋 `traceId + 线程名` 复现，比 heap dump 快。**堆内存涨 / OOM** → heap dump 看 `java.lang.ThreadLocal$ThreadLocalMap$Entry` 的 `value` 支配树，按"哪类业务对象被 `Thread` → `threadLocals` → `table` 强引用"倒推；配合 `jcmd GC.class_histogram`、`jmap -histo`、MAT 的 "ThreadLocal" 相关支配者视图，以及 NMT/监控看老年代随线程数增长。实测（② 段）：`任务2 未 set 却读到=user-A` 是**最早、最便宜**的信号；④ 段的 `key=null value=byte[]` 是泄漏态的可观察形态。证据链口径与《运行时内存区域与 OOM 调优》第 10、11 题的"泄漏 vs 容量两次 dump 倒推"一致。边界：`WeakReference` key 为 null 的 Entry 不一定立刻出现在 dump 里（惰性清理时机不定）；`static final` ThreadLocal 时 key 永不为 null，dump 里看到的是"每线程一份正常 Entry"，别误判成"没有泄漏"；容器化环境还要区分 JVM 堆 OOM 与 cgroup OOMKilled（同指南第 9 题）。反直觉点：**串号通常比 OOM 早几个月出现，而且不需要任何工具就能发现**——它只是"线程是可复用资源"的直接后果；把排查重心全放在堆转储与 GC 参数上，会漏掉一个用日志就能定位的正确性缺陷。
- 评分：❌ 只答"看 heap dump" 3 / ⭕ 能分两类证据链、说清工具 6 / ✅ 双链排查 + 支配树归因 + 实测信号 + 静态 key 例外 + 泄漏 vs 容量 + "串号先于 OOM" 10

**15. 上下文传递有哪些方案？怎么按维度选？【P6】**
- 高分回答：因为**"上下文"的难点是跨线程边界而非存值**，按"是否池化、是否需要可变、是否跨异步"四个维度切：**① 显式参数** —— 最稳、可测试、可追踪，但污染签名；**② `ThreadLocal` + `try/finally remove`** —— 单线程内隐式上下文（MDC、事务、请求上下文），池化必须成对 remove；**③ `InheritableThreadLocal`** —— 仅"新建子线程"场景，构造期复制一次、池化失效（第 10 题）；**④ TTL（TransmittableThreadLocal）** —— 池化下传上下文的正式工程解法，在**任务提交时抓快照、执行前回放、执行后清理**，补的正是任务边界；**⑤ `ScopedValue`（JEP 506，JDK 25 正式）** —— 不可变、**由代码结构界定的动态作用域**自动清理（JEP 506 明确不是 lexical scope），与虚拟线程/结构化并发配合，但不能中途 `set`；**⑥ 显式传递 + 结构化并发** —— 把子任务收进由代码结构界定的作用域，取消与失败传播清晰。口径：能传参就传参 → 单线程内用 TL 且必 finally remove → 真·新建线程用 ITL → 池化异步用 TTL/显式快照 → 虚拟线程新代码评估 ScopedValue。边界：JEP 506 **不废弃也不要求迁移** ThreadLocal；TTL 是三方库而非 JDK API；ScopedValue 的 `where(...).run(...)` 是作用域绑定，跨出作用域自动失效。反直觉点：**这些方案没有"最先进的一个"，只有"边界匹配的一个"**——ITL 不是"TL 的升级版"、ScopedValue 也不是"TL 的替代品"；把版本新旧当选型依据，会在池化场景里选到只复制一次的 ITL。
- 评分：❌ 只列方案名 3 / ⭕ 能列四五类、说清池化边界 6 / ✅ 四维度对比 + 六方案 + 快照/回放机制 + JEP 506 Non-Goals + 决策次序 + "边界匹配" 10

**16. 框架里 ThreadLocal 怎么用？给出可写进规约的编码口径。【P6】**
- 高分回答：因为**框架正是"跨层隐式传上下文"需求最集中的地方**，典型用法：Spring 的 `RequestContextHolder` / 事务同步管理器（`TransactionSynchronizationManager`）用 ThreadLocal 存请求属性与事务资源、SLF4J **MDC** 存 traceId、`SimpleDateFormat` 等非线程安全工具每线程一份。规约五条：**① 声明 `private static final ThreadLocal<T>`**（减少 ThreadLocal 实例数、key 常驻便于 remove 定位）；**② `set` 与 `remove` 必须成对写在 `try/finally`**，且 remove 在**任务边界**（Filter/Interceptor 的 finally、线程池任务体的 finally）；**③ 不放大对象/连接**（ThreadLocal 里放连接要配合连接池归还，别把池化资源再按线程缓存）；**④ 跨异步显式快照**（提交到另一个执行器时把上下文读出来当参数传，或用 TTL 回放）；**⑤ 可观测** —— 用 traceId 串日志、监控堆里 `ThreadLocalMap$Entry` 数量、虚拟线程上开 `jdk.traceVirtualThreadLocals` 做迁移审计。实测（② 段）：任务3 的 `try/finally CTX.remove()` 让 `任务4 读到=null`，就是规约 ② 的最小验证；④ 段说明"key 没了再补 remove 无效"，所以 finally 必须写在 ThreadLocal 仍存活的路径上（第 9 题）。边界：`withInitial` 的 supplier 每线程可能执行一次，**别放有副作用或大默认值**（第 2 题）；`childValue` 默认浅拷贝，父子共享可变对象时仍需要自己的同步（第 10、11 题）。反直觉点：**"框架帮我清理了"是最危险的假设**——Web 容器与线程池只管复用线程，不认识你的 ThreadLocal；清理责任必须在**谁 set 谁 remove** 的任务边界，而不是寄希望于 JVM 的惰性清理或容器的线程回收。
- 评分：❌ 只答"用完 remove" 3 / ⭕ 能列规约、说清任务边界 6 / ✅ 四类框架用法 + 五条规约 + 实测验证 + key 存活前提 + withInitial/childValue 边界 + "框架不代清" 10

**17. 如果让你重新设计一套"线程上下文"机制，会改哪三处？【P7】**
- 高分回答：因为**现有 ThreadLocal 的三个代价都来自"Map 挂在线程上"**，改进要对着根因：**① 生命周期显式化** —— 把"值随线程死"改成"值随作用域/任务死"（ScopedValue 的 `where(...).run(...)` 所界定的**动态作用域**、结构化并发的任务作用域），让自动清理不依赖 GC 与惰性探测；**② 存储模型换掉** —— 不可用可变 Map + 弱引用 key，改用**不可变绑定 + 每线程少量快照**，避免 key 被回收后的 stale entry 与每线程一份大 Map 的内存放大（虚拟线程百万级尤其关键）；**③ 跨边界语义显式** —— 把"新建线程才复制一次"改成"提交任务时抓快照、执行时回放、结束清理"（TTL 思路），或干脆显式参数传递，让上下文传播在代码里可见、可测。可保留的：**同一线程内零竞争的读取速度**、`get()` 的懒初始化体验、与既有库的兼容（JEP 506 明确不要求迁移）。实测（③ 段 `池化不重传`、④ 段 `stale value 仍在=true`）正是前两处要改的动机；② 段 `任务2 未 set 却读到=user-A` 是第三处。边界：这不是"重写 JDK"的提案题，考的是**能否把缺点归因到设计决策**；不可变绑定解决不了"中途要改写的上下文"（如 MDC 追加字段），要说明取舍；JDK 25 的 ScopedValue 已经把 ① 落地，②③ 仍是工程侧课题。反直觉点：**三条改进没有一条是"把弱引用换成强引用"或"加个后台清理线程"**——前者让 ThreadLocal 对象永不回收、后者给百万线程引入全局扫描成本；真正的杠杆是把生命周期从"线程"挪到"作用域/任务"，这也正好是 Loom 三条 JEP 的共同方向。
- 评分：❌ 只答"加清理线程" 3 / ⭕ 能提两三处、说清根因 6 / ✅ 三处对着根因 + 保留项 + 实测动机 + ScopedValue 落地 + 改写上下文边界 + "杠杆是生命周期" 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把 ThreadLocal 的版本演进串成一条线，标出 JEP 与形态。【P7】**
- 高分回答：**因为 `ThreadLocalMap` 的内核从 JDK 1.2 到 21 几乎没有结构性重写、后续改动全落在承载线程与替代方案上，所以**版本线要按"机制 → 语法糖 → 载体适配 → 作用域替代"串：主线是「**JDK 1.2 立机制 → JDK 8 补语法糖 → JDK 21 虚拟线程适配 → JDK 25 给出作用域替代**」：**JDK 1.2** 引入 `ThreadLocal` 与 `InheritableThreadLocal`（JEP 506 Motivation 原文口径；同期还有 TCCL，《类加载与双亲委派》第 16 题），`Thread.threadLocals`/`inheritableThreadLocals` 双 Map 结构成形；**JDK 5（JSR-166）** JUC 与 `Thread.State` 等并发体系落地，ThreadLocal 本身无结构性重写；**JDK 8** `ThreadLocal.withInitial(Supplier)` / `SuppliedThreadLocal`、lambda 化工具方法，同期 `@Contended`（JEP 142）与 `LongAdder`（《CAS 与原子类》第 10 题）；**JDK 9** 模块化（**JDK 9–15 默认仅给 illegal reflective access 警告、仍可运行；JDK 16（JEP 396）强封装后反射进 `java.lang` 才真正必须 `--add-opens`**，示例的运行前提），`ThreadLocalMap` 内核未变；**JDK 19 / 20（JEP 425 / 436）** 虚拟线程预览，提供 `Thread.Builder.allowSetThreadLocals(boolean)` 可创建不支持 thread locals 的虚拟线程；**JDK 21（JEP 444）** 虚拟线程正式，**删除该开关**并规定虚拟线程总是支持 ThreadLocal/ITL，新增 `jdk.traceVirtualThreadLocals` 诊断属性，JDK 内部移除大量 `java.base` 的 ThreadLocal 用法；**JDK 20–24（JEP 429→446→464→481→487）** ScopedValue 孵化/多轮预览；**JDK 25（JEP 506）** ScopedValue 正式（`orElse` 不再接受 null），Non-Goals 明确不废弃 ThreadLocal。边界：JEP 155 是 JDK 8 并发增强 umbrella，与 ThreadLocal 的 `withInitial` 不是一对一归属，别硬挂；`ThreadLocalMap` 的 `HASH_INCREMENT`/开放定址/弱引用 key 从 1.2 到 21 **没有结构性重写**（与 AQS 在 JDK 14 的 JDK-8229442 重写形成对照，《AQS》第 18 题）；截至 JDK 25 结构化并发（JEP 505）仍是预览。反直觉点：**演进的主角不是 ThreadLocal 本身，而是"承载它的线程"变了**——平台线程稀缺且池化（串号 + 泄漏），虚拟线程海量且不池化（每线程一份 Map 的内存放大），于是 JDK 的应对是"保证兼容 + 加诊断 + 给一个作用域化的替代"，而不是改 `ThreadLocalMap` 的一行代码。
- 评分：❌ 只答 JDK 1.2 引入 3 / ⭕ 知 1.2/8/21、分清形态 6 / ✅ 完整演进线 + JEP 编号 + allowSetThreadLocals 撤回 + trace 属性 + 内核未重写 + 对照 AQS + "主角是线程" 10

**19. 把 ThreadLocal 与垃圾判定、JMM、死锁、synchronized、线程池、CAS、虚拟线程、类加载串成体系。【P7】**
- 高分回答：主线是「**一份挂在线程上的状态，牵动引用、可见性、复用、载体与上下文五条线**」：① **《垃圾判定与引用类型》** —— `Entry extends WeakReference` 是四级可达性中的弱引用，value 强引用构成泄漏链，`ThreadLocalMap`/`WeakHashMap` 同属**惰性清理**（第 7、11 题）；但 ThreadLocalMap **不用 ReferenceQueue**，与 WeakHashMap 不同。② **《JMM》** —— 线程封闭不靠 hb，`InheritableThreadLocal` 的构造期复制由 `Thread.start()` 的 happens-before 兜住；浅拷贝出真共享就必须回到 volatile/锁（第 11 题）。③ **《死锁》** —— 线程饥饿死锁里"工作线程是限量资源"（第 9、13 题）与 ThreadLocal 的"线程是复用资源"是同一事实的两面；把大对象挂在线程上会放大池容量不足的后果。④ **《synchronized》** —— monitor 的 `_owner`/`_EntryList`/`_cxq` 三队列是"共享一份、排队访问"，ThreadLocal 是"各持一份、不排队"（第 1 题）；偏向锁禁用/移除的版本线与 TL 无关。⑤ **《线程池》** —— `ThreadPoolExecutor` 复用 `Worker`（`Worker extends AQS`）使串号与泄漏成为可能；`Worker` 延迟创建也决定 ITL 复制的父值（第 10、14 题）。⑥ **《CAS 与原子类》** —— `nextHashCode` 是 `AtomicInteger.getAndAdd(HASH_INCREMENT)`，与 `compareAndSet`/VarHandle 同源；`@Contended` 用于 `Striped64.Cell`/`CHM.CounterCell` 等共享热点字段，而 `HoldCounter` 走 ThreadLocal、**不涉及伪共享**（《ReentrantReadWriteLock 与 StampedLock》第 19 题）——正好是"ThreadLocal 作为伪共享解法"的教科书用例。⑦ **《虚拟线程与结构化并发》** —— JEP 444/506 的成本账与作用域替代（第 12 题）。⑧ **《类加载与双亲委派》** —— commonPool 工作线程的 TCCL 由 system class loader 提供（《CompletableFuture 异步编程》第 19 题），异步回调里做 SPI 加载时上下文与 ThreadLocal 一样会"跨线程丢失"，需显式传递。统一取舍：**ThreadLocal 管"一份状态跟着线程走"，其余指南管"引用怎么回收、可见性怎么建立、线程怎么复用、载体怎么变、上下文从哪来"**。反直觉点：**`HoldCounter` 与 `ThreadLocal` 是同一个设计被用在两个极端**——一个用 ThreadLocal 把热点计数**拆散到各线程**以避开伪共享，一个因为把状态挂在可复用线程上而**制造泄漏**；判 P7+ 的不是背出这两个结论，而是能指出"拆散 vs 复用"取决于线程是不是被池化、值是不是长期存活。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清引用链 6 / ✅ 八点联动 + 统一取舍 + ReferenceQueue/start()/延迟创建硬联动 + HoldCounter 对照 + "拆散 vs 复用" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**类名 + 版本 + 实现坐标 + 语义**"四元组做统一判据，四类最典型：① **结构错配** —— "ThreadLocal 内部是 `Map<Thread, T>`"（实为 `Thread.threadLocals` → `ThreadLocalMap.table`，挂线程不挂 TL）、"ThreadLocalMap 用链表解决冲突"（实为开放定址线性探测、`Entry` 无 `next`）、"weak key 所以不会泄漏"（弱引用恰是 stale entry 来源）；判据是回 `java.lang.Thread` / `ThreadLocal.ThreadLocalMap` 源码与实测 ⑤ 段。② **版本错配** —— "`withInitial` 是 JDK 1.2 就有"（实为 JDK 8）、"虚拟线程可以禁用 ThreadLocal"（JEP 425/436 预览的 `allowSetThreadLocals` 被 JEP 444 删除）、"ScopedValue 在 JDK 21 转正"（JEP 446 首预览、JEP 506 在 25 正式）；判据是核 `@since` 与 JEP 的 History/Status。③ **机制错配** —— "JDK 有后台线程定时清理 stale entry"（只有 `get`/`set`/`remove`/`rehash` 顺带的 best-effort）、"key 被回收后补一次 remove 就行"（`remove` 靠 `e.get()==key`，实测清不掉）、"ITL 在线程池里能传新值"（构造期复制一次）；判据是回到 `expungeStaleEntry`/`cleanSomeSlots`/`createInheritedMap` 坐标。④ **同版误并** —— 把 `@Contended`、JEP 155 的 `CompletableFuture`/`StampedLock`、JDK 14 的 AQS 重写都算进"ThreadLocal 的演进"（同版/同期但分属不同组件）；判据是"这条改动是否落在 `ThreadLocal`/`Thread.threadLocals` 的字段或方法上"。设计口径：**状态台账（版本/坐标）+ `static final` 声明 + `try/finally` 任务边界 remove + 不放大对象 + 跨异步显式快照 + 可观测**，六条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 25）；`ThreadLocalMap` 内核 1.2→21 未重写，不要把"承载线程变了"说成"TL 重写了"。反直觉点：**这四类错误没有一类是"API 用错"，全是"结构、版本、清理责任、组件归属记混"**——面试官追问 ThreadLocal 时真正照妖的从来不是能不能写 `set/get`，而是能不能把 `Entry` 的强弱引用、`HASH_INCREMENT` 与四条清理路径钉死；能给出"核 @since/JEP History + 回源码坐标 + 看改动落在哪个类"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + @since/JEP History + 源码坐标 + 设计六口径 + 数据截止 + "错在结构非 API" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 上下文动机与空间换时间 | P5 |  |  |
| 概念 | 2 | 四个核心 API 语义 | P5 |  |  |
| 概念 | 3 | Thread/TL/Map/Entry 四者关系 | P5 |  |  |
| 机制 | 4 | 散列与开放定址法 | P7 |  |  |
| 机制 | 5 | set 与 replaceStaleEntry 逐行 | P7 |  |  |
| 机制 | 6 | 读路径与 getEntryAfterMiss | P7 |  |  |
| 机制 | 7 | 弱引用 key 与泄漏链 | P6 |  |  |
| 底层 | 8 | 一个核心原语 + 三种触发/扩展路径 | P7 |  |  |
| 底层 | 9 | remove 逐行与失效前提 | P7 |  |  |
| 底层 | 10 | InheritableThreadLocal | P7 |  |  |
| 底层 | 11 | JMM/GC Roots/引用类型 | P7 |  |  |
| 底层 | 12 | 虚拟线程成本与 ScopedValue | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 串号与泄漏排查 | P7 |  |  |
| 实战 | 15 | 上下文传递选型 | P6 |  |  |
| 实战 | 16 | 框架实践与编码规约 | P6 |  |  |
| 实战 | 17 | 重新设计上下文机制 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 4、5、7、9、13、19 题——最能区分"会用 API"和"懂弱引用、开放定址、惰性清理与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| ThreadLocal 内部是 Map<Thread, T> | ❌ 值挂在 Thread.threadLocals 的 ThreadLocalMap 上，TL 只是弱引用 key |
| 每个线程有一个 ThreadLocal 对象 | ❌ static final 的 TL 通常全局一个；每线程一份的是 value |
| ThreadLocalMap 实现 Map 接口 | ❌ 是 ThreadLocal 的静态内部类，不实现 java.util.Map |
| ThreadLocal 用锁保证线程安全 | ❌ 值不共享，属线程封闭，无锁无竞争；与 synchronized 是空间换时间 vs 时间换空间 |
| withInitial 是 JDK 1.2 就有 | ❌ JDK 8 新增；ThreadLocal/InheritableThreadLocal 才是 JDK 1.2 |
| get() 是纯读 | ❌ 未命中会 setInitialValue() 建 Map/写 Entry；withInitial 的 supplier 每线程可能各跑一次 |
| remove 后 get 永远为 null | ❌ 会重新走到 initialValue()；有 withInitial 时再给默认值 |
| Entry 的 key 是强引用 | ❌ extends WeakReference<ThreadLocal<?>>；value 是 Object 强引用 |
| 弱引用 key 所以不会泄漏 | ❌ 弱引用制造 key=null 的 stale entry；泄漏的是 value 强引用 + 线程长期存活 |
| ThreadLocal 泄漏漏的是 ThreadLocal 对象 | ❌ TL 对象被正常回收；漏的是 Entry.value 指向的业务对象 |
| 冲突用链表解决 | ❌ 开放定址法线性探测，table 长 2 的幂，nextIndex/prevIndex 环形回绕，Entry 无 next 字段 |
| HASH_INCREMENT 是随便的魔数 | ❌ 0x61c88647 = 1640531527 = 2^32×(3−√5)/2，是 0x9E3779B9 的 2³² 补数，与黄金比例相关的乘法散列；相邻实例 hash 差恒为此值 |
| HASH_INCREMENT = 2^32×(√5−1)/2 | ❌ 那是 Knuth 常数 0x9E3779B9≈2654435769；TL 用的是它的补数 |
| 每次 JVM 启动 nextHashCode 起点不同 | ❌ 源码注释 "Starts at zero"，起点固定 0；变的是创建实例前已消耗的序号 |
| ScopedValue 是词法作用域 | ❌ JEP 506 明确区分 lexical/dynamic scope，其绑定是由 where(...).run(...) 代码结构界定的动态作用域 |
| JDK 9 起反射进 java.lang 必须 --add-opens | ❌ JDK 9–15 仅警告仍可运行；JDK 16（JEP 396）强封装后才必需 |
| 初始容量 16、阈值 3/4 | ❌ INITIAL_CAPACITY=16，threshold = len * 2/3 |
| 删除 Entry 只要置空槽位 | ❌ 会截断探测链；expungeStaleEntry 必须清 value + 后继 rehash 搬迁 |
| JDK 有后台线程定时清理 | ❌ 只靠 get/set/remove/rehash 顺带清理，best-effort；cleanSomeSlots 是 O(logN) 启发式 |
| cleanSomeSlots 保证扫全表 | ❌ 无脏 Entry 时 O(logN) 结束；实测另一次 set 后 stale value 仍在 |
| key 被回收后补一次 remove 就行 | ❌ remove 靠 e.get()==key 定位，key 没了找不到；必须在 key 还活着时 try/finally remove |
| remove 与 get 走同一查找路径 | ❌ remove 不走 getEntryAfterMiss；get 的 getEntryAfterMiss 才会 expungeStaleEntry |
| InheritableThreadLocal 运行时动态继承 | ❌ new Thread() 构造期 createInheritedMap + childValue 复制一次；池化不重传 |
| childValue 默认深拷贝 | ❌ 默认返回父值（浅），父子共享可变对象时仍是真共享 |
| ThreadLocalMap 用 ReferenceQueue | ❌ 靠 e.get()==null 判 stale，不用 ReferenceQueue（WeakHashMap 才用） |
| ThreadLocal 靠 volatile/hb 保证可见 | ❌ 线程封闭不需要内存屏障；ITL 构造期复制由 Thread.start() 的 hb 兜住 |
| 虚拟线程可以禁用 ThreadLocal | ❌ JEP 425/436 预览的 allowSetThreadLocals 被 JEP 444 删除，21 起总是支持 |
| ScopedValue 是 ThreadLocal 的替代品 | ❌ JEP 506 正式于 JDK 25，Non-Goals 明确不废弃不要求迁移；不可变 + 作用域绑定 |
| JEP 155 是 ThreadLocal 专属 JEP | ❌ 155 是 JDK 8 并发增强 umbrella；withInitial 见 JDK 8 API |
| JDK 14 重写 AQS 时也改了 ThreadLocalMap | ❌ JDK-8229442 落在 AQS Node/status；TL 内核 1.2→21 无结构性重写 |
| @Contended 与 ThreadLocal 无关 | ❌ RRWL 的 HoldCounter 用 ThreadLocal 拆散热点以避伪共享，与 Cell/CounterCell 是两种解法 |

---

> 考察逻辑：这是"一份挂在线程上的状态"的题，**第一原理**是值不存在 ThreadLocal 里，而是挂在 Thread 自己的 ThreadLocalMap 上——因为 Map 随线程走、ThreadLocal 只是查表的弱引用 key，所以天然线程隔离、无需加锁；但也正因为 Map 的生命周期等于线程，而线程池里的线程被复用，于是"不 remove 会串号"和"key 被回收后 value 仍被强引用"两个坑同源：清理责任从 JVM 转到了使用者。
> 上下文动机与空间换时间 → 四 API 与懒创建 → Thread/TL/Map/Entry 四者关系 → HASH_INCREMENT 与开放定址 → set/replaceStaleEntry 逐行 → getEntryAfterMiss 读路径 → 弱引用 key 与泄漏链 → 一个核心原语 + 三种触发/扩展路径 → remove 失效前提 → InheritableThreadLocal → JMM/GC Roots → 虚拟线程与 ScopedValue → 综合代码六问 → 串号与泄漏排查 → 上下文传递选型 → 框架规约 → 重新设计 → 版本演进 → 八指南体系联动 → 四类张冠李戴判据。
> 最能照妖的是值挂在 Thread 而非 ThreadLocal 上、key 弱 value 强、冲突用线性探测无链表、清理是 best-effort 而非后台线程、key 没了 remove 也救不回来、ITL 只在构造期复制一次、虚拟线程不池化但放大每线程 Map 成本——讲通就是 P6+；再能讲清 set/get/remove 三条路径的差别与 expungeStaleEntry 的搬迁、JEP 444 撤回 allowSetThreadLocals 与 JEP 506 版本线、"HoldCounter 用 ThreadLocal 拆散热点"与"ThreadLocal 因复用制造泄漏"是同一设计的两面，就是 P7+ 架构视角。