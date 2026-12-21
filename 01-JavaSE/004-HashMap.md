# HashMap 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（实现即考点，须考到核心字段、状态机、关键方法流程、CAS/加锁路径）
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道数组+链表+红黑树、能说 `hashCode`/`equals` 契约、null 允许、非线程安全、默认容量 16 与负载因子 0.75 |
| **P6（中级）** | 讲清 `hash()` 扰动、`putVal` 主流程、`resize` 高低位拆分、8/64/6 树化阈值、2 的幂与 `tableSizeFor`、`modCount` fail-fast、JDK7 头插死循环 → JDK8 尾插 |
| **P7+（高级/架构）** | 打通 `TreeNode.split` 的 `lc <= UNTREEIFY_THRESHOLD`、`tableSizeFor` 位运算、`MAXIMUM_CAPACITY` 停止扩容、三个空钩子与 LinkedHashMap、可变 key 泄漏链、与 CHM / 线程池 / 虚拟线程的体系对照，能做源码级选型与线上问题定位 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 HashMap 当"哈希表"背概念）
- 第二层 4 题平均 < 7 分 → 仅停在会用、不懂实现
- 第三层 5 题偏低 → 源码认知不足，上限 P6
- 第四层实战题（尤其第 16、17 题）→ 有无真实并发/缓存治理经验的分水岭
- 第五层 → 区分是否具备底层体系视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 基础薄弱 |
| 62~100 | 八股背诵到位，缺源码与实战，初级 |
| 101~140 | 源码扎实、有实战，P6 水平 |
| 141+ | 源码级 + 体系联动 + 生产治理，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 定位辨析：HashMap 在集合框架里处于什么位置？它"不是"什么？【P5】**
- 高分回答：`java.util.HashMap` 是 `Map` 接口的**哈希表实现**，JDK 1.2 引入（替代 `Hashtable` 的定位），JDK 8 结构性重写。它**不实现** `ConcurrentMap`、不保证顺序（区别于 `LinkedHashMap` 插入序 / `TreeMap` 排序）、不保证线程安全、不保证迭代期间结构性修改安全（fail-fast）。因为底层是 `Node<K,V>[] table` 按 hash 分桶，所以 `get/put/remove` 均摊 O(1)，但最坏（全碰撞且未树化）退化到 O(n)，树化后 O(log n)。边界：均摊 O(1) 的前提是 hash 分布均匀 + 负载因子控制下链表短；**有序性与线程安全都要靠别的类**（与 #16 CHM、#33 TreeMap/TreeSet 联动）。反直觉点：HashMap 的 `entrySet()` / `keySet()` 返回的是**视图**而非拷贝，遍历时改结构会抛 `ConcurrentModificationException`——很多人以为"取出来就独立了"。
- 评分：❌ 只答"key-value 存储" 3 / ⭕ 知哈希实现说不清四个"不是" 6 / ✅ 定位 + 四个边界 + 复杂度前提 + 视图语义 10

**2. 结构辨析：JDK 8 的底层结构是什么？Node 有哪些字段？【P5】**
- 高分回答：主体是 `transient Node<K,V>[] table`，每个桶是链表或红黑树。`Node<K,V>` 实现 `Map.Entry<K,V>`，字段为 **`final int hash; final K key; V value; Node<K,V> next;`**——`hash` 与 `key` 是 final（放进表后不可变，避免定位失效），`value` 与 `next` **不是 volatile**（HashMap 不做并发保证，这是它与 CHM `Node` 的关键差别，CHM 的 `val/next` 是 volatile）。链表过长时节点被替换为 `TreeNode extends LinkedHashMap.Entry<K,V>`（后者又 extends `HashMap.Node`），`TreeNode` 增加 `parent/left/right/prev/red` 红黑树字段，但仍保留 `next/prev` 维持链表顺序，便于 `untreeify` 退化。边界：`table` 长度恒为 2 的幂，默认 `DEFAULT_INITIAL_CAPACITY = 1 << 4 = 16`，最大 `MAXIMUM_CAPACITY = 1 << 30`。反直觉点：**树化后桶里仍是一条链表**——TreeNode 的双链 `prev/next` 与红黑树指针并存，所以 `TreeNode.split` 能像链表一样拆高低位，再按 `lc <= 6` 决定是否退化回普通 Node。
- 评分：❌ 只答"数组+链表+红黑树" 3 / ⭕ 知结构说不清 Node 字段与继承链 6 / ✅ Node 四字段 final 性 + TreeNode 继承链 + 容量常量 + 与 CHM 对照 10

**3. 契约辨析：作为 key 的对象要满足什么？null key / null value 怎么处理？【P5】**
- 高分回答：key 必须**同时正确重写 `hashCode()` 与 `equals()`**，且满足：equals 相等 ⇒ hashCode 必相等（反之不成立）；参与 hashCode 的字段在作为 key 期间**不可变**。因为 `putVal` 先用 `hash(key)` 定桶、再用 `if (p.hash == hash && ((k = p.key) == key || (key != null && key.equals(k))))` 比对，所以只重写其一都会导致"逻辑相等却取不到值"。`hash(null) = 0`，**null key 恒定落在第 0 个桶且只允许一个**（第二次 put 会覆盖 value）；null value 允许多个，且 `get` 返回 null 时**无法区分"key 不存在"与"key 存在但值为 null"**，须用 `containsKey` 二次确认——这正是 CHM 拒绝 null 的歧义根因（与 #16 CHM 第 2 题联动）。实测（JDK 11）：`hash(null)=0`、`get(k)=null / containsKey(k)=true`、`get(absent)=null / containsKey(absent)=false`。反直觉点：**HashMap 允许多把"看不到"的 key**——null value 让 `get` 这个最常用的方法失去判别力，而 `containsKey` 是额外一次哈希查找，不是免费补判。
- 评分：❌ 只答"要重写 hashCode 和 equals" 3 / ⭕ 知契约说不清 null 歧义 6 / ✅ 双向契约 + 不可变要求 + putVal 比对链 + null 桶位 + 实测 10

### 第二层：核心机制【区分中级水平】

