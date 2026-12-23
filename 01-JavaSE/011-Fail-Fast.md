# Fail-Fast 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 判定依据 → 并发下为何必然失效 → 如何平衡强一致 → 工程取舍**
> 类型：**概念/机制型**（以迭代器检测机制、`modCount` 契约、检查点时机、弱一致/快照语义、版本演进与工程归因为主；不涉及 JDK 源码逐行流程，不考字段名/方法实现行号）
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。
> 边界声明：清单条名 "fail-fast、`ArrayList` / `LinkedList` 与集合选型" 已拆为两份——**本指南负责 fail-fast 机制**，**《ArrayList / LinkedList 与集合选型面试评分指南》负责结构差异、复杂度与选型**；两处在 `modCount`/CME 的检查点、`CopyOnWriteArrayList` 快照、`subList` 视图上互相引用，不重复展开。
> 核心原则：**Fail-Fast 不是一道概念题，它坑在"很多人以为它是并发安全机制"**。不看你能否背出 `modCount`，看你能否说清"它是 fail-fast 而非 fail-safe、modCount 非 volatile 因此并发下不保证、并发容器为何改用弱一致、强一致为何代价高到被移除"。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道"遍历时改集合会 `ConcurrentModificationException`"，背得出 `modCount`/`expectedModCount` |
| **P6（中级）** | 讲透 `modCount` 机制与触发边界（含 `Iterator.remove` 重同步、enhanced-for 的隐藏迭代器、remove 后 break、set 不递增），能解释非 volatile 与并发不保证 |
| **P7+（高级/架构）** | 打通 fail-fast 是尽力而为的调试特性、并发容器为何选弱一致而非 fail-fast、CopyOnWrite 语义层级、GC fast-fail 概念区分、JFR 采样式检测的设计权衡、版本演进与体系联动 |

### 打分汇总规则
- 第一层 2 题平均 < 6 分 → 停在"遍历不能改"这句口诀上
- 第二层 3 题平均 < 7 分 → `modCount` 背得出，触发边界与并发语义讲不透
- 第三层 3 题偏低 → 不懂"为何是尽力而为"，上限 P6
- 第四层实战题（第 11 题循环 remove）是最高频实战，第 9 题并发容器取舍区分 P6/P7
- 第五层 → 版本史与架构权衡，直接区分是否有 JVM/并发底层视角

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | 只知道报异常，机制理解薄弱 |
| 56~90 | `modCount` 背得出，边界与并发不清，初级 |
| 91~126 | 机制扎实，能讲清尽力而为与边界，P6 水平 |
| 127+ | 打通弱一致/选型权衡/版本史，P7+ 潜力 |

> 面试提醒：这题的**差距全在"为什么"**。候选人说"用 modCount 实现的"只是起点，拉分的是"modCount 为什么不加 volatile""为什么并发容器宁愿弱一致也不抛异常""GC 的 fast-fail 和集合的 fail-fast 有什么关系"。

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. 什么是 Fail-Fast？它和 Fail-Safe 的本质区别是什么？【P5】**
- 高分回答：因为**"发现结构变化后怎么处理"**才是两者的分界，所以本质区别不是"安不安全"，而是**处理策略**：**Fail-Fast** 是集合迭代器里的一种**错误检测机制**——迭代中若结构被修改，在下一个检查点立即抛 `ConcurrentModificationException`，宁可快速失败也不返回不确定结果，典型是 `ArrayList`、`HashMap`、`HashSet` 等 `java.util` 非同步集合；**Fail-Safe**（更准确叫**弱一致/快照迭代**）不在原集合上直接比对版本，而是基于**快照或弱一致视图**，因此不抛异常，典型是 `CopyOnWriteArrayList`（不可变数组快照）、`ConcurrentHashMap`（弱一致）。实测（JDK 11，`FailFastDemo`）：`① 删第一个抛 ConcurrentModificationException`，`⑦ COW 迭代中 add 未抛异常，本轮看到=ab 迭代后 size=4`、`⑧ CHM 迭代中 put 未抛异常，本轮键=abc 迭代后 size=3`（⑧ 本轮键随调度浮动，只看"不抛"这一性质）。边界："Fail-Safe" 不是官方规范术语，Javadoc 用的是 **weakly consistent**；它**不等于线程安全**——不抛异常只说明迭代器容忍并发修改，不保证看到某一刻的全量数据；`Collections.synchronizedList` 的迭代器仍会抛 CME 且需手动同步（与 #4 集合选型第 10 题联动）。反直觉点：**"fail-safe" 这个名字暗示了"安全"，实际是"放弃检测"**——它把"可能读到脏数据"的成本从"抛异常"转成了"调用方自己接受弱一致"；把它当成"更强的线程安全"就会在写多场景误用 `CopyOnWriteArrayList`。
- 评分：❌ 把 fail-safe 等同线程安全、以为它是并发保证 3 / ⭕ 知抛异常 vs 不抛、说不出实现差异 6 / ✅ 处理策略定性 + 快照/弱一致两路线 + 实测 + weakly consistent 术语 + 非线程安全边界 10

**2. Fail-Fast 是 JVM 层面的机制吗？它由谁触发？【P5】**
- 高分回答：因为它是**集合类自己在迭代器里写出的检查代码**，所以既不是 JVM 机制、不是语言特性、也不是 `volatile`/内存屏障的产物：以 `ArrayList.Itr` 为例，迭代器持有一份 `expectedModCount`，每次 `next()`（及 `remove()` 等）调 `checkForComodification()` 比对集合的 `modCount`，不一致就抛异常。结论是**库级别（java.util）、尽力而为的检测**，不是运行时强制保证。实测（JDK 11）：`③ 迭代中 set 未抛异常，结果=[a, B, c]` 说明"改了内容"不触发检测——检测的是**结构版本号**，不是任何写操作；`⑤ 未 next 就 remove 抛 IllegalStateException` 更说明另有一套迭代器状态机约束，与 JVM 无关。边界：异常类 `ConcurrentModificationException` 虽在 `java.util`，但由库代码显式 `throw`；JVM 只在验证/解析/初始化阶段抛 `LinkageError` 一类（与 #31 类加载与双亲委派第 14 题的归因链分工）。反直觉点：**异常类名里带 "Concurrent"，却是单线程里最容易触发的异常**（第 4 题）——名字描述的是"结构被并发地改了"（相对于迭代这个动作），不是"必须有另一个线程"；把它当成 JVM 的并发检测，就会误以为多线程加锁能解决，而根因其实是库里那几行比对代码。
- 评分：❌ 以为是 JVM/语言机制或 volatile 触发 2 / ⭕ 知道是集合自己实现、说不清触发点 5 / ✅ 库级显式检查 + 检查点 + 实测两条 + 异常名误导 + JVM 归因分工 10

