# equals 与 hashCode 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（以 `Object`/`java.lang.ref` 之外的 Javadoc 契约、语义辨析、容器行为、版本演进与设计权衡为主；不考 JDK 源码逐行流程，不考字段名/方法实现行号）
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。
> 第一原理：**`equals` 定义"逻辑相等"，`hashCode` 是它的必要不充分摘要**——契约只要求"相等 ⇒ 哈希相等"，于是哈希容器可以先用 hash 缩到桶、再用 equals 定音；这个不对称正是所有坑的源头。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清 `==` 与 equals 的区别，知道重写 equals 必须重写 hashCode，能背契约里的自反/对称/传递 |
| **P6（中级）** | 讲透 hashCode 三条契约与"相等⇒哈希相等、反之不必"、正确实现模板（同一组字段）、HashMap/HashSet 两步判等、可变 key 泄漏、对称性陷阱、`Objects` 工具 |
| **P7+（高级/架构）** | 打通继承下的 equals 对称性与 canEqual、`BigDecimal`/`TreeSet` 的比较顺序 vs 相等、`Double` 的 NaN/±0.0 位级语义、`IdentityHashMap` 故意违约、`record`/Lombok 生成策略、版本演进、与 String/HashMap/泛型/JMM 的体系联动 |

### 打分汇总规则
- 第一层 2 题平均 < 6 分 → **基础不合格**（把 `==` 与 equals 混为一谈）
- 第二层 4 题平均 < 7 分 → 会写模板、不懂契约的因果与边界
- 第三层 6 题偏低 → 不懂容器判等机制与语义冲突，上限 P6
- 第四层 3 题（尤其第 13 题综合代码）→ 有无真实排查经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与"相等语义分层"的架构视野

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | 基础薄弱 |
| 56~90 | 八股背诵到位、边界不清，初级 |
| 91~126 | 契约扎实、能定位容器问题，P6 水平 |
| 127+ | 语义分层 + 位级细节 + 体系联动，P7+ 潜力 |

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. `==` 和 `equals()` 的区别是什么？基本类型和引用类型分别怎么判？【P5】**
- 高分回答：因为 `==` 是**语言运算符**，对基本类型比**数值**（有类型提升与 NaN 特例），对引用类型比**引用同一性**（两个引用是否指向同一对象）；而 `equals()` 是 `java.lang.Object` 的实例方法，默认实现就是 `return (this == obj)`，只有被重写后才表达**逻辑相等**。所以对引用类型，`==` 判断"是不是同一个"，`equals` 判断"内容算不算一样"。实测（`EqualsHashCodeDemo`，JDK 11，连跑 3 次稳定）：`a==b=true / a==c=false / a.equals(c)=true`，其中 `a="ab", b="ab"` 是常量池同一实例、`c=new String("ab")` 是新对象，而 `String.equals` 重写为逐字符比较。边界：基本类型没有 `equals` 方法（`1==1L` 走二元数值提升为 true），包装类型的 `==` 又回到引用比较——`Integer.valueOf(127)==Integer.valueOf(127)` 为 true 是缓存，128 通常为 false；`Double.NaN == Double.NaN` 为 false 是 IEEE 754 规定（第 11 题）。反直觉点：**`Object.equals` 的默认实现就是 `==`**——所以"重写 equals"不是给语言加新能力，而是替换掉这个默认的同一性判据；没重写的类，`equals` 与 `==` 完全等价。
- 评分：❌ 只答"`==` 比地址、equals 比内容"、说不清基本类型 3 / ⭕ 知道默认实现是 ==、能说包装类型缓存 6 / ✅ 运算符/方法分层 + 常量池实测 + 基本类型提升 + 缓存/NaN 边界 10

**2. `Object.equals` 与 `hashCode` 的通用契约分别是什么？【P5】**
- 高分回答：因为散列表要靠"先哈希分桶、再相等定音"，Javadoc 给两个方法各定了一组**必须遵守**的契约：`equals` 五条 —— **自反性**（`x.equals(x)` 恒 true）、**对称性**（`x.equals(y)` 与 `y.equals(x)` 同真同假）、**传递性**（x=y、y=z ⇒ x=z）、**一致性**（equals 比较所用信息未修改时多次调用结果不变）、**非空性**（`x.equals(null)` 恒 false）；`hashCode` 三条 —— ① equals 比较所用信息未修改时**同一对象多次调用必须返回同一整数**；② **`x.equals(y)` 为 true ⇒ `x.hashCode()==y.hashCode()`**；③ equals 为 false **不要求** hashCode 不同，但为不同对象产生不同哈希能改善散列表性能。因为契约只规定"相等 ⇒ 哈希相等"这一**单向蕴含**，hash 相等只是 equals 相等的**必要不充分**条件，容器才必须再做一次 equals 比较（第 7 题）。实测：`② k1.equals(k2)=true / hashCode 相同=false` 时 `HashSet size=2`，正是违反第②条的后果。边界：契约是 **`Object` 类 Javadoc 的规范**，不是 JVM 强制检查——违反它的代码能编译能跑，只是在哈希容器里行为错乱；"一致性"不承诺跨进程/跨 JVM 稳定，所以 `hashCode` 不该持久化或用于分布式一致性哈希。反直觉点：**契约里"equals 不等可以不要求 hash 不等"是刻意的留白**——整数只有 2³² 个而对象无限多，鸽巢原理下碰撞必然存在；把"hash 不同"当成"对象不等"的判据是逻辑上把必要不充分条件用反了。
- 评分：❌ 只答"equals 相等 hashCode 必须相等" 3 / ⭕ 能列契约、说清单向蕴含 6 / ✅ 五条 + 三条 + 鸽巢原理 + 实测 + 非 JVM 强制/不持久化边界 10

### 第二层：核心机制【区分中级水平】

**3. 为什么重写 `equals` 必须重写 `hashCode`？只重写 equals 会发生什么？【P6】**
- 高分回答：因为契约第②条要求"equals 相等 ⇒ hashCode 相等"，而 `Object.hashCode()` 的默认实现是按**对象身份/地址**派生的（HotSpot 不保证唯一，但不同对象通常不同）；只重写 equals 让两个逻辑相等的对象仍带不同 hash，`HashMap`/`HashSet` 会把它们**放进不同桶**，于是在"hash 定桶"第一步就被分开了，equals 根本没机会被调用。实测：`② 只重写 equals：k1.equals(k2)=true / hashCode 相同=false`，`HashSet size=2 / HashMap get(k2)=null`——明明 `equals` 说相等，用 k2 却取不到 k1 存的值。对照：`③ equals+hashCode 同字段` 后 `HashSet size=1 / HashMap get(g2)=v`。边界：不进哈希容器的类（如纯 DTO 只做 `List.contains`）技术上可以只重写 equals，但这是**给未来埋雷**，IDEA/SpotBugs/Error Prone 都会告警；`hashCode` 的取值不要求唯一，只要求与 equals 使用**同一组字段**。反直觉点：**"equals 相等却 get 不到"不是 HashMap 的 bug，是契约违约后容器的合法行为**——`HashMap` 在源码里明确按 `hash` 先筛、再 `== || equals`，它没义务修复调用方的契约错误；排查时先看 `hashCode` 而不是怀疑集合实现。
- 评分：❌ 只答"约定要一起重写" 3 / ⭕ 知默认 hash 按身份、说清两步判等 6 / ✅ 契约推导 + 实测对照 + 工具告警 + "容器合法行为"边界 10