**4. 散列细节：`hash()` 做了什么？为什么容量必须是 2 的幂？【P6】**
- 高分回答：`static final int hash(Object key) { int h; return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16); }`——**高位扰动**：把 hashCode 高 16 位异或进低 16 位。因为桶下标是 `(n - 1) & hash`，`n` 较小时只有 hash 的低几位参与定位（n=16 只看低 4 位），若 hashCode 高位有良好分布而低位集中（如 `Integer` 的连续值、自定义对象高位编码），会大量碰撞；一次异或把高位信息混进低位，成本极低（一次移位一次异或）。**2 的幂**带来两个好处：① `(n-1) & hash` 等价于 `hash % n` 但更快（位与代替取模）；② 扩容 `n → 2n` 时，元素新下标只可能是**原下标 j 或 j + oldCap**（由 `hash & oldCap` 这一位决定），于是 `resize` 能拆成高低位两条链直接搬，无需重新计算每个 key 的哈希。实测（JDK 11）：`hashCode=0x12345678` 经扰动为 `0x1234444c`，`index(16)=12`、`index(32)=12`；遍历 10000 个 hash 做 16→32 扩容，`留原位=5008 / 移到 +16=4992 / 其他=0`。边界：扰动**不是加密哈希**，对抗不了刻意构造的碰撞（见第 12 题树化）；`HashMap` 不能用非 2 幂容量，`tableSizeFor` 会把任意初始容量向上取到 2 的幂（第 11 题）。反直觉点：**"2 的幂"不是性能洁癖，而是扩容算法的成立条件**——换掉它，`resize` 就得逐元素重新取模，JDK 8 那套 O(n) 高低位拆分直接失效。
- 评分：❌ 只背"高低位异或" 3 / ⭕ 知扰动说不清 2 的幂与扩容关系 6 / ✅ 源码 + 扰动动机 + 位与/取模 + 高低位拆分 + 实测 + 边界 10

**5. 源码流程：逐行讲清 `putVal` 的流程。【P7】**
- 高分回答：

> 源码节选 · `java.util.HashMap.putVal`（OpenJDK 8u，节选保留原逻辑）

```java
final V putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict) {
    Node<K,V>[] tab; Node<K,V> p; int n, i;
    if ((tab = table) == null || (n = tab.length) == 0)
        n = (tab = resize()).length;                       // ① 懒初始化
    if ((p = tab[i = (n - 1) & hash]) == null)
        tab[i] = newNode(hash, key, value, null);          // ② 空桶直接放
    else {
        Node<K,V> e; K k;
        if (p.hash == hash && ((k = p.key) == key || (key != null && key.equals(k))))
            e = p;                                          // ③ 桶头即目标
        else if (p instanceof TreeNode)
            e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value);
        else {
            for (int binCount = 0; ; ++binCount) {         // ④ 尾插遍历链表
                if ((e = p.next) == null) {
                    p.next = newNode(hash, key, value, null);
                    if (binCount >= TREEIFY_THRESHOLD - 1) // -1 for 1st，即插第 9 个
                        treeifyBin(tab, hash);
                    break;
                }
                if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k))))
                    break;
                p = e;
            }
        }
        if (e != null) {                                    // ⑤ 覆盖旧值
            V oldValue = e.value;
            if (!onlyIfAbsent || oldValue == null) e.value = value;
            afterNodeAccess(e);
            return oldValue;
        }
    }
    ++modCount;
    if (++size > threshold) resize();                      // ⑥ 计数与扩容
    afterNodeInsertion(evict);
    return null;
}
```

  六步：① `table` 为 null 时 `resize()` 懒初始化（**构造时不建表**）；② `(n-1)&hash` 定位，空桶直接 `newNode`；③ 桶头命中则 `e=p`，否则 `TreeNode` 走 `putTreeVal`，否则进链表循环；④ **尾插**（JDK 7 是头插），遍历中 `binCount` 从 0 起、统计插入前的已有节点数，`binCount >= TREEIFY_THRESHOLD - 1 = 7`（即桶里已有 8 个节点、**插入第 9 个**）调 `treeifyBin`；⑤ 找到 `e` 则覆盖 value（`onlyIfAbsent` 控制 `putIfAbsent`），调 `afterNodeAccess` 并**直接返回 oldValue**（不走 modCount/size）；⑥ 新增才 `++modCount`、`++size > threshold` 触发 `resize()`、`afterNodeInsertion(evict)`。三个 `afterNode*` / `afterNodeAccess` 在 HashMap 里是**空钩子**，留给 LinkedHashMap 实现（第 19 题）。反直觉点：**覆盖已有 key 不算结构性修改**——`modCount` 与 `size` 都不动、也不触发 resize，所以 `map.put(k, newV)` 期间另一个线程在遍历不会因此抛 CME（与 #17 fail-fast 联动，这是 fail-fast "best-effort" 的又一层含义）。
- 评分：❌ 流程说不清 3 / ⭕ 知大体但答不出尾插/树化判断/钩子 6 / ✅ 六分支 + binCount 精确口径 + modCount 只在新增 + 三个空钩子 10

**6. 源码流程：`resize()` 怎么扩容？高低位链拆分是什么？【P7】**
- 高分回答：`resize()` 分两段。**算新容量**：`oldCap > 0` 时若 `oldCap >= MAXIMUM_CAPACITY` 则 `threshold = Integer.MAX_VALUE` 并**直接返回 oldTab（不再扩容）**；否则 `newCap = oldCap << 1`，且 `oldCap >= DEFAULT_INITIAL_CAPACITY(16)` 时 `newThr = oldThr << 1`（阈值翻倍）。`oldCap == 0` 且 `oldThr > 0` 时（构造传了 initialCapacity，`threshold` 暂存了 `tableSizeFor` 结果）`newCap = oldThr`；纯默认构造则 `newCap = 16`、`newThr = 0.75f * 16 = 12`。**搬数据**：遍历 oldTab 每个桶，单节点按 `e.hash & (newCap-1)` 直接放；链表用 **`loHead/loTail` 与 `hiHead/hiTail` 四条链**，按 `(e.hash & oldCap) == 0` 判：为真进低位链放 `newTab[j]`，为假进高位链放 `newTab[j + oldCap]`；`TreeNode` 走 `split` 同理拆两棵树，且 `lc <= UNTREEIFY_THRESHOLD(6)` 时把该树 `untreeify` 回链表。因为容量翻倍只多出一位（oldCap 那一位），所以**不需要重新 hash**，一次遍历即可完成 O(n) 迁移，且**保持原链表相对顺序**（尾插 + 顺序追加），这正是 JDK 7 头插倒序迁移导致多线程死循环的修复（第 13 题）。反直觉点：**扩容不是"重新分配所有元素"，而是"按一个 bit 把每个桶劈成两半"**——所以扩容后同桶元素只有两个去处，JDK 8 才有底气把树化门槛设到 8 而不怕迁移成本爆炸（与 #16 CHM 的 `ForwardingNode` 高低位拆分同源）。
- 评分：❌ 只答"容量翻倍" 3 / ⭕ 知翻倍说不清 lo/hi 链 6 / ✅ 容量三种分支 + MAXIMUM_CAPACITY 终止 + 四条链与 j/j+oldCap + split + 顺序保持 10

