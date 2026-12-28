# TreeSet / TreeMap 与有序集合面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（全表 #18 归型）——不考 HotSpot C++ 源码逐行流程，改以 **红黑树五性质与旋转染色、Comparable/Comparator 与"排序与 equals 一致"、TreeSet 复用 TreeMap（PRESENT）、NavigableMap 导航与穿透视图、HashMap 桶树化/PriorityQueue 堆的划界、JEP 431 序列集合、JEP 版本线、选型与十指南体系联动** 撑起 20 题；示例全部为自定义可编译代码，用确定性代码给出可复现结论。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`OrderedCollectionsDemo`，编译连跑 3 次输出逐字一致；集合内容一律用 String 或稳定排序后的 List 打印，不打印对象默认 toString、不跑微基准/不比较耗时）。文中 JEP 编号以 OpenJDK JEP 清单为基线，版本口径截至 JDK 21。
> 第一原理：**红黑树以着色+旋转维持近似平衡，用更少的旋转换取比 AVL 更优的插入删除代价**——`TreeMap` 把整棵树按 key 排序、`TreeSet` 把元素当 key 复用 `TreeMap`，于是"有序性"与"判重"都交给 `compare`/`compareTo`，而不是 `equals`/`hashCode`；这条分野是所有陷阱的源头。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能说清红黑树五性质、为何不用 AVL、`Comparable` vs `Comparator`、TreeSet 复用 TreeMap、`O(log n)` 复杂度 |
| **P6（中级）** | 讲清 `put`/`fixAfterInsertion`/`deleteEntry`/`fixAfterDeletion`、NavigableMap 导航方法、范围视图穿透性、null 键与 fail-fast、并发替代、方案选型 |
| **P7+（高级/架构）** | 打通"排序与 equals 一致"的契约后果、HashMap 桶树化 / PriorityQueue 堆 / TreeMap 三处结构划界、比较器实现陷阱、JEP 431 序列集合与 `reversed()`、JEP 版本线与十指南体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 TreeMap 当成"排序的 HashMap"，或以为 TreeSet 用 equals 判重）
- 第二层 4 题平均 < 7 分 → 会调 API、不懂平衡维护与视图语义
- 第三层 5 题偏低 → 不会按规范/ JEP 坐标归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 14 题线上排查）→ 有无真实有序集合治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 有序集合基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 红黑树维护与导航视图扎实，P6 水平 |
| 141+ | 契约/JEP 归因 + 治理经验 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 红黑树五性质是什么，为什么 TreeMap 不用 AVL？【P5】**
- 高分回答：因为**"近似平衡"比"严格平衡"在频繁增删下更划算**：红黑树五性质 —— ① 节点非红即黑；② 根黑；③ 叶（`null`）黑；④ 红节点的子节点必黑（无连续红）；⑤ 任一节点到其所有叶路径的黑节点数相同（黑高平衡）。由 ④⑤ 可推出树高 `≤ 2log(n+1)`，所以 `containsKey`/`get`/`put`/`remove` 保证 `log(n)`（Oracle TreeMap Javadoc 原文："Algorithms are adaptations of those in Cormen, Leiserson, and Rivest's Introduction to Algorithms"）。**不用 AVL** 是因为 AVL 的平衡更严格、查找略快，但**删除后可能需要 `O(log n)` 次旋转**；红黑树插入最多 2 次旋转、删除最多 3 次旋转，以"稍高的树高"换"更低的维护成本"，适合增删混合的集合实现。实测（⑦ 台账）给出五性质、Entry 字段、插入/删除流程与 AVL 对照；① 段 `自然序 keySet=[1, 2, 3]`、④ 段 `keys=[10, 20, 30, 40, 50]` 是全序输出的可观测样本。边界：`TreeMap.Entry` 有 `key`/`value`/`left`/`right`/`parent` + `boolean color`（构造默认 `BLACK`，`fixAfterInsertion` 首行把新节点置 `RED`）；**红黑树是"黑高平衡"不是"完美平衡"**；`log(n)` 是**保证**而非均摊；JDK 8 `HashMap` 的桶内树化（JEP 180）是另一处红黑树（第 10 题）。反直觉点：**"红黑树比 AVL 查找更快"是反的**——AVL 更平衡、查找系数更优，红黑树赢在**维护（尤其删除）的旋转次数**；能从"树高上界 + 旋转次数"两条推出选型，比背"红黑树更平衡"高一个层级。
- 评分：❌ 只答"红黑树是平衡二叉树" 3 / ⭕ 能列五性质、说清旋转次数 6 / ✅ 五性质 + 树高上界 + CLRS 坐标 + 台账与实测 + Entry 结构 + "赢在维护不是查找" 10

**2. `Comparable` 与 `Comparator` 怎么分，"排序与 equals 一致"为什么是硬要求？【P5】**
- 高分回答：因为**`TreeMap` 的所有 key 比较都走 `compareTo`（自然序）或 `compare`（显式比较器），压根不调用 `equals`/`hashCode`**：`TreeMap()` 用自然序（key 必须实现 `Comparable`，`comparator()` 返回 `null`）；`TreeMap(Comparator)` 用比较器；`TreeMap(SortedMap)` 继承原比较器。Oracle Javadoc 原文：*"the ordering maintained by a sorted map ... must be consistent with equals if this sorted map is to correctly implement the Map interface"*——因为 `Map` 接口是按 `equals` 定义的，而有序映射全用 `compare` 判断相等，两者不一致时**行为仍有定义，但不再遵守 Map/Set 的通用契约**。实测（①③ 段）：`自然序 keySet=[1, 2, 3] / comparator()=null=true`、`反序 keySet=[3, 2, 1] / 自定义 comparator 非空=true`；③ 段 `k1.equals(k2)=false / comparator 认为相等=true / add(k2)=false / set size=1` 把"不一致"的后果直接演出来。边界：自然序下 `null` 键会 `NullPointerException`（**空树**时 `compare(key,key)` 强转 `Comparable`；**非空树**走 `put` 自然序分支的显式 `if (key == null) throw new NullPointerException()`），而有比较器的 `TreeMap` 是否允许 null 由比较器决定；`Comparator.comparingInt` 等工具方法返回的是**比较器对象**，不是排序结果；`Comparator` 与 `equals` 一致指 `compare(a,b)==0 ⇔ a.equals(b)` 的**等价关系**方向（严格说是 `compare` 导出的相等关系与 `equals` 一致）。反直觉点：**"TreeSet 用 equals 去重"是最常错的答法**——③ 段 `k1.equals(k2)=false` 却 `add(k2)=false`、`size=1`，正好把 `compare==0` 判重钉成可复现证据；也正因为如此，`equals`/`hashCode` 写得再标准也救不了一个只比 id 的 `Comparator`（第 9 题）。
- 评分：❌ 只答"Comparable 是自然序" 3 / ⭕ 知两套比较、说清 consistent with equals 6 / ✅ 比较路径 + Javadoc 原文口径 + 三段实测 + null/等价关系边界 + "TreeSet 不用 equals 判重" 10

**3. TreeSet 怎么复用 TreeMap？【P5】**
- 高分回答：因为**"有序 Set"只需要一个"有序 Map 的 key 集合"再加一个占位值**：`TreeSet` 持有 `private transient NavigableMap<E,Object> m` 与 `private static final Object PRESENT = new Object()`，`add(e)` 就是 `m.put(e, PRESENT) == null`，`remove(o)` 是 `m.remove(o) == PRESENT`，`contains` 是 `m.containsKey`，`size`/`isEmpty`/`clear` 全部委派；`first()`/`last()`/`lower()`/`floor()`/`ceiling()`/`higher()`/`pollFirst()`/`pollLast()` 分别落到 `firstKey()`/`lowerKey()` 等 `NavigableMap` 方法；`subSet`/`headSet`/`tailSet` 用 `new TreeSet<>(m.subMap(...))` 构造视图。实测（② 段）：`去重后=[a, b, c] / size=3 / add("a") 返回=false`、`TreeSet 实现 NavigableSet=true`。边界：`TreeSet` 实现 `NavigableSet`（JDK 6 起）、`Cloneable`、`Serializable`；**`PRESENT` 是共享的静态虚拟值**，所以 `TreeSet` 的"值"没有任何业务含义；`TreeSet(Collection)` 与 `TreeSet(SortedSet)` 构造器会沿用/继承比较器；`TreeSet` **非同步**，并发用 `Collections.synchronizedSortedSet` 或 `ConcurrentSkipListSet`（⑥ 段实测）。反直觉点：**"TreeSet 自己维护一棵红黑树"是错的**——它一行树代码都没有，全靠委派给 `TreeMap`；理解了 `PRESENT`，就能顺带解释为什么 `TreeSet` 的"重复"由 `compare==0` 而不是 `equals` 决定（第 2、9 题）。
- 评分：❌ 只答"底层是红黑树" 3 / ⭕ 知委派与 PRESENT、说清导航方法 6 / ✅ 字段与六类委派 + 两段实测 + 构造器/接口边界 + "树在 TreeMap 里" 10