**4. 如何正确实现一个 `equals`？`getClass()` 与 `instanceof` 怎么选？【P6】**
- 高分回答：标准五步模板：**① `if (this == o) return true;`**（同引用快路径）；**② `if (!(o instanceof X)) return false;`** 或 `getClass() != o.getClass()`；**③ 强转**；**④ 逐字段比较**（基本类型用 `==`，引用用 `Objects.equals`，数组用 `Arrays.equals`/`deepEquals`，浮点用 `Double.compare` 而非 `==` 以正确处理 NaN 与 ±0.0）；**⑤ 返回比较结果**。选型维度是**继承策略**：`getClass()` 严格同类才可能相等，不会破坏对称性，但**子类与父类永不相等**，对代理/子类增强（Hibernate/CGLIB 代理）不友好；`instanceof` 允许跨父子相等，但子类一旦增加字段并收紧比较，就与父类 equals 形成 `base.equals(sub)=true / sub.equals(base)=false` 的**对称性破坏**（实测 `⑤`）。工程解法：类声明 `final` 或 equals 用 `getClass()`；若必须 `instanceof`，采用 **canEqual 模式**（子类重写 `canEqual` 让父类也询问对方是否接受该类型），或干脆"组合优于继承"。边界：字段集合要与 `hashCode` **完全一致**（第 5 题）；`transient`/派生字段不该进 equals；一致性要求"equals 所用信息未修改"期间结果稳定，所以别把可变时间、随机值纳入。反直觉点：**对称性破坏不是"子类写错了"，是 `instanceof` 式父类 equals 与子类新增语义的固有冲突**——Effective Java 把它表述为"无法在增加组件的同时既扩展可实例化类又保住 equals 契约"，能说出这条不可能三角，比背模板高一档。
- 评分：❌ 只背模板 3 / ⭕ 知 getClass/instanceof 差异、说清对称性 6 / ✅ 五步模板 + 选型维度 + 实测 + canEqual/组合 + 字段一致边界 10

**5. 如何正确实现 `hashCode`？为什么常用 31？`Objects.hash` 有什么代价？【P6】**
- 高分回答：因为 `hashCode` 要"同一组字段、稳定的 31 链"，标准写法是 `int result = 首个字段的 hash; result = 31 * result + 次字段的 hash; …`，字段取值规则与 equals 对齐（基本类型用包装类的静态 `hashCode`：`Integer.hashCode(int)` 是 **JDK 8** 加的静态方法；引用用 `Objects.hashCode`；数组用 `Arrays.hashCode`）。**31** 是奇素数、`31 * i` 可被 HotSpot 优化为 `(i << 5) - i`（移位+减法比乘法便宜），且经验上分布较好；`String.hashCode()` 用的就是 `s[0]*31^(n-1)+…` 并把结果**缓存**在自身 hash 字段（空串为 0）。`Objects.hash(Object... values)`（**JDK 7 `java.util.Objects`**）内部走 `Arrays.hashCode(Object[])`，同一条 31 链：实测 `⑧ Objects.hash(1,2)=994 / 31链复算=994 / Arrays.hashCode(new int[]{1,2})=994`，三者一致。代价维度：`Objects.hash` 是 **varargs**，每次调用**隐式 new 一个 Object[]** 且基本类型要**装箱**，在热点循环里是可观的分配与 GC 压力；手写 31 链无分配。边界：哈希链**允许溢出**（int 回绕是设计内），不必防；`hashCode` 不必唯一，只要与 equals 同字段；缓存 hash 的前提是对象不可变（`String` 正是靠 final/不可变才敢缓存）。反直觉点：**"31 是魔法最优素数"是过度解读**——它不是数学证明的最优值，只是"奇素数 + 可移位优化 + 历史沿革"的折中；真正决定正确性的是"与 equals 同一组字段"，而不是乘数选 31 还是 37。
- 评分：❌ 只答"随便组合字段" 3 / ⭕ 知 31 与 Objects.hash、说清同字段 6 / ✅ 31 移位优化 + 实测三值一致 + varargs/装箱代价 + 缓存依赖不可变 10

**6. `hashCode` 相等意味着 equals 相等吗？碰撞怎么处理？【P6】**
- 高分回答：不意味着。因为契约是**单向蕴含**（相等⇒哈希相等），而 `int` 只有 2³² 个取值、对象状态空间远大于此，**鸽巢原理**下碰撞必然存在；hash 只是把对象**缩到桶**的摘要，equals 才是最终判据。容器应对碰撞的两步：`HashMap` 用扰动后的 hash 以 `(n-1)&hash` 定位桶，桶内链表/树里先比 hash、再 `== || equals` 逐个比键；桶内节点达到 **8** 且表容量 ≥ **64** 时（`MIN_TREEIFY_CAPACITY=64`）转红黑树，把最坏查找从 O(n) 降到 O(log n)，容量不足 64 时优先扩容（`HashMap` 第 12、15 题）。实测：`②` 里 k1/k2 是**哈希不同**导致分桶失败；而 `③` 的正确实现即便 hash 偶然相同，equals 仍能在桶内定音。边界：`String.hashCode()` 是**确定性算法**不是加密哈希，可人为构造大量同哈希字符串（`"Aa"`/`"BB"` 即一例），所以不能拿它做安全令牌或签名；JDK 8 的树化是对**哈希碰撞攻击**的实际缓解，但仍不构成安全保证。反直觉点：**"equals 相等 hashCode 必相等"成立，反过来"hashCode 相等 equals 必相等"不成立，但"hashCode 不等 ⇒ equals 不等"却是成立的**（逆否命题）——很多人在写 `if (a.hashCode()!=b.hashCode()) return false;` 这类短路优化时，恰恰是靠这条逆否命题，而不是靠"hash 相等即相等"。
- 评分：❌ 以为 hash 相等即相等 3 / ⭕ 知鸽巢原理、说清桶内 equals 6 / ✅ 单向蕴含 + 逆否命题 + 8/64 树化 + 确定性哈希非安全边界 10

