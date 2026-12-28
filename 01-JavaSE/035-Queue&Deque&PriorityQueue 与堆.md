# Queue / Deque / PriorityQueue 与堆面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（全表 #49 归型）——以 `PriorityQueue` 的堆实现与 `ArrayDeque` 的循环数组实现为核心考点；**必须覆盖源码考察**：核心字段、下标公式、`siftUp`/`siftDown`/`grow` 逐行流程、扩容与迭代器路径。B 类节选标注 OpenJDK 11u 坐标，A 类示例已沙盒编译实测。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`QueueHeapDemo`，编译连跑 3 次输出逐字一致；调度/容量相关量只做布尔性质断言，不绑死浮点或线程调度值）。源码字段、常量与 `javap` 坐标均在本沙盒 JDK 11 实测核过。②/⑥ 段刻意把"有副作用的调用"与"打印"拆开，规避 JEP 280 字符串拼接求值顺序的 javac 版本差异（第 2、15 题）。
> 第一原理：**PriorityQueue 用数组实现的二叉小顶堆，靠 `siftUp`/`siftDown` 维持堆序，出队永远是堆顶而非全排序**——因为堆只保证"父 ≤ 子"的偏序，所以 `poll()` 序列有序而迭代器/`toArray()` 不是全序；这条分野是所有陷阱的源头。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能说清 `Queue` 两组方法、`Deque` 双端与栈/队列用法、`PriorityQueue` 堆顶有序而非全排序、null 禁令 |
| **P6（中级）** | 讲清二叉堆下标公式、`offer`/`siftUp`、`poll`/`siftDown`/`heapify`、`grow` 扩容公式、Comparator 与 `equals` 契约、k 路归并应用 |
| **P7+（高级/架构）** | 打通 `siftUpComparable`/`siftUpUsingComparator` 分流、`ArrayDeque` 的 `inc`/`dec` 与 `grow` 搬迁、`modCount` fail-fast、JDK 8/9 的 `ArrayDeque` 重写版本线、`PriorityBlockingQueue.tryGrow` 差异与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把堆当有序集合、不知道 `offer`/`poll` 与 `add`/`remove` 的差别）
- 第二层 4 题平均 < 7 分 → 会调 API、不懂下标与上下滤
- 第三层 4 题偏低 → 不会按源码坐标归因，上限 P6
- 第四层 5 题（尤其第 15 题综合代码、第 16 题线上排查）→ 有无真实数据结构选型经验的分水岭
- 第五层 4 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 队列与堆基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 堆/循环数组/比较器语义扎实，P6 水平 |
| 141+ | 源码与版本归因 + 选型经验 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. `Queue` 的两组方法与接口契约讲清楚？【P5】**
- 高分回答：`Queue` 把每个操作做成**两组**——失败时抛异常（`add`/`remove`/`element`）与失败时返特殊值（`offer`/`poll`/`peek`，队列实现返 `false`/`null`）；因为 `offer`/`poll` 用返回值表达"容量限制或空队列"，有界队列才不会被异常打断正常流。Javadoc 明确"Queues typically, but do not necessarily, order elements in a FIFO manner"，优先队列与 LIFO 都是合法例外；还规定 Queue 实现**通常不定义基于元素的 `equals`/`hashCode`**，而是继承 `Object` 的身份语义——相同元素不同顺序的队列相等性没有良定义。证据：① 段 `空队列 peek=null / poll=null / element 抛=NoSuchElementException / remove 抛=NoSuchElementException`；`Queue` 接口 `@since 1.5`。边界：`poll`/`remove` 都返回并移除队首，`peek`/`element` 都不移除；`LinkedList` 实现 `Queue` 但无界。
- 评分：❌ "offer 和 add 一样" 3 / ⭕ 两组方法 + FIFO 例外 6 / ✅ 加 `equals`/`hashCode` 身份语义、① 段四个实测与 `@since 1.5` 10

**2. `Deque` 双端语义与 `ArrayDeque`/`LinkedList` 怎么选？【P5】**
- 高分回答：`Deque` 在 `Queue` 上加首尾两端操作（`addFirst`/`addLast`/`removeFirst`/`removeLast`/`peekFirst`/`peekLast` 及其 `offer*`/`poll*` 版本），`push`/`pop` 映射到 `addFirst`/`removeFirst`，因此**同一个类既能当栈又能当队列**；因为 `ArrayDeque` 用循环数组、`LinkedList` 用双向节点，前者局部性好、无节点分配，后者支持 `null` 与任意位置插入（`List` 语义）。证据：② 段 `[A, B, C]` → `removeFirst=A` → `removeLast=C`，`push/pop=Y` 后余 `[X, B]`；⑤ 段 `ArrayDeque.addFirst(null) 抛=NullPointerException`（`ArrayDeque` 用 `null` 作为空槽标记，所以禁 null）。边界：`Stack` 是 `Vector` 子类、带 synchronized 的遗留类，Javadoc 明写 `ArrayDeque` 作栈通常比 `Stack` 快、作队列通常比 `LinkedList` 快；`Deque` 接口 `@since 1.6`，`ArrayDeque` 同为 1.6。**P7 加分陷阱**：若把 `dq` 与 `removeFirst()`/`removeLast()` 写进**同一条**字符串拼接，JDK 8 的 `StringBuilder` 逐项 append 会先 `toString()` 得 `[A, B, C]`；JDK 9+（JEP 280 `invokedynamic makeConcatWithConstants`）把 `dq` 引用作为参数、所有参数先求值，某些 javac（如 JDK 11.0.2，indy 签名 `(Ljava/util/Deque;Ljava/lang/String;Ljava/lang/String;)`）在 `dq.toString()` 时已移除两端，打印 `[B]`；本沙盒 JDK 11.0.33.1 的 javac 会先插入 `String.valueOf(Object)`（indy 签名 `(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)`），仍得 `[A, B, C]`——**这是 javac 版本相关的编译策略差异**，所以 ② 段拆成两条语句，跨版本输出一致（《Lambda / Stream》第 8、17 题的 JEP 280 归属同源）。
- 评分：❌ "Deque 就是队列加个尾巴" 3 / ⭕ 双端 + 栈映射 + 两者结构差异 6 / ✅ 加 null 禁令原因、②/⑤ 段实测、`@since 1.6`/`Stack` 边界与 ② 段 JEP 280 拼接求值陷阱 10

