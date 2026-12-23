# ArrayList / LinkedList 与集合选型 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（以数据结构取舍、复杂度、API 契约、视图/不可变边界、版本演进与工程选型为主；不涉及 JDK 源码逐行流程，不考字段名/方法实现行号）
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。
> 边界声明：本指南聚焦 **List 家族的结构差异与选型**；`modCount` / `ConcurrentModificationException` 的完整机制由《Fail-Fast面试评分指南》负责，此处只在选型联动处引用，不重复展开。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 ArrayList 是数组、LinkedList 是链表，能说"查多用 ArrayList、增删多用 LinkedList"，会用 `List.of`/`Arrays.asList`，知道迭代中不能 remove |
| **P6（中级）** | 讲清复杂度维度（随机访问/头尾插/中间插/内存开销）、`RandomAccess` 标记接口、扩容与预分配、视图类 API 的陷阱、线程安全 List 的三种路线及其适用面 |
| **P7+（高级/架构）** | 打通数组协变与泛型不变、`equals/hashCode` 契约对线性查找的影响、`List.copyOf`/不可变工厂的版本演进、JEP 431 序列集合对 List/Deque 体系的影响，能给出团队级集合使用规范与生产事故归因 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**
- 第二层 4 题平均 < 7 分 → 仅停在会用、不懂机制
- 第三层 4 题偏低 → 契约与版本认知不足，上限 P6
- 第四层实战题（尤其第 13 题）→ 有无真实排查经验的分水岭
- 第五层 → 区分是否具备版本演进与体系视野

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | 基础薄弱 |
| 56~90 | 八股背诵到位，缺机制与实战，初级 |
| 91~126 | 理论扎实、有实战，P6 水平 |
| 127+ | 版本演进 + 体系联动 + 生产治理，P7+ 潜力 |

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. ArrayList 与 LinkedList 的数据结构与复杂度差异？为什么"增删多用 LinkedList"经常是错的？【P5】**
- 高分回答：因为两者的**物理存储**完全不同，所以复杂度必须按"操作位置"逐维度拆：**ArrayList** 是连续 `Object[]` + `size`，`get(i)` 是 O(1) 的偏移寻址，尾部追加均摊 O(1)（扩容时 O(n) 拷贝），中间/头部插入删除是 O(n)（要 `System.arraycopy` 搬运后续元素）；**LinkedList** 是双向链表（每个 `Node` 存 item + prev + next），头尾插删是 O(1)（已知节点时），但 `get(i)` 是 O(n)——要从 head 或 tail 按距离选方向逐跳。关键点：**"LinkedList 插入删除 O(1)"只在已经拿到节点引用（迭代器位置、头尾）时成立**，用 `list.add(i, x)` 这种下标调用，LinkedList 得先花 O(n) 找到位置，反而比 ArrayList 更慢。实测（JDK 11，`CollectionSelectionDemo`，20000 元素）：随机访问 `ArrayList=1~2ms`、`LinkedList=146~161ms`（约两个数量级）；`LinkedList.addFirst` 20000 次仅 `2~3ms`（数值随机器浮动，只看量级）。此外 LinkedList 每个元素多两个引用 + 对象头，内存开销显著更大、缓存局部性差。反直觉点：**JEP 431 的官方文本直接把"List 接口支持按下标访问"称为 "perpetuating the mistake of LinkedList"（延续 LinkedList 的错误）**——意思是把一个 O(n) 索引访问的结构塞进声明了 `get(int)` 的 List 接口，本身就是个设计失误；所以"增删多就选 LinkedList"这句口诀在绝大多数真实代码里是错的，绝大多数场景 ArrayList 更优。
- 评分：❌ 只背"ArrayList 数组、LinkedList 链表" 3 / ⭕ 知结构说不清按位置分维度 6 / ✅ 四维度复杂度 + O(1) 前提 + 实测 + 内存与局部性 + JEP 431 官方评价 10

**2. `List` / `Set` / `Queue` / `Deque` 的契约差异？LinkedList 为什么同时属于多个体系？【P5】**
- 高分回答：因为 Java 集合框架按"**是否允许重复 / 是否有确定顺序 / 从哪端存取**"三个维度划分接口，所以同一个实现类可以同时落在多条继承线上：`List` 有序可重复、按下标访问；`Set` 不重复（靠 `equals/hashCode`）；`Queue` 一般 FIFO、从一端进另一端出，有 `offer/poll/peek` 这对"失败返回特殊值"的方法族；`Deque` 双端队列，同时提供 `addFirst/addLast`、`push/pop`、`offerFirst/offerLast` 等栈与队列双语义。`LinkedList` 既 `implements List` 又 `implements Deque`，所以它既能当下标 List、又能当栈/队列，代价是"每个角色都不是最优实现"：当队列用通常 `ArrayDeque` 更快更省，当 List 用通常 `ArrayList` 更快更省。边界：`Deque` 一般**不允许 null**（`ArrayDeque` 明确拒绝，LinkedList 虽允许但作为 Queue 用时 `poll()` 用 null 表示"空"，会与真实 null 元素歧义），而 `List` 大多允许 null（`List.of` 例外，第 7 题）。反直觉点：**"LinkedList 什么都能当"恰恰是它最不该被默认选中的理由**——接口兼容性带来的灵活性，换来的是每个具体场景都有更专一、更快的实现；面试里能说出"该用 ArrayDeque"比能背出 LinkedList 实现了几个接口更有价值。
- 评分：❌ 分不清 List 与 Set、不知 Deque 3 / ⭕ 知接口说不清多角色与更优替代 6 / ✅ 三维度划分 + 两方法族 + LinkedList 多角色 + ArrayDeque 替代 + null 歧义 10

**3. 集合选型该按哪些维度判断？给一条可复用的决策链。【P5】**
- 高分回答：因为"选哪个集合"本质是**对访问模式、一致性要求、生命周期的约束求解**，所以决策链应固定为六步：① **是否要按下标随机访问** → 是则 `ArrayList`；② **是否主要在两端增删 / 需要栈或队列语义** → 是则 `ArrayDeque`，不要顺手 `LinkedList`；③ **是否要去重** → `HashSet`（无序）/ `LinkedHashSet`（插入序）/ `TreeSet`（排序，O(log n)）；④ **是否需要键值与并发** → `HashMap` / `ConcurrentHashMap`（与 #15 HashMap、#16 CHM 联动）；⑤ **是否跨线程共享** → 读多写极少用 `CopyOnWriteArrayList`，写多用 `ConcurrentHashMap` 的键视图或外部同步，别直接 `synchronizedList` 当高并发方案（第 10 题）；⑥ **是否需要不可变/防御性拷贝** → `List.of` / `List.copyOf`（第 7 题）。再加两个工程约束：预估容量（第 5 题）与 `equals/hashCode` 契约（第 11 题）。实测（JDK 11）：`Collections` 的工具方法（如 `binarySearch`、`shuffle`）会按 `RandomAccess` 分派算法，说明"接口标记"本身也是选型的一部分（第 6 题）。边界：这是**默认优先级**，不是绝对规则——元素极大、插入永远在已知节点之后、或明确需要 `Deque` 与 `List` 双接口时 LinkedList 仍合理。反直觉点：**选型的第一步不是"我常做哪种操作"，而是"我是否真的需要下标"**——大量代码只是 `for (X x : list)` 遍历，这时 ArrayList 与 LinkedList 的插入差异根本不重要，ArrayList 的局部性与内存优势反而决定性地胜出。
- 评分：❌ 只答"查多用 ArrayList、增删多用 LinkedList" 3 / ⭕ 能列 2~3 步 6 / ✅ 六步决策链 + 两工程约束 + RandomAccess 分派 + 默认非绝对边界 10