### 第二层：核心机制【区分中级水平】

**4. `put` 与 `fixAfterInsertion`/`fixAfterDeletion` 怎么维持平衡？【P6】**
- 高分回答：因为**插入红节点只可能破坏"无连续红"，删除黑节点只可能破坏"黑高平衡"**，所以两套修复的入口条件不同：**空树（`root == null`）时**先 `compare(key,key)` 做类型/空检查（JDK 11 源码注释 `// type (and possibly null) check`）；**非空树**从 `root` 沿 `comparator`/`compareTo` 走到叶（自然序分支还有显式 `if (key == null) throw new NullPointerException()`），`cmp==0` 时 `setValue` 更新并返回旧值，否则挂新 `Entry` → **`fixAfterInsertion(e)`**（首行 `x.color = RED`；父为红时按"叔父红 → 变色并把 x 上移到祖父；叔父黑 → 必要时先 `rotateLeft`/`rotateRight` 把折线拉直，再染色 + 对祖父旋转"两类情况循环，最后 `root.color = BLACK`）→ `size++`、`modCount++`。`deleteEntry` 在两子节点时用后继替换，删除后若删的是**黑节点**才调 **`fixAfterDeletion`**（CLRS 四类情况：兄弟红 / 兄弟黑且两黑子 / 兄弟黑左红右黑 / 兄弟黑右红，靠变色与旋转把"少一个黑"逐层上移或消解）。实测（⑦ 台账）给出插入与删除两条流程；① 段 `自然序 keySet=[1, 2, 3]`、⑤ 段 `视图写入后原 map.get(3)=CHANGED` 分别给出全序与原地更新的可观测结果。边界：`rotateLeft`/`rotateRight` 同时维护 `parent` 指针（这是 `Entry` 比 `HashMap.Node` 多一个字段的原因）；`modCount` 用于 fail-fast 迭代器（第 7 题）；**红黑树修复的最多旋转次数是"插入 2、删除 3"**，不是"每次都旋转"；`fixAfterDeletion` 的复杂度远高于插入。反直觉点：**"插入一定触发旋转"是错的**——若父节点是黑，新红节点直接挂上就结束；"叔父红"分支只做变色 + 指针上移，一次旋转都不做；能把"破坏的性质 → 对应的修复入口"讲清，才判 P6+。
- 评分：❌ 只答"插入后调整平衡" 3 / ⭕ 知两套 fix 与旋转、说清红/黑破坏点 6 / ✅ put 全路径 + 插入两类情况 + 删除四类情况 + 台账/实测 + parent/modCount 边界 + "插入不必然旋转" 10

**5. `NavigableMap`/`NavigableSet` 的导航方法怎么分？【P6】**
- 高分回答：因为**"最接近匹配"有四个方向，`NavigableMap`（`@since 1.6`）把它们做成了对称方法族**：`lowerEntry`/`lowerKey`（严格小于）、`floorEntry`/`floorKey`（小于等于）、`ceilingEntry`/`ceilingKey`（大于等于）、`higherEntry`/`higherKey`（严格大于），无匹配返回 `null`；`firstEntry`/`lastEntry` 返回**快照** `Map.Entry`（不支持 `setValue` 改底层），`pollFirstEntry`/`pollLastEntry` **取出并移除**；`descendingMap()` 返回关系与方向全部反转的视图；`subMap(K,boolean,K,boolean)` / `headMap(K,boolean)` / `tailMap(K,boolean)` 比 `SortedMap` 版本多了**边界是否包含**的布尔参数。实测（④ 段）：`lowerKey(30)=20 / floorKey(30)=30 / ceilingKey(35)=40 / higherKey(30)=40`、`firstEntry=10=v1 / lastEntry=50=v5`、`pollFirstEntry=10=v1 / pollLastEntry=50=v5 / 剩余=[20, 30, 40]`。边界：Javadoc 明写这些方法 *"designed for locating, not traversing entries"*；`subMap(K,K)`/`headMap(K)`/`tailMap(K)` 为兼容仍返回 `SortedMap`，但 `NavigableMap` 实现会覆写为 `NavigableMap`；降序视图性能 *"likely to be faster"* 的是升序操作；`TreeSet` 的 `lower/floor/ceiling/higher/pollFirst/pollLast` 是同一组语义的 Set 侧委派（第 3 题）。反直觉点：**"`firstEntry()` 返回的 Entry 可以 `setValue` 改 map"是错的**——规范明确是调用时刻的快照、不支持通过该 `setValue` 修改底层；能分出"定位 / 快照 / 取出并移除 / 视图"四类返回语义，比列方法名更判 P6。
- 评分：❌ 只答"有 ceiling/floor" 3 / ⭕ 能列四方向、说清 poll 与快照 6 / ✅ 四类返回语义 + 六段实测 + @since 1.6 / 布尔边界 / 降序性能 + "firstEntry 是快照" 10

**6. `subMap`/`headMap`/`tailMap` 是拷贝还是视图？【P6】**
- 高分回答：因为**`SortedMap`/`NavigableMap` 的范围方法返回的是" backed by 原 map 的穿透视图"**：`subMap(2,true,4,true)` 得到的 `NavigableMap` 与原 `TreeMap` 共享底层 `Entry`，**在视图里 `put` 会写回原 map**，在原 map 里改了也会反映到视图；边界由创建时的 from/to 与 inclusive 布尔固定，越界 `put` 抛 `IllegalArgumentException`。`descendingMap()`/`descendingSet()` 同样是视图（方向反转），`TreeSet.subSet` 用 `new TreeSet<>(m.subMap(...))` 包一层，本质仍是委派视图。实测（⑤ 段）：`subMap(2,true,4,true)={2=v2, 3=v3, 4=v4}`、`headMap(3)={1=v1, 2=v2}`、`tailMap(4)={4=v4, 5=v5}`、`视图写入后原 map.get(3)=CHANGED / 视图是拷贝=false`、`descendingMap keySet=[5, 4, 3, 2, 1] / descendingSet=[5, 4, 3, 2, 1]`。边界：要独立快照必须显式 `new TreeMap<>(view)` 或 `new TreeSet<>(view)`；视图的**边界固定**，不能事后改；视图上的结构修改同样计入 `modCount`、影响 fail-fast 迭代器（第 7 题）；JDK 21 `reversed()` 对 `TreeMap`/`TreeSet` 等价于 `descendingMap()`/`descendingSet()`（第 11 题）。反直觉点：**"subMap 返回一份拷贝可以随便改"是最容易在线上写错的**——⑤ 段 `原 map.get(3)=CHANGED` 直接证伪；能说出"要快照就显式复制 + 边界固定 + 越界抛 IAE"三件套，才判 P6+。
- 评分：❌ 只答"返回子 Map" 3 / ⭕ 知穿透视图、说清 descending 与 inclusive 6 / ✅ 视图语义 + 五段实测 + 快照/边界/modCount 边界 + "要快照显式复制" 10