**7. `HashMap`/`HashSet` 是怎么用 equals 与 hashCode 的？为什么是"两步判等"？【P6】**
- 高分回答：因为 hashCode 便宜且能**把候选集缩到一个桶**，equals 昂贵但精确，容器先做前者再做后者：`put/get` 时先算 key 的 hash（JDK 8 `HashMap` 用 `h ^ (h >>> 16)` 把高位混进低位），以 `(n-1)&hash` 落桶；桶为空直接插入，否则沿链表/树用 `hash` 相等 + (`==` 或 `equals`) 找已有键，找到则覆盖值、找不到则追加。`HashSet` 只是把元素当作 `HashMap` 的 key（value 是共享的哨兵对象），所以**同一套契约**适用于它；`contains`/`remove` 走同一条路径。实测：`③ HashSet size=1 / HashMap get(g2)=v`，`④ 改 id 后 get(原引用)=null / remove(原引用)=null / size=1`——后者是 key 的 hash 变了、落到另一个桶，旧条目成了"找不到也删不掉"的泄漏。边界：**`TreeMap`/`TreeSet` 不走这条路**，它们用 `compareTo`/`Comparator` 判重（第 10 题）；`IdentityHashMap` 用 `==` 判等、故意违反通用契约（第 12 题）；`ConcurrentHashMap` 判等逻辑同源但 key 不允许 null（CHM 第 14 题）。反直觉点：**"覆盖值"与"追加节点"是同一个查找过程的两种结果**——很多人以为 `HashMap.put` 会先全局扫一遍看有没有相等 key，实际上它只在同一桶里找；一旦 hashCode 违约，跨桶的重复 key 就被合法地当成两个不同键。
- 评分：❌ 只答"用 hashCode 找、用 equals 比" 3 / ⭕ 知两步、说清只在同一桶内比 6 / ✅ 扰动/落桶 + 桶内判定 + HashSet 哨兵 + 实测 + Tree/Identity/CHM 边界 10

**8. 用可变字段作 HashMap 的 key 会怎样？怎么修？【P6】**
- 高分回答：因为插入时桶位置由**当时的 hashCode** 决定，而字段变化后 `hashCode()` 返回新值，再用该对象去 `get`/`remove` 会算出**另一个桶**，于是旧条目既取不出也删不掉、只能等整个 Map 被回收，等价一次**逻辑内存泄漏**。实测：`④ 可变 key 的泄漏：改 id 后 get(原引用)=null / remove(原引用)=null / size=1`——注意连"用原引用"都取不到，因为引用没变、hash 变了。修复按优先级：① **key 设计成不可变**（`final` 字段、无 setter，最稳）；② 用不可变的**值对象/record**（JDK 16 正式）作 key；③ 真的要变，先 `remove` → 改字段 → 再 `put`；④ 避免用 `equals/hashCode` 依赖可变集合或数组作 key（`Arrays.hashCode` 取的是调用时内容）。边界：这与"对象被改后 `HashSet.contains` 返回 false"同源，也与 `String` 靠不可变才能缓存 hash 互为印证（第 5 题、`String` 第 1 题）；`HashMap` 不会因 key 变化主动 rehash，它**完全不知道** key 的字段被改了。反直觉点：**泄漏的不是对象本身而是"哈希表里那条无法再被寻址的条目"**——map 还持有 key 和 value 的强引用，所以用 MAT 看引用链会看到一条"完全合法"的持有路径，只有回到 `hashCode` 契约才能解释它为什么成了垃圾。
- 评分：❌ 只答"key 要不可变" 3 / ⭕ 知 hash 变了、说清落到别的桶 6 / ✅ 实测 + 换桶原理 + 四种修复 + MAT 引用链边界 10

**9. 继承体系下 equals 的对称性为什么容易破？canEqual 是什么？【P7】**
- 高分回答：因为父类用 `instanceof Base` 只比较自己的字段，子类加了字段后必然要收紧比较条件，于是"父类看子类 OK、子类看父类不 OK"：实测 `⑤ 对称性破坏：base.equals(sub)=true / sub.equals(base)=false`，直接违反契约第②条对称性，把它塞进 `HashSet` 会出现**插入顺序决定结果**的诡异行为。三条出路：① **`getClass()` 判等**（严格同类，对称性天然保住，代价是子类/代理与父类永不相等）；② **canEqual 模式**（Scala case class / 部分代码生成器的做法）：基类 equals 里加一句 `o.canEqual(this)`，子类重写 `canEqual` 只接受同类，使双方判据对称；③ **组合优于继承 / 类声明 final**，从根上取消"可实例化父类 + 有值组件子类"的局面。边界：`hashCode` 也必须跟着用**同一套字段与同一套类型判据**，否则对称性修好了、契约第②条又破；`@Override` 只是编译期校验，不能发现语义违约；Lombok `@EqualsAndHashCode` 默认 `callSuper=false`，继承场景要显式 `callSuper=true` 并核对父类实现（第 15 题）。反直觉点：**Effective Java 把这条表述为"无法在给可实例化类增加值组件的同时保住 equals 契约"**——不是实现技巧问题，而是规范层面的不可能三角；能主动说出"所以优先组合/final"，比给出一段 canEqual 代码更能判 P7+。
- 评分：❌ 只答"用 instanceof 会出问题" 3 / ⭕ 知对称性破坏、给出 getClass 解法 6 / ✅ 实测 + 三出路 + hashCode 同步 + Lombok 边界 + 不可能三角 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**10. `BigDecimal.equals` 与 `compareTo` 不一致说明了什么？有序集合怎么判重？【P7】**
- 高分回答：因为 `BigDecimal.equals` 同时比较**数值与标度（scale）**，而 `compareTo` 只比较数值、忽略 scale，所以 `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` 为 false 但 `compareTo` 返回 0——实测 `⑥ d1.equals(d2)=false / d1.compareTo(d2)=0 / TreeSet size=1`。`TreeSet`/`TreeMap` 按 **`compareTo`/`Comparator` 返回 0** 判"同一个键"（有序集合的 Javadoc 明确提醒：若排序与 equals 不一致，集合行为会"看起来奇怪"但符合其自身规范），因此两个标度不同的 BigDecimal 在 `TreeSet` 里只留一个，而 `HashSet` 会留两个。**这是设计差异不是 bug**：equals 负责"逻辑相等"，compareTo 负责"全序比较"，Javadoc 只是**建议**二者保持一致（`Comparable` 的强烈推荐条款），并未强制。边界：`BigDecimal` 作为 `HashMap` key 时务必固定标度（`setScale`/`stripTrailingZeros` 需谨慎，后者对 0 有特殊表现）；用 `Comparator.comparing(BigDecimal::stripTrailingZeros)` 之类自定义比较器同样要核对与 equals 的一致性。反直觉点：**"同一个对象集合，换 HashSet 变 TreeSet 元素个数就不一样"不是容器出错，而是两套规范各自成立**——排查这类问题要看"这个容器用哪种判等"，而不是试图统一所有类的 equals 语义。
- 评分：❌ 只答"BigDecimal 比较标度" 3 / ⭕ 知 compareTo 忽略 scale、说清有序集合判重 6 / ✅ 实测 + 两套规范 + Comparable 推荐非强制 + HashMap key 标度边界 10