### 第二层：核心机制【区分中级水平】

**4. ArrayList 的扩容策略是什么？为什么是 1.5 倍？【P6】**
- 高分回答：因为连续数组必须"整块换新的"，所以增长策略要平衡**拷贝摊还成本**与**空间浪费**：JDK 6 及以前是 `newCapacity = (oldCapacity * 3) / 2 + 1`；**JDK 7 起**改为 `oldCapacity + (oldCapacity >> 1)`（即 1.5 倍，用移位避免 `oldCapacity * 3` 先溢出的老问题）；较新的 JDK（如 17）把上限判定收进 `ArraysSupport.newLength(oldCapacity, minCapacity - oldCapacity, oldCapacity >> 1)`，溢出时抛 `OutOfMemoryError: Required array length ... is too large`。默认容量序列（反射读 `elementData.length`，JDK 17）：`0 → 10 → 15 → 22 → 33 → 49 → 73 ...`，奇数容量右移向下取整故不是严格 1.5。内部上限在 **JDK 8/11 是 `ArrayList.MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8`**（约 21 亿），**JDK 17 起 ArrayList 已无该字段**，收进 `jdk.internal.util.ArraysSupport.SOFT_MAX_ARRAY_LENGTH`（同值），`grow()` 改调 `ArraysSupport.newLength`（javap -p 可核）。1.5 倍的取舍：倍数太小则扩容频繁、O(n) 拷贝次数多；太大（如 2 倍）则浪费空间且旧数组几乎不可能被复用，GC 压力大；**JDK 源码与 javadoc 都没有解释为什么取 1.5**，能讲清"摊还成本 vs 空间浪费"这个取舍即可，别编造官方理由。边界：扩容是 `Arrays.copyOf` 的 O(n) 拷贝，发生在 `add` 的临界点，所以"ArrayList 尾部追加均摊 O(1)"是均摊而非每次 O(1)；`ensureCapacity(n)` 可提前一次性扩容。反直觉点：**1.5 倍不是"性能最优解"的官方结论，而是历史遗留的折中值**——把它说成"JDK 因为内存复用选了 1.5"属于典型的编造型答案；真正能定级的是知道 JDK 6 到 7 的公式变化、JDK 17 的 `ArraysSupport.newLength` 改写，以及"源码没解释"这个诚实边界。
- 评分：❌ 只答"扩容 1.5 倍" 3 / ⭕ 知倍数说不清公式演进与取舍 6 / ✅ 两代公式 + newLength + 容量序列 + MAX_ARRAY_SIZE/ArraysSupport 版本归属 + 诚实边界 10