**3. `PriorityQueue` 是"有序集合"吗？【P5】**
- 高分回答：不是。它只保证**堆顶最小**（或按 comparator 最优），内部数组只满足父 ≤ 子的偏序；`poll()` 每次拿堆顶并 `siftDown`，所以**逐个出队得到全序**，但 `iterator()`/`toArray()`/`toString()` 都不保序，且 `contains`/`remove` 是 O(n) 线性扫描。证据：③ 段 `peek=1 / toArray 满足小顶堆性质=true / toArray 全序=false / iterator 全序=false`，而 `逐个 poll 出队=[1, 2, 3, 5, 9] / 出队全序=true`。边界：想按序遍历或范围查询要 `TreeSet`（红黑树全序）；`PriorityQueue` 非线程安全，并发用 `PriorityBlockingQueue`。反直觉点：**`size()` 是 O(1)，`contains(Object)` 却是 O(n)**，很多人以为堆能 O(log n) 查任意元素。
- 评分：❌ "堆里元素排好序了" 3 / ⭕ 堆顶有序 + 迭代器不保序 6 / ✅ 加偏序/全序之别、③ 段四实测、TreeSet 边界与 contains 复杂度反直觉点 10

### 第二层：核心机制【区分中级水平】

**4. `PriorityQueue` 的核心字段与二叉堆下标公式？【P6】**
- 高分回答：`transient Object[] queue` 存完全二叉树、`int size` 元素数、`private final Comparator<? super E> comparator`（`null` 表自然序）、`transient int modCount`；常量 `DEFAULT_INITIAL_CAPACITY=11`、`MAX_ARRAY_SIZE=2147483639`（即 `Integer.MAX_VALUE - 8`），都是 JDK 11 `javap -p -constants` 实测值。因为数组按层序铺开，节点 `k` 的父是 `(k-1) >>> 1`、左右子是 `2k+1`/`2k+2`；`heapify()` 从最后一个非叶节点 `(size >>> 1) - 1` 倒序 `siftDown` 即可把任意数组整成堆。证据：④ 段 `节点 3 的父=1 / 节点 2 的左右子=5,6 / 5 元素 heapify 起点=1`；⑨ 段两个常量。边界：`>>>` 是无符号右移，`k=0` 时 `(0-1)>>>1` 得 `2147483647`，但循环条件 `k>0` 保证不会用到；数组容量不等于元素个数。
- 评分：❌ "底层是链表/树节点" 3 / ⭕ 数组 + 下标公式 6 / ✅ 加四字段与两常量实测、`heapify` 起点、`>>>` 与容量边界 10

**5. `offer` 到 `siftUp` 的逐行流程？【P6】**
- 高分回答：`offer(e)` 先判 null（抛 `NullPointerException`）、`modCount++`，若 `size >= queue.length` 先 `grow(size+1)`，再 `siftUp(size, e)` 并 `size++`；`siftUp` 按 `comparator == null` 分派到 `siftUpComparable` 或 `siftUpUsingComparator`。因为上滤是"把新元素放叶位、沿父链一路比较上浮"，每次比较减半高度，所以插入 O(log n)，且**不移动已经有序的部分**。

**源码节选 · `java.util.PriorityQueue#offer` / `#siftUpComparable`（OpenJDK 11u，按控制流精简摘录）**
```java
public boolean offer(E e) {
    if (e == null) throw new NullPointerException();
    modCount++;
    int i = size;
    if (i >= queue.length) grow(i + 1);
    siftUp(i, e);
    size = i + 1;
    return true;
}
private static <T> void siftUpComparable(int k, T x, Object[] es) {
    Comparable<? super T> key = (Comparable<? super T>) x;
    while (k > 0) {
        int parent = (k - 1) >>> 1;
        Object e = es[parent];
        if (key.compareTo((T) e) >= 0) break;
        es[k] = e;  k = parent;
    }
    es[k] = key;
}
```
- 证据：⑤ 段 `PriorityQueue.offer(null) 抛=NullPointerException`；`javap -p` 可核 `siftUp`/`siftUpComparable`/`siftUpUsingComparator` 三个方法。边界：`add(e)` 就是 `offer(e)`（`AbstractQueue.add` 在 `offer` 返 false 时抛 `IllegalStateException`），但 `PriorityQueue` 无界，实际不会返 false；`modCount` 是 `PriorityQueue` 自己维护的字段，不是从 `AbstractList` 继承的。
- 评分：❌ "offer 直接插入数组末尾" 3 / ⭕ 上滤与分派 6 / ✅ 加逐行顺序、`modCount`/`grow` 时机、节选坐标与 `add` 边界 10

**6. `poll`/`siftDown` 与 `heapify` 的逐行流程？【P6】**
- 高分回答：`poll()` 取 `queue[0]`，把末元素 `x = queue[--size]` 置 null 后**从堆顶下滤** `siftDown(0, x)`；下滤每步在左右子里取较小者（`(child = 2k+1)` 与 `child+1` 比较），若 `x` 不大于较小子则停，否则子上浮、继续下行，循环上限 `half = size >>> 1`（超过即叶节点）。`heapify()` 则从 `(size >>> 1) - 1` 倒序对每个非叶节点调 `siftDown`，**整体 O(n) 而非 O(n log n)**，因为绝大多数节点在底层、下滤高度小。证据：③ 段逐个 `poll` 得 `[1,2,3,5,9]`；④ 段 `heapify` 起点=1（5 元素）。边界：`remove(Object)` 先 `indexOf` 线性查，命中后 `removeAt(i)` 把末元素放到 `i` 位再决定 `siftDown(i, x)` 或 `siftUp(i, x)`（后者可能被上滤，故不能直接认为只下滤）；`peek()` 是 O(1) 且不移除。
- 评分：❌ "poll 后整体重排" 3 / ⭕ 末元素补堆顶 + 下滤 6 / ✅ 加 `half=size>>>1`、heapify O(n) 归因、`removeAt` 双向上滤边界 10

**7. `grow` 扩容公式与上限怎么处理？【P6】**
- 高分回答：JDK 11 `PriorityQueue.grow(int minCapacity)` 是 `int newCap = oldCap + ((oldCap < 64) ? (oldCap + 2) : (oldCap >> 1))`——即**小于 64 约翻倍、达到 64 后每次增 50%**；若 `newCap - MAX_ARRAY_SIZE > 0` 则交给 `hugeCapacity(minCapacity)`，最后 `Arrays.copyOf`。因为堆只要求数组连续，扩容只搬数组、不重排堆序。证据：⑨ 段台账 + `javap -p -c java.util.PriorityQueue` 的 `grow` 指令序列（`bipush 64` / `iconst_2` / `iconst_1 ishr` / `ldc 2147483639` 可核）。边界：`MAX_ARRAY_SIZE=2147483639` 是数组上限而非元素数上限；`hugeCapacity` 在 `minCapacity > MAX_ARRAY_SIZE` 时给 `Integer.MAX_VALUE`，再溢出由 `OutOfMemoryError` 兜底；**JDK 17+ 主线改用 `ArraysSupport.newLength`，公式口径不同**，本指南一律按 JDK 11。
- 评分：❌ "每次翻倍" 3 / ⭕ 64 阈值 + 两档增长 6 / ✅ 加 `MAX_ARRAY_SIZE`/`hugeCapacity`、javap 坐标与 JDK 17+ 版本边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. `siftUpComparable` 与 `siftUpUsingComparator` 怎么分流，为什么首个不可比较元素就抛异常？【P7】**
- 高分回答：`siftUp(int k, E x)` 在 `comparator != null` 时调 `siftUpUsingComparator(k, x, queue, comparator)`（每次 `comparator.compare(x, (E) e) >= 0` 判断），否则调 `siftUpComparable`（强转 `Comparable<? super T>` 后 `key.compareTo`）；因为泛型擦除后 `siftUpComparable` 的 `key` 强转会插入 `checkcast java/lang/Comparable`，**自然序下放入第一个非 Comparable 元素就抛 `ClassCastException`**，不必等第二个元素才比较。证据：`javap -p java.util.PriorityQueue` 四个 `sift*` 静态方法齐备；《阻塞队列与生产者消费者》指南 ⑥ 段在 `PriorityBlockingQueue` 上实测 `不可比较对象首个 add 抛=ClassCastException（`siftUpComparable `的 Comparable 强转）`，两份同源。边界：给了显式 comparator 就不再要求元素实现 `Comparable`；comparator 与 `equals` 不一致不会让 `offer` 判重（堆不去重），但会影响 `poll` 顺序——这与 `TreeSet` 按 `compare==0` 判重完全不同。
- 评分：❌ "两个元素才会比较" 3 / ⭕ 分派 + comparator 路径 6 / ✅ 加 checkcast 归因、跨指南实测、TreeSet 判重边界 10