**11. `Double`/`Float` 的 equals 与 hashCode 有哪些反直觉行为？为什么？【P7】**
- 高分回答：因为包装类的 `equals`/`hashCode` 基于**IEEE 754 位模式**（`Double.doubleToLongBits`）而不是 `==` 的数值比较，于是出现三个反直觉点：① `0.0` 与 `-0.0` 数值上 `==` 为 true，但符号位不同 → `equals` 为 false、`hashCode` 也不同；② 所有 NaN 被 `doubleToLongBits` 规范成**同一个 canonical 位模式**（`0x7ff8000000000000L`），所以 `Double.valueOf(Double.NaN).equals(Double.valueOf(Double.NaN))` 为 **true**，尽管 `NaN == NaN` 为 false；③ `hashCode()` 用位模式高低 32 位异或，同样区分 ±0.0。实测：`⑦ 0.0.equals(-0.0)=false / hashCode 相同=false / NaN.equals(NaN)=true`。边界：`HashMap<Double, …>` 里 `0.0` 与 `-0.0` 是两个键，而 NaN 虽然自相等却与 `==` 语义冲突；`Double.compare` 用 `doubleToLongBits` 的全序比较，与 `equals` 一致但与 `==` 不一致；实现 equals 时浮点字段应使用 `Double.compare`（或 JDK 8 的 `Double.hashCode`），**不要**用 `==`。反直觉点：**"NaN 不等于自身"这条 IEEE 754 铁律在 `Double.equals` 里被推翻了**——规范为了让哈希表能正常处理 NaN 键，主动把 NaN 规范化；能说清"位模式 vs 数值比较"这条分野，就不会在浮点 key 的容器问题上答反。
- 评分：❌ 只答"浮点比较要小心" 3 / ⭕ 知 ±0.0 与 NaN 特例 6 / ✅ 位模式根因 + canonical NaN + 实测 + Double.compare 修复 + IEEE 754 边界 10

**12. `IdentityHashMap` 为什么"故意违反" equals/hashCode 契约？什么场景用它？【P6】**
- 高分回答：因为有些场景要的是**对象身份**而不是逻辑相等（拓扑/序列化图遍历、代理与元数据的身份映射、追踪某实例是否访问过），`IdentityHashMap` 在 Javadoc 里明确声明**故意违反 `Object` 通用契约**：判等用 `==`、哈希用 `System.identityHashCode`（不受重写的 `hashCode` 影响）。实测：`⑨ get(new String("k"))=null / size=1`——用内容相同的新 String 取不到值，而同一实例可以。代价维度：它用线性探测的开放寻址（`Object[]` 交替存 key/value），不做链表/树化，且**不保证**迭代顺序；比较 `IdentityHashMap` 与 `HashMap` 的"是否合理"没有意义，因为两者优化的是不同判据。边界：`System.identityHashCode` 与默认 `Object.hashCode` 同源但不承诺值相同；`IdentityHashMap` 允许 null key/value；`Collections.newSetFromMap(new IdentityHashMap<>())` 可得到身份去重 Set。反直觉点：**"违反契约"在这里是明写在 Javadoc 里的设计意图，不是实现缺陷**——它反证了契约是"给通用容器用的约定"，容器可以声明自己不参与；把 `IdentityHashMap` 当成"更严格的 HashMap"就会在迭代器与容量行为上继续踩坑。
- 评分：❌ 只答"用 == 比较" 3 / ⭕ 知 identityHashCode、说清场景 6 / ✅ Javadoc 故意违约 + 实测 + 开放寻址/迭代顺序边界 + 身份 Set 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `EqualsHashCodeDemo`，回答九问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；全部为确定性断言，不依赖 GC 或线程调度，连跑 3 次输出稳定）
> 九问：① `==` 与 equals 在常量池/`new` 下各输出什么？② 只重写 equals 为何 `HashSet size=2`、`get(k2)=null`？③ 补上 hashCode 后为何变为 1 / "v"？④ 可变 key 改 id 后为何连原引用都取不到、size 仍是 1？⑤ 对称性如何被破坏？⑥ 为何 `HashSet` 留两个 BigDecimal 而 `TreeSet` 只留一个？⑦ `Double` 的 ±0.0 与 NaN 各说明什么？⑧ `Objects.hash` 与 31 链、`Arrays.hashCode` 为何同为 994？⑨ `IdentityHashMap` 为何用内容相同的新 String 取不到？