**5. 预估容量、懒分配与 `trimToSize()` 分别解决什么？【P6】**
- 高分回答：因为扩容是整数组拷贝，所以**已知规模时预分配**是最便宜的优化：`new ArrayList<>(expectedSize)` 或 `ensureCapacity(n)` 可把批量导入的多次 O(n) 拷贝压成一次。与之配套的是**懒分配**：**JDK 7 起**无参构造不再立刻创建长度 10 的数组，而是先指向共享空数组（`EMPTY_ELEMENTDATA`），首次 `add` 经 `ensureCapacityInternal` 把 `minCapacity` 抬到 `DEFAULT_CAPACITY = 10` 才扩容；**JDK 8 起把空数组拆成两个常量**——无参构造用 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA`、显式 `new ArrayList<>(0)` 用 `EMPTY_ELEMENTDATA`，区分"默认构造的空"与"显式传 `initialCapacity=0` 的空"，让前者首次扩到 10、后者按最小需求扩（DEFAULTCAPACITY_EMPTY_ELEMENTDATA 在 JDK 8 GA 源码里就有，不是 8u 后期才引入）。因此 `new ArrayList<>()` 与 `new ArrayList<>(0)` 在首次扩容路径上并不等价。`trimToSize()` 则反向把容量裁到 `size`，用于"一次性灌满后长期只读"的大列表省内存，代价是它会 `modCount++`（结构性修改），之后再 add 会重新扩容。边界：预分配不是越大越好——超大初始化直接吃堆且可能触发 OOM；`trimToSize` 后列表若还要继续写就白裁了；这些都与 #15 HashMap 第 15 题的 `N/0.75+1` 预估容量公式是同一类"用空间换拷贝次数"的工程直觉。反直觉点：**"空 ArrayList 不占数组"是 JDK 7 之后的事**（JDK 8 又进一步把"哪种空"拆成两个常量），说明 JVM 连空的类型都要区分；把 `new ArrayList<>(0)` 当成"更省的默认构造"是错的，它只是走了另一条首次扩容路径。
- 评分：❌ 只答"传初始容量能避免扩容" 3 / ⭕ 知预分配说不清懒分配与两个空常量 6 / ✅ 三者职责 + 版本演进 + trimToSize 的 modCount + 工程边界 10

**6. `RandomAccess` 标记接口有什么用？为什么 LinkedList 不实现它？【P6】**
- 高分回答：因为"按下标 `get(i)` 是 O(1) 还是 O(n)"无法从 `List` 接口本身看出，所以 JDK 用 **`RandomAccess` 空标记接口**给算法提供分派依据：`Collections.binarySearch`、`shuffle`、`reverse`、`fill`、`copy` 等工具方法内部判 `list instanceof RandomAccess`，是则走下标循环，否则走 `ListIterator` 顺序遍历，避免对链表做 O(n²) 的下标访问。`ArrayList`、`Vector`、`CopyOnWriteArrayList` 实现它，`LinkedList` 不实现。这是标记接口（marker interface）的经典用例，与 `Serializable`、`Cloneable` 同族；它**不带任何方法**，纯靠类型判断传递"实现具备何种性能特征"的元数据。边界：标记是**实现者的承诺**，自定义 List 可以谎报；`Collections` 只按标记分派，不做实测；JDK 21 的 JEP 431 也在文本里点名"List 支持下标访问会让不支持索引的结构出现 O(n) 索引访问"，正是这个标记存在意义的另一种表述（第 1 题）。反直觉点：**"LinkedList 不实现 RandomAccess"不是遗漏，而是它唯一诚实的自述**——接口层面它确实提供了 `get(int)`，但用性能标记告诉所有工具方法"别按 O(1) 用我"；这也是为什么 JEP 431 会说把 List 当通用序列接口是"延续 LinkedList 的错误"。
- 评分：❌ 没听过 RandomAccess 3 / ⭕ 知名词说不清分派与 O(n²) 6 / ✅ 标记接口语义 + 工具方法分派 + 实现类清单 + JEP 431 呼应 + 承诺可谎报边界 10

**7. `Arrays.asList`、`List.of`、`List.copyOf`、`Collections.unmodifiableList` 四者有何不同？【P6】**
- 高分回答：因为"**能不能改 / 改动会不会传导 / 允不允许 null**"三个维度各不相同，所以这四个常被当作"造个只读 List"的 API 其实不能互换：
  - **`Arrays.asList(arr)`**（JDK 1.2）：返回**固定大小的数组视图**，`set` 可用、`add/remove` 抛 `UnsupportedOperationException`，且与原数组**双向联动**（改 list 改数组、改数组也改 list）；允许 null；底层是 `java.util.Arrays$ArrayList`，不是 `java.util.ArrayList`。
  - **`List.of(...)`**（**JDK 9，JEP 269 便利工厂**）：真正**不可变**，`add/set/remove` 全抛 UOE，**拒绝 null**（构造时即 NPE），不与原数组联动；`List.of()` 返回共享的不可变空实例。
  - **`List.copyOf(coll)`**（**JDK 10**）：做**防御性拷贝**，若源本身已是不可变工厂产物可能直接返回原实例；同样**拒绝 null**、不可变。
  - **`Collections.unmodifiableList(list)`**：只是**不可修改视图/包装器**，底层 list 变了它会跟着变（不是快照），且允许 null（取决于底层）。
  实测（JDK 11，`CollectionSelectionDemo`）：`① asList.set 后原数组[0]=A`、`① add 抛 UnsupportedOperationException`、`③ List.of add 抛 UnsupportedOperationException`、`③ List.of(null) 抛 NullPointerException`。边界：`Set.of`/`Map.of` 同族且同样拒绝 null；`Collections.emptyList()` 也是不可变但允许不含 null 的空语义；给外部返回集合时用 `List.copyOf` 才是真正的防御性拷贝，用 `unmodifiableList` 包一层仍会被内部修改"穿透"。反直觉点：**"抛 UOE"不等于"不可变"**——`Arrays.asList` 和 `unmodifiableList` 都可能在你眼皮底下被 `set` 或底层引用改掉；只有 `List.of`/`List.copyOf` 的不可变是"内容永不变化"，而 `unmodifiableList` 只是"通过我不能改"。这是 API 返回防御里最常见的一处误判。
- 评分：❌ 把四者都当"只读 List" 3 / ⭕ 知两三种说不清三维度 6 / ✅ 四者逐项 + 版本 + 实测 + 防御性拷贝边界 + UOE≠不可变 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. `subList()` 为什么是视图？原列表结构性修改后会发生什么？【P7】**
- 高分回答：因为 `ArrayList.subList` 返回的是带 `offset` 与父引用、`modCount` 快照的 **`SubList` 视图**而非拷贝，所以两边改动**互相可见**（`sub.set(0,"B")` 直接写回父数组），且视图自己维护一份 `expectedModCount = 父.modCount`。一旦父列表发生结构性修改（`add`/`remove`/扩容触发的 modCount 变化），视图随后任何操作都会在 `checkForComodification()` 上抛 `ConcurrentModificationException`——**注意这与"另一个线程并发修改"无关，单线程顺序操作也能触发**。实测（JDK 11）：`② 改 sub 后 base=[a, B, c, d]`、`② 结构性修改后读 sub 抛 ConcurrentModificationException`。正确用法：把 `subList` 当**临时操作窗口**（如 `list.subList(a,b).clear()` 批量删区间），用完即弃；要长期持有就 `List.copyOf(sub)` 或 `new ArrayList<>(sub)` 做拷贝。边界：`subList` 的 `set` 不是结构性修改、不增 modCount，故不触发 CME；而 `subList` 自身 `add` 会同时改父，属于结构性修改；"视图"语义与 `Arrays.asList` 的"数组视图"是两种不同的联动链（第 7 题）。反直觉点：**fail-fast 在这里是"单线程自己把自己坑了"**——大多数人把 CME 和多线程并发绑定，而 `subList` 是 JMM/线程无关、纯 API 契约层面的检查点失效；与《Fail-Fast面试评分指南》的 `modCount` best-effort 机制同源但触发路径完全不同。
- 评分：❌ 以为 subList 是拷贝 3 / ⭕ 知视图说不清 modCount 检查 6 / ✅ 视图结构 + 双向联动 + 单线程 CME + 实测 + 正确用法 + set 边界 10

**9. fail-fast 在迭代中"有时不抛"是怎么回事？`Iterator.remove` 为什么合法？【P7】**
- 高分回答：因为迭代器只在**检查点**（`next()` 前的 `checkForComodification()`、`Iterator.remove` 等）比对 `expectedModCount` 与 `modCount`，而 `hasNext()` 只判 `cursor != size` **不检查 modCount**，所以"删掉倒数第二个元素"会让 `cursor` 恰好等于新的 `size`，循环直接结束，结构性修改从未被检查到——**这不抛异常，也不代表操作安全**。`Iterator.remove()` 之所以合法，是因为它在删除后主动同步 `expectedModCount = modCount`，是唯一被契约允许的迭代中结构性修改；`ListIterator` 的 `add/set` 同理。实测（JDK 11，`CollectionSelectionDemo`，`[a,b,c]`）：`④ 删倒数第二个未抛异常（hasNext 不检查 modCount，best-effort 反例）`、`④ 删第一个抛 ConcurrentModificationException`、`④ Iterator.remove 后=[a, c]`。工程结论：遍历中要删就用 `Iterator.remove()` / `removeIf` / 先收集后批量 `removeAll`，别靠"上次没抛"当保证；`CopyOnWriteArrayList` 的迭代器走快照语义，迭代期写入不抛 CME 但**本轮看不到新元素**（实测 `⑦ COW 迭代中 add 未抛异常，本轮看到=ab 迭代后 size=4`）。边界：`modCount` 非 volatile、无锁，故 fail-fast 是 **best-effort 调试辅助而非并发契约**；完整机制见《Fail-Fast面试评分指南》，此处只作选型联动。反直觉点：**"没抛 CME"比"抛了 CME"更危险**——抛了起码把 bug 暴露在当场，没抛时列表已被悄悄改过、后续逻辑基于脏状态继续跑；这也是为什么 Javadoc 明确写 fail-fast 行为"不能用于保证正确性"。
- 评分：❌ 以为遍历中删除必抛 3 / ⭕ 知 Iterator.remove 说不清检查点 6 / ✅ hasNext 不检查 + 两种情形实测 + remove 同步 modCount + COW 快照 + best-effort 边界 10

**10. 线程安全的 List 有哪几条路线？`CopyOnWriteArrayList` 适合什么场景？【P7】**
- 高分回答：因为"**读多写少 / 写多 / 迭代期是否允许修改**"三者诉求冲突，所以没有通吃方案，按维度选：① **`Vector`**（JDK 1.0）：方法级 `synchronized`，全表串行、并发度 1，遗留兼容价值；② **`Collections.synchronizedList(list)`**：包装器把所有方法委托给同一把锁，**迭代仍需手动 `synchronized(list)`**，否则同样 CME；且 null 行为由底层决定；③ **`CopyOnWriteArrayList`**（JDK 5，JUC）：写时复制整个数组 + volatile 引用切换，**读完全无锁**，迭代器持有创建时的数组快照（弱一致），迭代期写入不抛 CME 但看不到新元素（第 9 题实测）；适合**读极多、写极少、元素量不大**的监听器列表/白名单/配置缓存。④ 写多场景压根不该用并发 List——用 `ConcurrentHashMap` 的键视图、`ConcurrentLinkedQueue`/`ArrayBlockingQueue`，或外部同步 + 普通 ArrayList。边界：COW 每次写 O(n) 拷贝且内存瞬时翻倍，`add` 频繁时是灾难；它的"线程安全"是**迭代器弱一致**，不提供跨方法复合操作的原子性（`contains` 后 `add` 仍是竞态，与 #16 CHM 的 `containsKey+put` 同构）；`synchronizedList` 的"线程安全"也只到单次方法调用。反直觉点：**COW 迭代器不抛 CME 不是"更强的一致保证"，而是"更弱的一致保证"**——它靠放弃实时性换来了不抛异常；把它当成"更好的 synchronizedList"用在写多场景，会同时付出拷贝开销和脏读双重代价。
- 评分：❌ 只答"用 Vector 或加 synchronized" 3 / ⭕ 知 COW 说不清快照与写代价 6 / ✅ 四路线 + 迭代边界 + 快照弱一致 + 复合竞态 + 场景选型 10

**11. `equals/hashCode` 契约如何影响 List 的 `contains` / `remove(Object)`？【P7】**
- 高分回答：因为 `List` 的 `contains(o)`、`indexOf(o)`、`remove(Object)` 走的是**线性扫描 + `equals` 比较**（`o==null ? e==null : o.equals(e)` 一类判据），而 `Set`/`Map` 走 `hashCode` 分桶，所以两类结构对 `equals/hashCode` 契约的敏感度完全不同：List 只要求 `equals` 正确（`hashCode` 不参与），但**每次查找 O(n)**；自定义元素类只重写 `equals` 不重写 `hashCode` 在 ArrayList 里能正常工作，一旦放进 `HashSet`/`HashMap` key 就会"存得进取不出"。反向的坑更常见：**把可变对象放进 HashSet / 当 HashMap key**，参与 `hashCode` 的字段改了就再也命中不了（#15 HashMap 第 14 题的可变 key 泄漏链），而 List 因为不做哈希分桶没有这条问题。String 之所以是理想的 Map key 与 List 元素，正因为不可变 + `hashCode` 缓存（与 #1 String 第 7 题联动）。边界：`ArrayList.remove(int)` 与 `remove(Object)` 是重载，`list.remove(1)` 删的是**下标 1**、`list.remove(Integer.valueOf(1))` 才是删元素，整数类型时会静默选错；`List.of`/`Set.of` 的不可变集合仍靠 `equals/hashCode` 判重。反直觉点：**"equals/hashCode 必须一起重写"这条铁律在 List 里其实不成立**——它是 Set/Map 的契约要求；能说清"为什么 List 可以只重写 equals"，比背一百遍"必须同时重写"更能证明真懂集合体系，而不是背书。
- 评分：❌ 以为 List 也靠 hashCode 查找 3 / ⭕ 知线性扫描说不清重载与跨结构差异 6 / ✅ equals 判据 + O(n) + Set/Map 对照 + 可变 key 联动 + remove 重载陷阱 10

### 第四层：实战应用【照妖镜区】

**12. `toArray()` 与 `toArray(new T[0])` 有什么区别？【P6】**
- 高分回答：因为二者**返回数组的运行时类型**不同，所以混用会踩 `ArrayStoreException` 或 `ClassCastException`：`toArray()` 返回 `Object[]`（即使源是 `List<String>`，也不能强转成 `String[]`）；`toArray(new String[0])` 返回 `String[]`，把元素按实际类型填入，是拿具体类型数组的标准写法。实测（JDK 11）：`⑤ toArray() 类型=Object[] toArray(new String[0]) 类型=String[]`。JDK 11 起 `Collection.toArray(IntFunction<T[]> generator)` 又提供了 `list.toArray(String[]::new)` 写法，语义等价更简洁；传 `new String[list.size()]`  historically 可复用传入数组，但现代 JVM 里 `new T[0]` 往往同样快甚至更快（零长数组分配与逃逸分析优化），不必为"省一次分配"手动算长度。边界：JDK 8 的 `ArrayList(Collection)` 构造器里有 `if (elementData.getClass() != Object[].class) elementData = Arrays.copyOf(...)` 的兼容处理，正是因为某些集合的 `toArray()` 可能不返回 `Object[]`（JDK-6260652），这是 `Arrays.asList` 之类视图与自定义集合的历史坑。反直觉点：**`toArray(new String[0])` 里的"0"不是"数组长度为 0 所以没用"**——传入数组主要用来告诉 JVM 目标组件类型，长度只是初始容量提示；把它改成 `new String[size]` 并不必然更快，这类"看起来省了分配"的微优化在 modern HotSpot 上经常是负收益。
- 评分：❌ 以为两者都能强转 3 / ⭕ 知类型不同说不清 generator 与性能 6 / ✅ 运行时类型 + 实测 + IntFunction 写法 + 历史兼容坑 + 长度微优化边界 10

**13.【综合场景题】读下面实测通过的代码，回答四问。【P7】**

> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；可重复运行，输出稳定；⑥ 段耗时数值随机器与调度浮动，只看量级）

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.ConcurrentModificationException;
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

/** 集合选型机制演示：Arrays.asList / subList 视图 / List.of 不可变 /
 *  迭代中删除与 fail-fast / toArray / ArrayList 与 LinkedList 的访问与插入量级 /
 *  CopyOnWriteArrayList 快照迭代。
 *  ⑥ 段耗时数值随机器与调度浮动，只看量级，不看具体数字。 */
public class CollectionSelectionDemo {

    public static void main(String[] args) {
        // ① Arrays.asList 是固定大小的数组视图，set 可用、add 不可用，且与原数组联动
        String[] arr = {"a", "b", "c"};
        List<String> asList = Arrays.asList(arr);
        asList.set(0, "A");
        System.out.println("① asList.set 后原数组[0]=" + arr[0]);
        try {
            asList.add("d");
            System.out.println("① add 成功（不应出现）");
        } catch (UnsupportedOperationException e) {
            System.out.println("① add 抛 UnsupportedOperationException");
        }

        // ② subList 是视图，改动互相可见；原 list 结构性修改后再用 subList 触发 fail-fast
        List<String> base = new ArrayList<>(Arrays.asList("a", "b", "c", "d"));
        List<String> sub = base.subList(1, 3);
        sub.set(0, "B");
        System.out.println("② 改 sub 后 base=" + base);
        base.add("e");
        try {
            System.out.println("② 结构性修改后读 sub=" + sub.get(0) + "（不应出现）");
        } catch (ConcurrentModificationException e) {
            System.out.println("② 结构性修改后读 sub 抛 ConcurrentModificationException");
        }

        // ③ List.of 不可变且拒绝 null
        List<String> immutable = List.of("x", "y");
        try {
            immutable.add("z");
            System.out.println("③ add 成功（不应出现）");
        } catch (UnsupportedOperationException e) {
            System.out.println("③ List.of add 抛 UnsupportedOperationException");
        }
        try {
            List.of("x", null);
            System.out.println("③ 含 null 构造成功（不应出现）");
        } catch (NullPointerException e) {
            System.out.println("③ List.of(null) 抛 NullPointerException");
        }

        // ④ fail-fast 是 best-effort：删掉"倒数第二个"时 hasNext() 不再检查 modCount，反而不抛；
        //    删第一个元素则下一轮 next() 的检查点必然抛 CME；Iterator.remove 是唯一合法删除
        List<String> it = new ArrayList<>(Arrays.asList("a", "b", "c"));
        try {
            for (String s : it) {
                if ("b".equals(s)) it.remove(s);   // 倒数第二个
            }
            System.out.println("④ 删倒数第二个未抛异常（hasNext 不检查 modCount，best-effort 反例）");
        } catch (ConcurrentModificationException e) {
            System.out.println("④ 删倒数第二个抛 ConcurrentModificationException（不应出现）");
        }
        List<String> itFirst = new ArrayList<>(Arrays.asList("a", "b", "c"));
        try {
            for (String s : itFirst) {
                if ("a".equals(s)) itFirst.remove(s);  // 第一个
            }
            System.out.println("④ 删第一个未抛异常（不应出现）");
        } catch (ConcurrentModificationException e) {
            System.out.println("④ 删第一个抛 ConcurrentModificationException");
        }
        List<String> it2 = new ArrayList<>(Arrays.asList("a", "b", "c"));
        for (Iterator<String> i = it2.iterator(); i.hasNext(); ) {
            if ("b".equals(i.next())) i.remove();
        }
        System.out.println("④ Iterator.remove 后=" + it2);

        // ⑤ toArray 两种写法
        List<String> src = Arrays.asList("a", "b");
        Object[] objArr = src.toArray();
        String[] strArr = src.toArray(new String[0]);
        System.out.println("⑤ toArray() 类型=" + objArr.getClass().getSimpleName()
                + " toArray(new String[0]) 类型=" + strArr.getClass().getSimpleName());

        // ⑥ 随机访问与头插的量级差异（数值随环境浮动，只看量级）
        int n = 20000;
        List<Integer> al = new ArrayList<>();
        List<Integer> ll = new LinkedList<>();
        for (int i = 0; i < n; i++) { al.add(i); ll.add(i); }
        long t1 = System.nanoTime();
        long sumA = 0;
        for (int i = 0; i < n; i++) sumA += al.get(i);
        long alGet = System.nanoTime() - t1;
        long t2 = System.nanoTime();
        long sumL = 0;
        for (int i = 0; i < n; i++) sumL += ll.get(i);
        long llGet = System.nanoTime() - t2;
        long t3 = System.nanoTime();
        LinkedList<Integer> head = new LinkedList<>();
        for (int i = 0; i < n; i++) head.addFirst(i);
        long llHead = System.nanoTime() - t3;
        System.out.println("⑥ 随机访问 ArrayList=" + alGet / 1_000_000 + "ms LinkedList=" + llGet / 1_000_000
                + "ms；LinkedList 头插 " + n + " 次=" + llHead / 1_000_000 + "ms（和相同=" + (sumA == sumL) + "）");

        // ⑦ CopyOnWriteArrayList 迭代期写入不抛 CME（快照弱一致）
        List<String> cow = new CopyOnWriteArrayList<>(Arrays.asList("a", "b"));
        StringBuilder seen = new StringBuilder();
        for (String s : cow) {
            seen.append(s);
            cow.add("c");
        }
        System.out.println("⑦ COW 迭代中 add 未抛异常，本轮看到=" + seen + " 迭代后 size=" + cow.size());
    }
}
```

  四问：① ①/③ 段都抛 `UnsupportedOperationException`，两者性质有何不同？② ② 段单线程顺序操作为何抛 CME？③ ④ 段删"倒数第二个"不抛、删"第一个"抛，说明 fail-fast 的什么性质？④ ⑥ 段量级差距与 ⑦ 段"本轮只看到 ab"分别支持什么选型结论？