**9. JDK 11 `ArrayDeque` 的循环数组与 `inc`/`dec` 到底怎么回绕？【P7】**
- 高分回答：`transient Object[] elements` + `transient int head`（首元素下标）+ `transient int tail`（下一个可写位）；`head == tail` 表空、插入填满最后空位后立即 `grow`。**JDK 11 的回绕不是位与**：`static final int inc(int i, int modulus)` 是 `if (++i >= modulus) i = 0; return i;`，`dec` 对称用 `< 0` 回绕到 `modulus - 1`；`size()` 走 `sub(tail, head, es.length)` 处理负数。因为空槽用 `null` 标记，所以禁 null，`pollFirst()` 读到 null 直接返回不移动下标。

**源码节选 · `java.util.ArrayDeque#addLast` / `#inc` / `#grow`（OpenJDK 11u，按控制流精简摘录）**
```java
public void addLast(E e) {
    if (e == null) throw new NullPointerException();
    final Object[] es = elements;
    es[tail] = e;
    if (head == (tail = inc(tail, es.length))) grow(1);
}
static final int inc(int i, int modulus) {
    if (++i >= modulus) i = 0;
    return i;
}
private void grow(int needed) {
    final int oldCapacity = elements.length;
    int jump = (oldCapacity < 64) ? (oldCapacity + 2) : (oldCapacity >> 1);
    int newCapacity;
    if (jump < needed || (newCapacity = (oldCapacity + jump)) - MAX_ARRAY_SIZE > 0)
        newCapacity = newCapacity(needed, jump);
    final Object[] es = elements = Arrays.copyOf(elements, newCapacity);
    // head > tail 或已满时，把 head 之后的一段后移 newSpace，并清空旧位置
    if (tail < head || (tail == head && es[head] != null)) { ... }
}
```
- 证据：⑦ 段 1000 轮头出尾入后 `size=10 / 首尾元素=990,999`，是循环回绕的可复现证据；`javap -p java.util.ArrayDeque` 可核 `inc`/`dec`/`sub`/`elementAt`/`grow`/`newCapacity`。边界：**"容量恒为 2 的幂 + `& (len-1)` 位与回绕 + `doubleCapacity()` + `MIN_INITIAL_CAPACITY=8`" 是 JDK 8 的实现**，JDK 9 起（JDK-8167202 "ArrayDeque improvements" 重写）改成任意容量与分支回绕；JDK 11 `javap -p -c` 显示默认构造是 `new Object[16]`、无 `doubleCapacity`/`allocateElements`。写 2 的幂而不给版本限定是常见硬错。
- 评分：❌ "ArrayDeque 容量必须是 2 的幂" 3 / ⭕ head/tail + 循环数组 6 / ✅ 加 `inc`/`dec` 分支回绕、节选坐标、⑦ 段实测与 JDK 8/9 版本边界 10

**10. `ArrayDeque.grow` 为什么要搬两段、扩容公式是什么？【P7】**
- 高分回答：`grow(needed)` 先算 `jump = oldCapacity < 64 ? oldCapacity + 2 : oldCapacity >> 1`，若 `jump < needed` 或 `oldCapacity + jump - MAX_ARRAY_SIZE > 0` 改走 `newCapacity(needed, jump)`；`Arrays.copyOf` 后，如果 `tail < head`（已绕回）或 `tail == head && es[head] != null`（刚好填满），要把 `head` 之后的那一段**后移 `newSpace = newCapacity - oldCapacity`** 并清空旧槽，否则逻辑上的"环"在新数组里会断开。因为 `Arrays.copyOf` 只按原下标复制，绕回情形必须手工修复。证据：`javap -p -c java.util.ArrayDeque` 的 `grow` 里有 `System.arraycopy` 与 `for` 清 null 两段；`MAX_ARRAY_SIZE=2147483639` 与 `PriorityQueue` 同值（`javap -p -constants`）。边界：`newCapacity` 在溢出时抛 `IllegalStateException: Sorry, deque too big` 或返回 `Integer.MAX_VALUE`；`grow` 的 `jump` 公式与 `PriorityQueue.grow` 同构，但**多出来的搬迁逻辑是循环数组特有的**。
- 评分：❌ "扩容就是 Arrays.copyOf" 3 / ⭕ jump 公式 + 搬迁必要性 6 / ✅ 加两种触发条件、newSpace 计算、javap 坐标与溢出边界 10

**11. 迭代器、`toArray()` 与 fail-fast 在 `PriorityQueue` 里怎么落地？【P7】**
- 高分回答：`PriorityQueue` 自己维护 `transient int modCount`，内部 `Itr` 记 `expectedModCount = modCount`、用 `int cursor` 与 `Object[] forgetMeNot` 兜住"迭代中 `poll` 把末元素换到前面"导致的漏读；每次 `next`/`remove` 检查 `modCount`，不一致抛 `ConcurrentModificationException`。因为堆序不是全序，`Itr` 就是数组下标遍历、`toArray()` 直接 `Arrays.copyOf(queue, size)`，**都不排序**。证据：⑧ 段 `迭代中 offer 抛=ConcurrentModificationException`，③ 段 `iterator 全序=false`；`javap -p java.util.PriorityQueue` 可核 `modCount` 与 `Itr`/`Itr` 相关内部成员。边界：fail-fast 是**尽力而为**的检测，不提供并发保证（《Fail-Fast》指南同源）；`PriorityQueue.spliterator()` 在 JDK 8 是 `IteratorSpliterator`、JDK 9 后有自定义实现，但不改变"不保序"结论。
- 评分：❌ "迭代器按优先级输出" 3 / ⭕ modCount + 不保序 6 / ✅ 加 `forgetMeNot` 成因、⑧/③ 段实测、fail-fast 尽力而为边界 10