**7. 树化：8 / 64 / 6 三个数字分别是什么？为什么到 8 不直接变红黑树？【P6】**
- 高分回答：`TREEIFY_THRESHOLD = 8`（`putVal` 里 `binCount >= TREEIFY_THRESHOLD - 1`，即桶里已有 8 个节点、插入**第 9 个**时调 `treeifyBin`）、`MIN_TREEIFY_CAPACITY = 64`（`treeifyBin` 首句 `if (tab == null || (n = tab.length) < MIN_TREEIFY_CAPACITY) resize();`，**容量不足 64 时只扩容不树化**）、`UNTREEIFY_THRESHOLD = 6`（`TreeNode.split` 里 `lc <= UNTREEIFY_THRESHOLD` 触发 `untreeify`，是 **≤ 6** 而非"少于 6"）。因果链：容量小时冲突主要源于桶位不足，扩容能把一条链按 `hash & oldCap` 劈成两半，比建红黑树开销低且更治本；只有容量已达 64 还出现长度 8 的链，才认定为哈希分布/恶意碰撞问题并转成 `TreeNode`。8 与 6 之间的**滞回（hysteresis）**防止在阈值附近反复树化/退化抖动；源码注释给出泊松分布依据：**在默认扩容阈值 0.75 下，桶中节点数近似服从参数约 0.5（不是 0.75）的泊松分布**，注释列表里 `8: 0.00000006`（即 6×10⁻⁸，千万分之 0.6）、`more: less than 1 in ten million`（超过 8 不到千万分之一），正常数据几乎不会树化。"千万分之六"是常见口算误读，大了 10 倍。实测（JDK 11）：构造 9 个 `hashCode()` 恒为 1 的碰撞 key 放进默认 HashMap，`size=9`、`get(C8)=8` 全部正常——因为容量还在 16/32，走的是 `resize` 而非树化，链表仍能工作（与 #16 CHM 第 12 题同构）。边界：树化前提还要求 `table` 非 null 且桶位有效；`TreeNode` 保留链表指针，故退化是 O(n) 的 `untreeify`。反直觉点：**"链表到 8 就变红黑树"是错的**——先扩容、扩容到 64 以上才真树化；树化是对"异常 hash 分布"的兜底，不是常规路径。
- 评分：❌ 答"到 8 就树化" 3 / ⭕ 知三个数说不清先后顺序 6 / ✅ 先扩容后树化 + binCount 精确口径 + ≤6 + 泊松参数 0.5 与 6×10⁻⁸ + 实测 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. 容量与阈值：`tableSizeFor` 的位运算、构造时 `threshold` 的暂存、以及 0.75 的取舍？【P7】**
- 高分回答：`static final int tableSizeFor(int cap) { int n = cap - 1; n |= n >>> 1; n |= n >>> 2; n |= n >>> 4; n |= n >>> 8; n |= n >>> 16; return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1; }`——五次移位把最高位以下的位全填 1，再 +1 得到 **≥ cap 的最小 2 的幂**（`cap-1` 是为了 cap 本身已是 2 的幂时不翻倍）。构造器 `HashMap(int initialCapacity, float loadFactor)` **只**校验并设 `this.loadFactor` 与 `this.threshold = tableSizeFor(initialCapacity)`，**不创建 table**；第一次 `putVal` 进 `resize()` 时把 `oldThr`（即暂存的 threshold）当作 `newCap`，再算 `newThr = (float)newCap * loadFactor`。默认 `DEFAULT_LOAD_FACTOR = 0.75f`、`DEFAULT_INITIAL_CAPACITY = 16` ⇒ 初始 `threshold = 12`，`++size > threshold`（即**第 13 个**不同 key）触发首次扩容到 32。0.75 是**时间/空间折中**：太小则频繁 resize（每次 O(n) 迁移），太大则链表变长、查询退化；源码注释用泊松分布说明 0.75 下 8 节点桶概率极低。边界：`loadFactor` 可自定义甚至 >1，但阈值与树化概率的推导都按 0.75 标定；`threshold` 在表未初始化时**语义是容量**而非阈值，这是读源码最易卡住的一行。反直觉点：**`new HashMap<>(1000)` 不会创建 1000 长度的表，而是记下 1024，等第一次 put 才真分配**——所以"预估容量避免扩容"的正确写法是传 `expectedSize / 0.75 + 1`，否则第 **769** 个元素就触发扩容（反射实测：`new HashMap<>(1000)` 首次 put 分配容量 1024、阈值 768，第 769 个才触发 1024→2048；751 是按 1000×0.75 口算的错值，与第 15 题口径一致）。
- 评分：❌ 只答"容量取 2 的幂" 3 / ⭕ 知位运算说不清 threshold 暂存 6 / ✅ tableSizeFor 五行 + 构造不建表 + 13 个触发 + 0.75 折中 + 预估容量写法 10

**9. 查询与删除：`getNode` / `removeNode` 的流程，以及为什么删除要特殊处理树节点？【P6】**
- 高分回答：`getNode(int hash, Object key)`：先判 `table != null && (n = table.length) > 0 && (first = tab[(n-1)&hash]) != null`；桶头命中（`hash == hash && (k == key || key.equals(k))`）直接返回；否则若 `first instanceof TreeNode` 走 `getTreeNode` → `find`（红黑树查找，但 `TreeNode` 仍保留 `next` 链表，必要时可线性遍历）；否则沿 `next` 链逐个比对。`removeNode` 先定位并记住 `node`，`TreeNode` 走 `removeTreeNode`（涉及红黑树旋转与 `untreeify` 判定），链表则改前驱 `next` 或把 `tab[index]` 指向 `node.next`；最后 `++modCount; --size; afterNodeRemoval(node)`。因为删除是**结构性修改**，所以 `modCount` 必增；而 `putVal` 覆盖旧值不增（第 5 题），两者不对称。边界：`containsKey` 复用 `getNode(...) != null`，`containsValue` 则是**双重遍历全表**（O(n)），与 `size` 精确计数无关；`clear()` 只把 table 各位置 null、不缩容。反直觉点：**`remove` 比 `put` 更容易触发 fail-fast**——哪怕删的是自己刚 put 的 key，`modCount` 也会变，遍历途中一删就抛 CME；而覆盖 value 反而安全。
- 评分：❌ 流程说不清 3 / ⭕ 知哈希定位说不清树节点分支 6 / ✅ getNode 三分支 + removeTreeNode + modCount 不对称 + containsValue 复杂度 10