- 高分回答：实测输出（连跑 3 次稳定，仅 ⑥ 的毫秒数浮动）：`① asList.set 后原数组[0]=A`、`① add 抛 UnsupportedOperationException`、`② 改 sub 后 base=[a, B, c, d]`、`② 结构性修改后读 sub 抛 ConcurrentModificationException`、`③ List.of add 抛 UnsupportedOperationException`、`③ List.of(null) 抛 NullPointerException`、`④ 删倒数第二个未抛异常（hasNext 不检查 modCount，best-effort 反例）`、`④ 删第一个抛 ConcurrentModificationException`、`④ Iterator.remove 后=[a, c]`、`⑤ toArray() 类型=Object[] toArray(new String[0]) 类型=String[]`、`⑥ 随机访问 ArrayList=1~2ms LinkedList=146~161ms；LinkedList 头插 20000 次=2~3ms（和相同=true）`、`⑦ COW 迭代中 add 未抛异常，本轮看到=ab 迭代后 size=4`。① 两者只是**症状相同、性质相反**：`Arrays.asList` 是固定大小的**数组视图**，`set` 可用、改动与原数组双向联动（① 段 `set` 后 `arr[0]` 变 A 就是证据），只是 `add/remove` 被禁；`List.of`（JDK 9）是**真正不可变且拒绝 null**，任何 `add/set/remove` 都禁、也不与任何底层数组联动。② `subList` 是带 `modCount` 快照的**视图**，`sub.set` 直接写回父数组故 `base=[a, B, c, d]`；随后 `base.add("e")` 是结构性修改使父 `modCount` 变化，视图下次操作 `checkForComodification()` 失败——**与多线程无关，纯单线程契约失效**（第 8 题）。③ 说明 fail-fast 是 **best-effort 检查点比对**：`hasNext()` 只判 `cursor != size` 不查 `modCount`，删倒数第二个后 `cursor` 恰等于新 `size`，循环退出前没有检查点，故不抛；删第一个则下一轮 `next()` 必查并抛；`Iterator.remove()` 因同步 `expectedModCount = modCount` 而合法（第 9 题）。④ ⑥ 段说明"按下标随机访问"上 ArrayList 与 LinkedList 差约两个数量级， LinkedList 的 O(1) 头插只在**已知端点**时成立，而 List 接口的下标语义恰恰是它的错误（JEP 431 原文）；⑦ 段说明 COW 迭代器是**创建时快照**，迭代期写入不抛 CME 也不被本轮看到（本轮 `ab`、迭代后 `size=4`），只适合读极多写极少，且 `contains+add` 这类复合操作仍非原子。反直觉点：**这段代码里"抛了异常"的三处反而是最安全的**（UOE/CME 都把契约破坏暴露在当场），真正危险的是两处"没抛"——④ 的静默通过和 ⑦ 的静默脏读；选型时把"不抛异常"当成"更强保证"，是最典型的定级分水岭。
- 评分：❌ 四问看不出 3 / ⭕ 答出 2~3 问 6 / ✅ 四问全对 + 实测输出 + 视图/不可变区分 + 检查点推演 + best-effort 与快照的选型含义 10