### 第四层：实战应用【照妖镜区】

**12. Comparator、"排序与 equals 一致"和 `remove`/`contains` 的关系？【P6】**
- 高分回答：comparator 只决定**堆序**（`siftUp`/`siftDown` 的比较），`remove(Object)`/`contains(Object)` 走 `indexOf` 的 `o.equals(queue[i])` 线性扫描，所以"compare==0 但 equals=false"在 `PriorityQueue` 里**不会判重、也都允许入队**，与 `TreeSet` 用 `compare==0` 判重形成硬对比（《TreeSet / TreeMap 与有序集合》第 3、9 题）。因为堆不是搜索结构，判重既不必要也不高效。证据：⑥ 段 `按长度优先，poll 序列=a,bb,ddd`（`Comparator.comparingInt(String::length)`）、`反序比较器 peek=7`，以及 `offer 前 contains(cc)=false / offer(cc)=true / size=3`——"bb" 与 "cc" 长度相同（`compare==0`）但 `equals=false`，三行连起来分别证明 `contains` 走 `equals` 线性扫描、堆不按 compare 判重、两个等价元素都能入队；示例先把 `contains` 结果存进局部变量再做 `offer`，避免同一条拼接里副作用污染证据。边界：若 comparator 与 `equals` 不一致，业务上"等价"的两个对象在堆里是两个独立元素；想按值去重要外层 `Set`。
- 评分：❌ "compare 相等就判重" 3 / ⭕ comparator 只管顺序 6 / ✅ 加 `indexOf`/equals 路径、⑥ 段四实测与 TreeSet 维度对比 10

**13. 堆偏序与 `TreeSet` 全序，按什么维度选？【P7】**
- 高分回答：至少四个维度。**有序性**：堆是偏序（只堆顶最小），`TreeSet` 红黑树是全序（中序遍历有序）；**复杂度**：堆 `offer`/`poll` O(log n)、`peek` O(1)、`contains` O(n)，`TreeSet` `add`/`remove`/`contains` 全 O(log n) 且支持 `lower`/`ceiling`/`subSet` 导航；**判重**：堆用 `equals` 且不判重，TreeSet 用 `compare==0` 判重；**内存**：堆是紧凑 `Object[]`，红黑树每元素一个 `Entry` 对象。证据：③ 段 `toArray 全序=false` vs `出队全序=true`；⑫ 段台账 `TreeSet 红黑树是全序/compare 判重；PriorityQueue 是偏序、remove/contains 走 equals`。边界：`PriorityQueue` 的 `remove(Object)` 是 O(n)，别拿它做高频删除；需要"反复取最小 + 大量插入"用堆，需要"范围查询/按序遍历"用 TreeSet。
- 评分：❌ "都要有序，随便换" 3 / ⭕ 两三个维度 6 / ✅ 四维度齐 + 复杂度实数 + ③/⑫ 段证据与选型边界 10

**14. 堆在工程里的典型用法：k 路归并与优先调度？【P6】**
- 高分回答：k 路归并把每个有序序列的当前元素放进一个大小为 k 的小顶堆，每次弹最小、把该序列的下一个元素补进去，**总复杂度 O(N log k) 而非 O(N log N)**；同理定时器/任务调度用堆按"下次执行时间"排序，`DelayQueue` 内部就是 `PriorityQueue<E>`。因为堆只维护 k 个候选的偏序，正好匹配"每次只要最优者"的需求。证据：⑩ 段 `三路归并结果=[1, 2, 3, 4, 5, 6, 7, 8] / 全序=true / 元素总数=8`；`javap -p java.util.concurrent.DelayQueue` 可见 `private final PriorityQueue<E> q`。边界：`mergeK` 的堆元素要带"来自哪一路"的信息（示例用 `int[]{值, 序列下标, 位置}`），且 comparator 必须处理值相等的情形；`PriorityBlockingQueue` 无界，不适合直接当定时器背压边界。
- 评分：❌ "堆只能做 TopK" 3 / ⭕ k 路归并 + 调度 6 / ✅ 加 O(N log k) 归因、⑩ 段实测、DelayQueue 字段坐标与 comparator 边界 10