```java
import java.math.BigDecimal;
import java.util.Arrays;
import java.util.HashMap;
import java.util.HashSet;
import java.util.IdentityHashMap;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;

/**
 * equals / hashCode 契约综合演示（JDK 11）。覆盖：
 * ① == 与 equals 的分工（常量池复用 vs new）
 * ② 只重写 equals 不重写 hashCode → 哈希容器判重/查找失败
 * ③ 两者都重写后契约闭合
 * ④ 可变字段作 key：改字段后 get=null / remove=null / size=1
 * ⑤ 对称性破坏：instanceof 式父类 equals 与带新字段的子类 equals
 * ⑥ BigDecimal.equals 看 scale、TreeSet 用 compareTo 判重
 * ⑦ Double 的 0.0/-0.0/NaN 反直觉行为
 * ⑧ Objects.equals / Objects.hash / Objects.deepEquals
 * ⑨ IdentityHashMap 用 ==（引用相等）判等
 * 输出稳定，全部为确定性断言，不依赖 GC 或线程调度。
 */
public class EqualsHashCodeDemo {

    /** ② 故意只重写 equals，不重写 hashCode（破坏契约） */
    static class BadKey {
        final int id;
        BadKey(int id) { this.id = id; }
        @Override public boolean equals(Object o) {
            return o instanceof BadKey && ((BadKey) o).id == id;
        }
    }

    /** ③ equals 与 hashCode 使用同一组字段，契约闭合 */
    static class GoodKey {
        final int id;
        GoodKey(int id) { this.id = id; }
        @Override public boolean equals(Object o) {
            return o instanceof GoodKey && ((GoodKey) o).id == id;
        }
        @Override public int hashCode() { return Integer.hashCode(id); }
    }

    /** ④ 可变字段作 key */
    static class MutableKey {
        int id;
        MutableKey(int id) { this.id = id; }
        @Override public boolean equals(Object o) {
            return o instanceof MutableKey && ((MutableKey) o).id == id;
        }
        @Override public int hashCode() { return Integer.hashCode(id); }
    }

    /** ⑤ 父类 equals 用 instanceof，子类加了字段并复用父类比较逻辑 */
    static class Base {
        int x;
        Base(int x) { this.x = x; }
        @Override public boolean equals(Object o) {
            return o instanceof Base && ((Base) o).x == x;
        }
        @Override public int hashCode() { return Integer.hashCode(x); }
    }
    static class Sub extends Base {
        int y;
        Sub(int x, int y) { super(x); this.y = y; }
        @Override public boolean equals(Object o) {
            return o instanceof Sub && super.equals(o) && ((Sub) o).y == y;
        }
        @Override public int hashCode() { return 31 * super.hashCode() + Integer.hashCode(y); }
    }

    public static void main(String[] args) {
        System.out.println("① == vs equals：");
        String a = "ab", b = "ab", c = new String("ab");
        System.out.println("  a==b=" + (a == b) + " / a==c=" + (a == c) + " / a.equals(c)=" + a.equals(c));

        System.out.println("② 只重写 equals：");
        BadKey k1 = new BadKey(7), k2 = new BadKey(7);
        System.out.println("  k1.equals(k2)=" + k1.equals(k2) + " / hashCode 相同=" + (k1.hashCode() == k2.hashCode()));
        Set<BadKey> badSet = new HashSet<>();
        badSet.add(k1); badSet.add(k2);
        Map<BadKey, String> badMap = new HashMap<>();
        badMap.put(k1, "v");
        System.out.println("  HashSet size=" + badSet.size() + " / HashMap get(k2)=" + badMap.get(k2));

        System.out.println("③ equals+hashCode 同字段：");
        GoodKey g1 = new GoodKey(7), g2 = new GoodKey(7);
        Set<GoodKey> goodSet = new HashSet<>();
        goodSet.add(g1); goodSet.add(g2);
        Map<GoodKey, String> goodMap = new HashMap<>();
        goodMap.put(g1, "v");
        System.out.println("  HashSet size=" + goodSet.size() + " / HashMap get(g2)=" + goodMap.get(g2));

        System.out.println("④ 可变 key 的泄漏：");
        Map<MutableKey, String> m = new HashMap<>();
        MutableKey mk = new MutableKey(1);
        m.put(mk, "one");
        mk.id = 2;
        System.out.println("  改 id 后 get(原引用)=" + m.get(mk) + " / remove(原引用)=" + m.remove(mk) + " / size=" + m.size());

        System.out.println("⑤ 对称性破坏：");
        Base base = new Base(1); Sub sub = new Sub(1, 2);
        System.out.println("  base.equals(sub)=" + base.equals(sub) + " / sub.equals(base)=" + sub.equals(base));

        System.out.println("⑥ BigDecimal.equals 看 scale，TreeSet 用 compareTo：");
        BigDecimal d1 = new BigDecimal("1.0"), d2 = new BigDecimal("1.00");
        TreeSet<BigDecimal> ts = new TreeSet<>();
        ts.add(d1); ts.add(d2);
        System.out.println("  d1.equals(d2)=" + d1.equals(d2) + " / d1.compareTo(d2)=" + d1.compareTo(d2) + " / TreeSet size=" + ts.size());

        System.out.println("⑦ Double 的反直觉：");
        System.out.println("  0.0.equals(-0.0)=" + Double.valueOf(0.0).equals(Double.valueOf(-0.0))
                + " / hashCode 相同=" + (Double.valueOf(0.0).hashCode() == Double.valueOf(-0.0).hashCode())
                + " / NaN.equals(NaN)=" + Double.valueOf(Double.NaN).equals(Double.valueOf(Double.NaN)));

        System.out.println("⑧ Objects 工具：");
        System.out.println("  Objects.equals(null,null)=" + Objects.equals(null, null)
                + " / Objects.hash(1,2)=" + Objects.hash(1, 2)
                + " / 31链复算=" + (31 * (31 * 1 + Integer.valueOf(1).hashCode()) + Integer.valueOf(2).hashCode())
                + " / deepEquals(数组)=" + Objects.deepEquals(new int[]{1, 2}, new int[]{1, 2})
                + " / Arrays.hashCode=" + Arrays.hashCode(new int[]{1, 2}));

        System.out.println("⑨ IdentityHashMap 用 == 判等：");
        Map<String, Integer> idm = new IdentityHashMap<>();
        idm.put(new String("k"), 1);
        System.out.println("  get(new String(\"k\"))=" + idm.get(new String("k")) + " / size=" + idm.size());
    }
}
```

- 高分回答：**因为九段现象全部由"契约单向蕴含 + 容器两步判等 + 相等语义分层"三组规则推出，所以**答题关键是逐段归因而不是背输出：实测输出（连跑 3 次稳定）：`① a==b=true / a==c=false / a.equals(c)=true`；`② k1.equals(k2)=true / hashCode 相同=false`、`HashSet size=2 / HashMap get(k2)=null`；`③ HashSet size=1 / HashMap get(g2)=v`；`④ 改 id 后 get(原引用)=null / remove(原引用)=null / size=1`；`⑤ base.equals(sub)=true / sub.equals(base)=false`；`⑥ d1.equals(d2)=false / d1.compareTo(d2)=0 / TreeSet size=1`；`⑦ 0.0.equals(-0.0)=false / hashCode 相同=false / NaN.equals(NaN)=true`；`⑧ Objects.equals(null,null)=true / Objects.hash(1,2)=994 / 31链复算=994 / deepEquals(数组)=true / Arrays.hashCode=994`；`⑨ get(new String("k"))=null / size=1`。逐问归因：① `==` 比引用同一性，`"ab"` 字面量常量池复用、`new String` 新对象，`String.equals` 逐字符比较（第 1 题）；② `BadKey` 只重写 equals，`Object` 默认 hash 按身份，两对象落不同桶，equals 没机会被调用（第 3、7 题）；③ `GoodKey` 用 `Integer.hashCode(id)` 与 equals 同一字段，契约闭合（第 5 题）；④ `mk.id` 从 1 改到 2 后 hash 变了，查找落到别的桶，旧条目成为"取不出删不掉"的泄漏（第 8 题）；⑤ 父类 `instanceof Base` 只比 x，子类 `instanceof Sub` 还要比 y，对称性破坏（第 4、9 题）；⑥ `BigDecimal.equals` 看 scale，`TreeSet` 用 `compareTo`/`Comparator` 判重（第 10 题）；⑦ 包装类 equals/hashCode 基于 IEEE 754 位模式，NaN 被规范化（第 11 题）；⑧ `Objects.hash(Object...)` 内部就是 `Arrays.hashCode(Object[])` 的 31 链，`Arrays.hashCode(int[])` 同式，故同为 994，而 `deepEquals` 负责数组内容比较（第 5 题）；⑨ `IdentityHashMap` 用 `==` + `System.identityHashCode`，故意违约（第 12 题）。边界：② 中 `Object.hashCode` 默认实现不**保证**不同对象必不同，只是 HotSpot 下实测不同，故示例依赖的是"通常不同"而非规范保证；⑧ 的 994 是 `31*(31*1+1)+2` 的结果，不是特殊常量。反直觉点：**九段现象全部可以由"契约单向蕴含 + 容器两步判等 + 相等语义分层"三组规则推出**——能逐段归到规则而不是逐段背输出，才是 P7+ 的规范化答法；其中 ④ 和 ⑥ 最容易在面试里被误判成"容器的 bug"。
- 评分：❌ 九问答不出 3 / ⭕ 答对 4~5 问、说清契约与两步判等 6 / ✅ 九问全对 + 实测输出逐条归因 + 三组统一规则 + 994 推导与默认 hash 边界 10