### 第二层：核心机制【区分中级水平】

**3. `modCount` 是怎么运作的？`expectedModCount` 又是什么？【P6】**
- 高分回答：因为要**用一个低成本版本号识别"结构被改过"**，所以 `AbstractList` 里放 `modCount`，记录**结构修改次数**（`add`/`remove`/`clear`/扩容等改变元素个数或结构的操作递增；`set` 只换内容、不递增），迭代器构造时用当时的 `modCount` 初始化自己的 `expectedModCount`，之后每次 `next()`/`remove()` 调 `checkForComodification()` 比对两者，不等即抛 CME。关键是**迭代器只认创建时那个版本号**，集合被外界改过就对不上；而 `Iterator.remove()` 在删除后会**主动同步 `expectedModCount = modCount`**，所以是唯一合法的迭代中删除。实测（JDK 11）：`④ Iterator.remove + break 未抛异常，结果=[a, c]`、`③ 迭代中 set 未抛异常`（set 不递增）、`⑥ removeIf 结果=[a, c]`（removeIf 内部即封装了这套安全删除）。边界：`modCount` 是**普通 int 非 volatile、非原子**（第 5 题）；`HashMap` 等也有同名字段但不在 `AbstractList`；`subList` 视图自己维护一份 `expectedModCount`，父列表结构性修改后单线程也会抛 CME（与 #4 集合选型第 8 题联动）。反直觉点：**`modCount` 记的是"次数"不是"时间戳"，且没有溢出保护**——理论上极多次结构修改后回绕可能让版本号碰巧相等，虽然实际不可达，但这正说明它是个"够用的调试计数器"而非正确性机制；理解这一点，第 5 题"为什么不加 volatile"就水到渠成。
- 评分：❌ 只背"modCount 计数"、说不清比对逻辑 3 / ⭕ 知两者比对、赋值/递增时机模糊 6 / ✅ 结构修改才递增 + 构造时快照 + 每次 next 比对 + remove 重同步 + 实测 + 非原子边界 10

**4. 为什么单线程下也会抛 `ConcurrentModificationException`？【P6】**
- 高分回答：因为**它检测的是"结构被修改"，与有没有第二个线程无关**，所以单线程同样会触发：enhanced-for 编译后展开为隐藏的 `Iterator`，循环体里写 `list.remove(obj)` 调的是**集合自身的 remove**（只 `modCount++`，不同步 `expectedModCount`），下一轮 `next()` 的检查点比对失败即抛。实测（JDK 11，`FailFastDemo`）：`① 删第一个抛 ConcurrentModificationException`。**但检查点是关键**——同样单线程，`② 删倒数第二个未抛异常（best-effort 反例，结果=[a, c]）`：删掉倒数第二个后 `cursor` 恰等于新的 `size`，`hasNext()` 只判 `cursor != size` 且**不检查 modCount**，循环直接结束，失步的版本号从未被比对到。所以"单线程一定会抛/一定不抛"都不对，**取决于删的位置有没有留下检查点**。正确写法是 `Iterator.remove()`（第 3、6 题）或 `removeIf`。边界：这与 #4 集合选型第 9 题是同一处机制，那份从"选型"角度讲，本份从"检测可靠性"角度讲；`ExceptionInInitializerError`/`NoClassDefFoundError` 等 JVM 错误与本异常完全不同族（#31 第 14 题）。反直觉点：**"没抛异常"在这道题里比"抛了异常"更危险**——抛了起码把 bug 暴露在当场，没抛时列表已被悄悄改过、后续逻辑基于脏状态继续跑；这也是为什么 Javadoc 明确写 fail-fast 行为**不能用于保证正确性**，只用于检测 bug。
- 评分：❌ 以为单线程不会抛 2 / ⭕ 知单线程会抛、说不清隐藏迭代器 5 / ✅ enhanced-for 展开 + 计数器失步 + 两段实测对照 + 检查点定性 + 没抛更危险 10

**5. 为什么 `modCount` 不声明成 volatile？这对 fail-fast 意味着什么？【P6】**
- 高分回答：因为**代价与收益不匹配**，且加了也修不好，所以有两个层次的原因：① **性能**——`modCount` 在每次结构性修改都要递增，volatile 写的可见性开销会加在每一次 `add`/`remove` 上，而 fail-fast 定位是**调试辅助**，不值得让所有常态写操作买单；② **正确性**——即便 volatile 保证可见，"检查-再行动"（比对版本号 → 使用元素）本身是复合操作，volatile 只管可见不管原子，并发下依然可能漏检或误判。结论：**fail-fast 是尽力而为（best-effort）、非确定性机制，绝不可作为并发正确性的依赖**，官方明确 CME 只应用于检测 bug。连带推论：既然并发下不可靠，并发容器干脆放弃抛异常、改用弱一致（第 9 题）。边界：这与 #30 JMM 指南的"volatile 只保可见+有序、不保复合操作原子"（volatile `i++` 实测 8 线程 × 10000 得 79263/68024/73878）是同一条原理在集合域的复现；`modCount` 连 volatile 都不是，比 `volatileCounter` 更弱。反直觉点：**"加 volatile 就能修好 fail-fast"是最常见的错误答案**——它把"可见性"错当成"一致性"；真正的并发正确性要靠锁/CAS 建立 happens-before（如 AQS 的 `volatile int state` + CAS，#22 AQS），而不是给一个调试计数器升级内存语义。
- 评分：❌ 以为 volatile 能解决并发漏检 2 / ⭕ 知非 volatile、说不出性能与复合操作双重原因 5 / ✅ 双重原因 + best-effort 结论 + 并发容器推论 + JMM 联动 + 可见性≠一致性 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**6. 哪些操作会触发 `ConcurrentModificationException`？`set` 会吗？`remove` 特殊在哪？【P7】**
- 高分回答：因为**只有改变结构的操作才递增 `modCount`**，所以触发边界是：`add`/`remove`/`clear`/扩容/排序等递增；**`set(index, element)` 只替换内容、不递增，不触发**（实测 `③ 迭代中 set 未抛异常，结果=[a, B, c]`）。两个特殊点：① **`Iterator.remove()` 不触发**——删除后执行 `expectedModCount = modCount` 重同步（实测 `④ Iterator.remove + break 未抛异常，结果=[a, c]`）；② **`Iterator.remove()` 之前必须先 `next()`**，否则抛 `IllegalStateException`（实测 `⑤ 未 next 就 remove 抛 IllegalStateException`），这是**迭代器状态机约束**，不是 fail-fast。另有一条容易漏：`ListIterator` 的 `add`/`set` 由迭代器自己实现、会同步计数器，也不触发；`removeIf`（JDK 8）内部封装安全迭代删除（实测 `⑥ removeIf 结果=[a, c]`）。边界：`subList` 的 `set` 同样不是结构性修改、不触发，但 `subList` 自身 `add` 会改父并触发父/视图的 CME（#4 集合选型第 8 题）；`HashMap` 的 `put` 覆盖已有 key 不改变结构、不递增（与 #15 HashMap 第 3 题联动）。反直觉点：**"remove 会抛异常"和"remove 不会抛异常"各自只说对了一半**——集合自身的 remove 与迭代器的 remove 是两条完全不同的路径，差别就在那句"重同步"；面试里能当场指出"你说的 remove 是哪一个"，基本可以判定读过实现而非背结论。
- 评分：❌ 以为 set 也触发、或以为 iterator.remove 也触发 3 / ⭕ 知结构修改才触发、边界细节模糊 6 / ✅ set 不触发 + 两种 remove 分路径 + 三条实测 + next 前置约束 + ListIterator/HashMap 边界 10