**15.【综合代码题】读 `QueueHeapDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.util.*;
import java.util.function.*;

/** Queue / Deque / PriorityQueue 与堆综合演示；JDK 11 编译运行，输出全部确定性。 */
public class QueueHeapDemo {

    static String call(Runnable r) {
        try { r.run(); return "无异常"; }
        catch (Exception e) { return e.getClass().getSimpleName(); }
    }

    /** 检查数组是否满足小顶堆性质（只按 Comparable 比较），不要求全序。 */
    static boolean isMinHeap(Object[] a, int size) {
        for (int k = 1; k < size; k++) {
            @SuppressWarnings("unchecked")
            Comparable<Object> parent = (Comparable<Object>) a[(k - 1) >>> 1];
            if (parent.compareTo(a[k]) > 0) return false;
        }
        return true;
    }

    static boolean isSorted(List<Integer> xs) {
        for (int i = 1; i < xs.size(); i++) if (xs.get(i - 1) > xs.get(i)) return false;
        return true;
    }

    /** ⑩ 用堆做 k 路归并：优先队列里放 (值, 序列下标)，每次弹最小并推进该序列。 */
    static List<Integer> mergeK(List<List<Integer>> sources) {
        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        for (int i = 0; i < sources.size(); i++)
            if (!sources.get(i).isEmpty())
                heap.offer(new int[]{sources.get(i).get(0), i, 0});
        List<Integer> out = new ArrayList<>();
        while (!heap.isEmpty()) {
            int[] cur = heap.poll();
            out.add(cur[0]);
            int next = cur[2] + 1;
            if (next < sources.get(cur[1]).size())
                heap.offer(new int[]{sources.get(cur[1]).get(next), cur[1], next});
        }
        return out;
    }

    public static void main(String[] args) {
        // ① Queue 两组方法：抛异常 vs 返特殊值
        Queue<String> q = new LinkedList<>();
        q.offer("a"); q.offer("b");
        System.out.println("① peek=" + q.peek() + " / poll=" + q.poll() + " / 剩余=" + q.size());
        q.poll();
        System.out.println("① 空队列 peek=" + q.peek() + " / poll=" + q.poll()
                + " / element 抛=" + call(q::element) + " / remove 抛=" + call(q::remove));

        // ② Deque 双端与栈语义
        Deque<String> dq = new ArrayDeque<>();
        dq.addFirst("B"); dq.addLast("C"); dq.addFirst("A");
        // 拆成两条语句：避免把 dq 引用与有副作用的 removeFirst/removeLast 放进同一条字符串拼接
        // （JDK 9+ JEP 280 invokedynamic 的求值顺序会让不同 javac 版本得出不同的 ② 段输出）
        System.out.println("② 双端插入后=" + dq);
        System.out.println("② removeFirst=" + dq.removeFirst() + " / removeLast=" + dq.removeLast());
        dq.push("X"); dq.push("Y");
        System.out.println("② 作栈 push/pop=" + dq.pop() + " / 余=" + dq);

        // ③ 小顶堆：堆顶有序出队，但内部不是全排序
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        for (int v : new int[]{5, 1, 3, 9, 2}) pq.offer(v);
        Object[] heapArray = pq.toArray();
        List<Integer> iterOrder = new ArrayList<>();
        for (int v : pq) iterOrder.add(v);
        List<Integer> pollOrder = new ArrayList<>();
        while (!pq.isEmpty()) pollOrder.add(pq.poll());
        System.out.println("③ peek=" + heapArray[0] + " / toArray 满足小顶堆性质=" + isMinHeap(heapArray, heapArray.length)
                + " / toArray 全序=" + isSorted(Arrays.asList((Integer[]) Arrays.copyOf(heapArray, heapArray.length, Integer[].class)))
                + " / iterator 全序=" + isSorted(iterOrder));
        System.out.println("③ 逐个 poll 出队=" + pollOrder + " / 出队全序=" + isSorted(pollOrder));

        // ④ 二叉堆下标公式（文本口径 + 可核算术，不反射 JDK 内部数组）
        System.out.println("④ 节点 3 的父=(3-1)>>>1=" + ((3 - 1) >>> 1)
                + " / 节点 2 的左右子=" + (2 * 2 + 1) + "," + (2 * 2 + 2)
                + " / 5 元素 heapify 起点=(5>>>1)-1=" + ((5 >>> 1) - 1));

        // ⑤ null 禁令
        System.out.println("⑤ PriorityQueue.offer(null) 抛=" + call(() -> new PriorityQueue<Integer>().offer(null))
                + " / ArrayDeque.addFirst(null) 抛=" + call(() -> new ArrayDeque<String>().addFirst(null)));

        // ⑥ Comparator 与排序一致性：比较器决定顺序，equals 决定 contains/remove
        PriorityQueue<String> byLen = new PriorityQueue<>(Comparator.comparingInt(String::length));
        byLen.offer("ddd"); byLen.offer("a"); byLen.offer("bb");
        PriorityQueue<Integer> desc = new PriorityQueue<>(Comparator.reverseOrder());
        desc.offer(1); desc.offer(7); desc.offer(3);
        System.out.println("⑥ 按长度优先，poll 序列=" + byLen.poll() + "," + byLen.poll() + "," + byLen.poll()
                + " / 反序比较器 peek=" + desc.peek());
        PriorityQueue<String> cmpQ = new PriorityQueue<>(Comparator.comparingInt(String::length));
        cmpQ.offer("aa"); cmpQ.offer("bb");
        boolean containsBefore = cmpQ.contains("cc");  // false：contains 走 equals 线性扫描
        boolean addedCc = cmpQ.offer("cc");            // "bb" 与 "cc" 长度相同（compare==0）但 equals=false
        System.out.println("⑥ compare==0 但 equals=false：offer 前 contains(cc)=" + containsBefore
                + " / offer(cc)=" + addedCc + " / size=" + cmpQ.size()
                + " / 与 TreeSet 按 compare 判重不同（文本口径）");

        // ⑦ ArrayDeque 循环回绕：反复头出尾入，size 恒定，不触发扩容
        Deque<Integer> ring = new ArrayDeque<>();
        for (int i = 0; i < 10; i++) ring.addLast(i);
        for (int r = 0; r < 1000; r++) { ring.pollFirst(); ring.addLast(r); }
        System.out.println("⑦ 1000 轮头出尾入后 size=" + ring.size() + " / 首尾元素="
                + ring.peekFirst() + "," + ring.peekLast() + "（循环数组，不做扩容次数断言）");

        // ⑧ fail-fast：迭代中结构性修改
        PriorityQueue<Integer> ff = new PriorityQueue<>(Arrays.asList(1, 2, 3));
        System.out.println("⑧ 迭代中 offer 抛=" + call(() -> {
            for (int v : ff) ff.offer(99);
        }) + " / modCount 由 PriorityQueue 自己维护（javap -p 可核）");

        // ⑨ 扩容与容量常量（javap 坐标，非运行时探测）
        System.out.println("⑨ DEFAULT_INITIAL_CAPACITY=11 / MAX_ARRAY_SIZE=2147483639（JDK 11 javap -p -constants 实测）");
        System.out.println("⑨ grow：newCap = oldCap + (oldCap < 64 ? oldCap + 2 : oldCap >> 1)，超上限走 hugeCapacity");

        // ⑩ k 路归并：堆的经典应用
        List<List<Integer>> src = Arrays.asList(
                Arrays.asList(1, 4, 7), Arrays.asList(2, 5, 8), Arrays.asList(3, 6));
        List<Integer> merged = mergeK(src);
        System.out.println("⑩ 三路归并结果=" + merged + " / 全序=" + isSorted(merged)
                + " / 元素总数=" + merged.size());

        // ⑪ 版本台账（口径文本，非运行时探测）
        System.out.println("⑪ JDK 5：Queue 接口与 PriorityQueue（JSR 166 系）；JDK 6：Deque 与 ArrayDeque");
        System.out.println("⑪ JDK 9（JDK-8167202）ArrayDeque 重写：任意容量、inc/dec 分支回绕；JDK 8 才是 2 的幂 + 位与");
        System.out.println("⑪ JDK 11 实测口径：ArrayDeque() 分配 Object[16]，无 doubleCapacity/allocateElements");

        // ⑫ 与有序集合、并发队列的边界（文本台账）
        System.out.println("⑫ TreeSet 红黑树是全序/compare 判重；PriorityQueue 是偏序、remove/contains 走 equals");
        System.out.println("⑫ 并发优先用 PriorityBlockingQueue（无界）；线程池默认队列是 LinkedBlockingQueue / SynchronousQueue");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① peek=a / poll=a / 剩余=1
① 空队列 peek=null / poll=null / element 抛=NoSuchElementException / remove 抛=NoSuchElementException
② 双端插入后=[A, B, C]
② removeFirst=A / removeLast=C
② 作栈 push/pop=Y / 余=[X, B]
③ peek=1 / toArray 满足小顶堆性质=true / toArray 全序=false / iterator 全序=false
③ 逐个 poll 出队=[1, 2, 3, 5, 9] / 出队全序=true
④ 节点 3 的父=(3-1)>>>1=1 / 节点 2 的左右子=5,6 / 5 元素 heapify 起点=(5>>>1)-1=1
⑤ PriorityQueue.offer(null) 抛=NullPointerException / ArrayDeque.addFirst(null) 抛=NullPointerException
⑥ 按长度优先，poll 序列=a,bb,ddd / 反序比较器 peek=7
⑥ compare==0 但 equals=false：offer 前 contains(cc)=false / offer(cc)=true / size=3 / 与 TreeSet 按 compare 判重不同（文本口径）
⑦ 1000 轮头出尾入后 size=10 / 首尾元素=990,999（循环数组，不做扩容次数断言）
⑧ 迭代中 offer 抛=ConcurrentModificationException / modCount 由 PriorityQueue 自己维护（javap -p 可核）
⑨ DEFAULT_INITIAL_CAPACITY=11 / MAX_ARRAY_SIZE=2147483639（JDK 11 javap -p -constants 实测）
⑨ grow：newCap = oldCap + (oldCap < 64 ? oldCap + 2 : oldCap >> 1)，超上限走 hugeCapacity
⑩ 三路归并结果=[1, 2, 3, 4, 5, 6, 7, 8] / 全序=true / 元素总数=8
⑪ JDK 5：Queue 接口与 PriorityQueue（JSR 166 系）；JDK 6：Deque 与 ArrayDeque
⑪ JDK 9（JDK-8167202）ArrayDeque 重写：任意容量、inc/dec 分支回绕；JDK 8 才是 2 的幂 + 位与
⑪ JDK 11 实测口径：ArrayDeque() 分配 Object[16]，无 doubleCapacity/allocateElements
⑫ TreeSet 红黑树是全序/compare 判重；PriorityQueue 是偏序、remove/contains 走 equals
⑫ 并发优先用 PriorityBlockingQueue（无界）；线程池默认队列是 LinkedBlockingQueue / SynchronousQueue
```