**10. 状态字段：`size` / `modCount` / `threshold` / `loadFactor` 各自语义？fail-fast 怎么实现？【P6】**
- 高分回答：`size` 是**精确**的键值对数量（`transient int size`，与 CHM 的 `baseCount + CounterCell` 近似值形成对照，见 #16 CHM 第 10 题）；`modCount` 记录**结构性修改**次数（新增/删除/扩容/clear，覆盖 value 不算），用于迭代器 best-effort 检测；`threshold` 是扩容阈值（`capacity * loadFactor`），未初始化时暂存初始容量；`loadFactor` 是 `final float`。迭代器构造时 `expectedModCount = modCount`，每次 `next()` / `forEachRemaining` / `remove()` 前 `checkForComodification()` 比对，不等抛 `ConcurrentModificationException`。因为只是"检查点比对"且无锁、`modCount` 非 volatile，所以 fail-fast 是**尽力而为**而非保证：并发修改未必立刻被发现，单线程在循环里 `put` 则必然在下个检查点暴露。实测（JDK 11）：`m5` 含 a/b 两元素，遍历中 `put("c",3)` → `ConcurrentModificationException`（若只有 1 个元素，`next()` 后 `hasNext()` 返回 false 且**不检查 modCount**，反而不抛）。边界：迭代器的 `remove()` 是唯一合法的结构性修改，它同步 `expectedModCount = modCount`；`entrySet().removeIf` 等同样受约束。反直觉点：**"遍历中改了却不抛"不代表安全**——只有 1 个元素时那个坑就是活证据，说明 fail-fast 是调试辅助、不是并发契约（与 #17 fail-fast 指南联动）。
- 评分：❌ 以为 fail-fast 是并发保证 3 / ⭕ 知 modCount 说不清检查点与覆盖例外 6 / ✅ 四字段 + 检查点机制 + best-effort + 实测 + 迭代器 remove 例外 10

**11. 演进辨析：JDK 7 → JDK 8 的 HashMap 改了什么？为什么改？【P7】**
- 高分回答：四个结构性变化：①**头插 → 尾插**：JDK 7 `transfer()` 扩容时头插导致链表**倒序**，多线程并发 resize 可形成环形链表、`get` 死循环 CPU 100%；JDK 8 用 `loHead/loTail` + `hiHead/hiTail` 尾插保持相对顺序，死循环修复（但**并发 put 仍会丢数据/覆盖**，并未变成线程安全）。②**引入红黑树**：`TreeNode` + 8/64/6 阈值，把最坏查询从 O(n) 压到 O(log n)。③**`hash()` 简化**：JDK 7 多次扰动，JDK 8 只一次 `h ^ (h >>> 16)`，配合树化兜底，够用且更快。④**扩容重写**：`resize()` 按 `hash & oldCap` 拆高低位，不再逐元素重算下标；`Entry` 改名 `Node`，`table` 仍懒初始化。动机：JDK 7 的两个痛点——并发扩容死循环（虽非承诺场景但线上致命）、恶意/退化 hash 导致的性能悬崖。边界：JDK 8 的 `HashMap` 仍是 fail-fast、仍非线程安全，高并发必须用 `ConcurrentHashMap`（与 #16 联动）；JDK 9+ 有 `Map.of` 不可变工厂，但与 HashMap 实现无关。反直觉点：**"修了死循环"不等于"修了并发"**——JDK 8 只是把最吓人的症状（CPU 打满）换成更隐蔽的静默丢数据，实测 8 线程 × 1000 互异 key 并发 put 得到 `size` 明显小于 8000（不同机器/调度波动很大，文中样本 5886~~7676，另一环境 3408~~3922），这才是升级后更该警惕的坑。
- 评分：❌ 只答"加了红黑树" 3 / ⭕ 知两点说不清死循环成因 6 / ✅ 四点改动 + 环形链表推演 + 并发仍不安全 + 实测 10

**12. 并发深潜：JDK 8 并发 put 具体坏在哪？为什么不会死循环但仍丢数据？【P7】**
- 高分回答：JDK 8 并发 put 的损坏面有三类：①**覆盖丢失**——两线程同时读到同一空桶为 null，各自 `newNode` 后写 `tab[i]`，后写覆盖先写；②**size 失真**——`++size` 非原子、且 `++modCount` 与 `resize` 交叉，导致 `size` 小于实际节点数；③**resize 期间丢链**——一个线程在 `resize` 搬 `lo/hi` 链，另一个线程往 oldTab 的桶里尾插，这部分节点不会被迁移到 newTab，随后 oldTab 被丢弃。因为 JDK 8 是**尾插且保持顺序**，不会再像 JDK 7 头插那样把链表反转成环，所以 `get` 不会无限循环；但 `Node.next` 与 `tab[i]` 都是普通字段（无 volatile、无 CAS、无锁），所以上述竞态全部成立。实测（JDK 11，`HashMapDemo` / `HashMapComprehensiveDemo`，8 线程 + `CountDownLatch` 对齐起点 + 循环放大，连跑 3 次；**具体数值随机器/调度浮动很大**，另一台同版本 JDK 11 上得到 3408/3502/3922，性质一致）：`HashMap 预期=8000 实际=5886 / 7676 / 7118`，而同参数 `ConcurrentHashMap 预期=8000 实际=8000`。修复：并发场景换 `ConcurrentHashMap`（锁桶头 + CAS 空桶，见 #16），或外部同步/`Collections.synchronizedMap`（但后者全表一把锁）。反直觉点：**并发 bug 从"打满 CPU"变成"少了几条数据"后更难发现**——没有异常、没有堆栈、没有告警，只在业务对账时暴露；所以"JDK 8 已修死循环"常被误读成"可以并发写"。
- 评分：❌ 只答"非线程安全" 3 / ⭕ 知丢数据说不清三类竞态 6 / ✅ 三损坏面 + 无 volatile/CAS 根因 + 尾插不成环 + 实测数据 + 修复 10

### 第四层：实战应用【照妖镜区】

**13. 选型：把 HashMap 与 Hashtable / synchronizedMap / LinkedHashMap / TreeMap / ConcurrentHashMap 按维度对比。【P6】**
- 高分回答：因为"线程安全、null 容忍、顺序、迭代一致性"这四者互相制约，所以不存在"全面更好"的 Map，选型只能按维度对照业务约束：按维度给结论——**线程安全**：HashMap/LinkedHashMap/TreeMap 无；Hashtable 与 `Collections.synchronizedMap` 全表一把 `synchronized`（并发度 1，且包装器迭代仍需手动 `synchronized(map)`）；CHM 空桶 CAS、冲突锁单桶、读不锁。**null**：HashMap/LinkedHashMap 允许 1 个 null key + 多 null value；Hashtable、CHM、ConcurrentSkipListMap 不允许；`synchronizedMap` **不检查 null**，由被包装的 map 决定（包装 HashMap 就允许，见 #16 CHM 第 14 题）。**顺序**：HashMap/Hashtable/CHM 无序；LinkedHashMap 插入序或 `accessOrder=true` 的 LRU 访问序；TreeMap/ConcurrentSkipListMap 按 key 排序（O(log n)）。**复杂度**：哈希表均摊 O(1)，树/跳表 O(log n)。**迭代**：除 CHM 弱一致外，其余多为 fail-fast（Hashtable 的 `Enumerator` 也是 fail-fast）。**选型**：单线程通用 HashMap；需要 LRU/确定性遍历用 LinkedHashMap；需要排序用 TreeMap；高并发用 CHM；Hashtable 仅遗留兼容。反直觉点：**`synchronizedMap` 不是"CHM 的简化版"**——它把整张表锁成串行，且 `null` 行为随底层 map 漂移，是"最容易被当成安全其实最不可控"的一个。
- 评分：❌ 只答"CHM 性能好" 3 / ⭕ 知差异但不给维度 6 / ✅ 六维度逐项 + 选型 + synchronizedMap null 边界 10