**14.【综合场景题】批量导入 / 本地缓存 / 消息队列 / 对外返回集合，逐一列出集合选型隐患与修复方式。【P7】**
- 高分回答：因为"规模已知、是否共享、是否要防御、两端还是随机"四个约束在不同场景里组合不同，所以选型链要逐场景给：① **批量导入**：`new ArrayList<>(expectedSize)` 预分配避免反复扩容拷贝（第 4、5 题），元素用不可变业务 ID 或正确重写 `equals/hashCode` 的 DTO（第 11 题），去重优先 `HashSet`/`LinkedHashSet` 而非 `list.contains` 的 O(n²)；② **本地缓存**：需要 LRU 用 `LinkedHashMap(accessOrder=true)` 而非自己用 List 维护顺序（#15 HashMap 第 17 题），需要过期/容量上限上 Caffeine；对外暴露时用 `List.copyOf` 做防御性拷贝，别返回 `unmodifiableList` 视图让内部修改穿透（第 7 题）；③ **消息队列/栈**：用 `ArrayDeque`（循环数组，无节点开销、拒绝 null），不要顺手 `new LinkedList()`；跨线程用 `ArrayBlockingQueue`/`ConcurrentLinkedQueue` 等专门队列（#24 线程池的 `BlockingQueue` 联动）；④ **读多写少的监听器/白名单**：`CopyOnWriteArrayList`，但要评估写时 O(n) 拷贝与快照弱一致（第 10 题）；⑤ **对外返回**：`List.copyOf`/`List.of` 给不可变快照，`toArray(new T[0])` 给数组（第 12 题）；⑥ **迭代中删除**：`Iterator.remove`/`removeIf`/先收集后 `removeAll`，别依赖"上次没抛 CME"（第 9 题）；⑦ **虚拟线程/Java 21**：`SequencedCollection` 的 `getFirst/getLast/reversed()` 让 List/Deque/LinkedHashSet 统一了端点操作（第 16 题），但集合本身不因虚拟线程变线程安全，海量虚拟线程共享写仍要并发容器。反直觉点：**这些事故里没有一起是"选错了数据结构导致性能差"**——全是"把视图当快照、把 best-effort 当保证、把包装器当防御、把 List 当队列"这类**契约误读**；能按契约维度而不是按 API 名字做 code review，才是 P7+ 的工程能力。
- 评分：❌ 只答"用 ArrayList、别用 Vector" 3 / ⭕ 列 2~3 处 6 / ✅ 七类场景 + 每处修复 + 契约维度归因 + 版本联动 10