六问与归因：
① `element`/`remove` 与 `peek`/`poll` 在空队列上差在哪？→ 抛 `NoSuchElementException` vs 返 null，对应 Queue 的两组方法（第 1 题）。
② 为什么 `toArray 满足小顶堆性质=true` 却 `全序=false`，而 `逐个 poll` 反而全序？→ 堆只保证父 ≤ 子；`poll` 每次取堆顶并 `siftDown` 才产出全序（第 3、6 题）。
③ `heapify` 起点为什么是 `(size>>>1)-1`？→ 之后全是叶节点，倒序下滤可 O(n) 建堆（第 4、6 题）。
④ `offer 前 contains(cc)=false / offer(cc)=true / size=3` 三行连起来说明什么？→ `contains` 走 `equals` 线性扫描（故 offer 前找不到 "cc"）、`compare==0` 既不去重也不阻止入队（size=3），与 TreeSet 的 `compare` 判重不同；且探测先于 offer、② 段打印先于两次 remove，都是"不让拼接求值顺序改写证据"的同一条确定性断言原则（第 2、12、13 题）。
⑤ ⑦ 段 1000 轮"头出尾入"后 `size=10` 为什么能证明循环回绕？→ 若每次都搬数组，size 不变但首尾值不会精确收敛到 `990,999`；示例用固定轮数与确定值，不打印容量或扩容次数这类环境相关量（第 9、10 题）。
⑥ ⑨ 段常量、⑪ 段版本台账与 ⑫ 段联动文本，哪些是运行时实测、哪些是 `javap`/口径台账？→ ③/⑤/⑦/⑧/⑩ 是实测；⑨ 是 `javap -p -constants` 坐标、⑪⑫ 是台账，示例明确标注，不假装反射读 JDK 内部数组（第 7、17 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ①②⑥ 6 / ✅ 六问全通 + ⑤ 的确定性断言设计 + ②/⑥ 段拼接副作用规避 + ⑥ 的实测/台账分野 10

**16. 线上把 `PriorityQueue` 当"有序集合"用会怎么翻车，怎么排查？【P7】**
- 高分回答：典型事故是**把 `toString()`/`iterator()`/序列化结果当有序输出**，或依赖 `contains` 做高频判断导致 CPU 随数据量线性上涨；因为堆只保证堆顶，日志里看到 `[1, 2, 3, 9, 5]` 就以为乱序是 bug，其实是合法堆序（③ 段 `toArray 全序=false`）。排查先确认是否误用遍历顺序，再看 `remove`/`contains` 的调用频次（O(n)），再看 comparator 是否与业务"等价"定义一致（第 12 题），最后看是否该换 `TreeSet`/`PriorityBlockingQueue`。证据：③ 段四断言、⑥ 段 comparator 分派、⑧ 段 fail-fast；`jstack`/采样里会看到 `PriorityQueue.indexOf`/`siftDownComparable` 栈帧。边界：堆本身没坏，**是语义预期错了**；`PriorityBlockingQueue` 只解决并发，不解决全序与 `contains` 复杂度。
- 评分：❌ "加 synchronized 就好" 3 / ⭕ 想到遍历顺序误用 6 / ✅ 加 O(n) 调用、comparator 一致性、栈帧证据与"语义错非实现错"边界 10

### 第五层：开放深潜【P7+ 区分度】

**17. 把 `Queue`/`Deque`/`ArrayDeque` 的版本演进线讲清楚（含易错版本坐标）。【P7】**
- 高分回答：**JDK 5 / JSR 166 系**引入 `Queue` 接口（`@since 1.5`）与 `PriorityQueue`；**JDK 6** 引入 `Deque` 与 `ArrayDeque`（Oracle JDK 6 Javadoc "从以下版本开始：1.6"，默认构造"初始容量能够容纳 16 个元素"）；**JDK 9** 的 **JDK-8167202 "ArrayDeque improvements"** 提出重写（原文 "Currently we're restricted to n^2 backing array sizes … We should allow any capacity and not waste an extra slot, by using a size field instead of a tail field"、"We should grow by 3/2 instead of 2"）；**但最终实现与提议不完全一致**——JDK 11 `javap -p` 仍是 `transient int head` + `transient int tail` 两个字段、**没有 `size` 字段**，`size()` 由 `sub(tail, head, es.length)` 算出，"不浪费空槽"靠填满后立即 `grow` 与 `tail == head && es[head] != null` 区分空/满；真正落地的是**任意容量 + `inc`/`dec` 分支回绕 + 大数组 3/2 增长**。因此**JDK 8 的 2 的幂 + 位与 + `doubleCapacity()` + `MIN_INITIAL_CAPACITY=8` 只对 8 及更早成立**；**JDK 11 实测**：`ArrayDeque()` 分配 `new Object[16]`、`grow` 的 `jump` 公式为 `oldCap<64 ? oldCap+2 : oldCap>>1`、`MAX_ARRAY_SIZE=2147483639`，无 `doubleCapacity`/`allocateElements`。**JDK 17+** 主线又调整了默认容量与 `ArraysSupport.newLength` 口径。证据：⑪ 段三行台账 + 本地 `javap -p -c -constants java.util.ArrayDeque`；JDK-8167202 原文 "Currently we're restricted to n^2 backing array sizes … We should allow any capacity and not waste an extra slot"。边界：这条线没有专属 JEP 编号（`java.util.concurrent` 那批改动早于/独立于 JEP 流程），别把 JEP 154（撤回的愚人节 JEP）或 JEP 269（JDK 9 集合工厂）混进来；凡给实现细节必须带 JDK 版本限定。
- 评分：❌ "JDK 8 出的，一直没变" 3 / ⭕ 5/6/9 三节点 6 / ✅ 加 JDK-8167202 提议与 JDK 11 实际实现的区分、JDK 8 与 11 两套口径对比、javap 坐标与无 JEP 编号边界 10