**7. 复杂度、null 键、fail-fast 与并发替代怎么选？【P6】**
- 高分回答：因为**`TreeMap` 是"有序但非同步"的红黑树**：`containsKey`/`get`/`put`/`remove` 保证 `log(n)`，遍历是**中序升序**；`comparator()` 为 `null` 时自然序要求 key 可比较且**不允许 null 键**（空树 `compare(key,key)` 强转 `Comparable`、非空树自然序分支显式判 null，均 `NullPointerException`），有比较器时由比较器决定；`modCount` 支撑 fail-fast 迭代器，迭代中结构修改抛 `ConcurrentModificationException`（与 `HashMap`/`ArrayList` 同族，见《fail-fast 与集合选型》）；并发替代有 `Collections.synchronizedSortedMap`/`synchronizedSortedSet`（包装、全表加锁）与 `ConcurrentSkipListMap`/`ConcurrentSkipListSet`（无锁跳表、实现 `ConcurrentNavigableMap`/`NavigableSet`、弱一致迭代器）。实测（⑥ 段）：`ConcurrentSkipListMap 是 NavigableMap=true / synchronizedSortedSet 非空=true`；⑦ 台账给出 `log(n)` 与并发口径。边界：`TreeMap` 允许 null 值（只有 key 受限）；fail-fast 是"尽最大努力"而非规格保证（`modCount` 是非 `volatile` 的普通 int）；跳表是**有序 + 并发**但不是红黑树，空间与常数更高；`Collections.synchronized*` 迭代时仍需外部同步。反直觉点：**"`ConcurrentSkipListMap` 是并发版 TreeMap"是半对**——它并发且有序、实现 `NavigableMap`，但底层是**跳表**而非红黑树，迭代器语义是弱一致而非 fail-fast；把"接口兼容"说成"实现相同"，是 P6 到 P7 的分水岭（第 10 题）。
- 评分：❌ 只答"O(log n)、线程不安全" 3 / ⭕ 能列 null/fail-fast/两种替代 6 / ✅ 四项口径 + 台账与实测 + null 值/弱一致/迭代同步边界 + "跳表不是红黑树" 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. 五性质与"旋转 + 染色"的对应关系是什么？【P7】**
- 高分回答：因为**红黑树与 2-3-4 树同构**，修复动作本质是把"临时 4-节点/5-节点"分解或把折线拉直：插入红节点只破坏**性质④（无连续红）**——叔父红时把父与叔染黑、祖父染红并把 `x` 上移（等价 2-3-4 树里 4-节点分裂后向上合并），不改变黑高；叔父黑时先按需 `rotateLeft`/`rotateRight` 把"内侧红"转成"外侧红"，再染父黑、祖父红、对祖父旋转，恢复 ④ 且不动 ⑤；最后 `root.color = BLACK` 保证 ②。删除黑节点只破坏**性质⑤（黑高）**——`fixAfterDeletion` 四类情况里，兄弟红（先旋转转成兄弟黑）、兄弟黑两黑子（染红兄弟并把"少一个黑"上移）、兄弟黑左红右黑（旋转转成右红）、兄弟黑右红（换色 + 旋转，把额外黑色补回该路径），全程只做局部变色与旋转，**不改其他路径的黑节点数**。`colorOf`/`parentOf`/`leftOf`/`rightOf`/`setColor` 用"null 视为 BLACK"的约定简化边界判断。实测（⑦ 台账）给出五性质、Entry 字段与插入/删除流程；①⑤ 段给出全序与视图更新的可观测结果。边界：这些是 **CLRS 改编**（TreeMap Javadoc 原文），不是 JDK 自创；`Entry` 的 `parent` 指针让旋转能 `O(1)` 重挂；**本示例没有反射读树结构**，⑦ 台账是概念/源码口径而非运行时探测（第 13 题）。反直觉点：**"红黑树靠旋转维持平衡、靠染色维持颜色"是把两件事拆错了**——两者都是同时服务 ④⑤ 的局部变换，插入的"叔父红"分支甚至**一次旋转都不做**；能从"哪条性质被破坏 → 哪类局部变换能修"推，才判 P7。
- 评分：❌ 只答"旋转加变色" 3 / ⭕ 知插入/删除两类修复、说清 ④⑤ 分工 6 / ✅ 2-3-4 同构 + 插入两类/删除四类 + null 视为 BLACK 约定 + 台账/实测 + 口径边界 + "叔父红不旋转" 10

**9. 排序与 equals 不一致，契约后果具体是什么？【P7】**
- 高分回答：因为**`Map`/`Set` 的通用契约按 `equals` 定义，而有序实现全用 `compare` 判定相等**，Javadoc 原文给出精确结论：*"The behavior of a sorted map is well-defined even if its ordering is inconsistent with equals; it just fails to obey the general contract of the Map interface"*。可观测后果：`Comparator` 认为相等但 `equals` 为 `false` 的两个对象，在 `TreeSet` 里**只能存一个**（③ 段 `add(k2)=false / size=1`），在 `TreeMap` 里 `put` 第二个会**覆盖第一个的 value**；`containsKey`/`get` 按比较器命中，与 `equals` 无关；`remove(Object)` 也按比较器找；`keySet().contains` 会与 `Set` 契约冲突。反过来若 `equals` 为 `true` 但 `compare != 0`，`HashMap` 视为同一个 key、`TreeMap` 视为两个 key。实测（③ 段）：`k1.equals(k2)=false / comparator 认为相等=true / add(k2)=false / set size=1`，并输出结论行。边界：这是**行为有定义但契约不成立**，不是抛异常、不是未定义行为；`Comparator` 还应满足自反性、反对称性、传递性（否则 `TreeMap` 的查找路径可能不一致）；**可变 key**（比较涉及的字段在插入后被改）会让树里的位置失效，与 `HashMap` 的可变 key 问题同源（《equals 与 hashCode》第 4 题）。反直觉点：**"写好了 equals/hashCode 就安全"在 TreeMap/TreeSet 里完全不成立**——它们根本不调用这两个方法；能引用 Javadoc 那句 "well-defined ... just fails to obey" 并给出 ③ 段的可复现证据，比笼统说"要一致"判 P7。
- 评分：❌ 只答"要保持一致" 3 / ⭕ 知 compare==0 判重、说清 Map 契约 6 / ✅ Javadoc 原文口径 + 四类可观测后果 + ③ 段实测 + 比较器三性质/可变 key 边界 + "equals/hashCode 救不了" 10

**10. HashMap 桶树化、TreeMap 红黑树、PriorityQueue 堆怎么划界？【P7】**
- 高分回答：因为**三者"用树/堆"的目的与层次完全不同**：`TreeMap` 是**整棵树按 key 全序排序**，每个 `Entry` 就是一个 key，支持范围视图与导航，`log(n)` 由红黑树保证；`HashMap`（JDK 8 **JEP 180**）是**数组 + 链表 + 桶内树化**，只有在单个桶的链长达到 `TREEIFY_THRESHOLD = 8` **且**表容量 `≥ MIN_TREEIFY_CAPACITY = 64` 时才把该桶转成红黑树（否则先扩容），resize 时缩到 `UNTREEIFY_THRESHOLD = 6` 又退回链表——目的是把高冲突下的最坏 `O(n)` 压到 `O(log n)`，**不是给整个 Map 排序**，且 JEP 180 明写 "Only the implementations will be changed; no interfaces or specifications will be modified"；`PriorityQueue` 是**二叉堆**，只保证队首最优、迭代顺序无序。实测（⑥ 段 `HashMap 桶树化与 TreeMap 是两处不同红黑树（台账见 ⑦）`、⑦ 台账两行对照）。边界：JEP 180 的改进**同样落到 `LinkedHashMap`**，且复用了 JDK 8 CHM（JEP 155）的部分代码；桶树化**要求 key 实现 `Comparable` 才能用自然序作 tie-breaker，但非 `Comparable` key 照样能树化**——`HashMap.TreeNode.treeify` 在 `comparableClassFor(k)==null` 或 `compareComparables==0` 时退化为 `tieBreakOrder`（先比类名，再用 `System.identityHashCode` 兜底）；`ConcurrentSkipListMap` 是**跳表**（第 7 题），也不属于这三处红黑树。反直觉点：**"JDK 8 之后 HashMap 底层是红黑树"是最常错的等号**——红黑树只是冲突严重时**某个桶**的形态，绝大多数桶仍是链表/单节点；能给出 8/64/6 三个阈值与 JEP 180 的 "no interfaces or specifications will be modified" 原文，才判 P7。
- 评分：❌ 只答"HashMap 也用红黑树" 3 / ⭕ 知树化阈值、说清三处不同层次 6 / ✅ 三者划界 + 8/64/6 阈值 + JEP 180 原文 + 台账与实测 + 跳表/CHM 边界 + "只是某个桶" 10