### 第五层：开放深潜【P7+ 区分度】

**15. 数组协变与泛型不变有什么区别？为什么这条会影响集合选型？【P7】**
- 高分回答：因为**数组是协变且 reifiable（运行期持有元素类型）**，而**泛型是不变且被擦除**，所以两者对类型安全的处理哲学完全相反：`String[]` 是 `Object[]` 的子类型，故 `Object[] oa = new String[1]; oa[0] = 1;` 编译通过、运行期抛 `ArrayStoreException`（数组在每次写入时做运行期类型检查）；而 `List<String>` **不是** `List<Object>` 的子类型，想互转只能编译期报错或靠通配符 `List<? extends Object>` 过渡。这条差异正是 **"不能创建泛型数组 `new List<String>[10]`"** 的根因：数组协变 + 运行期类型检查，与泛型擦除后"运行期不知道 T"直接冲突，若允许就能借数组协变绕过泛型检查、把 `List<Integer>` 塞进 `List<String>[]`，把编译期错误推迟成运行期 `ClassCastException`（与 #2 Java泛型第 6 题联动）。工程后果：需要"泛型容器 + 数组语义"时只能用 `ArrayList`（内部 `Object[]`，靠编译器插入 `checkcast` 保证类型）、`(T[]) new Object[n]` 强转并配 `@SuppressWarnings`，或传 `Class<T>` 用 `Array.newInstance` 造真正带类型的数组；`toArray(new String[0])` 也正是靠"传入数组提供运行时组件类型"来绕开擦除（第 12 题）。边界：**基本类型数组不协变**（`int[]` 不是 `Object[]` 的子类型，但它是 `Object` 的子类型）；泛型不变只在"无通配符"时成立，`? extends`/`? super` 提供受控的型变（PECS）。反直觉点：**数组的"运行期类型检查"看起来比泛型更安全，实际上正是它让泛型数组不可能实现**——一个为了安全而存在的机制，与另一个为了兼容而存在的机制（擦除）撞在一起，产生了 Java 类型系统里最著名的那块补丁；理解这条，才能解释 `ClassCastException`、`ArrayStoreException`、`heap pollution` 三种异常各自的来源。
- 评分：❌ 只答"数组协变、泛型不变" 3 / ⭕ 知名词说不清 reifiable 与泛型数组禁令 6 / ✅ 两条哲学 + ArrayStoreException + 泛型数组禁令因果 + 三种工程变通 + 边界 10

**16. Java 21 的 `SequencedCollection`（JEP 431）对 List/Deque 体系改了什么？【P7】**
- 高分回答：因为"**有确定遇到顺序**"这一共性此前散落在 List、Deque、SortedSet、LinkedHashSet、LinkedHashMap 各自不一致的 API 里（`get(0)`、`getFirst`、`descendingSet`…），所以 **JEP 431（Java 21 正式）** 新增三个接口统一它：`SequencedCollection`（`reversed()` 返回逆序**视图**、`addFirst/addLast/getFirst/getLast/removeFirst/removeLast`）、`SequencedSet`（协变 `reversed()`，`LinkedHashSet.addFirst` 对已存在元素是**移动到相应位置**）、`SequencedMap`（`reversed()`、`sequencedKeySet/Values/EntrySet`、`putFirst/putLast`，对 LinkedHashMap 有重定位语义）。体系改造：**`List` 与 `Deque` 的直接父接口改为 `SequencedCollection`**，`SortedSet`→`SequencedSet`、`SortedMap`→`SequencedMap`，`LinkedHashSet`/`LinkedHashMap` 分别追加实现；`Collections` 新增三个 `unmodifiableSequencedXxx` 包装器。契约细节：`add*/remove*` 是**可选操作**（主要照顾不可变集合），`get*/remove*` 在空集合抛 `NoSuchElementException`；`reversed()` 是视图，对原集合的修改在视图可见、对视图的写穿透回原集合；`SequencedCollection` **不定义 `equals/hashCode`**（子接口定义冲突）；`SortedSet` 这类按比较排序的集合，`addFirst/addLast` 可抛 UOE。边界：这是**接口层的体系整理**，不改变 ArrayList/LinkedList 的实现与复杂度，也不影响既有 `get(int)`；与 #36 Java21 指南的序列集合考点同一条。反直觉点：**JEP 431 的备选方案讨论里明确写了"把 List 当通用序列接口会让不支持索引的结构出现 O(n) 索引访问， perpetuating the mistake of LinkedList"**——官方在 JEP 文本里点名批评了 LinkedList 的设计，这比任何性能博客都更能终结"增删多用 LinkedList"的争论，也呼应第 1、6 题的 `RandomAccess` 分派。
- 评分：❌ 不知 JEP 431 3 / ⭕ 知 reversed() 说不清体系改造与契约细节 6 / ✅ 三接口 + 父接口调整 + 视图/可选操作/空集合异常 + 官方评价 + 边界 10