**18. `PriorityQueue.grow` 与 `PriorityBlockingQueue.tryGrow` 差在哪？【P7】**
- 高分回答：前者在**持锁无关的单线程语义**下直接 `Arrays.copyOf(queue, newCap)`；后者因为并发，扩容不能长期占着 `ReentrantLock`，于是 `tryGrow` **第一行就是 `lock.unlock()`**（先释放主锁，让 take 能与分配并发），**之后**才用 `ALLOCATIONSPINLOCK`（JDK 11 是 `VarHandle`，JDK 8 是 `Unsafe`）把 `allocationSpinLock` 从 0 CAS 成 1 抢"分配权"并分配新数组，完成后重新 `lock.lock()` 并二次检查 `queue == oldArray` 才替换，最后把 spin lock 归零。因为期间可能有其他线程已经扩过容，必须重检；`PriorityBlockingQueue` 无界（无 `notFull`），`put` 不阻塞。证据：`javap -p java.util.concurrent.PriorityBlockingQueue` 可见 `private volatile transient int allocationSpinLock`、`ALLOCATIONSPINLOCK` VarHandle、`tryGrow`、`notEmpty` 但**无 `notFull`**；《阻塞队列与生产者消费者》指南 ⑥ 段实测 `remainingCapacity=2147483647`（`Integer.MAX_VALUE`，无界），与本类 `MAX_ARRAY_SIZE=2147483639` 是两回事。边界：`tryGrow` 的"解锁后分配"是吞吐优化，不是锁升级；`PriorityBlockingQueue` 的 `iterator()` 同样不保序，且 `toArray()` 走 `Arrays.copyOf`（见《阻塞队列与生产者消费者》第 9 题）。
- 评分：❌ "并发版就是加个锁" 3 / ⭕ CAS 抢分配权 + 无界 6 / ✅ 加 unlock→CAS→重锁重检顺序、VarHandle 与 JDK 8 Unsafe 差异、`Integer.MAX_VALUE` vs `2147483639` 划界 10

**19. 队列/堆与已有指南的联动主线怎么串？【P7】**
- 高分回答：至少八条。①《TreeSet / TreeMap 与有序集合》：偏序 vs 全序、`compare` 判重 vs `equals` 线性扫描、红黑树 vs 数组堆；②《HashMap》/《equals 与 hashCode》：`contains`/`remove` 依赖 `equals`，比较器契约与"排序与 equals 一致"的讨论同源；③《Fail-Fast》：`modCount` 与 `ConcurrentModificationException` 同一套尽力而为语义；④《线程池》：`ThreadPoolExecutor` 的任务队列是 `LinkedBlockingQueue`/`SynchronousQueue`，`execute` 第二步 `workQueue.offer`；⑤《阻塞队列与生产者消费者》：`PriorityBlockingQueue` 是 `PriorityQueue` 的并发无界版，`DelayQueue` 内部直接持 `PriorityQueue<E>`；⑥《Java 泛型》：`Comparator<? super E>` 与 `siftUpComparable` 泛型擦除后的 `checkcast`；⑦《JMM》：非线程安全的 `PriorityQueue`/`ArrayDeque` 跨线程共享需要外部 happens-before；⑧《运行时内存区域与 OOM 调优》：`MAX_ARRAY_SIZE=2147483639` 与数组上限/OOM 归因同一套口径。边界：联动讲的是语义与实现依赖，不是"所有集合都互相继承"。
- 评分：❌ 只能举一两个 3 / ⭕ 四到五条 6 / ✅ 八条齐 + 每条给具体机制 + 语义依赖边界 10