**7. enhanced-for 循环里 remove 为什么会抛异常？编译后是什么样？【P6】**
- 高分回答：因为 **enhanced-for 是语法糖**，编译后展开成 `Iterator` 的 `hasNext()`/`next()` 循环（对数组才展开成下标循环），所以循环体里 `list.remove(obj)` 调的是 `ArrayList` 自身的 remove，只 `modCount++` 而迭代器的 `expectedModCount` 没变；下一轮 `next()` 的 `checkForComodification()` 比对失败即抛。改成 `iterator.remove()` 则会重同步计数器，不抛。实测（JDK 11）：`① 删第一个抛 ConcurrentModificationException` vs `④ Iterator.remove + break 未抛异常，结果=[a, c]`。**但"必然抛"仍是错的**：`② 删倒数第二个未抛异常（best-effort 反例，结果=[a, c]）`——`hasNext()` 不检查 `modCount`，`cursor` 恰等于新 `size` 时循环结束、无检查点。边界：对**数组**的 enhanced-for 编译成下标循环，不存在 CME 问题；`Iterable` 的 for-each 才是迭代器展开；`removeIf` 与显式 `Iterator` 是两种正道。反直觉点：**"编译后是 Iterator"这句只解释了抛的一半，另一半是"检查点在 next 而不是 hasNext"**——只答前一半的人解释不了第 4、8 题的"删倒数第二个不抛"和"remove 后 break 不抛"，两处合起来才是完整的检查点模型。
- 评分：❌ 以为 enhanced-for 用下标遍历 2 / ⭕ 知是 Iterator、说不清计数器不同步 6 / ✅ 语法糖展开 + 失步链 + 抛/不抛两段实测 + hasNext 不检查 + 数组分支边界 10

**8. 用 `Iterator.remove()` 删除元素后，若立即 break 跳出循环，还会抛异常吗？【P6】**
- 高分回答：因为 **CME 只可能在下一次检查点（`next()` 或其他触发 `checkForComodification()` 的方法）抛出**，所以 `iterator.remove()` 后直接 `break`，循环终止、不再有任何 `next()`，自然**不会抛**；何况 `Iterator.remove()` 本身已重同步 `expectedModCount = modCount`，就算继续迭代也是安全的。实测（JDK 11）：`④ Iterator.remove + break 未抛异常，结果=[a, c]`。这个细节是"找到即删除"这类代码的理论依据，但**别把它当成"靠 break 躲异常"的技巧**——正道仍是 `iterator.remove()`/`removeIf`，靠"跳过检查点"来掩盖集合自身的 `list.remove()` 只会留下脏状态（第 4 题）。边界：若 `break` 前还调了 `next()` 或 `forEachRemaining`，检查点仍在；`Iterator.remove()` 的 `next()` 前置约束（第 6 题实测的 ISE）与 fail-fast 无关。反直觉点：**"没抛"有两个完全不同的成因**——一个是"检查点合法且计数器已同步"（本该如此），一个是"检查点恰好被跳过"（第 4 题的漏检）；把两者都归为"没事了"，正是 best-effort 机制最迷惑人的地方。
- 评分：❌ 以为必然抛异常 2 / ⭕ 知道不抛、说不出"检查点在 next" 5 / ✅ 检查点时机 + remove 重同步 + 实测 + 两类"没抛"的区分 + 不靠 break 躲异常 10

### 第四层：实战应用【照妖镜区】

**9. `ConcurrentHashMap` / `CopyOnWriteArrayList` 为什么宁愿"弱一致"也不抛 CME？【P7】**
- 高分回答：因为 **fail-fast 在并发下本就不可靠**（`modCount` 非 volatile、复合操作有竞态，第 5 题），所以并发容器在迭代语义上做了相反选择：**不抛异常、也不保证看到某一刻的全量快照，而是弱一致（weakly consistent）**——允许迭代与修改并发，保证"遍历能完成、不抛异常、每个元素至多遍历一次、能反映迭代期间的部分修改"。两条实现路线：`CopyOnWriteArrayList` 基于**不可变数组快照**，写时复制整个数组并切换 volatile 引用，迭代器持有创建时的数组、完全看不到后续修改（实测 `⑦ COW 迭代中 add 未抛异常，本轮看到=ab 迭代后 size=4`）；`ConcurrentHashMap` 是**弱一致**，迭代器遍历期间可能看到部分更新（实测 `⑧ CHM 迭代中 put 未抛异常，本轮键=abc 迭代后 size=3`，本轮键随调度浮动，可能 `ab` 也可能 `abc`），靠 `ForwardingNode` 等机制在扩容中继续遍历（与 #16 CHM 第 11 题的 `transferIndex` 分段扩容联动）。边界：弱一致**不等于**"绝对一致的快照"，也不提供跨方法复合操作的原子性（`containsKey` 后 `put`、COW 的 `contains` 后 `add` 仍是竞态，#4 集合选型第 10 题）；`Collections.synchronizedList` 的迭代器仍 fail-fast 且需手动同步，不属于这一族。反直觉点：**"不抛异常"是更弱的一致性保证，不是更强的**——它靠放弃实时性换来遍历能完成；把 COW 当成"更好的 synchronizedList"用在写多场景，会同时吃下写时 O(n) 拷贝与快照脏读的双重代价。
- 评分：❌ 以为并发容器也抛 CME、以为 fail-safe 是绝对一致快照 3 / ⭕ 知道不抛、说不出弱一致与快照区别 6 / ✅ 不可靠→放弃检测 + 两种实现语义 + 两段实测 + 复合竞态边界 + 不抛=更弱 10