**14. 陷阱：为什么不能用可变对象做 key？内存泄漏链是什么？【P6】**
- 高分回答：因为 `putVal` 用 `hash(key)` 决定桶位并把该 hash **final** 存进 `Node.hash`，之后 `getNode` 仍按 `(n-1)&hash(newKey)` 定位；若 key 参与 `hashCode()` 的字段被改动，新 hash 指向**另一个桶**，原桶里的 Node 永远不会被命中——既 `get` 不到，也 `remove` 不掉，`containsKey` 为 false，但 `size` 仍算它、GC 仍通过 `table → Node → key` 强引用链持有它，形成**逻辑内存泄漏**。扩容也救不了：resize 按 `Node.hash`（旧值）拆分，不会重新调用 key 的 `hashCode()`。实测（JDK 11）：`MutableKey(10)` put 后改 `id=99`，`get(原引用)=null`、`remove(new MutableKey(10))=null`、`size=1`。修复：key 用不可变对象（`String`/`Integer`/`record` 或自定义类字段全 final 且不重写可变字段 hashCode），或改动前先 `remove` 再重新 `put`；缓存场景干脆用 `String`/`Long` 等业务 ID 做 key。反直觉点：**泄漏的不是 value 而是"key 与桶位的绑定关系"**——Node 里存的是**旧 hash 快照**，所以即使把 key 改回原值，`hash` 字段不匹配仍可能取不到；这条链与 #34 垃圾判定/引用类型的"不可达 ≠ 泄漏"判据是互补的（对象可达但业务上永远用不到）。
- 评分：❌ 只答"取不到值" 3 / ⭕ 知取不到说不清泄漏链 6 / ✅ hash final 快照 + 换桶 + get/remove 均失效 + resize 不重算 + 实测 + 修复 10

**15. 工程实践：预估容量怎么写？为什么 `new HashMap<>(1000)` 仍可能扩容？【P6】**
- 高分回答：因为 `threshold = capacity * loadFactor = capacity * 0.75`，要装 N 个元素不扩容需 `capacity >= N / 0.75 + 1`，再交给 `tableSizeFor` 向上取 2 的幂。所以装 1000 个应写 `new HashMap<>((int)(1000 / 0.75f) + 1)` = **1334** → `tableSizeFor(1334)` 仍得 2048，阈值 1536，不会扩容；直接 `new HashMap<>(1000)` 得容量 1024、阈值 768，**第 769 个元素就触发 resize 到 2048**，白做一次全表迁移。Guava `Maps.newHashMapWithExpectedSize(N)` / JDK 19+ `HashMap.newHashMap(N)` 就是封装这个公式。边界：预估只影响**首次分配与首次阈值**，元素持续增加仍会扩容；`loadFactor` 自定义时公式要跟着换。反直觉点：**初始容量参数不是"能装多少个"，而是"表的长度"**（且会被向上取幂），真正决定扩容时机的是 `capacity × 0.75`——把两者混为一谈是"明明预分配了还是慢"的常见根因（与第 8 题联动）。
- 评分：❌ 直接传 N 3 / ⭕ 知 0.75 说不清公式 6 / ✅ 公式 + 1334/2048 + 769 触发点 + 工厂封装 + loadFactor 边界 10

**16.【综合代码题】读下面实测通过的代码，回答四问。【P7】**

> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；并发丢数据为偶发行为，用 `CountDownLatch` 对齐起点 + 循环放大，需多次运行观察差异）

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

/** 综合代码题：扰动函数、扩容高低位拆分、可变 key 泄漏、并发丢数据与修复。
 *  可重复运行；并发丢数据为偶发行为，用 CountDownLatch 对齐起点 + 循环放大，需多次运行观察差异。 */
public class HashMapComprehensiveDemo {

    static int hash(Object key) {
        int h;
        return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
    }
    static int index(int h, int n) { return (n - 1) & h; }

    static class MutableKey {
        int id;
        MutableKey(int id) { this.id = id; }
        @Override public int hashCode() { return Integer.hashCode(id); }
        @Override public boolean equals(Object o) {
            return o instanceof MutableKey && ((MutableKey) o).id == id;
        }
    }

    public static void main(String[] args) throws Exception {
        // ① null key 的 hash 恒为 0，落在第 0 个桶
        System.out.println("① hash(null)=" + hash(null)
                + " hash(\"a\")=" + hash("a") + " index(16)=" + index(hash("a"), 16));

        // ② 扩容 16->32：下标只可能不变或 +16（oldCap），即高低位链拆分
        int same = 0, moved = 0, other = 0;
        for (int h = 0; h < 10000; h++) {
            int d = index(h, 32) - index(h, 16);
            if (d == 0) same++; else if (d == 16) moved++; else other++;
        }
        System.out.println("② 16->32 扩容: 留原位=" + same + " 移到 +16=" + moved + " 其他=" + other);

        // ③ 可变 key：改字段后既 get 不到也 remove 不掉，形成内存泄漏
        Map<MutableKey, String> m1 = new HashMap<>();
        MutableKey k = new MutableKey(7);
        m1.put(k, "v");
        k.id = 8;
        System.out.println("③ 改 key 后 get=" + m1.get(k) + " remove=" + m1.remove(k)
                + " size=" + m1.size());

        // ④ 并发 put 丢数据，以及 ConcurrentHashMap 的修复对照
        runConcurrent(new HashMap<>(), "HashMap");
        runConcurrent(new ConcurrentHashMap<>(), "ConcurrentHashMap");
    }