**20. 队列选型与团队规约怎么写？【P7】**
- 高分回答：六条可落地：① 只要 FIFO 且无界用 `ArrayDeque`（禁 null、非线程安全）；② 需要按优先级反复取最优用 `PriorityQueue`，**绝不依赖遍历顺序**；③ 需要全序/范围查询/按 `compare` 判重用 `TreeSet`；④ 并发场景用 `java.util.concurrent` 家族并显式给 `LinkedBlockingQueue` 容量；⑤ comparator 要么与 `equals` 一致、要么在文档里写明"等价但不去重"；⑥ 容量与扩容口径必须带 JDK 版本（JDK 8 的 2 的幂说法不能套到 11+）。证据：③/⑤/⑦/⑧/⑩/⑪ 段分别给这些规则提供实测或 `javap` 坐标；第 16 题是违规后的典型症状。边界：规约是**一致性约定**，不是"`ArrayDeque` 有 bug"；遗留 `Stack`/`Vector` 在边界处可直接换 `ArrayDeque`，不必重写业务逻辑。
- 评分：❌ "一律用 ArrayList 模拟队列" 3 / ⭕ 三四条规约 6 / ✅ 六条齐 + 实测回指 + 版本限定与遗留替换边界 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | Queue 两组方法与接口契约 | P5 |  |  |
| 一 | 2 | Deque 双端与 ArrayDeque/LinkedList | P5 |  |  |
| 一 | 3 | PriorityQueue 堆顶有序而非全排序 | P5 |  |  |
| 二 | 4 | 核心字段与二叉堆下标公式 | P6 |  |  |
| 二 | 5 | offer/siftUp 逐行流程 | P6 |  |  |
| 二 | 6 | poll/siftDown 与 heapify | P6 |  |  |
| 二 | 7 | grow 扩容公式与上限 | P6 |  |  |
| 三 | 8 | siftUp 分派与 Comparable 强转 | P7 |  |  |
| 三 | 9 | ArrayDeque 循环数组与 inc/dec | P7 |  |  |
| 三 | 10 | ArrayDeque.grow 搬迁 | P7 |  |  |
| 三 | 11 | iterator/toArray/fail-fast | P7 |  |  |
| 四 | 12 | Comparator 与 equals 契约 | P6 |  |  |
| 四 | 13 | 堆偏序 vs TreeSet 全序四维度 | P7 |  |  |
| 四 | 14 | k 路归并与优先调度 | P6 |  |  |
| 四 | 15 | 综合代码 QueueHeapDemo 六问 | P7 |  |  |
| 四 | 16 | 线上误用排查 | P7 |  |  |
| 五 | 17 | 版本演进线（JDK 5/6/9/11） | P7 |  |  |
| 五 | 18 | grow vs tryGrow | P7 |  |  |
| 五 | 19 | 八指南体系联动 | P7 |  |  |
| 五 | 20 | 选型与规约 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 3 题（偏序/全序）、第 6 题（`heapify` O(n) 与 `removeAt` 双向）、第 9 题（JDK 8/9 `ArrayDeque` 重写）、第 15 题（六问 + 确定性断言设计）、第 17 题（版本坐标与提议/实现之别），这五题决定 P6 → P7+ 的分水岭。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| offer 与 add 完全一样 | ❌ 失败时 offer 返 false、add 抛 IllegalStateException；peek/poll 返 null，element/remove 抛 NoSuchElementException |
| Queue 必须 FIFO | ❌ Javadoc 明确优先队列与 LIFO 都是合法例外；Queue 实现通常不定义基于元素的 equals/hashCode，继承 Object 身份语义 |
| PriorityQueue 内部元素已排好序 | ❌ 只满足父 ≤ 子的偏序；③ 段 toArray 全序=false、iterator 全序=false，逐个 poll 才是 [1,2,3,5,9] |
| PriorityQueue.contains 是 O(log n) | ❌ 走 indexOf 的 equals 线性扫描，O(n)；peek O(1)、offer/poll O(log n) |
| PriorityQueue 用 compare==0 判重 | ❌ 不去重；remove/contains 走 equals，TreeSet 才用 compare==0 判重（⑥ 段 offer 前 contains(cc)=false / offer(cc)=true / size=3） |
| PriorityQueue 底层是树节点 | ❌ transient Object[] queue 按层序铺开；父 (k-1)>>>1、左右子 2k+1/2k+2 |
| heapify 是 O(n log n) | ❌ 从 (size>>>1)-1 倒序 siftDown，整体 O(n)；④ 段 5 元素起点=1 |
| poll 后要把剩余元素整体重排 | ❌ 末元素补堆顶再 siftDown(0,x)，循环上限 half=size>>>1 |
| removeAt 只做下滤 | ❌ 末元素放到 i 位后可能 siftUp 也可能 siftDown，取决与新位置父子比较 |
| PriorityQueue 每次扩容翻倍 | ❌ JDK 11 grow：oldCap + (oldCap<64 ? oldCap+2 : oldCap>>1)；达到 64 后增 50%，MAX_ARRAY_SIZE=2147483639 |
| DEFAULT_INITIAL_CAPACITY 是 16 | ❌ PriorityQueue 是 11；16 是 JDK 11 ArrayDeque() 的初始数组长度，两者无关 |
| 自然序下放入第二个不可比较元素才抛 CCE | ❌ siftUpComparable 的 Comparable 强转在首个元素就插入 checkcast；给了显式 comparator 则不要求 Comparable |
| ArrayDeque 容量恒为 2 的幂、用 & (len-1) 回绕 | ❌ 那是 JDK 8；JDK 9 起 JDK-8167202 重写为任意容量 + inc/dec 分支回绕，JDK 11 无 doubleCapacity/allocateElements |
| JDK 9 重写后 ArrayDeque 有个 size 字段 | ❌ JDK-8167202 只是提议 "by using a size field instead of a tail field"；JDK 11 实际仍是 head/tail，size() 由 sub(tail, head, es.length) 计算 |
| ② 段把 dq 与 removeFirst/removeLast 写进同一条拼接必然得 [A, B, C] | ❌ JEP 280（JDK 9+）indy 让 dq 引用延后求值：JDK 11.0.2 实测得 [B]，JDK 8 与 11.0.33.1（javac 插 String.valueOf）得 [A, B, C]；示例拆成两条语句回避 |
| ArrayDeque 允许 null | ❌ addFirst/addLast 首行判 null 抛 NPE；空槽与空结果都靠 null 标记 |
| ArrayDeque 扩容只是一次 Arrays.copyOf | ❌ tail<head 或刚好填满时要后移 head 之后一段并清空旧槽，否则环断开 |
| Deque 的 push/pop 是额外实现 | ❌ 映射到 addFirst/removeFirst；ArrayDeque 作栈通常快于 Stack、作队列通常快于 LinkedList |
| 迭代器按优先级顺序输出 | ❌ Itr 就是数组下标遍历，toArray 直接 copyOf；modCount 不一致抛 ConcurrentModificationException（⑧ 段实测） |
| PriorityQueue 的 modCount 继承自 AbstractList | ❌ PriorityQueue 自己维护 transient int modCount（javap -p 可核） |
| 堆和 TreeSet 可以互换 | ❌ 四维度不同：偏序/全序、O(n) contains vs O(log n)、equals vs compare 判重、紧凑数组 vs Entry 节点 |
| k 路归并是 O(N log N) | ❌ 堆大小恒为 k，弹最小再补一路，O(N log k)；⑩ 段三路归并 [1..8] 全序 |
| PriorityBlockingQueue 与 PriorityQueue 扩容一样 | ❌ 前者 tryGrow 先 unlock，再 CAS 抢 allocationSpinLock 分配权并分配，最后重锁重检 queue==oldArray；且无界、无 notFull |
| PriorityBlockingQueue.remainingCapacity 是 2147483639 | ❌ 实测返回 Integer.MAX_VALUE=2147483647（无界）；2147483639 是 MAX_ARRAY_SIZE 数组上限 |
| 把堆当有序集合输出是"JDK 的 bug" | ❌ 合法堆序；第 16 题排查要先纠正语义预期，再看 contains 的 O(n) 调用与 comparator 一致性 |
| 队列实现细节可以不带版本号讲 | ❌ JDK 5 Queue/PriorityQueue、6 Deque/ArrayDeque、9 重写、11 实测口径；JDK 17+ 主线又换 ArraysSupport.newLength |

---

> 考察逻辑：这是"偏序结构只承诺堆顶"的题，**第一原理**是 PriorityQueue 用数组二叉小顶堆靠 siftUp/siftDown 维持堆序，出队永远是堆顶而非全排序；这条分野决定了全部语义与选型边界。
> Queue 两组方法 → Deque 双端 → 堆顶有序 → 字段与下标公式 → offer/siftUp → poll/siftDown/heapify → grow → siftUp 分派 → ArrayDeque inc/dec 与 grow 搬迁 → fail-fast → Comparator 与 equals → 偏序 vs 全序 → k 路归并 → 综合代码六问 → 线上排查 → 版本线 → grow vs tryGrow → 体系联动 → 规约与取舍 → 四类判据。
> 最能照妖的是"toArray 全序=false 但逐个 poll 全序=true"、"heapify 是 O(n)"、"ArrayDeque 的 2 的幂说法只对 JDK 8 成立"、"compare==0 不去重"、"② 段为什么非拆成两条语句不可（JEP 280 求值 + javac 版本差异）"、"JDK-8167202 提议的 size 字段并未落地"、"MAX_ARRAY_SIZE 与 Integer.MAX_VALUE 不是一回事"——讲通就是 P6+；再能讲清"演进主线是循环数组从 2 的幂走向任意容量、堆始终没变成搜索结构"、"队列与堆常是症状、触发规则在别处"的体系划界，就是 P7+ 架构视角。