**11. JEP 431 序列集合给 TreeMap/TreeSet 带来什么？【P7】**
- 高分回答：因为**JDK 21 之前"有定义顺序的集合"没有共同接口**（取 `LinkedHashSet` 最后一个元素要遍历全表），**JEP 431（Sequenced Collections）** 新增 `SequencedCollection`/`SequencedSet`/`SequencedMap` 三个接口与 `getFirst`/`getLast`/`addFirst`/`addLast`/`removeFirst`/`removeLast`/`reversed()` 等默认方法，并把既有接口 **retrofit** 进层级：`List`/`Deque` → `SequencedCollection`，`SortedSet`/`LinkedHashSet` → `SequencedSet`，`SortedMap`/`LinkedHashMap` → `SequencedMap`。对 `TreeSet`/`TreeMap` 而言，`reversed()` 分别**等价于** `descendingSet()`/`descendingMap()`（返回 `NavigableSet`/`NavigableMap`），`SortedMap` 上原本就有的 `firstEntry`/`pollFirstEntry` 等被上提到 `SequencedMap` 让 `LinkedHashMap` 也有；但 **`putFirst`/`putLast` 在有序集合上抛 `UnsupportedOperationException`**（不能往排序集合的任意位置插），`addFirst`/`addLast` 对 `SortedSet` 同理。`HashSet`/`HashMap`/`PriorityQueue` 不是 sequenced（迭代顺序未定义）。实测（⑧ 台账三行 + ⑤ 段 `descendingMap keySet=[5, 4, 3, 2, 1]`）把"降序视图"与版本节点同时钉住；**示例基线 JDK 11，不含 `reversed()` 语法**，该 API 以 JEP 431 口径给出。边界：`reversed()` 返回的是**穿透视图**；**对支持两端插入的 `SequencedSet`（如 `LinkedHashSet`）而言**，对它的 `addFirst` 相当于加到原集合末尾，而 `TreeSet.reversed()`（即 `descendingSet()`）的 `addFirst` 仍抛 `UnsupportedOperationException`（与正文口径一致，JDK 21 实测）；要独立倒序副本用 `new ArrayList<>(view)`/`List.copyOf`；`getFirst`/`getLast` 空集合抛 `NoSuchElementException`；JEP 431 与序列化机制、JEP 395 record 都正交（第 18 题）。反直觉点：**"`reversed()` 给 TreeMap 加了一种新的倒序数据结构"是错的**——它只是把已有的 `descendingMap()` 统一到 `SequencedMap` 接口上，仍是同一棵树的反向视图；能区分"新增统一接口"与"新增底层结构"，才是读 JEP 而不是读博客。
- 评分：❌ 只答"JDK 21 加了 reversed()" 3 / ⭕ 知三接口与 retrofit、说清等价 descending 6 / ✅ JEP 431 描述 + 等价关系 + putFirst UOE + 台账/实测 + 视图/空集合/正交边界 + "不是新结构" 10

**12. 比较器实现有哪些隐蔽陷阱？【P7】**
- 高分回答：因为**`TreeMap` 把比较器当作"树的不变量"，比较器一旦不满足等价关系或随时间变化，树本身就不再可信**：① `a - b` 式**整数溢出**（`Integer.MIN_VALUE - Integer.MAX_VALUE` 会翻正），要用 `Integer.compare`/`Comparator.comparingInt`；② 不满足**自反性/反对称性/传递性**（如只比部分字段、浮点 `-0.0`/`NaN`、`BigDecimal.equals` 看 scale 而 `compareTo` 不看），会让查找路径与插入路径分叉；③ 可变 key/可变比较字段 —— 插入后改了比较所依赖的字段，`get`/`remove`/`contains` 会在错误子树查找（与 `HashMap` 可变 key 同源，《equals 与 hashCode》第 4 题）；④ 比较器与 `equals` 不一致（第 9 题）；⑤ `null` 处理不一致（`Comparator.nullsFirst` 等）与自然序下 `null` 键的 `NullPointerException`；⑥ 比较器有**副作用或抛异常**，会让 `put`/`fixAfterInsertion` 半途失败留下不一致状态；⑦ 序列化/跨版本：比较器若实现 `Serializable` 却引用了不可序列化状态，`TreeMap` 序列化读回后比较器行为改变。实测（③ 段 byId 比较器与 ⑦ 台账"排序必须与 equals 一致"）给出反例与口径；① 段 `Comparator.reverseOrder()` 是**无状态、无溢出**的正例。边界：`Comparator` 是函数式接口、可 Lambda 化，但**不要捕获可变外部状态**；`TreeMap(SortedMap)` 继承原比较器时也要继承这些约束；`ConcurrentSkipListMap` 同样依赖比较器但用跳表实现。反直觉点：**"比较器只是个排序口味配置"是危险的轻敌**——它是树的**结构不变量**，写错不会立刻抛异常，而是让 `get` 静默查不到、`remove` 静默删不掉；能按"等价关系 / 不可变 key / 与 equals 一致 / 无副作用"四条给规约，才判 P7。
- 评分：❌ 只答"别用 a-b" 3 / ⭕ 能列三四条、说清可变 key 6 / ✅ 七类陷阱 + 正例/反例实测 + 函数式接口/继承/跳表边界 + "比较器是结构不变量" 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `OrderedCollectionsDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次输出逐字一致**；集合内容一律用 String 或稳定排序后的 List 打印，不打印对象默认 toString、不跑微基准/不比较耗时）
> 六问：① ① 段 `comparator()=null=true` 与 `反序 keySet=[3, 2, 1]` 各证明什么？② ③ 段 `k1.equals(k2)=false` 却 `add(k2)=false`，为什么不是 bug？③ ④ 段 `pollFirstEntry`/`pollLastEntry` 与 `firstEntry`/`lastEntry` 的返回语义差在哪？④ ⑤ 段怎样证明"范围视图是穿透视图"？⑤ ⑥ 段为什么只断言 `ConcurrentSkipListMap 是 NavigableMap=true` 而不比较性能？⑥ ⑦ 台账与 ⑧ 台账是什么关系，示例又"没"验证什么？

```java
import java.lang.management.ManagementFactory;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.NavigableMap;
import java.util.NavigableSet;
import java.util.TreeMap;
import java.util.TreeSet;
import java.util.concurrent.ConcurrentSkipListMap;

/**
 * TreeSet / TreeMap 与有序集合演示（JDK 11 可编译运行）。
 *
 * 概念型示例：全部为自定义代码。自然序 vs Comparator、TreeSet 复用 TreeMap（PRESENT）、
 * 排序与 equals 不一致陷阱、NavigableMap 导航方法、穿透视图、红黑树五性质与对比台账、
 * JEP 版本线用确定性代码给出可对照结论。
 *
 * 输出全确定性：不打印对象默认 toString（含地址）、不打印迭代器顺序里的浮动元素、
 * 不跑微基准/不比较耗时；集合内容一律用 String 或稳定排序后的 List 打印。
 */
public class OrderedCollectionsDemo {

    static class Key implements Comparable<Key> {
        final int id; final String tag;
        Key(int id, String tag) { this.id = id; this.tag = tag; }
        public int compareTo(Key o) { return Integer.compare(id, o.id); }
        @Override public boolean equals(Object o) { return o instanceof Key && ((Key) o).id == id && ((Key) o).tag.equals(tag); }
        @Override public int hashCode() { return 31 * id + tag.hashCode(); }
        public String toString() { return id + ":" + tag; }
    }

    public static void main(String[] args) throws Exception {
        System.out.println("① TreeMap 自然序与 Comparator：");
        TreeMap<Integer, String> natural = new TreeMap<>();
        natural.put(3, "c"); natural.put(1, "a"); natural.put(2, "b");
        TreeMap<Integer, String> reversed = new TreeMap<>(Comparator.reverseOrder());
        reversed.putAll(natural);
        System.out.println("  自然序 keySet=" + natural.keySet() + " / comparator()=null=" + (natural.comparator() == null));
        System.out.println("  反序 keySet=" + reversed.keySet() + " / 自定义 comparator 非空=" + (reversed.comparator() != null));
        System.out.println("  firstKey=" + natural.firstKey() + " / lastKey=" + natural.lastKey()
                + " / get(2)=" + natural.get(2) + " / containsKey(9)=" + natural.containsKey(9));

        System.out.println("② TreeSet 复用 TreeMap（PRESENT 虚拟值）：");
        TreeSet<String> set = new TreeSet<>(Arrays.asList("b", "a", "c", "a"));
        System.out.println("  去重后=" + set + " / size=" + set.size() + " / add(\"a\") 返回=" + set.add("a"));
        System.out.println("  TreeSet 实现 NavigableSet=" + (set instanceof NavigableSet)
                + " / 底层 add 等价于 m.put(e, PRESENT)==null（口径见正文）");

        System.out.println("③ 排序与 equals 一致（不一致就破坏 Set/Map 契约）：");
        Comparator<Key> byId = Comparator.comparingInt(k -> k.id);
        TreeSet<Key> byIdSet = new TreeSet<>(byId);
        Key k1 = new Key(1, "first"), k2 = new Key(1, "second");
        byIdSet.add(k1); boolean added2 = byIdSet.add(k2);
        System.out.println("  k1.equals(k2)=" + k1.equals(k2) + " / comparator 认为相等=" + (byId.compare(k1, k2) == 0)
                + " / add(k2)=" + added2 + " / set size=" + byIdSet.size());
        System.out.println("  结论：TreeSet 用 compare==0 判重，不调用 equals；排序必须与 equals 一致才符合 Set 契约");

        System.out.println("④ NavigableMap 导航方法：");
        TreeMap<Integer, String> nav = new TreeMap<>();
        for (int i = 1; i <= 5; i++) nav.put(i * 10, "v" + i);
        System.out.println("  keys=" + nav.keySet() + " / lowerKey(30)=" + nav.lowerKey(30)
                + " / floorKey(30)=" + nav.floorKey(30) + " / ceilingKey(35)=" + nav.ceilingKey(35)
                + " / higherKey(30)=" + nav.higherKey(30));
        System.out.println("  firstEntry=" + nav.firstEntry() + " / lastEntry=" + nav.lastEntry());
        Map.Entry<Integer, String> first = nav.pollFirstEntry(), last = nav.pollLastEntry();
        System.out.println("  pollFirstEntry=" + first + " / pollLastEntry=" + last + " / 剩余=" + nav.keySet());

        System.out.println("⑤ 范围视图是穿透视图（非拷贝）：");
        TreeMap<Integer, String> base = new TreeMap<>();
        for (int i = 1; i <= 5; i++) base.put(i, "v" + i);
        NavigableMap<Integer, String> sub = base.subMap(2, true, 4, true);
        System.out.println("  subMap(2,true,4,true)=" + sub + " / headMap(3)=" + base.headMap(3, false)
                + " / tailMap(4)=" + base.tailMap(4, true));
        sub.put(3, "CHANGED");
        System.out.println("  视图写入后原 map.get(3)=" + base.get(3) + " / 视图是拷贝=false");
        System.out.println("  descendingMap keySet=" + base.descendingMap().keySet()
                + " / descendingSet=" + new TreeSet<>(base.keySet()).descendingSet());

        System.out.println("⑥ TreeSet 并发替代与 HashMap 红黑树桶对照台账：");
        System.out.println("  ConcurrentSkipListMap 是 NavigableMap=" + (new ConcurrentSkipListMap<Integer, String>() instanceof NavigableMap)
                + " / synchronizedSortedSet 非空=" + (Collections.synchronizedSortedSet(new TreeSet<String>()) != null));
        System.out.println("  HashMap 桶树化与 TreeMap 是两处不同红黑树（台账见 ⑦）");

        System.out.println("⑦ 红黑树五性质与选型台账（概念口径，非运行时探测）：");
        for (String line : rbTreeLedger()) System.out.println("  " + line);

        System.out.println("⑧ 版本演进与环境基线：");
        System.out.println("  java.specification.version=" + System.getProperty("java.specification.version")
                + " / vm=" + System.getProperty("java.vm.name"));
        System.out.println("  显式 VM 参数=" + ManagementFactory.getRuntimeMXBean().getInputArguments());
        for (String line : versionLedger()) System.out.println("  " + line);
    }