    static void runConcurrent(Map<Integer, Integer> map, String name) throws Exception {
        int threads = 8, per = 1000;
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(threads);
        for (int t = 0; t < threads; t++) {
            final int base = t * per;
            new Thread(() -> {
                try { start.await(); }
                catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                for (int i = 0; i < per; i++) map.put(base + i, i);
                done.countDown();
            }).start();
        }
        start.countDown(); done.await();
        System.out.println("④ " + name + " 预期=" + (threads * per) + " 实际=" + map.size());
    }
}
```

  四问：① `hash(null)` 为什么是 0、落在哪个桶？② 段统计结果说明什么、与 `resize` 的哪段源码对应？③ 段为什么 `get`/`remove` 都失败但 `size=1`？④ 段两个容器输出为何不同？
- 高分回答：实测输出（①②③ 连跑 3 次稳定；④ 的 HashMap 数字**随机器/调度浮动很大**，本处仅为一台 JDK 11 上的样本，不必按文中数值复现，已有"偶发行为、需多次运行"说明）：`① hash(null)=0 hash("a")=97 index(16)=1`、`② 16->32 扩容: 留原位=5008 移到 +16=4992 其他=0`、`③ 改 key 后 get=null remove=null size=1`、`④ HashMap 预期=8000 实际=5886/7676/7118`、`④ ConcurrentHashMap 预期=8000 实际=8000`。① `hash()` 首行 `(key == null) ? 0`，故恒 0、`(16-1)&0 = 0` 落第 0 桶；`"a".hashCode()=97`，`97 ^ (97>>>16)=97`，`15 & 97 = 1`。② 10000 个 hash 做 16→32 扩容，下标差**只有 0 或 16（oldCap）**、"其他=0"，正是 `resize` 里 `if ((e.hash & oldCap) == 0)` 把链表拆成 `loHead/loTail`（放 `j`）与 `hiHead/hiTail`（放 `j+oldCap`）的直接证据；也印证了 2 的幂容量让扩容无需重算 hash（第 4、6 题）。③ `Node.hash` 是 **final 旧 hash 快照**，`MutableKey.id` 从 7 改到 8 后新 hash 指向另一个桶，原 Node 仍在旧桶且 `size` 不减，`get`/`remove` 均按新桶查找故返回 null，构成逻辑内存泄漏（第 14 题）。④ HashMap 的 `tab[i]` 与 `Node.next` 都是普通字段、无 CAS/锁/volatile，并发 put 同桶覆盖、`++size` 丢更新、resize 期间丢链（第 12 题）；CHM 用 `casTabAt` 空桶无锁插入 + `synchronized(f)` 锁桶头 + `ForwardingNode` 协助扩容（#16），因此 8000 个互异 key 一个不少。反直觉点：**② 段是一段"纯数学统计"却能证明一段源码**——不用反射看 table、不用断点，靠 `(n-1)&h` 的位性质就能把 `resize` 的高低位拆分验出来，这类"可推导的确定性证据"比跑一次并发 demo 更有说服力。
- 评分：❌ 四问看不出 3 / ⭕ 答出 2~3 问 6 / ✅ 四问全对 + 实测输出 + 位运算推演 + 三类竞态 + CHM 修复链 10

**17.【综合场景题】本地缓存 / 计数 / 批量导入场景，怎么用 HashMap？逐一列出隐患并给修复方式。【P7】**
- 高分回答：选型链：① **预估容量**按 `N/0.75+1`（第 15 题），避免批量导入时反复 resize；② **key 用不可变业务 ID**（`String`/`Long`），杜绝可变 key 泄漏（第 14 题）；③ **存在性判断用 `containsKey` 而非 `get != null`**，因为 null value 让两者不等价（第 3 题）；④ **遍历中禁止结构性修改**，要删用 `Iterator.remove()` / `removeIf`，或先收集后统一处理（第 10 题）；⑤ **本地缓存想要 LRU 用 `LinkedHashMap(accessOrder=true)` 并重写 `removeEldestEntry`**，其原理正是 HashMap 留给子类的 `afterNodeAccess` / `afterNodeInsertion` 空钩子（第 19 题）；⑥ **缓存需过期/容量上限/命中率**时 HashMap 没有这些语义，应上 Caffeine 等专用缓存，别自己用 `size()` 做限流判断；⑦ **任何共享写入场景一律换 `ConcurrentHashMap`**，且即使换了 CHM 也要注意 `size()` 是近似值、`containsKey+put` 是复合竞态（#16），需要原子懒加载用 `computeIfAbsent`；⑧ **与虚拟线程配合**：HashMap 本身无锁、也就没有"synchronized 内阻塞 pin 载体线程"的问题（#19/#38），但正因无锁更不能跨虚拟线程共享写。反直觉点：**HashMap 的多数生产事故不是"性能不够"，而是把它当成了"有语义的容器"**——期望它管顺序、管过期、管并发、管存在性，可它的契约只有一条：按 hashCode 分桶的 Map；每加一个期望就要换一个类或补一层代码。
- 评分：❌ 只答"用 CHM 代替" 3 / ⭕ 列出 2~3 处 6 / ✅ 选型链 + 多处隐患 + 钩子联动 + 虚拟线程边界 + 契约结论 10

### 第五层：开放深潜【P7+ 区分度】

**18. 源码级：`TreeNode.split` 与 `untreeify` 的细节？为什么退化阈值是 ≤ 6？【P7】**
- 高分回答：扩容时 `resize` 遇到 `TreeNode` 桶不走普通链表拆分，而调 `((TreeNode<K,V>)e).split(this, newTab, index, oldCap)`：沿用 `loHead/loTail`、`hiHead/hiTail` 把树的**双向链表**（`TreeNode` 仍保留 `prev/next`）按 `(e.hash & oldCap) == 0` 拆成两棵，用 `lc`/`hc` 分别计数；拆完后对低位边按源码分支处理：**`if (lc <= UNTREEIFY_THRESHOLD) tab[index] = loHead.untreeify(map);`**，否则 `else { tab[index] = loHead; if (hiHead != null) loHead.treeify(tab); }`——即 **`lc > 6` 且另一边 `hiHead == null` 时直接复用原树、不调 `treeify`；只有 `hiHead != null` 时才 `loHead.treeify(tab)` 重建红黑树**（高位边对称处理）。`untreeify` 沿链表把每个 `TreeNode` 替换为普通 `Node`（`replacementNode`），返回链头。因为树化阈值 8 与退化阈值 6 之间留了 2 的滞回带，扩容拆分时若某半边节点数已降到 ≤6，继续维护红黑树（旋转/着色）的收益低于普通链表，故退化；若恰在 7~8 之间则保持树，避免频繁抖。**边界**：`split` 计的是**拆分后每半边的节点数**（`lc`/`hc`），不是原树总数；`TreeNode extends LinkedHashMap.Entry<K,V>` 因而同时具备三套指针——**`next` 继承自 `Node`**、`prev` 是 `TreeNode` 自己的中序前驱（二者构成拆分用的双向链），**`before/after` 才是 LinkedHashMap.Entry 带来的插入序链**，以及 `parent/left/right/red` 红黑树字段。反直觉点：**扩容会让已经树化的桶"退回"链表，但这不是"锁降级/树化失败"**——它只是 `split` 后局部密度不足的正常退化，与第 7 题的 8/6 滞回是同一套策略在扩容路径上的延伸。
- 评分：❌ 不知 split 3 / ⭕ 知树化说不清 lc/untreeify 6 / ✅ 双向链拆分 + lc/hc 计数 + ≤6 退化 + hiHead!=null 才 treeify + 三套指针归属 10

**19. 源码级冷门：HashMap 的三个空钩子是什么？LinkedHashMap 怎么借它们实现 LRU？【P7】**
- 高分回答：HashMap 在 `putVal` / `removeNode` 里留了三个**空实现**的回调：`void afterNodeAccess(Node<K,V> p) { }`（命中已有节点、覆盖 value 前调用）、`void afterNodeInsertion(boolean evict) { }`（新增节点、`++size` 与 resize 之后调用）、`void afterNodeRemoval(Node<K,V> p) { }`（删除节点后调用）。`LinkedHashMap.Entry<K,V> extends HashMap.Node<K,V>` 增加 `before/after` 双向链维护插入序；重写 `afterNodeAccess`：当 `accessOrder=true` 时把 p 移到链尾；重写 `afterNodeInsertion`：`if (evict && (first = head) != null && removeEldestEntry(first)) { removeNode(hash(first.key), first.key, null, false, true); }`——`removeEldestEntry` 默认返回 false，重写为 `size() > maxEntries` 即得到**LRU 缓存**。因为钩子是由 `putVal`/`removeNode` 的主流程**反向调用子类**，所以 HashMap 完全不知道 LinkedHashMap 的存在，却把顺序维护与淘汰策略插进了正确位置，这是模板方法在集合框架里的一次轻量应用（与 #22 AQS 的 tryAcquire 钩子同构）。边界：`accessOrder=true` 下连 `get` 都会触发 `afterNodeAccess` 改链，属于结构性变动之外的链表调整，但**不增 modCount**；LinkedHashMap 同样非线程安全。反直觉点：**LRU 不是 LinkedHashMap 单独实现的，是 HashMap 先"留了三个空方法"**——读 `putVal` 时那三行 `afterNode*` 看似无用，其实是整个 LinkedHashMap 扩展点的全部依据。
- 评分：❌ 不知空钩子 3 / ⭕ 知 LinkedHashMap 有序说不清钩子 6 / ✅ 三钩子位置 + Entry 双链 + removeEldestEntry LRU + 模板方法同构 + modCount 边界 10

**20. 体系联动：把 HashMap 与 CHM、AQS、线程池、虚拟线程串起来，并说出版本流转。【P7】**
- 高分回答：**与 #16 CHM**——`(n-1)&hash`、高低位拆分、8/64/6、`TreeNode`/`TreeBin`、扩容全同源；差别在 CHM 的 `Node.val/next` 是 volatile、`hash` 负值域编码 MOVED/TREEBIN/RESERVED、空桶 `casTabAt`、冲突 `synchronized(f)`、`ForwardingNode` 协助扩容、`CounterCell` 近似 size。HashMap 的 `size` 精确、CHM 近似；HashMap fail-fast、CHM 弱一致。**与 #22 AQS**——HashMap 的 `afterNode*` 空钩子与 AQS 的 `tryAcquire/tryRelease` 是同一种"骨架调钩子"的模板方法思想，只是前者在集合、后者在并发框架；CHM 与 HashMap 的扩容拆分则与 CHM 的 `transferIndex` 领区间、线程池 `tryTerminate` 的协作式推进同属"分摊式并发"家族。**与 #24 线程池**——`ThreadPoolExecutor` 的 `workers` 是 `HashSet<Worker>`（内部即 HashMap）且由 `mainLock` 保护，正是"HashMap 非线程安全所以需要外部锁"的生产级例证。**与 #38 虚拟线程 / #19 pin**——HashMap 无锁、无阻塞，不会 pin 载体线程；但它也不提供任何跨虚拟线程的写入保护，海量虚拟线程下应换 CHM 或用 `ScopedValue` 做线程内局部状态。**版本流转**：JDK 1.2 引入 HashMap（替代 Hashtable）；**JDK 5（JSR-166）引入 ConcurrentHashMap**（分段锁）；JDK 7 的 HashMap 头插扩容死循环是其历史污点；**JDK 8 结构性重写**（尾插 + 红黑树 + 一次扰动 + 高低位 resize；同年 CHM 也整体重写为 CAS + synchronized）；JDK 9 加 `Map.of` 不可变工厂（不改变 HashMap 实现）；**JDK 19 加 `HashMap.newHashMap(int)`** 封装预估容量公式（其 @since 已在 JDK 21 `HashMap.java` 核到；注意 `ConcurrentHashMap.newKeySet()` 是 **JDK 8** 就加的便利 API，与它不是同一批）；JDK 8 之后 HashMap 再无结构性重写。反直觉点：**JDK 8 一次性重写了 HashMap 与 CHM 两个类，且让它们共享了同一套扩容/树化数学**——所以吃透一份源码，另一份只剩"并发控制层"的差异；这也是 HashMap 至今仍是"读 JDK 源码第一站"的原因。
- 评分：❌ 说不清联动 3 / ⭕ 能连 2~3 条 6 / ✅ 五条联动 + 版本流转 + 同源扩容数学 + 非池化/无 pin 边界 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 定位与四个"不是" | P5 |  |  |
| 概念 | 2 | 结构与 Node 字段 | P5 |  |  |
| 概念 | 3 | key 契约与 null | P5 |  |  |
| 机制 | 4 | hash 扰动与 2 的幂 | P6 |  |  |
| 机制 | 5 | putVal 逐行 | P7 |  |  |
| 机制 | 6 | resize 高低位拆分 | P7 |  |  |
| 机制 | 7 | 树化 8/64/6 | P6 |  |  |
| 底层 | 8 | tableSizeFor 与阈值 | P7 |  |  |
| 底层 | 9 | getNode/removeNode | P6 |  |  |
| 底层 | 10 | size/modCount/fail-fast | P6 |  |  |
| 底层 | 11 | JDK7→8 演进 | P7 |  |  |
| 底层 | 12 | 并发 put 三类损坏 | P7 |  |  |
| 实战 | 13 | 多维选型 | P6 |  |  |
| 实战 | 14 | 可变 key 泄漏 | P6 |  |  |
| 实战 | 15 | 预估容量 | P6 |  |  |
| 实战 | 16 | 综合代码题 | P7 |  |  |
| 实战 | 17 | 综合场景题 | P7 |  |  |
| 开放 | 18 | TreeNode.split/untreeify | P7 |  |  |
| 开放 | 19 | 三个空钩子与 LRU | P7 |  |  |
| 开放 | 20 | 体系联动与版本 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 5、6、16、17、18 题——最能区分"会用 HashMap"和"懂 JDK 集合实现与治理"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| HashMap 保证顺序/线程安全 | ❌ 无序、非线程安全、fail-fast；有序找 LinkedHashMap/TreeMap，并发找 CHM |
| Node 的 val/next 是 volatile | ❌ HashMap 的 value/next 是普通字段；只有 CHM 的 val/next 才是 volatile |
| 只重写 hashCode 就能做 key | ❌ 必须同时正确重写 equals 且参与 hash 的字段不可变；hash(null)=0 落第 0 桶 |
| get 返回 null 就是 key 不存在 | ❌ null value 同样返回 null，需用 containsKey 二次确认；CHM 因此拒绝 null |
| 扰动函数是为了更均匀就够 | ❌ h ^ (h>>>16) 让高位参与低位定位；2 的幂容量才是 resize 高低位拆分的成立条件 |
| 容量是 2 的幂只为位与快 | ❌ 更关键是扩容后下标只可能是 j 或 j+oldCap，由 hash & oldCap 决定，无需重算 hash |
| 构造时就创建 table | ❌ 构造只记 loadFactor 与 threshold=tableSizeFor(cap)；第一次 putVal 进 resize 才分配 |
| threshold 一直是阈值 | ❌ 表未初始化时暂存的是初始容量；默认 16×0.75=12，第 13 个不同 key 触发扩容 |
| new HashMap<>(1000) 能装 1000 个 | ❌ 得容量 1024、阈值 768，第 769 个就扩容；应按 N/0.75+1 传入，1000 时为 1334 → tableSizeFor 得 2048 |
| 泊松参数是 0.75 / 8 节点概率千万分之六 | ❌ 默认阈值 0.75 下桶节点数近似泊松参数约 0.5；8: 0.00000006（6×10⁻⁸，千万分之 0.6），超过 8 不到千万分之一 |
| putVal 覆盖旧值会触发扩容 | ❌ 覆盖直接 return oldValue，++modCount 与 ++size 都不走；fail-fast 也只查结构性修改 |
| 链表到 8 就变红黑树 | ❌ binCount >= 7 即插入第 9 个时才 treeifyBin；容量 < 64 先 resize，退化是 lc <= 6（≤6） |
| 扩容要逐元素重新 hash | ❌ resize 用 lo/hi 四条链按 (e.hash & oldCap)==0 拆到 j 与 j+oldCap，一次遍历 O(n) 且保序 |
| JDK8 修了死循环所以能并发写 | ❌ 尾插只是不成环；tab[i]/Node.next 无锁无 volatile，并发 put 实测 size 明显小于预期（数值随环境浮动大，勿按具体数字复现） |
| JDK8 并发 put 还会 CPU 100% 死循环 | ❌ 那是 JDK7 头插倒序迁移成环；JDK8 换成静默丢数据/覆盖/size 失真 |
| fail-fast 是并发保证 | ❌ modCount 检查点 best-effort、非 volatile；单元素遍历中 put 因 hasNext 不检查反而不抛 |
| 覆盖 value 也算结构性修改 | ❌ 不算；remove/新增/扩容/clear 才算，迭代器 remove() 会同步 expectedModCount |
| size 是近似值 | ❌ HashMap 的 size 精确；近似值是 CHM 的 baseCount + Σ CounterCell.value |
| synchronizedMap 不允许 null | ❌ 它不检查 null，只是委托底层 map；包装 HashMap 就允许（Hashtable/CHM/CSLM 才拒绝） |
| 可变 key 只是取不到值 | ❌ Node.hash 是 final 旧快照，改字段后换桶，get/remove 双失效、size 不减、强引用链泄漏 |
| resize 会重新算 key 的 hashCode | ❌ 按 Node.hash 旧值拆分，不回调 hashCode()，所以可变 key 扩容也救不回来 |
| 树化后桶里没有链表了 | ❌ next 继承自 Node、prev 是 TreeNode 自己的中序前驱，二者构成双向链让 split 能像链表一样拆；before/after 才是 LinkedHashMap 插入序链 |
| split 后一定还是树 | ❌ lc <= 6 就 untreeify 回普通 Node；lc > 6 且 hiHead == null 直接复用原树，只有 hiHead != null 才 loHead.treeify(tab) 重建；计的是拆分后每半边节点数 |
| 三个 afterNode* 是废代码 | ❌ 是 HashMap 留给子类的扩展钩子；LinkedHashMap 靠 afterNodeAccess/Insertion + removeEldestEntry 实现 LRU |
| LinkedHashMap 的 LRU 自己实现 | ❌ 由 HashMap.putVal 主流程反向调用子类钩子，模板方法同构于 AQS 的 tryAcquire |
| HashMap 处处不如 CHM | ❌ 单线程下 HashMap 更轻（无 volatile/CAS/锁桶头）、size 精确；并发才需要换 |
| 虚拟线程下 HashMap 会 pin | ❌ 无锁无阻塞不会 pin 载体线程，但也无任何跨线程写保护，共享写应换 CHM |

---

> 考察逻辑：这是集合框架的**源码型核心题**，**第一原理**是「2 的幂容量的 `Node[] table` + `(n-1)&hash` 定位 + 扰动后链表/红黑树解决冲突」，全部实现细节都从这条推出：因为容量是 2 的幂所以扩容只需按 `hash & oldCap` 劈成高低位两链；因为哈希可能退化所以要 8/64/6 树化与滞回；因为要 O(1) 均摊所以负载因子 0.75 与 `tableSizeFor` 共同控制扩容时机；因为字段无锁无 volatile 所以并发写必然损坏、fail-fast 只是尽力而为。
> 定位与契约 → Node 结构 → hash 扰动 → putVal 逐行 → resize 拆分 → 树化阈值 → tableSizeFor/阈值 → get/remove → modCount → JDK7→8 演进 → 并发损坏 → 多维选型 → 可变 key → 预估容量 → 综合代码/场景 → TreeNode.split → 空钩子与 LRU → 体系联动。
> 最能照妖的是 putVal 六分支与 binCount 口径、resize 高低位拆分、8/64/6 与 ≤6 退化、并发丢数据三类竞态、可变 key 的 final hash 快照——讲通就是 P6+；再能讲清 tableSizeFor 五行位运算、threshold 暂存语义、TreeNode 三套指针、三个空钩子与 AQS 模板方法同构、JDK 8 双类重写共享扩容数学，就是 P7+ 体系视角。