**10. 遍历中安全删除元素有哪几种正确写法？各适用什么场景？【P6】**
- 高分回答：因为**"不能在迭代中触发检查点失步"**是唯一约束，所以常见四种正道：① **`Iterator.remove()`**——单线程遍历删除的标准写法，重同步计数器（实测 `④ ...结果=[a, c]`）；② **`removeIf(Predicate)`**（JDK 8）——内部封装安全迭代删除，最简洁（实测 `⑥ removeIf 结果=[a, c]`）；③ **倒序 `for` + 按下标 remove**——`ArrayList` 可用，倒序避免删除后下标错位，但 `LinkedList` 按索引删除 O(n)、整体 O(n²) 慎用（与 #4 集合选型第 1 题的 `RandomAccess` 联动）；④ **收集后批量 `removeAll`**——先记待删元素、遍历结束后一次性删，适合删除逻辑复杂不便在迭代中操作的场景。多线程场景则换 `ConcurrentHashMap`/`CopyOnWriteArrayList`，靠弱一致/快照避开问题（第 9 题），而不是给普通 ArrayList 外面套把锁。边界：`removeIf` 在 `CopyOnWriteArrayList` 上也有专门实现（写时加锁整段拷贝），语义与普通 List 不同；"倒序下标"在 `subList` 视图上会因父列表 modCount 变化触发 CME（#4 集合选型第 8 题）。反直觉点：**四种写法里有三种都在"绕开迭代器"，只有第一种在"用对迭代器"**——这恰好说明 fail-fast 是给调试用的、不是给业务逻辑当工具用的；工程上默认选 `removeIf`，把"手写迭代器"留给需要复杂判断的窄场景。
- 评分：❌ 只会一种、或给出错误写法 3 / ⭕ 知道两三种、场景取舍不清 6 / ✅ 四种 + 两段实测 + 复杂度/集合权衡 + 并发换容器 + COW/subList 边界 10

**11. 想"边遍历边删除"，线上代码怎么写才不出事？【灵魂题】【P7】**

> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；可重复运行，输出稳定；⑧ 段本轮看到的键随调度浮动，只看"不抛异常"这一性质；本指南第 1、2、3、4、6、7、8、9、10 题的实测证据均出自此例）

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.ConcurrentModificationException;
import java.util.Iterator;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

/** fail-fast 机制演示：enhanced-for 隐藏迭代器、检查点时机（删倒数第二个不抛）、
 *  set 不递增 modCount、Iterator.remove 重同步、remove 后 break、removeIf、
 *  并发容器不抛 CME（COW 快照 / CHM 弱一致）。
 *  可重复运行，输出稳定；⑧ 段本轮看到的键随调度浮动，只看"不抛异常"这一性质。 */
public class FailFastDemo {