**17. 集合框架的版本演进主线怎么串？哪些是"改语义"、哪些只是"加 API"？【P7】**
- 高分回答：因为集合框架二十多年里"接口契约层 / 实现层 / 纯 API 增补"三个层次的改动频率与影响面完全不同，所以必须按版本与性质分两类，不能笼统说"每代都在改"：按版本与性质分两类。**改语义/改实现**：JDK 1.2 引入集合框架（ArrayList/LinkedList/HashMap/HashSet/Vector 遗留）；**JDK 5** 泛型（JSR-14，擦除）、`for-each`、`CopyOnWriteArrayList`/`ConcurrentHashMap`（JSR-166，还有 `ArrayBlockingQueue` 等）、`ListIterator` 体系完善；**JDK 6** 加入 `Deque`/`ArrayDeque`（@since 1.6）；**JDK 7** ArrayList 扩容公式由 `(old*3)/2+1` 改为 `old + (old>>1)`（第 4 题）、并引入**懒分配**（无参构造指向共享空数组、首次 `add` 才扩到 10，第 5 题）；**JDK 8** 引入 `removeIf`、`replaceAll`、`sort`、`Collections` 的流式配套（`Collection.stream()` 经默认方法）、把空数组拆成 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA`/`EMPTY_ELEMENTDATA` 两个常量以区分两种空（第 5 题）、`Map` 默认方法族（`computeIfAbsent` 等，#16 CHM 第 20 题）；**JDK 9（JEP 269）** `List.of/Set.of/Map.of` 不可变工厂（拒绝 null）、`ArrayList` 等内部实现调整；**JDK 10** `List.copyOf/Set.copyOf/Map.copyOf`；**JDK 21（JEP 431）** 序列集合三接口，改的是**接口层级**（List/Deque 的直接父接口），属于"体系整理"。**只加 API 不改语义**：`Collections.unmodifiableXxx`（1.2）、`Arrays.asList`（1.2）、`Collections.emptyList`、JDK 11 的 `Collection.toArray(IntFunction)`（第 12 题）、各版本便利方法。边界：**泛型（JDK 5）是集合框架史上唯一一次"编译期语义大改"**，它把 `List` 变成 `List<E>` 并靠擦除保持字节码兼容；JEP 431 虽然改了父接口，但对现有源码**二进制兼容**，属于体系整理而非语义重写。反直觉点：**"Java 集合框架从 1.2 就没变过"和"每代都在改"其实都对，取决于看哪一层**——API 契约层（泛型、序列集合）改动很少但每次影响巨大，实现层（扩容公式、懒分配、不可变工厂内部）几乎每代都在调，而复杂度与选型结论基本稳定；能把这三层分开讲，才不会把"JDK 9 加了 List.of"说成"集合框架重写了"。
- 评分：❌ 只答"JDK 9 加了 List.of" 3 / ⭕ 知两三个版本说不清层次 6 / ✅ 完整版本链 + 改语义/加 API 二分 + 泛型与 JEP 431 定性 + 三层视角 10

**18. 把集合选型与泛型、HashMap、String、JMM、并发体系串起来，给出团队级使用规范。【P7】**
- 高分回答：**体系联动**——① **与 #2 Java泛型**：擦除决定了"不能 `new T[]`、不能 `instanceof List<String>`、不能按泛型重载"，所以 `ArrayList` 内部用 `Object[]` + 编译器 `checkcast`，`toArray(new T[0])` 靠传入数组提供运行时类型（第 12、15 题）；PECS 决定 `Collections.copy` 这类 API 的通配符方向。② **与 #15 HashMap / #16 CHM**：`contains`/去重靠哈希分桶而非 `equals` 线性扫描（第 11 题）；`HashMap` 的预估容量 `N/0.75+1` 与 ArrayList 预分配是同一类工程直觉；可变 key 泄漏链是 List 没有、Map 独有的坑；CHM 的 `size()` 近似与 `containsKey+put` 复合竞态，与 COW 的弱一致是同一族"别把复合操作当原子"的告诫（第 10 题）。③ **与 #1 String**：不可变 + `hashCode` 缓存让 String 既是理想 Map key 又是 `equals` 比较的稳定元素；`List.of` 拒绝 null 与 CHM 拒绝 null 同源（避免 null 歧义）。④ **与 #30 JMM**：`ArrayList` 字段无 volatile/无锁，跨线程共享写是**数据竞争**；`CopyOnWriteArrayList` 靠 volatile 数组引用切换建立 happens-before，`synchronizedList` 靠监视器锁规则，`ConcurrentHashMap` 靠 volatile + CAS——选哪种线程安全 List 本质是选哪条 hb 边界。⑤ **与 #24 线程池 / #22 AQS**：`BlockingQueue` 是 `ThreadPoolExecutor` 的任务通道，`LinkedBlockingQueue`/`ArrayBlockingQueue` 的取舍正是"链表节点 vs 循环数组"这一主题在并发域的复现。**团队规范**：默认 `ArrayList` 并预分配；两端操作用 `ArrayDeque`；去重/键值用哈希族且元素不可变；对外返回用 `List.copyOf`；迭代中删除用 `Iterator.remove`/`removeIf`；共享写显式选并发容器并注明一致性语义；禁止把 `Arrays.asList`/`subList` 结果长期持有；禁止用 `==` 比较元素、用 `synchronized("字面量")` 当锁（#19 synchronized 第 11 题）。反直觉点：**"集合选型"从来不是数据结构题，而是契约题**——复杂度只决定快慢，真正造成线上事故的是视图/快照、null 策略、一致性语义、复合操作原子性这四条契约；把它们写进规范并能在 review 里指出"这里返回的是视图不是快照"，比背出所有类的复杂度表更接近 P7+。
- 评分：❌ 说不清联动 3 / ⭕ 能连 2~3 条 6 / ✅ 五条联动 + 团队规范七条 + 契约题定性 + 跨指南对照 10

## 三、面试打分记录表（满分 180）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 两者结构与复杂度维度 | P5 |  |  |
| 概念 | 2 | 接口契约与多角色 | P5 |  |  |
| 概念 | 3 | 六步选型决策链 | P5 |  |  |
| 机制 | 4 | 扩容 1.5 倍与版本公式 | P6 |  |  |
| 机制 | 5 | 预分配/懒分配/trimToSize | P6 |  |  |
| 机制 | 6 | RandomAccess 标记接口 | P6 |  |  |
| 机制 | 7 | 四种只读/固定大小 API | P6 |  |  |
| 底层 | 8 | subList 视图与 CME | P7 |  |  |
| 底层 | 9 | fail-fast 检查点与 COW 快照 | P7 |  |  |
| 底层 | 10 | 线程安全 List 四路线 | P7 |  |  |
| 底层 | 11 | equals/hashCode 契约影响 | P7 |  |  |
| 实战 | 12 | toArray 两种写法 | P6 |  |  |
| 实战 | 13 | 综合代码题 | P7 |  |  |
| 实战 | 14 | 综合场景题 | P7 |  |  |
| 开放 | 15 | 数组协变 vs 泛型不变 | P7 |  |  |
| 开放 | 16 | JEP 431 序列集合 | P7 |  |  |
| 开放 | 17 | 版本演进与层次 | P7 |  |  |
| 开放 | 18 | 体系联动与团队规范 | P7 |  |  |
| **合计** |  |  |  | **/180** |  |

**关键拉分项**：第 1、7、9、13、16 题——最能区分"背过集合八股"和"懂契约、版本与生产治理"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 增删多就用 LinkedList | ❌ 仅"已知节点/头尾"时 O(1)；按下标 add(i,x) 先 O(n) 定位，实测随机访问差约两个数量级；JEP 431 官方称其下标语义是 "mistake of LinkedList" |
| LinkedList 的 get(i) 是 O(log n) | ❌ 双向链按距离从 head 或 tail 逐跳，O(n)；故不实现 RandomAccess |
| RandomAccess 是空接口所以没用 | ❌ 标记接口，Collections.binarySearch/shuffle/reverse 按 instanceof 分派，避免链表 O(n²) |
| ArrayList 扩容一直是 1.5 倍 | ❌ JDK 6 及以前 (old*3)/2+1，JDK 7 起 old+(old>>1)，JDK 17 起 ArraysSupport.newLength；上限 JDK 8/11 为 ArrayList.MAX_ARRAY_SIZE，JDK 17 起为 ArraysSupport.SOFT_MAX_ARRAY_LENGTH（同值）；容量序列 0→10→15→22→33→49 |
| JDK 官方解释过 1.5 倍的原因 | ❌ 源码与 javadoc 都没解释；能讲清"摊还成本 vs 空间浪费"即可，别编造官方理由 |
| new ArrayList<>() 立刻分配 10 长度数组 | ❌ JDK 7 起懒分配（共享空数组、首次 add 才扩到 10）；JDK 8 起拆成 DEFAULTCAPACITY_EMPTY_ELEMENTDATA / EMPTY_ELEMENTDATA 两个常量区分两种空 |
| ArrayDeque 是 JDK 5 随 JSR-166 一起加的 | ❌ Deque/ArrayDeque 是 JDK 6（@since 1.6）；JDK 5 的 JSR-166 给的是 CHM/COW/ArrayBlockingQueue 等 |
| ArrayList 懒分配是 JDK 8 才有的 | ❌ JDK 7 已懒分配；JDK 8 改的是把空数组拆成两个常量，DEFAULTCAPACITY_EMPTY_ELEMENTDATA 在 8 GA 就有、非 8u 后期 |
| new ArrayList<>(0) 与默认构造等价 | ❌ 分别指向两个不同空数组常量，首次扩容路径不同 |
| Arrays.asList 就是 java.util.ArrayList | ❌ 是 java.util.Arrays$ArrayList 固定大小数组视图；set 可用、add 抛 UOE，且与原数组双向联动 |
| 抛 UOE 就等于不可变 | ❌ Arrays.asList 与 unmodifiableList 都可能被 set 或底层引用改掉；只有 List.of(JDK9)/List.copyOf(JDK10) 是真不可变且拒绝 null |
| Collections.unmodifiableList 是防御性拷贝 | ❌ 只是不可修改视图，底层变化会穿透；对外返回要 List.copyOf |
| subList 是拷贝 | ❌ 是带 modCount 快照的视图，双向联动；父列表结构性修改后单线程顺序操作也会抛 CME |
| CME 一定是并发引起的 | ❌ fail-fast 是 modCount 检查点比对；subList 场景纯单线程即可触发 |
| 遍历中删除必然抛 CME | ❌ hasNext() 不检查 modCount；删倒数第二个时 cursor 恰等于新 size，循环退出前无检查点，不抛 |
| 没抛 CME 就说明操作安全 | ❌ best-effort 调试辅助，不是正确性保证；删第一个仍会抛，Iterator.remove 因同步 expectedModCount 才合法 |
| CopyOnWriteArrayList 是更强的 synchronizedList | ❌ 写时 O(n) 拷贝 + 迭代器快照弱一致，迭代期 add 不抛也不被本轮看到；只适合读极多写极少 |
| COW 的 contains+add 是原子的 | ❌ 与 CHM 的 containsKey+put 一样是复合竞态，无跨方法原子性 |
| Vector / synchronizedList 适合高并发 | ❌ 全表一把锁、并发度 1；synchronizedList 迭代还需手动 synchronized(list) |
| List 查找也靠 hashCode | ❌ contains/indexOf/remove(Object) 是线性扫描 + equals；hashCode 只影响 HashSet/HashMap |
| equals/hashCode 必须同时重写 | ❌ 对 List 元素只要求 equals；"必须同时"是 Set/Map 的契约要求 |
| list.remove(1) 删的是元素 1 | ❌ 选 remove(int) 重载删下标 1；删元素要 remove(Integer.valueOf(1)) |
| toArray() 能强转成 String[] | ❌ 返回 Object[]；要 toArray(new String[0]) 或 JDK11 起 toArray(String[]::new) |
| toArray(new String[0]) 的 0 是浪费 | ❌ 传入数组主要用来提供运行时组件类型；现代 JVM 上 new T[0] 通常不比预分配慢 |
| List.of 允许 null | ❌ JDK 9 不可变工厂族（List.of/Set.of/Map.of）与 JDK 10 copyOf 均拒绝 null，构造时即 NPE |
| JEP 431 改了 ArrayList 的实现 | ❌ Java 21 只新增 SequencedCollection/SequencedSet/SequencedMap 并调整 List/Deque 父接口，不改实现与复杂度 |
| reversed() 返回逆序拷贝 | ❌ 是逆序视图，原集合修改在视图可见、对视图的写穿透回原集合 |
| SequencedSet 的 addFirst 对已有元素无效 | ❌ LinkedHashSet 的 addFirst/addLast 会把已存在元素移动到相应位置；SortedSet 类可抛 UOE |
| 泛型数组可以 new List<String>[10] | ❌ 数组协变+reifiable 与泛型擦除冲突；用 ArrayList、(T[])new Object[n] 或 Array.newInstance 变通 |
| 集合选型是数据结构题 | ❌ 复杂度只决定快慢；线上事故多来自视图/快照、null 策略、一致性语义、复合操作原子性这四条契约 |

---

> 考察逻辑：这是集合框架的**概念型选型题**，**第一原理**是「数据结构决定复杂度、API 契约决定正确性」——因为连续数组与双向链的存储差异，所以复杂度必须按操作位置分维度；因为视图/不可变/null 策略各不相同，所以"抛 UOE"不等于"不可变"、"不抛 CME"不等于"安全"；因为泛型擦除与数组协变哲学冲突，所以泛型数组被禁、`toArray` 要传类型数组。
> 结构与复杂度 → 接口契约 → 六步选型链 → 扩容与预分配 → RandomAccess → 四种只读 API → subList 视图 → fail-fast 检查点 → 线程安全四路线 → equals/hashCode 契约 → toArray → 综合代码/场景 → 数组协变与泛型不变 → JEP 431 → 版本演进 → 体系联动与团队规范。
> 最能照妖的是四种只读 API 的区分、fail-fast 的"删倒数第二个不抛"、subList 的单线程 CME、COW 快照弱一致与复合竞态——讲通就是 P6+；再能讲清扩容公式的版本演进与两个空数组常量、数组协变 vs 泛型擦除的哲学冲突、JEP 431 的接口层级调整与官方对 LinkedList 的评价、以及"集合选型本质是契约题"，就是 P7+ 体系视角。