**14. 线上出现"equals/hashCode 相关"的诡异问题，排查清单怎么列？【P7】**
- 高分回答：按症状归到五类根因：① **"明明相等却取不到"** → 先查是否只重写了 equals/字段集合不一致（第 3、5 题），用 `a.equals(b)` 与 `a.hashCode()==b.hashCode()` 双打印定位；② **"条目莫名多份 / get 为 null"** → 查 key 是否被改过、是否用了可变集合/数组作 key（第 8 题），MAT 看引用链时会发现是"合法持有"；③ **"插入顺序影响结果 / 偶发不一致"** → 查继承体系下的对称性、Lombok `callSuper=false`、代理类（`getClass()` 判等会不认代理，第 4、9、15 题）；④ **"换集合容器结果就变"** → 查 `TreeSet`/`TreeMap` 用 `compareTo`、`IdentityHashMap` 用 `==`、`ConcurrentHashMap` 不允许 null key（第 10、12 题、CHM 第 14 题）；⑤ **"性能莫名差"** → 查 `hashCode` 是否每次 new 数组/装箱（`Objects.hash` 在热点）、是否可人为构造大量碰撞（确定性哈希非安全，第 5、6 题）。通用手法：复现时先固定输入与插入顺序、用 `-verbose:class` 或反射确认实际运行类（代理/子类）、JMH 做基准而非掐表；修复优先"让类不可变 + equals/hashCode 同字段"而非给容器打补丁。边界：契约违约**不会**抛异常、日志里也没有报错，所以靠"看异常"排查注定无果；`hashCode` 一致性只承诺"equals 所用信息未修改"，字段被改后 hash 变化在规范上是**允许的**，问题出在把它当 key 的设计。反直觉点：**这类 bug 的共同特征是"每一步都合法、整体不对"**——容器按 hash 分桶合法、equals 按字段比较合法、key 被业务修改合法；只有回到 `Object` 契约才能串起因果，这也是它常年作为照妖镜的原因。
- 评分：❌ 只答"检查有没有重写 hashCode" 3 / ⭕ 列三四类说清复现手法 6 / ✅ 五类根因 + 修复优先级 + 契约违约无异常 + 合法性拼接边界 10

**15. 值对象、record、Lombok `@EqualsAndHashCode` 与手写实现怎么选？【P7】**
- 高分回答：按"**生成者与字段来源**"维度选：① **手写 equals/hashCode** —— 完全可控、无分配，适合字段少且需特殊语义（浮点 `Double.compare`、数组 `Arrays.equals`）的核心值对象；② **`record`（JDK 16 正式，JEP 395）** —— 编译器为**全部组件**生成 equals/hashCode/toString（JDK 16 起通过 `invokedynamic` + `ObjectMethods` 引导方法实现），语义天然"同字段同相等"，且 record 不可变，正好消除可变 key 泄漏（第 8 题）；③ **Lombok `@EqualsAndHashCode`** —— 默认用非 static 非 transient 字段、默认 **`callSuper=false`**（继承场景必须显式 `callSuper=true` 且核对父类实现），可用 `of`/`exclude` 收窄字段，还可 `doNotUseGetters`；④ **IDE 生成** —— 与手写等价，但要检查 `getClass()`/`instanceof` 选型。因为生成实现同样受 `Object` 契约约束，所以"字段集合与 equals 一致""继承不破坏对称性""不可变性"三条判据对四种方式**一视同仁**。边界：record 的组件若是可变对象（如数组/`List`），生成 equals 会用 `Objects.equals`/组件自身 equals，仍可能因组件内容变化出问题；Lombok 是编译期注解处理，不进运行时；代理框架（Hibernate/CGLIB）下 `getClass()` 判等会把代理与实体判为不等，很多生成器默认用 `instanceof` + `canEqual` 风格正是为此。反直觉点：**"用了 record 就不用管 equals 了"只对"组件全是不可变值"成立**——record 保证的是**引用不可变**（字段 final），不保证组件对象的深层状态不变；把一个 `List` 组件塞进 record 再当 HashMap key，第 8 题的泄漏会原样复现。
- 评分：❌ 只答"用 Lombok/record 就行" 3 / ⭕ 知 callSuper 与 record 生成、说清三条判据 6 / ✅ 四方式维度化 + JEP 395/invokedynamic + 代理/getClass 边界 + 深层可变陷阱 10

### 第五层：开放深潜【P7+ 区分度】