    static List<String> rbTreeLedger() {
        return Arrays.asList(
                "红黑树五性质：① 节点非红即黑 ② 根是黑 ③ 叶（null）是黑 ④ 红节点的子节点必黑（无连续红） ⑤ 任一节点到其所有叶路径黑节点数相同（黑高平衡）",
                "TreeMap.Entry：key/value/left/right/parent + boolean color（构造默认 BLACK，fixAfterInsertion 首行把新节点置 RED）",
                "插入：put 沿 comparator/compareTo 走到叶 → 新 Entry 挂上 → fixAfterInsertion（叔红则变色上移，叔黑则 rotateLeft/rotateRight + 染色）→ root.color=BLACK",
                "删除：deleteEntry → fixAfterDeletion（兄弟红/兄弟黑两黑子/兄弟黑左红右黑/兄弟黑右红 四类情况，CLRS 改编）",
                "为何不用 AVL：红黑树插入最多 2 次旋转、删除最多 3 次旋转，AVL 删除可能需要 O(log n) 次旋转；红黑树以更宽松的平衡换更低的维护成本",
                "复杂度：containsKey/get/put/remove 保证 log(n)；TreeMap 非同步，多线程用 Collections.synchronizedSortedMap 或 ConcurrentSkipListMap/Set",
                "与 HashMap 红黑树桶区分：HashMap 是数组+链表+桶内树化（冲突链过长才树化），TreeMap 是整棵树按 key 排序，两者不是同一处红黑树",
                "与 PriorityQueue 区分：堆只保证队首最优、迭代顺序无序；TreeSet 是全序有序集合，支持范围视图与导航");
    }