    public static void main(String[] args) {
        // ① enhanced-for 中删第一个：下一轮 next() 的检查点必然抛
        List<String> first = new ArrayList<>(Arrays.asList("a", "b", "c"));
        try {
            for (String s : first) {
                if ("a".equals(s)) first.remove(s);
            }
            System.out.println("① 删第一个未抛异常（不应出现）");
        } catch (ConcurrentModificationException e) {
            System.out.println("① 删第一个抛 ConcurrentModificationException");
        }

        // ② 删倒数第二个：cursor 恰等于新 size，hasNext() 不检查 modCount，无检查点 ⇒ 不抛
        List<String> lastButOne = new ArrayList<>(Arrays.asList("a", "b", "c"));
        try {
            for (String s : lastButOne) {
                if ("b".equals(s)) lastButOne.remove(s);
            }
            System.out.println("② 删倒数第二个未抛异常（best-effort 反例，结果=" + lastButOne + "）");
        } catch (ConcurrentModificationException e) {
            System.out.println("② 删倒数第二个抛异常（不应出现）");
        }

        // ③ set 只改内容不改结构，不递增 modCount ⇒ 迭代中 set 不抛
        List<String> setList = new ArrayList<>(Arrays.asList("a", "b", "c"));
        for (String s : setList) {
            if ("b".equals(s)) setList.set(1, "B");
        }
        System.out.println("③ 迭代中 set 未抛异常，结果=" + setList);

        // ④ Iterator.remove() 重同步 expectedModCount=modCount，合法；
        //    remove 后立即 break 也不再有任何检查点
        List<String> it = new ArrayList<>(Arrays.asList("a", "b", "c"));
        for (Iterator<String> i = it.iterator(); i.hasNext(); ) {
            if ("b".equals(i.next())) {
                i.remove();
                break;
            }
        }
        System.out.println("④ Iterator.remove + break 未抛异常，结果=" + it);

        // ⑤ Iterator.remove 前必须先 next()，否则 IllegalStateException（状态机约束）
        List<String> noNext = new ArrayList<>(Arrays.asList("a"));
        try {
            noNext.iterator().remove();
            System.out.println("⑤ 未 next 就 remove 成功（不应出现）");
        } catch (IllegalStateException e) {
            System.out.println("⑤ 未 next 就 remove 抛 IllegalStateException");
        }

        // ⑥ removeIf（JDK 8）内部封装安全迭代删除
        List<String> ri = new ArrayList<>(Arrays.asList("a", "b", "c"));
        ri.removeIf("b"::equals);
        System.out.println("⑥ removeIf 结果=" + ri);

        // ⑦ CopyOnWriteArrayList：快照迭代，迭代期写入不抛且本轮看不到
        List<String> cow = new CopyOnWriteArrayList<>(Arrays.asList("a", "b"));
        StringBuilder seen = new StringBuilder();
        for (String s : cow) {
            seen.append(s);
            cow.add("c");
        }
        System.out.println("⑦ COW 迭代中 add 未抛异常，本轮看到=" + seen + " 迭代后 size=" + cow.size());

        // ⑧ ConcurrentHashMap：弱一致迭代，迭代期 put 不抛 CME（可能反映部分更新，本轮键随调度浮动）
        ConcurrentHashMap<String, Integer> chm = new ConcurrentHashMap<>();
        chm.put("a", 1);
        chm.put("b", 2);
        StringBuilder keys = new StringBuilder();
        for (String k : chm.keySet()) {
            keys.append(k);
            chm.put("c", 3);
        }
        System.out.println("⑧ CHM 迭代中 put 未抛异常，本轮键=" + keys + " 迭代后 size=" + chm.size());
    }
}
```

  实测输出（连跑 3 次稳定）：`① 删第一个抛 ConcurrentModificationException`、`② 删倒数第二个未抛异常（best-effort 反例，结果=[a, c]）`、`③ 迭代中 set 未抛异常，结果=[a, B, c]`、`④ Iterator.remove + break 未抛异常，结果=[a, c]`、`⑤ 未 next 就 remove 抛 IllegalStateException`、`⑥ removeIf 结果=[a, c]`、`⑦ COW 迭代中 add 未抛异常，本轮看到=ab 迭代后 size=4`、`⑧ CHM 迭代中 put 未抛异常，本轮键=abc 迭代后 size=3`。
- 高分回答：因为**单线程与多线程的失效机理完全不同**，所以写法要分开给。**单线程**：`list.removeIf(...)` 最省心（实测 `⑥`）；需遍历中做复杂判断则用显式 `Iterator` + `iterator.remove()`（实测 `④`），并记住 `remove()` 前须 `next()`（实测 `⑤` 的 ISE）。**铁律：绝不在 enhanced-for 里调集合自身的 `remove`/`add`**（实测 `①` 抛 CME、`②` 静默通过但留下脏状态）。**多线程**：不要在外部加锁去保护普通 ArrayList 的遍历删除（易遗漏、易死锁、性能差），而应改用并发容器——读多写少用 `CopyOnWriteArrayList`（快照，实测 `⑦`）、键值/高并发用 `ConcurrentHashMap`（弱一致，实测 `⑧`），**接受弱一致语义**；若必须强一致，用显式锁包住"遍历+修改"整体，但要清楚这牺牲并发度。**排查**：线上 CME 先看异常栈里是不是 enhanced-for 对应的隐藏迭代器，再确认"删的是第几个元素"——`②` 证明"没抛"不代表没问题；`⑧` 的本轮键可能 `ab` 也可能 `abc`，正是"可能反映部分更新"的弱一致表现，不能按固定输出写断言。边界：`Iterator.remove()` 在 COW 迭代器上抛 `UnsupportedOperationException`（快照不可改），与 ArrayList 的语义不同；`subList` 视图的 CME 是父列表 modCount 变化、与迭代无关（#4 集合选型第 8 题）。反直觉点：**这段代码里"抛了异常"的三处（①⑤ 与 ISE）反而把问题暴露在当场，真正危险的是 ② 的静默通过和 ⑦⑧ 的静默脏读**——生产排查时把"不抛异常"当成"更强保证"，是这道题最典型的定级分水岭；而"删倒数第二个不抛"不是 JDK bug，是 `hasNext()` 不检查 modCount 的必然结果，也是 Javadoc 写明"不可依赖"的原因。
- 评分：❌ 仍在 enhanced-for 里 remove、或无并发意识 2 / ⭕ 会用 iterator.remove、并发处理粗糙 6 / ✅ 分单/多线程写法 + 八段实测引用 + 容器选型 + 排查思路 + 静默更危险 + COW/subList 边界 10

### 第五层：开放深潜【P7+ 区分度】

**12. fail-fast 真的能保证"结构一被改就立刻抛异常"吗？GC 的 fast-fail 呢？【P7】**
- 高分回答：因为**检测只在检查点、版本号非 volatile、且"检查-再行动"是复合操作**，所以答案是**不能保证**：并发修改完全可能漏检而不抛（实测 `② 删倒数第二个未抛异常` 是单线程版的同构证据）。官方明确：**CME 只应用于检测 bug，不可作为程序逻辑的正确性依赖**。要区分一个易混点：**GC 侧的并发失败回退策略**（如 CMS 的 `concurrent mode failure` 回退到老年代 STW 收集、G1 并发标记失败时回退到 STW 回收路径）以及更广义的 **fast-fail** 机制，与集合的 **fail-fast** 是**完全不同的概念**——前者是 **GC 并发失败的处理策略**，后者是**集合迭代的检测策略**，名字像、层次完全不同（与 #29 GC 算法 / #35 ZGC 的并发失败回退联动）。边界：GC 侧具体 `-XX` 选项随版本变化（G1 演化中多次调整/移除），这里**只讲概念、不点具体选项名**，更不要把某个选项名写成稳定语义；`ConcurrentModificationException` 是 `RuntimeException`，`ExceptionInInitializerError`/`LinkageError` 是 `Error` 族，归因链见 #31 第 14 题。反直觉点：**"fail-fast"和"fast-fail"只差一个连字符与词序，却分属集合库与 GC 运行时两个世界**——面试官用这一对词最能照出"背过八股"还是"分得清集合检测策略与 GC 并发失败回退"；答混了，前面讲得再细也会被当场降级。
- 评分：❌ 以为必然检出、或把 GC fast-fail 与集合 fail-fast 混为一谈 2 / ⭕ 知尽力而为、说不清非确定性成因 5 / ✅ 三重成因 + 官方定性 + 两段实测引用 + 概念分层 + GC 概念/集合选项边界 10

**13. 如果让你设计一个"并发安全的迭代"，会怎么在"一致性 / 性能 / 复杂度"之间取舍？【P7】**
- 高分回答：因为**没有银弹、一致性越强代价越大**，所以按需求分四档语义：① **强一致快照**——迭代期间完全不受修改影响（`CopyOnWrite` 的快照，实测 `⑦`），读多写极少、可容忍写时全量拷贝开销时最佳；② **弱一致**——允许迭代与修改并发、可能看到部分更新、绝不抛异常（`ConcurrentHashMap`，实测 `⑧`），高吞吐并发场景首选；③ **fail-fast**——不提供一致性，只做 debug 期快速报错，适合单线程或调试；④ **外部加锁强一致**——用锁把"遍历+修改"变成临界区，一致性最强但并发度最低，仅小数据量或强一致刚需时用。核心权衡：**一致性越强，要么牺牲写性能（拷贝/锁），要么牺牲并发度**；工程上优先弱一致，把强一致留给真正需要的窄场景。边界：四档的 happens-before 依据不同——锁走监视器锁规则、COW/CHM 走 volatile + CAS（与 #30 JMM、#22 AQS、#16 CHM 联动）；`Collections.synchronizedList` 属第④档但迭代仍要手动同步，是常见误用点。反直觉点：**"强一致"通常是四档里最不该默认选的那档**——它把并发度压到 1 或把写放大到 O(n)；能主动说"先接受弱一致、再论证哪里真的需要强一致"，比列举四种方案更接近架构判断。
- 评分：❌ 只推崇一种方案、无权衡意识 3 / ⭕ 能列几种、代价说不清 6 / ✅ 四档语义 + 各档代价 + hb 依据 + 两段实测引用 + 弱一致优先 10

**14. JDK 里有哪些"用采样/尽力而为换开销"的同构设计？JFR 算一例吗？【P7】**
- 高分回答：因为**"常态零开销、异常时才精确"是 JVM 与类库反复采用的同一类工程折中**，所以 fail-fast 不是孤例：`modCount` 与 JFR 的**采样式事件**（如部分 `ObjectAllocationSample` 类事件用采样而非全量记录，避免每次分配都埋点）、HotSpot 的**逃逸分析/自适应自旋**（按历史成功率动态调整，不追求每次最优）、G1 的**并发标记 SATB 快照**（用写屏障记"开始时的快照"而非实时全量）、`synchronized` 的**自适应自旋**（JDK 6+，#19 synchronized 第 7 题）、CHM 的**近似 `size()`**（`baseCount + Σ CounterCell`，#16 CHM 第 10 题）同属一族：都**放弃确定性/全量精度，换常态开销可忽略**。对 fail-fast 而言，这个折中落到 `modCount` 非 volatile、只在检查点比对、官方明确"不可用于保证正确性"三条上。边界：JFR 具体事件、阈值与采样率随 JDK 版本变化，**只作"同构设计"类比，不把具体事件名/参数写成稳定事实**；SATB 写屏障、逃逸分析各有自己的内存语义与正确性证明，与"调试计数器"不是同一层次 —— 它们本身要保证正确性，只是"观测/优化"部分尽力而为。反直觉点：**"尽力而为"不等于"可以出错"**——JFR 采样漏记事件、CHM `size()` 近似、fail-fast 漏检，都是**观测/调试层面的精度让步**，核心数据结构与内存语义仍必须正确；把这条界线讲清，才能区分"接受弱一致"与"允许数据损坏"两种完全不同的设计。
- 评分：❌ 只会重复 modCount、看不出设计同构 3 / ⭕ 能举一两个例子、说不清精度让步的界线 6 / ✅ 五例同构 + 三条落地 + 版本边界 + 观测层/正确性层之分 10

**15. fail-fast 相关的版本演进怎么串？哪些是"加 API"、哪些是"改语义"？【P7】**
- 高分回答：因为"集合框架默认检测策略"与"周边 API 的便利写法"改动频率不同，所以必须按版本与性质分两类，才能看清机制有没有被重写：按版本与性质分两类。**改语义/改机制**：**JDK 1.2** 集合框架落地时 `AbstractList.modCount` 与 `Itr.checkForComodification` 一并确立（fail-fast 从此是 java.util 的默认检测策略）；**JDK 5（JSR-166）** 引入 `CopyOnWriteArrayList`/`ConcurrentHashMap`，在 JUC 里**明确选了弱一致而非 fail-fast**，是迭代语义层面的分叉；**JDK 9（JEP 269）** `List.of`/`Set.of`/`Map.of` 不可变工厂（拒绝 null、不可修改），从源头消掉了"迭代中修改"这个前提；**JDK 21（JEP 431）** 序列集合给 `List`/`Deque` 加 `reversed()` 等视图，视图语义与 `subList` 同源（与 #4 集合选型第 16 题联动）。**只加 API 不改语义**：**JDK 8 `removeIf`/`replaceAll`/`sort` 默认方法**（把安全迭代删除封进 API，实测 `⑥`）、`Collection.stream()`；**JDK 10 `List.copyOf`**（防御性拷贝，同样不可修改）；`ListIterator` 的 `add/set` 自早期就有。边界：**fail-fast 机制本身自 JDK 1.2 起没有语义重写**——`modCount` 非 volatile、best-effort 的定位一直是官方口径；变的都是"周边 API 让正确写法更顺手""新容器选择了另一档一致性"。反直觉点：**JDK 8 的 `removeIf` 是对 fail-fast 最实在的一次"修补"，但修的是调用方而不是机制**——它没让 `modCount` 更可靠，只是把"容易写错的迭代器代码"收进标准库；理解"机制不动、API 兜底"这个思路，比背版本号更能解释为什么二十年了 `modCount` 还是个普通 int。
- 评分：❌ 只答"JDK 8 加了 removeIf" 3 / ⭕ 知两三个版本说不清机制未变 6 / ✅ 完整版本链 + 改语义/加 API 二分 + JEP 编号 + 机制未重写边界 + API 兜底定性 10

**16. `modCount` 与 JMM 可见性、弱一致的 happens-before 依据怎么串？【P7】**
- 高分回答：因为**"能不能看到修改"由 JMM 的 happens-before 决定，而 `modCount` 根本不在这条链上**，所以要把三层分开：① `modCount` 是**普通非 volatile int**，线程 A 的结构修改对线程 B 的迭代器**没有可见性保证**，且"比对 → 使用"是复合操作，volatile 也修不了原子性（第 5 题，与 #30 JMM 的 volatile `i++` 实测同构）；② **`CopyOnWriteArrayList`** 靠 **volatile 数组引用切换**建立 hb：写线程 `setArray(newElements)` 的 volatile 写 hb 读线程 `getArray()` 的 volatile 读，迭代器持有创建时的数组引用即快照（实测 `⑦`）；③ **`ConcurrentHashMap`** 靠 **volatile 的 `Node.val`/`next`、`sizeCtl`、`CounterCell` + CAS** 建立可见性，扩容时用 `ForwardingNode.find` 转 `nextTable` 保证遍历不丢（#16 CHM 第 4、11 题），弱一致是"允许看到部分更新"而非"看不到更新"（实测 `⑧` 本轮键可能含 `c`）；④ 外部锁方案走**监视器锁规则**（解锁 hb 后续加锁，#19 synchronized）。边界：JMM 只保证**有 hb 关系**的操作可见，`ArrayList` 跨线程共享写本质是**数据竞争**，规范不给确定性行为（#4 集合选型第 18 题）；虚拟线程不改变这套语义，只改变阻塞手段的工程取舍（#36 Java21）。反直觉点：**"弱一致"听起来像"JMM 放松了"，其实恰恰相反**——它是**用更强的 volatile/CAS 语义**换来"遍历不抛异常"，而 fail-fast 才是那个"连 volatile 都没有"的弱保证；把两者按"一致性强度"排序容易排反，按"底层建立了哪条 hb 边"排序才不会错。
- 评分：❌ 把弱一致说成"JMM 放松" 3 / ⭕ 能连 JMM 与并发容器、说不清 hb 依据 6 / ✅ 四层分离 + 各容器 hb 链 + 两段实测引用 + 数据竞争边界 + 排序纠正 10

**17. 把 fail-fast 与集合选型、HashMap、CHM、AQS、虚拟线程串成体系。【P7】**
- 高分回答：因为 fail-fast 是整套体系里唯一明说"不保证正确性"的机制，把它和其他知识点放在一起对照，才能定位每种保证由哪一层提供：**体系联动**——① **与 #4 集合选型**：本指南管"检测机制"，那份管"结构与复杂度"；`subList` 视图的 CME 是父列表 modCount 变化、`RandomAccess` 分派、`Arrays.asList`/`List.of` 的视图/不可变边界，都在那份展开；本指南第 11 题的实测代码与那份第 13 题的 `CollectionSelectionDemo` 是同一组证据的两种读法。② **与 #15 HashMap**：`HashMap` 的 `modCount` 与 `ArrayList` 同族，覆盖已有 key 的 `put` 不改变结构、不递增（第 6 题）；`HashMap` 并发 put 的数据竞争与 fail-fast 是两回事。③ **与 #16 CHM**：CHM 放弃 fail-fast 选弱一致（第 9 题），`size()` 近似、`CounterCell`、`transferIndex` 分段扩容、`computeIfAbsent` 的 `ReservationNode` 检测，都是"volatile+CAS 建立 hb"这条线的产物（第 16 题）。④ **与 #22 AQS / #24 线程池**：AQS 的 `volatile int state` + CAS + `LockSupport` 是"可见性 + 原子性"一起解决的正例，与"给 modCount 加 volatile 也修不好"形成对照；`ThreadPoolExecutor` 的 `BlockingQueue` 是并发容器选型在线程池里的落点。⑤ **与 #36 Java21 / #38 虚拟线程**：虚拟线程不改 JMM 与迭代语义，但 `synchronized` 内阻塞 pin 载体线程（JDK 24 JEP 491 才解决）会影响"外部加锁强一致"那档方案的代价（第 13 题）。⑥ **与 #31 类加载与双亲委派**：CME 是 RuntimeException，与 `LinkageError`/`NoClassDefFoundError` 分属不同归因链（第 2 题）。反直觉点：**fail-fast 几乎是整套体系里唯一一个" deliberately 不保证正确性"的机制**——HashMap 的复杂度、AQS 的状态机、CHM 的弱一致、JMM 的 hb 都在给确定性下定义，只有它明说"只用来检测 bug"；把它放在体系里看，才明白为什么面试官爱拿它当"是否真懂契约"的照妖镜。
- 评分：❌ 说不清联动 3 / ⭕ 能连 2~3 条 6 / ✅ 六条联动 + 分工声明 + 证据互引 + 唯一 best-effort 定性 10

**18. 如果让你重新设计集合的迭代一致性，会保留什么、改什么？【P7】**
- 高分回答：因为**"调试可诊断"与"并发下正确"是两种不同需求**，所以设计题要按维度给结论而非推倒重来。**保留**：① 单线程里"结构被改立刻报错"的诊断价值（低成本、能当场暴露 bug）；② `Iterator.remove()` 重同步这条"合法修改通道"；③ 迭代器与集合的版本号解耦（调用方拿到的不是集合本身）。**改进方向**：① 把 **best-effort 明确定位成 debug 特性**并提供开关/更清晰的 Javadoc 措辞，别让调用方误当并发保证（第 12 题）；② 让**一致性档位可声明**（`Stream` 的弱一致、`List.copyOf` 的快照、显式 `snapshot()` API），把"接受什么语义"从隐式约定变成 API 契约（第 13 题）；③ 把 `removeIf` 这类**安全写法做成默认路径**，让"在 enhanced-for 里 remove"在编译期就给警告或静态检查提示；④ 并发容器继续走 **volatile/CAS 建立 hb + 弱一致**，不回头给迭代器加版本号；⑤ 给"检查点漏检"补**可观测性**（JFR 事件、诊断日志），而不是试图修成强一致。边界：任何"让 fail-fast 变可靠"的改动都要回答"常态开销谁付"——这正是 JDK 二十年来不动 `modCount` 的原因（第 15 题）；二进制兼容与既有 API 行为也是硬约束。反直觉点：**最优解不是"把 fail-fast 修好"，而是"让 fail-fast 只留在它该在的地方"**——诊断交给它、正确性交给 volatile/CAS/锁、便利交给 `removeIf`/不可变工厂；能说出"分而治之"而不是"设计一个更好的计数器"，才是 P7+ 的契约设计视角。
- 评分：❌ 答"改成全量加锁"无取舍 3 / ⭕ 能列保留与改进但无兼容/开销约束 6 / ✅ 三项保留 + 五项改进 + 开销与兼容边界 + 分而治之定性 10

## 三、面试打分记录表（满分 180）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | Fail-Fast vs Fail-Safe 本质 | P5 |  |  |
| 概念 | 2 | 非 JVM 机制/库级触发 | P5 |  |  |
| 机制 | 3 | modCount / expectedModCount | P6 |  |  |
| 机制 | 4 | 单线程为何也抛 | P6 |  |  |
| 机制 | 5 | modCount 为何非 volatile | P6 |  |  |
| 底层 | 6 | 触发边界（set/remove） | P7 |  |  |
| 底层 | 7 | enhanced-for 编译展开 | P6 |  |  |
| 底层 | 8 | remove 后 break 是否抛 | P6 |  |  |
| 实战 | 9 | 并发容器为何弱一致 | P7 |  |  |
| 实战 | 10 | 安全删除四种写法 | P6 |  |  |
| 实战 | 11 | 线上边遍历边删除 | P7 |  |  |
| 开放 | 12 | 尽力而为/与 GC fast-fail 区分 | P7 |  |  |
| 开放 | 13 | 一致性-性能-复杂度取舍 | P7 |  |  |
| 开放 | 14 | 采样式/尽力而为同构设计 | P7 |  |  |
| 开放 | 15 | 版本演进与机制未变 | P7 |  |  |
| 开放 | 16 | modCount 与 hb 依据 | P7 |  |  |
| 开放 | 17 | 体系联动 | P7 |  |  |
| 开放 | 18 | 重新设计迭代一致性 | P7 |  |  |
| **合计** |  |  |  | **/180** |  |

**关键拉分项**：第 5 题（`modCount` 为何非 volatile）、第 8 题（remove 后 break 不抛）、第 9 题（弱一致优于不可靠 fail-fast）、第 11 题（八段实测与静默更危险）、第 12 题（尽力而为 + 与 GC fast-fail 概念区分）——最能区分"背过口诀"和"懂契约与层次"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| fail-fast 是并发安全机制 | ❌ 库级、尽力而为的调试检测，非 JVM 机制、非并发安全保证 |
| fail-safe 就是线程安全 | ❌ 官方术语是 weakly consistent；不抛异常只说明容忍并发修改，不保证全量快照 |
| modCount 每次操作都递增 | ❌ 仅结构修改递增（add/remove/clear/扩容）；set 不递增；且非 volatile |
| 加 volatile 就能修好并发漏检 | ❌ 性能代价加在每次写；且"检查-再行动"是复合操作，volatile 不保原子 |
| expectedModCount 恒定 | ❌ 迭代器构造时=当时 modCount，每次 next() 用 checkForComodification 比对 |
| 只有多线程才抛 CME | ❌ 单线程也抛：enhanced-for 隐藏 Iterator，循环里 list.remove 不同步计数器→下次 next 抛 |
| enhanced-for 里删除必抛 CME | ❌ hasNext() 不检查 modCount；删倒数第二个时 cursor 恰等于新 size，循环退出前无检查点，不抛 |
| 没抛 CME 就说明操作安全 | ❌ best-effort 调试辅助，不是正确性保证；静默通过反而留下脏状态 |
| 任何 remove 都触发 CME | ❌ Iterator.remove() 会重同步 expectedModCount=modCount，安全；但需先 next()，否则 ISE |
| set 也会触发 CME | ❌ 只改内容不改结构，不递增 modCount；实测迭代中 set 不抛 |
| remove 后一定马上抛 | ❌ 异常只在下次检查点触发；remove 后立刻 break 则不抛，且 Iterator.remove 本身已重同步 |
| 未 next 就 iterator.remove 抛 CME | ❌ 抛 IllegalStateException，是迭代器状态机约束，与 fail-fast 无关 |
| 并发容器也 fail-fast | ❌ 不抛 CME：COW 快照、ConcurrentHashMap 弱一致（weakly consistent） |
| COW 是"更强的 synchronizedList" | ❌ 写时 O(n) 拷贝 + 快照弱一致；不抛异常是更弱的一致性保证 |
| 弱一致保证看不到迭代期更新 | ❌ 可能反映部分更新；实测 CHM 本轮键可能 ab 也可能 abc，随调度浮动 |
| 弱一致 = JMM 放松了 | ❌ 相反，靠 volatile/CAS 建立 happens-before；fail-fast 才是连 volatile 都没有的那个 |
| 遍历删除只能靠 fail-fast | ❌ 安全写法：iterator.remove / removeIf / 倒序下标（仅 ArrayList）/ 收集后 removeAll |
| 多线程加把锁保护普通 ArrayList 就行 | ❌ 易遗漏、易死锁、并发度 1；应换并发容器并接受弱一致 |
| 集合 fail-fast = GC fast-fail | ❌ 完全不同：后者是 GC 并发失败回退策略（如 CMS concurrent mode failure、G1 并发标记失败回退 STW），不是集合迭代器检测机制；GC 侧只讲概念、不点具体 -XX 选项名 |
| fail-fast 能 100% 检出并发修改 | ❌ 官方明确 CME 只用于检测 bug，不可作为正确性依赖 |
| ExceptionInInitializerError 也是 CME 一类 | ❌ CME 是 RuntimeException；EIIE/LinkageError 属 Error 族，归因链不同 |
| JDK 8 的 removeIf 修好了 modCount | ❌ 修的是调用方写法（把安全迭代封进 API），机制未变；modCount 自 JDK 1.2 起无语义重写 |
| 不可变工厂也需要 fail-fast | ❌ List.of(JDK9)/List.copyOf(JDK10) 不可修改，从源头消掉"迭代中修改"前提 |
| COW 迭代器也能 iterator.remove | ❌ 快照不可改，抛 UnsupportedOperationException |
| JFR 采样与 fail-fast 无关 | ❌ 同属"常态零开销、观测层尽力而为"的设计族；但核心正确性仍必须保证 |

---

> 考察逻辑：这是"人人会用、个个误解"的**机制型契约题**，**第一原理**是 `modCount` 版本号检测——它是库级、尽力而为（best-effort）的调试检测，不是并发安全机制。因为版本号非 volatile、检查点只在 next、且"检查-再行动"是复合操作，所以并发下必然不可靠；因为不可靠，所以并发容器改用 volatile/CAS 建立 happens-before 并接受弱一致；因为 JDK 二十年来不为调试特性付常态开销，所以机制未变、只靠 removeIf/不可变工厂在 API 层兜底。
> 是什么 → modCount/expectedModCount → 单线程也抛 → 检查点时机 → 非 volatile 尽力而为 → 触发边界 → enhanced-for 展开 → remove 后 break → 并发容器弱一致 → 安全遍历写法 → 线上灵魂题 → 与 GC fast-fail 区分 → 一致性取舍 → 采样式同构 → 版本演进 → hb 依据 → 体系联动 → 设计取舍。
> 最能照妖的是误当并发安全机制、单线程也抛、"删倒数第二个不抛"、remove 后 break 不抛、并发容器为何不抛 CME、以及抛/不抛的 GC fast-fail 概念分层——讲通就是 P6+；再能讲清检查点触发时机、弱一致/快照/外部锁的 hb 依据、"尽力而为是观测层而非正确性层"的界线、版本演进里"机制不动、API 兜底"的定性，就是 P7+ 并发契约视角。