**16. 把 equals/hashCode 相关的版本演进串成一条线，标出 JEP 与关键 API。【P7】**
- 高分回答：**因为 `Object` 的契约文字从 JDK 1.0 至今基本稳定，变的一直是辅助 API 与值对象的生成方式，所以**版本线要按"辅助 API + JEP"串而不是按"契约修订"串：主线是「**契约从 JDK 1.0 起没变，变的是辅助 API 与值对象的生成方式**」：**JDK 1.0** `Object.equals`（默认 `==`）与 `Object.hashCode`、`Hashtable`/早期 `HashMap` 确立契约；**JDK 1.2** 集合框架落地，`HashMap`/`HashSet` 让契约成为日常必答题；**JDK 5（JSR-14 泛型 + 自动装箱）** 让 `Map<K,V>` 的键类型可静态约束，但**泛型擦除**也带来桥接方法与"运行时类型信息有限"（《Java 泛型》第 4、16 题）；**JDK 7** 新增 `java.util.Objects`（`equals`/`hash`/`deepEquals`/`requireNonNull`/`toString`），`Objects.hash` 提供一行式 31 链；**JDK 8** 补 `Integer.hashCode(int)` 等基本类型静态辅助、`HashMap` 树化（`TREEIFY_THRESHOLD=8`/`MIN_TREEIFY_CAPACITY=64`）缓解碰撞、`HashMap.computeIfAbsent` 等一族；**JDK 9（JEP 213 / JEP 280 等）** `String` 拼接改 `invokedynamic`、VarHandle（JEP 193）等与本契约无直接关系，**不要混进版本线**；**JDK 16（JEP 395）** `record` 转正，编译器/引导方法生成 equals/hashCode；**JDK 17（JEP 409）** `sealed` 让"可实例化子类集合"可枚举，间接缓解继承对称性；**JDK 21（JEP 440 记录模式 / JEP 441 switch 模式匹配）** 提供按结构解构的静态分派，与 equals 的"逻辑相等"是互补关系；**Valhalla（值类型/基于值的类）** 仍在研究/预览方向，**不是已发布特性**，不能写成"值类型已取代对象身份"。边界：`Object` 的契约文字从 JDK 1.0 至今基本稳定，Javadoc 的措辞细化不构成语义变更；`Objects.requireNonNullElse` 属 JDK 9 但与判等无关。反直觉点：**真正的"版本大年"是 JDK 7（Objects）与 JDK 16（record），而契约本身一次都没改过**——面试里把 VarHandle、字符串拼接、虚拟线程塞进这条版本线，与《多态》第 15 题清理掉的"夹带无关项"是同一类错误。
- 评分：❌ 只答 JDK 7 和 16 3 / ⭕ 知四五个节点说清 JEP 编号 6 / ✅ 完整版本链 + JEP 编号 + 契约未变主线 + 无关项排除 + Valhalla 状态 10

**17. 把 equals/hashCode 与 String、HashMap、泛型、多态、JMM、类加载、CAS 串成体系。【P7】**
- 高分回答：主线是「**"相等"这件事在不同层次由不同机制定义，equals 只是其中一层**」：① **《String 不可变与常量池》** —— 常量池复用让 `==` 可能"碰巧"成立（`① a==b=true`），`String.equals` 逐字符比较、`String.hashCode` 用 31 链并**因不可变敢缓存**，是该契约最标准的范例；② **《HashMap》** —— 扰动 hash + `(n-1)&hash` 落桶 + 桶内 `== || equals` 两步判等、树化阈值 8/64、可变 key 泄漏（第 7、8 题）；③ **《Java 泛型》** —— 擦除后 `Map<K,V>` 的键类型约束只在编译期，运行期仍是 `Object`；桥接方法与 `equals` 的签名关系、泛型数组的禁令都影响"什么能当 key"；④ **《多态》** —— `equals` 本身是被重写的实例方法，走 `invokevirtual` 动态绑定；`getClass()` 判等与"动态分派"形成有趣张力：分派看实际类型，而 `getClass()` 判等恰恰要求实际类型严格相同（第 4 题）；⑤ **《JMM》** —— `final` 字段的安全发布与"正确构造后可见"是 hash 缓存（String）与不可变 key 能成立的内存语义前提，构造中 this 逸出会让"看起来不可变"的对象被观察到中间态；⑥ **《类加载与双亲委派》** —— 类的身份是"加载器 + 全限定名"，所以 `getClass()` 判等在**不同加载器加载的同名字节类**之间必然不等，这是 `ClassCastException` 之外的另一层身份语义；⑦ **《CAS 与原子类》** —— `AtomicReference`/`AtomicStampedReference` 用 `==` 比对引用（`Pair` 整体 CAS），与 equals 的逻辑相等是两套判据；`LongAdder.sum()` 的弱一致又提醒"相等/精确"在并发下要分场景；⑧ **《ArrayList/LinkedList 与集合选型》** —— `List.contains`/`indexOf` 只用 equals 不用 hashCode，所以**只重写 equals 的类在 List 里"看起来没问题"**，这正是第 3 题"埋雷"的原因。统一取舍：**hash 是性能摘要、equals 是语义判据、`==` 是身份判据、`compareTo` 是顺序判据、`Class`/加载器是类型身份判据**；容器选哪一种，决定了"相等"到底意味着什么。反直觉点：**同一个类在 `List` 里正常、在 `HashSet` 里出错、在 `TreeSet` 里又变一种行为**——不是实现不一致，而是八份指南各自优化不同判据；能画出这张"相等语义分层图"，比背多少个 `Objects` 方法都更能判 P7+。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串三四条、说清判据分层 6 / ✅ 八点联动 + 统一分层 + List 只看 equals 的雷 + 加载器身份边界 10

**18. 从架构角度，怎么设计"相等"的语义？有哪些必须在编码前定的口径？【P7】**
- 高分回答：因为"相等"没有唯一正确答案，设计期要先钉死五条口径：① **判据类型** —— 身份相等（`==`/`IdentityHashMap`）、逻辑相等（equals）、顺序相等（compareTo/Comparator）、数值相等（IEEE 754 / BigDecimal 标度策略）选哪个，并在类 Javadoc 写清；② **字段集合** —— equals 与 hashCode **必须同一组字段**，且排除派生/transient/可变时间；不可变优先，可变字段禁止进 key；③ **继承与代理策略** —— `final`/组合、`getClass()` 或 `instanceof` + canEqual、Lombok `callSuper`、Hibernate 代理下是否接受跨类相等（第 4、9、15 题）；④ **容器契约** —— 这个类会进 `HashMap`/`HashSet`/`TreeMap`/`IdentityHashMap`/并发容器吗？不同容器判重口径不同，要一并确认（第 10、12、17 题）；⑤ **稳定性与序列化** —— hash 不持久化、不跨 JVM 假设一致、不用于安全/分布式一致性；`record`/值对象要核对深层组件可变性。因为契约违约**不报错、只在特定容器与特定顺序下显形**，所以这五条口径属于"编码前规约 + CR 静态检查"而非运行时防御。边界：`Comparable` 与 equals 一致性是**强烈推荐**而非强制（第 10 题），`IdentityHashMap` 的违约是**声明在 Javadoc 里**的合法设计（第 12 题）——架构规约要允许这些"有意例外"并写明理由，而不是一刀切"所有类必须一致"。反直觉点：**"相等"是调用方与容器之间的协议，不是对象自带的属性**——同一个 `BigDecimal("1.0")` 在 `HashSet` 与 `TreeSet` 里的伙伴不同，说明判据由使用场景选定；把这层协议在设计期写清楚，能消灭一整类"每一步都合法、整体不对"的线上问题（第 14 题）。
- 评分：❌ 只答"equals 和 hashCode 要一起重写" 3 / ⭕ 列三四条口径、说清容器差异 6 / ✅ 五条口径 + 推荐非强制/有意例外边界 + 静态检查定位 + 协议视角 10