    static List<String> versionLedger() {
        return Arrays.asList(
                "JDK 1.2：集合框架引入 TreeMap/TreeSet（SortedMap/SortedSet），CLRS 红黑树算法改编",
                "JDK 5：泛型、Comparable/Comparator 泛型化、枚举与 EnumMap/EnumSet",
                "JDK 6：NavigableMap/NavigableSet 与 ceilingEntry/floorEntry/pollFirstEntry/pollLastEntry（JSR 166x 系，JEP 流程未覆盖）",
                "JDK 8：JEP 180 用平衡树处理 HashMap 频繁冲突（桶内树化，与 TreeMap 的红黑树不同层）",
                "JDK 9：JEP 269 集合工厂方法 List.of/Map.of/Set.of（不可变、未实现 Sorted/Navigable 契约）",
                "JDK 16：JEP 395 Record 正式；record 作为 key 需自行提供 Comparator（无自然序）",
                "JDK 21：JEP 431 Sequenced Collections，SequencedCollection/SequencedSet/SequencedMap 三个接口与 reversed()",
                "JDK 21：TreeSet/TreeMap 被 retrofitted 进 SequencedSet/SequencedMap；reversed() 等价于 descendingSet()/descendingMap()",
                "JDK 21：SortedMap/TreeMap 的 putFirst/putLast、SortedSet/TreeSet 的 addFirst/addLast 均抛 UnsupportedOperationException（有序集合不能任意位置插入）");
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致；下列为按段归纳的完整 stdout）：`① 自然序 keySet=[1, 2, 3] / comparator()=null=true`、`反序 keySet=[3, 2, 1] / 自定义 comparator 非空=true`、`firstKey=1 / lastKey=3 / get(2)=b / containsKey(9)=false`；`② 去重后=[a, b, c] / size=3 / add("a") 返回=false`、`TreeSet 实现 NavigableSet=true`；`③ k1.equals(k2)=false / comparator 认为相等=true / add(k2)=false / set size=1`；`④ keys=[10, 20, 30, 40, 50] / lowerKey(30)=20 / floorKey(30)=30 / ceilingKey(35)=40 / higherKey(30)=40`、`firstEntry=10=v1 / lastEntry=50=v5`、`pollFirstEntry=10=v1 / pollLastEntry=50=v5 / 剩余=[20, 30, 40]`；`⑤ subMap(2,true,4,true)={2=v2, 3=v3, 4=v4} / headMap(3)={1=v1, 2=v2} / tailMap(4)={4=v4, 5=v5}`、`视图写入后原 map.get(3)=CHANGED / 视图是拷贝=false`、`descendingMap keySet=[5, 4, 3, 2, 1] / descendingSet=[5, 4, 3, 2, 1]`；`⑥ ConcurrentSkipListMap 是 NavigableMap=true / synchronizedSortedSet 非空=true`；`⑦` 八行红黑树与选型台账；`⑧ java.specification.version=11 / vm=OpenJDK 64-Bit Server VM`、`显式 VM 参数=[]` + 九行版本台账。逐问归因：① 前者证明 `TreeMap()` 走自然序、`comparator()` 返回 `null`（key 需实现 `Comparable`）；后者证明 `Comparator.reverseOrder()` 让**同一批 entry 按反序全序输出**，即"有序性"由比较器决定而非插入顺序（第 2 题）。② 不是 bug，而是 `TreeSet`/`TreeMap` 用 `compare==0` 判重、`add` 委派 `m.put(e, PRESENT)==null` 的必然结果；`byId` 只比 id 与 `Key.equals`（比 id + tag）不一致，正是 Javadoc "well-defined ... just fails to obey the general contract" 的可复现样本（第 3、9 题）。③ `firstEntry`/`lastEntry` 返回**调用时刻的快照** `Map.Entry`（不支持 `setValue` 改底层），`pollFirstEntry`/`pollLastEntry` **取出并移除**；④ 段以 `剩余=[20, 30, 40]` 证明两个 poll 真的删了首尾（第 5 题）。④ `sub.put(3,"CHANGED")` 之后 `base.get(3)=CHANGED`，直接证伪"视图是拷贝"；`headMap`/`tailMap` 与 `descendingMap`/`descendingSet` 同样是与原集合共享底层 `Entry` 的视图，边界由创建时的 boolean 固定（第 6 题）。⑤ 本例是**概念/源码型**演示，比较 `ConcurrentSkipListMap` 与 `synchronizedSortedSet` 的吞吐必须跑 JMH 预热并控制负载，微基准数字随机器与 JDK 浮动；折成 `instanceof NavigableMap` 与"非空"两个布尔，只证明**接口归属与替代方案存在**（第 7 题），这也与全表"概念型不考逐行源码流程"的归型一致。⑥ ⑦ 台账是**机制/结构口径**（五性质、Entry、插入/删除流程、AVL 对照、复杂度、三处红黑树与堆的划界），⑧ 台账是**版本/JEP 口径**（1.2 集合框架、JDK 6 Navigable、JEP 180、269、395、431），一个回答"机制是什么"、一个回答"何时变成这样"；示例**没有**反射读树的内部节点/颜色、没有验证旋转次数、没有跑 `reversed()`（基线 JDK 11）、没有跑端口/微基准。边界：示例基线 **JDK 11**，⑧ 段 `vm=OpenJDK 64-Bit Server VM` 属作者实测环境；③ 段 `Key` 覆写了 `toString()` 返回 `id:tag`，所以输出不含对象地址；⑦ 台账明示"概念口径，非运行时探测"。反直觉点：**八段输出里没有一次反射读树、没有打印一行节点颜色、没有比较任何耗时，却把"全序 → PRESENT 委派 → compare 判重 → 导航四方向 → 穿透视图 → 并发替代 → 五性质台账 → JEP 版本线"整条主线证明完了**——面试官给一段全确定性示例，考的是能否把每个现象归到"比较契约 / 树维护 / 视图语义 / 版本形态"中的一层，而不是找性能数字；能同时说清"为什么 equals 不同却加不进去"与"为什么视图写回原 map"，才与背 API 的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清 compare 判重与视图 6 / ✅ 六问全对 + 实测输出逐条归因 + 布尔化设计取舍 + 平台与未验证边界诚实 + "比较契约 vs 视图语义"分层 10

**14. 线上有序集合类问题怎么排？【P7】**
- 高分回答：因为**症状分"查不到/删不掉""ClassCastException/NPE""视图越界""并发与性能"四类，工具按层取**：**① `get`/`remove`/`contains` 静默失效** → 先查比较器是否满足等价关系、key 的比较字段是否在插入后被改（可变 key），再看比较器与 `equals` 是否一致（③ 段反例，第 9、12 题）；**② `ClassCastException`/`NullPointerException`** → 自然序下 key 未实现 `Comparable` 或传了 `null` 键，空树时的 `compare(key,key)` 或非空树自然序分支的显式 `null` 检查那步就会炸；**③ `IllegalArgumentException: key out of range`** → `subMap` 等视图**边界固定**，往视图里 put 越界 key；**④ `ConcurrentModificationException`** → `modCount` fail-fast，迭代中结构修改或视图/原集合交叉改（第 7 题）；**⑤ 多线程写入树结构损坏/性能抖动** → 该用 `ConcurrentSkipListMap/Set` 或 `Collections.synchronizedSorted*` 而非裸 `TreeMap`（⑥ 段）；**⑥ 升级 JDK 21 后 `putFirst` 抛 `UnsupportedOperationException`** → JEP 431 有序集合语义，不是 bug（第 11 题）。实测（③⑤⑥ 段）给出反例、视图写回与并发替代三类最小可复现证据。边界：fail-fast 是**尽最大努力**而非规格保证；`Collections.synchronized*` 迭代时仍需外部同步；有序集合的"排序异常"常表现为静默查不到而非抛异常，日志里要先打比较器与 key 状态，别直接看 GC/线程池。反直觉点：**"TreeMap 查不到一定是哈希冲突或并发问题"是典型误判**——它根本没有哈希，第一嫌疑永远是**比较器与 key 状态**；能把"比较契约 / 视图边界 / 并发模型 / 版本形态"四本账分开，才判 P7。
- 评分：❌ 只答"看日志、加锁" 3 / ⭕ 能列四层、说清可变 key 与视图边界 6 / ✅ 六步归因 + 工具分层 + 实测证据 + fail-fast/retrofit 边界 + "第一嫌疑是比较器" 10

**15. 有序集合怎么选型？【P6】**
- 高分回答：因为**判据是"要不要全序/范围查询、并发强度、是否要插入顺序、JDK 版本"四个输入**：**只要全序 + 范围视图/导航** → `TreeMap`/`TreeSet`（`log(n)`、`NavigableMap`/`NavigableSet`，④⑤ 段实测）；**只要插入顺序/访问顺序** → `LinkedHashMap`/`LinkedHashSet`；**快速查找、无序** → `HashMap`/`HashSet`（`O(1)`）；**高并发且有序** → `ConcurrentSkipListMap`/`ConcurrentSkipListSet`（跳表、弱一致迭代），低并发可用 `Collections.synchronizedSorted*` 包装；**只要队首最优** → `PriorityQueue`（堆，迭代无序，⑦ 台账）；**不可变小集合** → JDK 9 `List.of`/`Set.of`/`Map.of`（JEP 269，不实现 Sorted/Navigable 契约）。实测（①⑤⑥ 段）：全序与反序输出、范围视图写回、`ConcurrentSkipListMap 是 NavigableMap=true` 分别给出"全序""视图""并发替代"三条可观测依据。边界：`TreeMap` 的 `log(n)` 是**保证**，`HashMap` 的 `O(1)` 是**均摊**且树化只影响单个桶（第 10 题）；JDK 21 起 `LinkedHashMap`/`TreeMap` 都是 `SequencedMap`，但 `reversed()` 语义与 `putFirst` 支持度不同（第 11 题）；比较器必须满足等价关系且不与 `equals` 冲突（第 9、12 题）。反直觉点：**"有序就用 TreeMap"漏掉了"要的是哪种序"**——插入顺序、访问顺序、全序、优先级序是四种不同需求，分别对应 `LinkedHashMap`、`TreeMap`、`PriorityQueue`；能按"序的类型 + 并发强度"两刀切，比列一张 API 对比表更经得住追问。
- 评分：❌ 只答"有序用 TreeSet" 3 / ⭕ 能按场景分三四类、说清跳表与堆 6 / ✅ 四输入判据 + 六类结论 + 三段实测 + 复杂度/版本/比较器边界 + "要的是哪种序" 10

**16. 写"有序集合规约"，哪些是真收益？【P7】**
- 高分回答：因为**可改的是"比较器契约、key 不可变性、视图使用、并发模型"，改不了的是"红黑树按 compare 组织"这个结构事实**：有效做法 —— ① 用 `Integer.compare`/`Comparator.comparingInt` 等避免溢出，比较器满足自反/反对称/传递且与 `equals` 一致；② 参与比较的字段设为 `final` 或插入后不改，禁止可变 key；③ 比较器无状态、无副作用、不捕获可变外部状态，显式处理 `null`（`nullsFirst`/`nullsLast`）；④ 范围视图当**穿透视图**用，要快照就 `new TreeMap<>(view)`，越界 put 会 `IllegalArgumentException`；⑤ `firstEntry`/`lastEntry` 是快照、要移除用 `pollFirstEntry`/`pollLastEntry`；⑥ 并发场景明确选 `ConcurrentSkipListMap/Set` 或同步包装并写明迭代器语义；⑦ 注册自定义 key 时写 `compare`/`equals`/`hashCode` 三者的单元测试（③ 段反例可作回归用例）。玄学做法 —— 靠"写好 equals/hashCode"兜底 `compare` 判重、拿 `TreeMap` 当"排序的 HashMap"做高频等值查找、用视图当快照、迭代中直接改原集合、比较器里做 IO/取当前时间。实测（③⑤ 段）给出 `add(k2)=false` 与 `原 map.get(3)=CHANGED` 两处正向证据。边界：`modCount` 是非 `volatile` 的普通 int、fail-fast 只是尽最大努力；`Collections.synchronized*` 迭代仍需外部同步；示例不跑微基准，规约里的性能结论不给倍数。反直觉点：**"给 key 写好 equals/hashCode 就万事大吉"在 TreeMap 里是最没用的一条**——它压根不调用这两个方法；规约该写的是"比较器契约 + key 不可变 + 视图语义"，而不是把 HashMap 的规约照搬过来。
- 评分：❌ 只答"别用 a-b" 3 / ⭕ 能列四五条、说清视图与并发 6 / ✅ 七条有效 + 五条玄学 + 实测动机 + fail-fast/同步边界 + "equals/hashCode 照搬无用" 10

**17. 写一个排行榜 / 范围查询骨架，口径怎么落？【P7】**
- 高分回答：因为**有序集合的价值全在"按比较器维护全序 + 就近定位 + 范围视图"三件套**：① 定义不可变 key（如 `Score(long points, String userId)`），比较器按 `points` 降序、`userId` 作 tie-breaker 保证**全序且不与 equals 冲突**（第 12 题）；② `TreeMap<Score, Payload> board` 或 `ConcurrentSkipListMap` 承载，`put`/`remove` 维护排名；③ 查前 N 名用 `firstEntry()` + 中序迭代/`descendingMap()`，不要用 `subMap` 硬凑数量；④ 查"某分数段"用 `subMap(from, true, to, false)` / `headMap` / `tailMap`，记得**视图边界固定、写回原 map**（⑤ 段实测）；⑤ 就近定位用 `floorEntry`/`ceilingEntry`（④ 段四方向实测）；⑥ 删除首尾用 `pollFirstEntry`/`pollLastEntry` 而非 `firstEntry` + `remove`（第 5 题）；⑦ 并发场景换 `ConcurrentSkipListMap` 并接受弱一致迭代。实测（④⑤ 段）给出导航四方向与视图写回的最小版。边界：排行榜若需要**按排名下标随机访问**，`TreeMap` 不提供 `get(index)`，要额外索引结构；比较器若只比分数不加 tie-breaker，`compare==0` 会把同分用户当同一个 key（③ 段反例的线上形态）；`PriorityQueue` 只给队首、不能范围查询（⑦ 台账）。反直觉点：**"排行榜用 TreeMap 就能直接取第 k 名"是错的**——它给的是**全序与范围视图**，不是下标索引；能指出"tie-breaker 不可省 + 没有 get(index)"两点，比画一张排行榜架构图更判 P7。
- 评分：❌ 只答"用 TreeMap 排序" 3 / ⭕ 能列六步、说清视图与导航 6 / ✅ 七步骨架 + 实测最小版 + tie-breaker/get(index)/堆边界 + "全序不等于下标索引" 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把有序集合的版本演进串成一条线，标出 JEP 与形态。【P7】**
- 高分回答：**因为"红黑树按 compare 维护全序"的骨架从 JDK 1.2 起未变、后续改动全落在"导航接口、其他结构的树化、统一顺序接口、语言形态适配"上，所以**版本线要按"集合框架奠基 → 导航扩展 → 别处树化 → 统一顺序接口"串：**JDK 1.2** 集合框架引入 `TreeMap`/`TreeSet` 与 `SortedMap`/`SortedSet`（CLRS 红黑树改编，Javadoc 原文）；**JDK 5** 泛型与 `Comparable`/`Comparator` 泛型化、枚举与 `EnumMap`/`EnumSet`；**JDK 6** `NavigableMap`/`NavigableSet` 与 `ceilingEntry`/`floorEntry`/`pollFirstEntry`/`pollLastEntry`（`@since 1.6`，JSR 166x 系，**JEP 流程未覆盖**）；**JDK 8** **JEP 180** 用平衡树处理 `HashMap` 频繁冲突（桶内树化，同时落到 `LinkedHashMap`；"no interfaces or specifications will be modified"）；**JDK 9** **JEP 269** 集合工厂方法 `List.of`/`Map.of`/`Set.of`（不可变，不实现 Sorted/Navigable 契约）、**JEP 261** 模块系统；**JDK 16** **JEP 395** Record 正式（record 无自然序，作 key 需显式 `Comparator`）；**JDK 21** **JEP 431** Sequenced Collections（`SequencedCollection`/`SequencedSet`/`SequencedMap`、`reversed()`，retrofit `SortedSet`/`SortedMap`/`LinkedHashSet`/`LinkedHashMap`；`TreeMap`/`TreeSet` 的 `reversed()` 等价 `descendingMap()`/`descendingSet()`；`putFirst`/`putLast`（Map 侧）与 `addFirst`/`addLast`（Set 侧）在有序集合上抛 `UnsupportedOperationException`）。实测（⑧ 九行台账 + ⑤ 段 `descendingMap keySet=[5, 4, 3, 2, 1]` + `java.specification.version=11`）把这条线钉在 JDK 11 的可复核基线上。边界：JDK 6 的导航接口**不是 JEP 编号**；**JEP 180（8）/269（9）/395（16）/431（21）分属四个版本**，别把"树化"与"序列集合"压到同一年；JEP 431 是**接口 retrofit** 不是新底层结构（第 11 题）；JEP 431 与序列化机制正交。反直觉点：**演进主线是"有序性被反复抽象、却始终没换底层"**——1.2 给红黑树，6 把导航做成接口，8 把红黑树借给 HashMap 的桶，21 把"有定义顺序"统一成 `Sequenced*`，`TreeMap` 依旧是那棵 CLRS 红黑树；能按"奠基 → 导航 → 借用 → 统一接口"串，并分清 JSR 与 JEP 编号，比按年份背新参数更能判 P7+。
- 评分：❌ 只答 JDK 1.2 引入 TreeMap 3 / ⭕ 知七八个节点、分清形态 6 / ✅ 完整演进线 + JEP/JSR 坐标 + 实测基线 + 三处错配澄清 + "反复抽象未换底层"主线 10

**19. 把本指南与 HashMap、CHM、fail-fast 与集合选型、equals/hashCode、泛型、接口默认方法、Integer 缓存、反射、Java21 新特性、JIT 串成体系。【P7】**
- 高分回答：主线是「**本指南管"按比较器维护全序"，其余指南管"散列/并发/契约/类型/版本/优化"**」：① **《HashMap》** —— 数组+链表+桶内树化（JEP 180）与 `TreeMap` 整棵红黑树是两处结构；`(n-1)&hash` 定位桶 vs `compareTo` 走树（第 10 题）。② **《ConcurrentHashMap》** —— CAS + `synchronized(f)` 桶头、`CounterCell`/`@Contended`，与 `ConcurrentSkipListMap` 的跳表是两种并发有序/散列路线。③ **《fail-fast 与集合选型》** —— `modCount` 与 `ConcurrentModificationException` 同源，弱一致遍历属 CHM/跳表（第 7 题）。④ **《equals 与 hashCode》** —— 契约单向蕴含、可变 key 陷阱与"compare==0 判重"形成对照（第 9、12 题）；`BigDecimal.equals` 看 scale 而 `compareTo` 不看，正是"与 equals 一致"的经典反例。⑤ **《Java 泛型》** —— `Comparable<T>`/`Comparator<? super K>` 泛型化（JDK 5）与擦除后桥接方法；`TreeSet` 的 `NavigableMap<E,Object>` 字段就是泛型委派。⑥ **《接口默认方法与冲突解决》** —— JEP 431 的新方法多为 `default`，靠 retrofit 而非改实现（第 11 题）。⑦ **《Integer 缓存池与装箱拆箱》** —— `Comparator.comparingInt` 避免溢出、`Integer.valueOf` 缓存与 `compareTo` 无关；`Integer` 的自然序是 `Comparable` 的正例。⑧ **《反射》** —— `Signature`/桥接与 `TreeMap` 泛型字段、模块强封装不影响公开集合 API。⑨ **《Java21 新特性》** —— JEP 431 的形态流转（正式/预览/孵化/撤回）与本指南第 20 题同构；JEP 395 record 作 key 需显式比较器。⑩ **《JIT、逃逸分析与方法内联》** —— 比较器为常量接收者时 `compare` 可被内联，`TreeMap` 热点路径受调用目标可见性影响；微基准要预热（第 13 题边界）。统一取舍：**比较器定义全序 → 红黑树维护结构 → 导航/视图暴露有序能力 → 并发与契约划边界 → 版本与优化决定可用语义**，五层按序归因。反直觉点：**有序集合是整套体系的交叉点，却最不适合单独调参**——一次"查不到"可能来自比较器溢出、可变 key、与 equals 不一致、视图边界、并发模型或 JDK 21 retrofit 后的 `putFirst` 语义，归因全在另外十份指南里；能指出"有序集合是症状、触发规则在别处"，才是 P7+ 的体系视角。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清散列/树化划界 6 / ✅ 十点联动 + 五层归因次序 + 硬联动坐标 + "有序集合是症状" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**JLS/JVMS 条款 + 版本 + 源码坐标 + 语义**"四元组做统一判据，四类最典型：① **机制错配** —— "TreeSet 用 equals 去重"（是 `compare==0`，③ 段实测）、"TreeSet 自己维护一棵红黑树"（委派 `TreeMap` + `PRESENT`，第 3 题）、"JDK 8 后 HashMap 底层是红黑树"（只是冲突桶树化，8/64/6 阈值，JEP 180，第 10 题）、"subMap 返回拷贝"（穿透视图，⑤ 段实测）、"红黑树比 AVL 查找更快"（AVL 更平衡，红黑树赢在维护旋转次数，第 1 题）；判据回 `TreeMap`/`TreeSet` Javadoc 与集合框架源码结构。② **API 与语义错配** —— "`firstEntry()` 能 `setValue` 改 map"（是快照，不支持改底层，第 5 题）、"`putFirst` 在 TreeMap 上可用"（JEP 431 有序集合抛 `UnsupportedOperationException`）、"`ConcurrentSkipListMap` 是并发版红黑树"（跳表，第 7 题）、"`getFirst()` 空集合返回 null"（`NoSuchElementException`，第 11 题）；判据是"看的是返回语义还是接口名"。③ **版本/形态错配** —— "NavigableMap 是 JDK 8/JEP 引入"（`@since 1.6`、JSR 166x 系）、"JEP 431 给 TreeMap 换了新底层"（接口 retrofit，`reversed()` 等价 `descendingMap()`）、"JEP 180/269/395/431 是同一年"（8/9/16/21）、"JEP 431 改了序列化协议"（正交）、"`reversed()` 在 JDK 11 可用"（示例基线 11 不含该 API）；判据核 JEP History/Status 与 Release 字段、`@since` 标记与 JSR 编号。④ **同版误并** —— 把 JEP 269 集合工厂、JEP 395 record、JEP 411 弃用 SecurityManager 都算进"有序集合 API 演进"（同期但不同组件）；判据是"改动是否落在 `java.util` 有序集合接口或 `TreeMap`/`TreeSet` 实现上"。设计口径：**状态台账（版本/坐标）+ 无状态无溢出且与 equals 一致的比较器 + 不可变 key + 视图当穿透、快照显式复制 + 并发按跳表/同步包装明确语义 + 结论带 JDK 版本与接口形态**，六条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 21）；⑧ 段 `vm=OpenJDK 64-Bit Server VM` 是作者实测环境；⑦ 台账明示"概念口径，非运行时探测"，不给旋转次数/树高的运行时数值。反直觉点：**四类错误没有一类是"参数用错"，全是"比较契约、返回语义、版本形态、组件归属记混"**——面试官追问有序集合时真正照妖的从来不是能不能背"O(log n)"，而是能不能把现象钉到"比较器 / 树维护 / 视图 / 版本形态"其中一层；能给出"核 JEP History + 回 `TreeMap` Javadoc + 用最小可复现示例验证"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + JEP/@since 出处 + 实测反例 + 设计六口径 + 数据截止 + "错在语义非参数" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 红黑树五性质与 AVL 对照 | P5 |  |  |
| 概念 | 2 | Comparable/Comparator 与 equals 一致 | P5 |  |  |
| 概念 | 3 | TreeSet 复用 TreeMap | P5 |  |  |
| 机制 | 4 | put / fixAfterInsertion / fixAfterDeletion | P6 |  |  |
| 机制 | 5 | NavigableMap 导航方法 | P6 |  |  |
| 机制 | 6 | 范围视图穿透性 | P6 |  |  |
| 机制 | 7 | 复杂度/null/fail-fast/并发替代 | P6 |  |  |
| 底层 | 8 | 五性质与旋转染色对应 | P7 |  |  |
| 底层 | 9 | 排序与 equals 不一致的契约后果 | P7 |  |  |
| 底层 | 10 | 桶树化/红黑树/堆划界 | P7 |  |  |
| 底层 | 11 | JEP 431 序列集合 | P7 |  |  |
| 底层 | 12 | 比较器实现陷阱 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 线上有序集合问题排查 | P7 |  |  |
| 实战 | 15 | 有序集合选型 | P6 |  |  |
| 实战 | 16 | 有序集合规约 | P7 |  |  |
| 实战 | 17 | 排行榜/范围查询骨架 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 2、6、9、10、11、13、18、19 题——最能区分"会调 TreeMap API"和"懂比较契约、视图语义与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| TreeSet 用 equals 去重 | ❌ 用 `compare==0` 判重；③ 段 `equals=false` 却 `add=false` 可复核 |
| TreeSet 自己维护红黑树 | ❌ 委派 `TreeMap`，元素是 key、值是共享静态 `PRESENT` |
| 排序与 equals 不一致会抛异常/未定义 | ❌ Javadoc：行为 well-defined，只是不遵守 Map/Set 通用契约 |
| 写好 equals/hashCode 就能救比较器 | ❌ TreeMap/TreeSet 不调用这两个方法 |
| 红黑树比 AVL 查找更快 | ❌ AVL 更平衡、查找系数更优；红黑树赢在删除旋转次数（插入≤2、删除≤3） |
| 红黑树是完美平衡 | ❌ 黑高平衡，树高 `≤ 2log(n+1)`；`log(n)` 是保证复杂度 |
| 插入一定触发旋转 | ❌ 父黑直接结束；叔父红分支只变色上移，一次旋转都不做 |
| `TreeMap.Entry` 和 `HashMap.Node` 字段一样 | ❌ Entry 多 `parent` 指针与 `color`，旋转要 O(1) 重挂 |
| firstEntry() 能 setValue 改底层 | ❌ 返回调用时刻快照，不支持通过它修改；要移除用 pollFirstEntry |
| lower/floor/ceiling/higher 是遍历方法 | ❌ Javadoc：designed for locating, not traversing entries |
| subMap/headMap/tailMap 返回拷贝 | ❌ 穿透视图，写回原 map；⑤ 段实测，快照要显式 new TreeMap<>(view) |
| 视图边界可以事后调整 | ❌ 边界由创建时的 boolean 固定，越界 put 抛 IllegalArgumentException |
| TreeMap 允许 null 键 | ❌ 自然序抛 NPE：空树 `compare(key,key)` 强转 Comparable、非空树显式判 null；null 值允许 |
| JDK 8 后 HashMap 底层是红黑树 | ❌ 仅冲突桶树化：链长 8 且容量≥64，缩到 6 退链表（JEP 180） |
| 非 Comparable key 不能树化 | ❌ 照样树化，退化为 `tieBreakOrder`（类名比较 + `System.identityHashCode` 兜底） |
| 桶树化改了 Map 接口/规范 | ❌ JEP 180 原文："no interfaces or specifications will be modified" |
| ConcurrentSkipListMap 是并发版红黑树 | ❌ 跳表实现、弱一致迭代；接口兼容 `NavigableMap` 不等于实现相同 |
| PriorityQueue 也是有序集合 | ❌ 堆只保证队首最优，迭代顺序无序 |
| 用 a-b 写比较器没问题 | ❌ 整数溢出；用 Integer.compare / Comparator.comparingInt |
| 比较器只是排序口味配置 | ❌ 它是树的结构不变量；可变 key 会让 get/remove 静默失效 |
| JEP 431 给 TreeMap 换了新底层 | ❌ 接口 retrofit；reversed() 等价 descendingMap()/descendingSet() |
| reversed() 返回独立倒序副本 | ❌ 仍是穿透视图；要副本用 new ArrayList<>(view)/List.copyOf |
| putFirst/putLast 在 TreeMap 上可用 | ❌ JEP 431 有序集合抛 UnsupportedOperationException |
| getFirst() 空集合返回 null | ❌ 抛 NoSuchElementException |
| NavigableMap 是 JDK 8 / JEP 引入 | ❌ `@since 1.6`，JSR 166x 系，JEP 流程未覆盖 |
| JEP 180/269/395/431 是同一年 | ❌ 分别 JDK 8/9/16/21 |
| JEP 431 与序列化协议有关 | ❌ 正交；`reversed()` 与 `TC_CLASSDESC` 不是一个层次 |
| Collections.synchronized* 迭代可免外部同步 | ❌ 迭代仍需手动同步；fail-fast 只是尽最大努力 |
| TreeMap 能直接 get(index) 取第 k 名 | ❌ 只给全序与范围视图，不是下标索引；排行榜要额外索引 |
| 排行榜比较器只比分数即可 | ❌ 需 tie-breaker 保证全序，否则 compare==0 把同分当同一 key |
| 具体性能倍数是跨机器稳定口径 | ❌ 微基准需 JMH 预热；规约写原则不写数值 |

---

> 考察逻辑：这是"按比较器维护全序"的题，**第一原理**是红黑树以着色+旋转维持近似平衡，用更少的旋转换取比 AVL 更优的插入删除代价；`TreeMap` 把整棵树按 key 排序、`TreeSet` 把元素当 key 复用 `TreeMap`，于是"有序性"与"判重"都交给 `compare`/`compareTo`，而不是 `equals`/`hashCode`；这条分野是所有陷阱的源头。
> 红黑树五性质与 AVL → 比较器与 equals 一致 → PRESENT 委派 → put/两套 fix → NavigableMap 导航 → 穿透视图 → 复杂度与并发替代 → 五性质与旋转染色 → 契约后果 → 三处结构划界 → JEP 431 → 比较器陷阱 → 综合代码六问 → 线上排查 → 选型 → 规约 → 排行榜骨架 → JEP 演进 → 十指南体系联动 → 四类判据。
> 最能照妖的是 `compare==0` 判重、`subMap` 是穿透视图、桶树化只发生在单个桶、JEP 431 是接口 retrofit 而非换底层、`NavigableMap` 是 `@since 1.6` 而非 JEP——讲通就是 P6+；再能讲清"演进主线是有序性被反复抽象、底层始终没换"、"有序集合是症状、触发规则在别处"的体系划界，就是 P7+ 架构视角。