## 三、面试打分记录表（满分 180）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | `==` 与 equals 区别 | P5 |  |  |
| 概念 | 2 | equals/hashCode 契约 | P5 |  |  |
| 机制 | 3 | 必须一起重写 | P6 |  |  |
| 机制 | 4 | 正确实现 equals | P6 |  |  |
| 机制 | 5 | 正确实现 hashCode / 31 | P6 |  |  |
| 机制 | 6 | 碰撞与单向蕴含 | P6 |  |  |
| 底层 | 7 | 容器两步判等 | P6 |  |  |
| 底层 | 8 | 可变 key 泄漏 | P6 |  |  |
| 底层 | 9 | 继承对称性 / canEqual | P7 |  |  |
| 底层 | 10 | BigDecimal 与有序集合 | P7 |  |  |
| 底层 | 11 | Double 位级语义 | P7 |  |  |
| 底层 | 12 | IdentityHashMap | P6 |  |  |
| 实战 | 13 | 综合代码九问 | P7 |  |  |
| 实战 | 14 | 线上排查清单 | P7 |  |  |
| 实战 | 15 | 值对象/record/Lombok | P7 |  |  |
| 开放 | 16 | 版本演进与 JEP | P7 |  |  |
| 开放 | 17 | 体系联动与判据分层 | P7 |  |  |
| 开放 | 18 | 相等语义的架构设计 | P7 |  |  |
| **合计** |  |  |  | **/180** |  |

**关键拉分项**：第 3、8、9、13、17 题——最能区分"会写模板"和"懂契约、容器与相等语义分层"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| == 比地址、equals 比内容（就这一句） | ❌ == 对基本类型比数值（有提升/NaN 特例）、对引用比同一性；Object.equals 默认实现就是 == |
| equals 相等 hashCode 可以不相等 | ❌ 契约第②条要求相等⇒哈希相等；反之 hash 相等不要求 equals 相等 |
| hash 相等即对象相等 | ❌ 单向蕴含 + 鸽巢原理，int 只有 2³² 个；但 hash 不等⇒equals 不等（逆否命题）成立 |
| 重写 equals 不重写 hashCode 也能用集合 | ❌ HashMap/HashSet 按 hash 先分桶，equals 没机会被调用；实测 HashSet size=2、get=null |
| equals 相等却 get 不到是 HashMap 的 bug | ❌ 是契约违约后容器的合法行为；先查 hashCode 与字段集合 |
| List 正常就说明 equals/hashCode 没问题 | ❌ List.contains/indexOf 只用 equals；只有哈希容器才暴露契约违约 |
| 31 是数学证明的最优素数 | ❌ 奇素数 + (i<<5)-i 移位优化 + 历史沿革；正确性取决于与 equals 同字段 |
| Objects.hash 没有额外开销 | ❌ varargs 隐式 new Object[] + 基本类型装箱，热点循环有分配与 GC 压力 |
| hashCode 可以持久化/用于分布式一致性 | ❌ 契约只承诺"equals 所用信息未修改"期间稳定，不承诺跨进程/跨 JVM |
| HashMap 会全局扫一遍找相等 key | ❌ 扰动 hash 落桶后只在同桶内比 `== || equals`；跨桶违约 key 被当成两个键 |
| key 改了 HashMap 会自动 rehash | ❌ 容器完全不知道字段被改；旧条目取不出也删不掉，成逻辑泄漏（实测 size=1） |
| instanceof 式父类 equals 与子类天然兼容 | ❌ base.equals(sub)=true 但 sub.equals(base)=false，破坏对称性；用 getClass/canEqual/final/组合 |
| HashSet 与 TreeSet 判重方式一样 | ❌ TreeSet/TreeMap 用 compareTo/Comparator 返回 0 判重；BigDecimal("1.0") vs ("1.00") 在 TreeSet 只留一个 |
| BigDecimal.equals 只看数值 | ❌ 同时看数值与 scale；compareTo 忽略 scale，二者不一致是设计差异非 bug |
| NaN.equals(NaN) 为 false | ❌ Double.equals 基于 doubleToLongBits，NaN 被规范化为同一位模式，equals 为 true |
| 0.0 和 -0.0 的 hashCode 相同 | ❌ 符号位不同，equals 为 false、hashCode 也不同；浮点字段用 Double.compare 而非 == |
| IdentityHashMap 是更严格的 HashMap | ❌ Javadoc 明确"故意违反"通用契约：== + System.identityHashCode，开放寻址、不保证迭代顺序 |
| record 就不用管 equals 了 | ❌ 只保证组件引用不可变；组件是可变 List/数组时，第 8 题的泄漏原样复现 |
| Lombok 默认会带上父类字段 | ❌ 默认 callSuper=false，继承场景要显式 true 并核对父类实现 |
| 契约违约会抛异常 | ❌ 不报错、只在特定容器与插入顺序下显形，排查要从契约而非异常入手 |
| VarHandle/虚拟线程/字符串拼接属于这条版本线 | ❌ 契约从 JDK 1.0 未变；大年是 JDK 7 Objects 与 JDK 16 record（JEP 395），无关项不纳入 |
| Valhalla 值类型已取代对象身份 | ❌ 仍处研究/预览方向，不是已发布特性 |

---

> 考察逻辑：这是"人人会写、追问见底"的契约题，**第一原理**是「equals 定义逻辑相等，hashCode 是它的必要不充分摘要」——契约只规定"相等 ⇒ 哈希相等"，于是哈希容器先用 hash 缩到桶、再用 equals 定音，这个不对称是所有坑的源头；而 `==`（身份）、`compareTo`（顺序）、`Class`/加载器（类型身份）又是与之并列的几层"相等语义"。
> == 与默认实现 → 五条/三条契约 → 必须一起重写 → equals 模板与 getClass/instanceof → hashCode 31 链与 Objects.hash → 碰撞与逆否命题 → 容器两步判等 → 可变 key 泄漏 → 继承对称性与 canEqual → BigDecimal/TreeSet → Double 位级语义 → IdentityHashMap → 综合代码九问 → 线上排查 → 值对象/record/Lombok → 版本演进 → 体系联动 → 相等语义的架构规约。
> 最能照妖的是契约单向蕴含、"equals 相等却 get 不到"的归因、可变 key 的合法引用链、对称性不可能三角、HashSet 与 TreeSet 的行为差异，以及九段输出能否归到"契约 + 两步判等 + 判据分层"三组规则——讲通就是 P6+；再能讲清 BigDecimal 标度与 Comparable 推荐非强制、NaN 位模式规范化、IdentityHashMap 的声明式违约、record 深层可变陷阱、八份指南的相等语义分层图，就是 P7+ 规范与架构视角。