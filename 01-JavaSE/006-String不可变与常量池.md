# String 不可变与常量池 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（以语义、规则、机制、用法、版本演进与权衡为主；不涉及 JDK 源码逐行流程，不考字段名/方法实现行号）
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 String 不可变、能说 `==` 与 `equals` 区别、知道字符串常量池、`new String("a")` 的经典答案、会用 StringBuilder |
| **P6（中级）** | 讲清不可变的实现手段与收益、常量池位置演进（PermGen→堆）、`intern()` 在 JDK 6/7 差异、编译期常量折叠与 JDK 9 invokedynamic 拼接、hashCode 公式与缓存、UTF-16 长度与码点 |
| **P7+（高级/架构）** | 打通 JEP 254 Compact Strings、`StringTableSize` 与 G1 字符串去重、`substring` 历史泄漏、class 文件 65535 字节上限、文本块/字符串模板流转、与 JMM final 语义及 HashMap key 的体系联动，能给出生产级字符串治理判断 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**
- 第二层 4 题平均 < 7 分 → 仅停在会用、不懂机制
- 第三层 4 题偏低 → 版本与底层认知不足，上限 P6
- 第四层实战题（尤其第 13 题综合代码）→ 有无真实排查经验的分水岭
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

**1. String 为什么设计成不可变？不可变靠哪几层手段保证？【P5】**
- 高分回答：String 的**值一旦创建就不能被修改**，`substring`/`concat`/`replace`/`trim` 等看似"改"的方法通常返回**新对象**（没有发生变化时可能返回 this：JDK 8 的 `substring(0, len)`、`trim()` 无空白、`replace` 无匹配）。保证手段是层层递进的：①类被 `final` 修饰，**不能被继承**，杜绝子类覆写方法改变行为；②承载字符的数组被 `private final` 修饰且**不对外暴露任何修改入口**，外部拿不到引用；③构造时对传入数组做**防御性拷贝**，避免外部持有原数组后改动内部状态；④`hashCode` 只做懒计算并缓存，不改动字符内容。因为不可变，所以能安全地被多线程共享、无需同步，能作为 `HashMap` 的 key（hash 恒定，见第 7、18 题），也让字符串常量池的复用成为可能（第 2 题）。边界：**"不可变"不等于"引用不可变"**——`String s = "a"; s = "b";` 改的是引用指向，不是对象内容；而数组字段的 `final` 只固定引用，理论上反射仍可强行改写内部数组，但那属于破坏语言契约的 hack，不算常规语义。反直觉点：**`final` 类不是为了性能，而是为了"语义不可破坏"**——只要允许继承，子类就能覆写 `length()`/`charAt()` 让一个"看起来是 String"的对象行为漂移，常量池缓存、hash 缓存、安全校验全都会失效；这和 JMM 指南里 `final` 字段的可见性语义是两条不同的 `final` 用法（见第 18 题）。
- 评分：❌ 只答"String 是 final 的" 3 / ⭕ 知不可变说不清四层手段 6 / ✅ 四层手段 + 三类收益 + 引用/对象边界 + final 类动机 10

**2. 字符串常量池是什么？它在 JDK 各版本位于哪里？【P5】**
- 高分回答：常量池是 JVM 为**字符串字面量**维护的一张全局去重表（HotSpot 里是 `StringTable`，本质是哈希表），目的是让 `"abc"` 这类相同字面量在内存中只有一份，从而省内存并让 `==` 比较字面量有意义。**位置演进**：**JDK 6 及以前在永久代（PermGen）**，容量受 `-XX:MaxPermSize` 限制且几乎不参与 GC，大量 `intern()` 极易 OOM；**JDK 7 把字符串常量池移到堆**，同时 `intern()` 行为改变（第 6 题）；**JDK 8 移除永久代、改元空间（Metaspace，使用本地内存）**，但字符串常量池**仍在堆里**，只有类的元数据进了元空间。因此"JDK 8 常量池在元空间"是常见错误答案。`StringTable` 桶数由 `-XX:StringTableSize` 控制（JDK 6 及 7u40 之前默认 1009，JDK 7u40 起 60013，JDK 11 起 65536；实测 JDK 8=60013、JDK 11/17/21=65536），桶数固定、不会自动扩容，字面量极多时哈希冲突拉长查找链，可用 `-XX:+PrintStringTableStatistics` 观察。边界：常量池存的是**字面量对象/引用**，运行期 `new String()` 出来的对象默认不进池，除非显式 `intern()`。反直觉点：**常量池是"堆里的一张表"，不是"一块特殊的只读内存"**——JDK 7 之后池中的 String 对象同样受 GC 管理，长时间不用且无强引用时可以被回收，这直接改变了"intern 会不会内存泄漏"的答案。
- 评分：❌ 答"在方法区/元空间"不知演进 3 / ⭕ 知在堆但说不清 JDK6/7/8 差异 6 / ✅ 三代位置 + StringTableSize + GC 语义 + 边界 10

**3. `==` 与 `equals()` 在 String 上差在哪？为什么面试总爱问？【P5】**
- 高分回答：`==` 比的是**引用是否指向同一对象**（栈上地址），`equals()` 被 String 覆写为**逐字符内容比较**（先判断引用相同直接返回 true，再 `instanceof String`，再按编码与长度逐位比）。所以两个独立 `new String("ab")` 用 `==` 为 false、`equals` 为 true；两个字面量 `"ab"` 因常量池复用 `==` 为 true。这道题的照妖价值在于它**逼候选人把"对象身份"和"值相等"分开**，并顺势引出常量池（第 2 题）、编译期折叠（第 5 题）、`intern()`（第 6 题）、hashCode 契约（第 7 题）四条线。实测（JDK 11，`StringComprehensiveDemo`）：`① 折叠 == true equals=true`、`② new == 字面量 false equals=true`。边界：`equals` 要求 `hashCode` 一致（Object 契约），String 恰好满足；**不要用 `==` 判业务字符串相等**，这是线上最经典的偶发 bug（值从 JSON/DB/拼接进来就不是池中的那个对象）。反直觉点：**`==` 在 String 上"有时能用"恰恰是最危险的地方**——本地写 `"ab" == "ab"` 永远 true，会让人误以为规则成立，一旦值来自运行期拼接或反序列化就随机失效，测试环境往往还复现不出来。
- 评分：❌ 只答"== 比地址 equals 比内容" 3 / ⭕ 知区别说不清与池/折叠的关联 6 / ✅ 两者语义 + 实测 + 四条引出线 + 业务禁用 == 10

### 第二层：核心机制【区分中级水平】

**4. `new String("abc")` 到底创建了几个对象？【P6】**
- 高分回答：答案是 **1 个或 2 个**，取决于执行到这一行时常量池里是否已有 `"abc"`。因为字面量 `"abc"` 会在类**加载/首次使用**时进入常量池，所以：若此前已有 `"abc"`（比如同一类里别处写过、或前一行刚 `String s = "abc";`），常量池对象已存在，这一行**只 new 出 1 个堆 String**；若此前没有，则先在池中创建 `"abc"` 字面量对象，再 `new` 一个堆 String，**共 2 个**。堆对象与池对象是两份独立内容，`new String("abc") == "abc"` 为 false，但 `new String("abc").intern() == "abc"` 为 true。实测（JDK 11）：`② new == 字面量 false equals=true intern == 字面量 true`。边界：JDK 9+ Compact Strings 下对象内部是 `byte[]` 而非 `char[]`，但"池对象 + 堆对象"的计数逻辑不变；`new String("a") + new String("b")` 是运行期拼接，不产生 `"ab"` 字面量（第 6 题）。反直觉点：**问的是"执行到这一行时"而不是"整个程序跑完"**——同一个表达式放在不同上下文里答案不同，只背"两个"或"一个"都会在追问下露馅；这也是它常年出现在面试里的原因。
- 评分：❌ 背死"2 个"或"1 个" 3 / ⭕ 知分情况说不清字面量何时入池 6 / ✅ 1 或 2 + 字面量时机 + 引用对比 + 实测 + 版本边界 10

**5. 字符串 `+` 拼接在编译期和运行期分别怎么工作？JDK 9 改了什么？【P6】**
- 高分回答：因为"拼接发生在编译期还是运行期"决定了有没有中间对象、以及结果是否进常量池，所以必须分三种情形讨论，不能笼统说"编译成 StringBuilder"：分三种情形。①**编译期常量折叠**：两个字面量或 `final` 常量拼接（`"a" + "b"`、`final String x = "a"; x + "b"`），编译器直接算成 `"ab"` 写进常量池，字节码只有一条 `ldc`，运行期零拼接开销，结果与字面量 `==` 为 true。②**运行期拼接（JDK 8 及以前）**：含非 final 变量时编译成 `new StringBuilder().append(...).toString()`，每次拼接产生新对象；循环里写 `s += x` 会**每轮新建 StringBuilder**，是经典性能坑。③**JDK 9（JEP 280 Indify String Concatenation）**：运行期拼接改为 **`invokedynamic` + `StringConcatFactory.makeConcatWithConstants`**，由 JVM 在首次调用时生成最优策略（可预分配精确长度的数组、避免中间对象、后续可替换实现而不改字节码），显式 `StringBuilder` 仍可用。实测（JDK 11）：`"a"+"b"` 字节码为 `ldc #2 // String ab`，`x + "b"` 为 `invokedynamic #12, 0 // InvokeDynamic #2:makeConcatWithConstants`，输出 `① 折叠 == true`、`③ 拼接 == 字面量 false`。边界：编译期折叠要求编译期可确定（`final` + 字面量初始化）；JDK 9 的改动**不改变语义只换实现**，`==` 判断规则照旧。反直觉点：**"JDK 9 起 `+` 不再用 StringBuilder"这句话只对"编译器生成的隐式拼接"成立**——显式 `new StringBuilder()` 当然还在，而且循环拼接仍应显式复用一个 StringBuilder；把 JEP 280 理解成"随便 `+` 都高性能"会写出依旧低效的代码。
- 评分：❌ 只答"编译成 StringBuilder" 3 / ⭕ 知折叠说不清 JDK 9 改动 6 / ✅ 三情形 + JEP 280 + 字节码实测 + 循环陷阱 + 边界 10

**6. `intern()` 做了什么？JDK 6 与 JDK 7+ 的行为差异为什么是经典题？【P6】**
- 高分回答：`intern()` 是**把运行期字符串纳入常量池**的显式入口：池里已有等值字符串则返回池中引用；没有则把自己"放进池"并返回。**JDK 6 及以前**：常量池在永久代，`intern()` 会把**字符串内容复制一份**到永久代，返回的是永久代那份的引用，因此**对 `new` / 运行期拼接产生的 s**，`s.intern() == s` 恒为 false；若 s 本身就是字面量（已在池中），`intern()` 返回自身、`==` 为 true。**JDK 7 起**：常量池移到堆，无需复制，`intern()` 只在 `StringTable` 里**记录当前堆对象的引用**并返回自身，于是池中原无该串时 `s.intern() == s` 为 true。这道经典题由此而来：`String e = new String("c") + new String("d");` 运行时拼接出 `"cd"` 是新堆对象且**池中没有 "cd" 字面量**，接着 `e.intern()` 在 JDK 7+ 把 `e` 的引用登记进池，故 `e.intern() == "cd"` 与 `e == e.intern()` 都为 true；若把 `e.intern()` 换成先写 `String cd = "cd";`（字面量先入池），则 `e.intern()` 返回的是 `cd` 而非 `e`，`e == e.intern()` 变 false。实测（JDK 11）：`③b 池中原无 cd: e == e.intern() true e.intern() == "cd" true`。边界：`intern()` 是 native 方法且有哈希表查找与可能的锁开销；JDK 6 永久代不回收、JDK 7+ 池中对象受 GC 管理，所以"大量 intern 必然泄漏"已不成立，但**池桶数固定**仍是瓶颈（第 9 题）。反直觉点：**差异的根因不是 intern 的算法变了，而是"池在哪"变了**——池挪进堆后，复制变得多余，一次"记引用"就够了；顺着这条线能解释 PermGen OOM、Metaspace、GC 可达性一整串问题。
- 评分：❌ 只答"放进常量池" 3 / ⭕ 知有差异说不清复制 vs 记引用 6 / ✅ 两代行为 + 经典题推演 + 实测 + 开销/GC 边界 10

**7. String 的 `hashCode()` 怎么算？为什么它适合做 HashMap 的 key？【P6】**
- 高分回答：公式为 `h = 31 * h + s[i]`（空串为 0），**31 是奇素数**：选奇数避免乘法溢出时低位信息丢失，选素数让分布更散；且 `31 * i == (i << 5) - i`，JVM 可优化成移位减法。因为 String 不可变，hash 只与内容有关且永远不变，所以 String 把结果**懒计算并缓存在实例字段里**（默认 0，注意 `"".hashCode()` 也是 0，故严格说需一次计算标记，实际实现以 hash 值是否为 0 作近似判据，重复计算只影响性能不影响正确性）。这带来两个收益：作为 `HashMap` key 时**hash 恒定**，不会像可变 key 那样"改了参与 hash 的字段就再也 get 不到"（见 #15 HashMap 第 14 题）；重复调用 `hashCode()` 近乎零成本，命中率高的缓存/查表场景很划算。实测（JDK 11）：`"ab".hashCode() = 31 * 'a' + 'b' = 3105`，输出 `⑥ "ab".hashCode()=3105 手算=3105`；`⑦ 等值 key 命中=1`（`new String("key")` 存入、另一个等值对象取出）。边界：31 的分布并不理想，**碰撞可人为构造**（"Aa" 与 "BB" 的 hashCode 相同），HashMap 的树化阈值正是为此兜底；hash 缓存字段本身不是 final，靠不可变性保证线程安全（与第 1、18 题联动）。反直觉点：**String 的 hash 缓存字段是"非 final 的可变状态"，却依然线程安全**——因为它的写入是幂等的（算多少次结果都一样），没有 intermediate 可见状态；这是"不可变对象内部允许良性可变缓存"的经典例子（类似 `BigInteger` 的缓存字段）。
- 评分：❌ 只答"按字符算 hash" 3 / ⭕ 知 31 说不清缓存与 key 适配 6 / ✅ 公式 + 31 理由 + 缓存 + HashMap key 联动 + 实测 + 碰撞边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. JDK 9 的 Compact Strings 改了什么？为什么这算一次重要的版本演进？【P7】**
- 高分回答：**JEP 254（JDK 9）** 把 String 内部的 `char[]`（每字符固定 2 字节 UTF-16）改成 **`byte[]` + 一个编码标识**：内容全是 Latin-1（ISO-8859-1，单字节可表示）时每字符 1 字节，含其他字符时按 UTF-16 每字符 2 字节。因为现实应用里绝大多数字符串是 ASCII/Latin-1 的标识符、URL、日志、JSON 键，这一改动**直接把 String 的堆占用砍掉约一半**，并降低 GC 压力与缓存行浪费，且对上层 API 完全透明（`length()`、`charAt()` 仍按 UTF-16 code unit 语义）。可用 `-XX:-CompactStrings` 关闭（默认开启）。配套改动：`StringBuilder`/`StringBuffer` 同步改造，比较/拼接走按编码分派的路径。边界：**它不是"压缩算法"**，没有压缩/解压过程，只是按内容选一种更紧的定长编码；含中文/emoji 的串仍走 2 字节路径，收益为零；而且 `String` 仍不可变，编码标识在构造时确定后不再变。反直觉点：**`length()` 的返回值与"占多少字节"彻底脱钩了**——JDK 9 之后同一个 `"abc"` 只占 3 字节但 `length()` 仍是 3，`"中"` 占 2 字节 `length()` 是 1；做内存估算、序列化长度、网络缓冲时若还按 `length()*2` 算就会错，正确姿势是看实际编码/字节数（第 10 题）。
- 评分：❌ 不知 JEP 254 3 / ⭕ 知 byte[] 说不清编码分派与收益 6 / ✅ JEP 编号 + Latin-1/UTF-16 + 透明性 + -XX 开关 + length 与字节数脱钩 10

**9. 常量池的桶数、字符串去重与 GC 之间是什么关系？【P7】**
- 高分回答：因为常量池查找、GC 期去重、对象回收分别作用在"哈希表结构 / 底层数组 / 可达性"三个不同层次，所以这三条机制常被混为一谈却互不替代：三条独立但常被混为一谈的机制。① **`StringTable` 桶数**：`-XX:StringTableSize` 固定桶数（JDK 6 及 7u40 之前 1009，JDK 7u40 起 60013，JDK 11 起 65536；实测 JDK 8=60013、JDK 11/17/21=65536），不会自动扩容；字面量/intern 数量远超桶数时哈希链变长，`intern()` 与类加载时的字面量解析都会变慢，可用 `-XX:+PrintStringTableStatistics` 看桶使用与冲突。② **G1 字符串去重**：`-XX:+UseStringDeduplication`（JDK 8u20+，JDK 8 时为 G1 专属；JDK 21 下配 `-XX:+UseZGC` 也能正常启动、不被拒绝）在 GC 时找出内容相同、**存活超过一定年龄**的 String，让它们共享同一个底层数组；去重的**是 value 数组不是 String 对象本身**，且是后台并发、有年龄门槛与开销，不是"所有相同字符串立刻合并"。③ **GC 可达性**：JDK 7 起池中 String 在堆里，无强引用即可被回收；JDK 6 永久代几乎不回收，那才是"intern 撑爆 PermGen"的年代。边界：常量池去重靠**字面量/intern**，G1 去重靠**内容比对**，两者互不替代；`intern()` 有哈希表操作成本，用 G1 去重替代滥用 intern 是常见生产优化。反直觉点：**"内容相同的两个 String 一定是同一对象"是错的**——运行期拼接、反序列化、`new String()` 都会造出内容相同但对象不同的实例，常量池与 G1 去重只是两条可选的收敛路径，都不能作为 `==` 的依据（第 3 题）。
- 评分：❌ 把三者混成"常量池去重" 3 / ⭕ 知 StringTableSize 说不清 G1 去重 6 / ✅ 三机制分列 + 默认桶数 + 年龄门槛 + GC 语义 + 边界 10

**10. `length()`、`codePointCount()`、编码与 65535 限制分别在说什么？【P7】**
- 高分回答：四个层次。**① `length()` 数的是 UTF-16 code unit（char）**，不是"字符个数"也不是字节数：ASCII 字符 1，BMP 汉字 1，补充平面字符（emoji、部分古汉字）占 **2 个 char（代理对）**，故 `"A😀".length()` 是 3、`codePointCount(0, len)` 是 2（实测 JDK 11：`⑤ length=3 codePointCount=2`）；要按 Unicode 码点遍历应用 `codePoints()` / `codePointAt()`，用 `charAt()` 截断可能把代理对劈开产生乱码。**② 编码**：`getBytes()` / `new String(byte[])` 不指定字符集时用平台默认字符集，**JDK 18（JEP 400）把默认字符集统一为 UTF-8**，此前依赖 `file.encoding` 与地区，是乱码的经典根因；务必显式传 `StandardCharsets.UTF_8`。**③ class 文件常量池上限**：`CONSTANT_Utf8` 的长度字段是 2 字节无符号，所以**源码里的字符串字面量（编译后进常量池）上限是 65535 字节**（按 MUTF-8 编码计，中文通常 3 字节/字），超了编译报错；编译期常量折叠出的长串同样受限。**④ 运行期 String 长度**上限是 `int` 最大值（约 21 亿），与 65535 无关。边界：`String` 内部 Latin-1/UTF-16 与 MUTF-8 是三套不同编码概念，别互相套用；`StringBuilder` 无 65535 限制，所以超长字面量常用拼接或资源文件规避。反直觉点：**"一个 emoji 占 2 个 length"和"字面量最多 65535 个字符"都是错的**——前者要看码点，后者单位是**字节**且只管编译期字面量，中文字符串可能两万多字就到顶；这两个数字常被写进错误的技术博客并一路传到面试答案里。
- 评分：❌ 把 length 当字符数/字节数 3 / ⭕ 知代理对说不清 65535 与编码 6 / ✅ 四层 + 实测 + JEP 400 + 常量池字节上限 + 三套编码区分 10

**11. `substring()` 在 JDK 6 为什么会内存泄漏？JDK 7 怎么修的？【P7】**
- 高分回答：**JDK 6 及以前** String 用 `char[] value` + `offset` + `count` 表示，`substring()` 为了 O(1) **复用原数组**，只改 offset/count 并返回新 String 对象。于是从一个很大的字符串里截取几个字符，那个新对象仍**强引用着整个大数组**：只要小串活着，原大串的全部字符就无法回收，长生命周期的小串（缓存、常量、日志上下文）会造成"逻辑内存泄漏"；常见规避写法是 `new String(s.substring(...))` 强制拷贝。**JDK 7 起** `substring` 改为**复制出新的字符数组**，不再共享，泄漏根因消除，代价是 `substring` 从 O(1) 变成 O(n)。JDK 9 Compact Strings 后同理复制 `byte[]` 切片。边界：`StringBuilder.substring`、`CharSequence` 视图、`String` 的 `split`/`replace` 等各有自己的复制策略，不能一概而论；"泄漏"在这里是**对象仍可达但业务上永远用不到**，与 #34 垃圾判定/引用类型里"不可达 ≠ 泄漏"的判据互补（可达性分析不会回收它，因为确实可达）。反直觉点：**修复方式是"让一个 O(1) 操作变慢"**——JDK 用一次数组拷贝换掉了整类隐蔽泄漏，是典型的"用可预测的性能换可预测的内存"；如果面试者只记"JDK 7 改了 substring"却说不出共享数组这条链，就还没真正理解收益权衡。
- 评分：❌ 只答"JDK 7 改成复制" 3 / ⭕ 知共享数组说不清泄漏链 6 / ✅ offset/count 结构 + 强引用链 + 规避写法 + O(1)→O(n) 权衡 + 可达性判据 10

### 第四层：实战应用【照妖镜区】

**12. StringBuilder / StringBuffer / `+` 怎么选？为什么循环里不能写 `s += x`？【P6】**
- 高分回答：按维度选——**线程安全**：`StringBuffer`（JDK 1.0）方法带 `synchronized`，`StringBuilder`（JDK 5 引入）不加锁，**单线程/局部默认用 StringBuilder**；`StringBuffer` 如今基本只剩遗留兼容价值。**使用场景**：**循环或多次拼接**必须显式复用一个 `StringBuilder` 并预估容量（`new StringBuilder(expectedSize)` 避免内部数组反复扩容拷贝），因为 `s += x` 在循环里 JDK 8 之前每轮新建 StringBuilder、JDK 9 之后每次 invokedynamic 拼接同样产生新结果对象（第 5 题）；**单次少量拼接**直接 `+` 可读性更好，JIT/JEP 280 已足够快；**编译期常量**用 `+` 会被折叠，零成本。**String.join / Collectors.joining / StringJoiner**（JDK 8）适合带分隔符的集合拼接，比手写循环更不易错。边界：StringBuilder **不是线程安全的**，多线程共享同一个实例需要外部同步或改用每线程独立实例；`StringBuffer` 的"线程安全"也只是单次方法调用级，`append` 序列整体仍需外部同步。反直觉点：**JDK 9 换了拼接实现，并没有让"循环里 `+=`"变便宜**——invokedynamic 优化的是单次拼接的策略与中间对象，改变不了"每轮都生成一个新的完整字符串"这个 O(n²) 的本质；这一条能把"听说过 JEP 280"和"真懂它解决什么"分开。
- 评分：❌ 只答"StringBuffer 安全、StringBuilder 快" 3 / ⭕ 知循环坑说不清 O(n²) 与版本 6 / ✅ 三维度 + 预分配 + JDK 8/9 对比 + join 工具 + 线程安全边界 10

**13.【综合代码题】读下面实测通过的代码，回答四问。【P7】**

> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；可重复运行，输出稳定）

```java
import java.util.HashMap;
import java.util.Map;

/** String 机制演示：编译期常量折叠、字面量与 new String、intern、== vs equals、
 *  UTF-16 length 与码点、hashCode 公式与缓存、String 作为 HashMap key。
 *  可重复运行，输出稳定。 */
public class StringComprehensiveDemo {

    public static void main(String[] args) {
        // ① 编译期常量折叠："a"+"b" 在编译期就是 "ab"，与字面量同引用
        String a = "a" + "b";
        String b = "ab";
        System.out.println("① 折叠 == " + (a == b) + " equals=" + a.equals(b));

        // ② new String("ab")：字面量已在常量池，只新建 1 个堆对象
        String c = new String("ab");
        System.out.println("② new == 字面量 " + (c == b) + " equals=" + c.equals(b)
                + " intern == 字面量 " + (c.intern() == b));

        // ③ 运行期拼接产生新对象；intern 后与池中引用一致
        String x = "a";
        String d = x + "b";               // 运行期拼接，非编译期常量
        System.out.println("③ 拼接 == 字面量 " + (d == b) + " intern == 字面量 " + (d.intern() == b));

        // ③b JDK 7+ 行为：池中原无 "cd" 时，intern 记录当前对象引用而不再复制
        String e = new String("c") + new String("d");
        String eIntern = e.intern();
        System.out.println("③b 池中原无 cd: e == e.intern() " + (e == eIntern)
                + " e.intern() == \"cd\" " + (eIntern == "cd"));

        // ④ StringBuilder 显式拼接
        String f = new StringBuilder("a").append("b").toString();
        System.out.println("④ StringBuilder == 字面量 " + (f == b) + " equals=" + f.equals(b));

        // ⑤ length() 是 UTF-16 code unit 数，emoji 占 2 个 char、1 个码点
        String emoji = "A😀";
        System.out.println("⑤ length=" + emoji.length()
                + " codePointCount=" + emoji.codePointCount(0, emoji.length()));

        // ⑥ hashCode 公式 h = 31*h + c，且被 String 缓存
        System.out.println("⑥ \"ab\".hashCode()=" + "ab".hashCode()
                + " 手算=" + (31 * 'a' + 'b'));

        // ⑦ 不可变 ⇒ hash 稳定，适合做 HashMap key
        Map<String, Integer> m = new HashMap<>();
        m.put(new String("key"), 1);
        System.out.println("⑦ 等值 key 命中=" + m.get(new String("key")));
    }
}
```

  四问：① 折叠段为何 `==` 为 true 而 ② 段 `new` 出来的是 false？③b 段为什么 `e == e.intern()` 为 true、换成 JDK 6 会怎样？⑤ 段 `length=3` 但 `codePointCount=2` 说明什么？⑦ 段用两个不同的 `new String("key")` 存/取为什么还能命中？
- 高分回答：实测输出（连跑 3 次稳定）：`① 折叠 == true equals=true`、`② new == 字面量 false equals=true intern == 字面量 true`、`③ 拼接 == 字面量 false intern == 字面量 true`、`③b 池中原无 cd: e == e.intern() true e.intern() == "cd" true`、`④ StringBuilder == 字面量 false equals=true`、`⑤ length=3 codePointCount=2`、`⑥ "ab".hashCode()=3105 手算=3105`、`⑦ 等值 key 命中=1`。① `"a"+"b"` 是编译期常量，直接折叠成 `"ab"` 写进常量池，字节码是 `ldc #2 // String ab`，`a` 与 `b` 都指向池中同一对象；② `new String("ab")` 无条件在堆上新建一个独立 String（池里已有 `"ab"`，所以本行只新建 1 个），引用必然不同，但内容相同故 `equals` 为 true、`intern()` 返回池中引用故 `intern == b` 为 true。③b `new String("c") + new String("d")` 是运行期拼接（JDK 11 字节码为 `invokedynamic ... makeConcatWithConstants`，实测可核），生成的新堆串 `"cd"` **不是字面量、池中原无此串**；JDK 7+ 的 `intern()` 只把 `e` 的引用登记进堆中的 `StringTable` 并返回自身，故 `e == e.intern()` 且之后 `"cd"` 字面量解析到的正是同一引用。**换成 JDK 6**（e 是运行期拼接产生的新堆串，符合复制路径）：池在永久代，`intern()` 会复制一份内容到 PermGen 并返回那份引用，`e == e.intern()` 变 **false**（且 `"cd"` 指向永久代副本）。⑤ 说明 `length()` 数的是 **UTF-16 code unit**：emoji 😀 属补充平面，用 2 个 char 的代理对表示、却是 1 个 Unicode 码点；按 `charAt` 截断会劈开代理对，需 `codePoints()` / `codePointCount()`。⑦ `HashMap` 定位靠 `hash(key)` 与 `equals`，String 不可变 ⇒ hash 恒定、公式 `31*h+c` 只依赖内容（`"ab"` 为 3105），`equals` 逐字符比对；两个独立对象内容相同即命中，且 hash 被缓存，重复查表极快（与 #15 HashMap 第 3、14 题联动）。反直觉点：**这段代码里几乎每个 `==` 的结果都由"这个值是怎么来的"决定，而不是由"值是什么"决定**——字面量、折叠、new、运行期拼接、intern 五条路径给出五种身份，业务代码却只能看见值；这正是禁止用 `==` 比较字符串的工程依据。
- 评分：❌ 四问看不出 3 / ⭕ 答出 2~3 问 6 / ✅ 四问全对 + 实测输出 + 折叠/intern 两代差异 + UTF-16 + HashMap 契约 10

**14.【综合场景题】日志/JSON/大文本处理里，String 有哪些会出事的用法？逐一给修复方式。【P7】**
- 高分回答：选型链：① **编码显式化**——`getBytes()` / `new String(byte[])` / `InputStreamReader` 一律传 `StandardCharsets.UTF_8`，别依赖平台默认（JDK 18 JEP 400 前默认随环境变，是乱码根因；见第 10 题）。② **拼接**——循环/大文本复用预分配的 StringBuilder 或 `String.join`/`Collectors.joining`，不用 `+=`；JDK 9 的 invokedynamic 不改 O(n²) 本质（第 5、12 题）。③ **业务比较**——一律 `equals`/`Objects.equals`，常量放前面（`"EXPECTED".equals(input)` 防 NPE），禁用 `==`；枚举/状态码建议直接换成 `enum` 而非字符串。④ **截取与切片**——`substring` 已不共享数组（JDK 7+），但把大文本的小片段长期放进缓存仍要评估整体内存；解析超大文本用流式 reader 而非一次性 `readAll`，并注意 class 文件字面量 65535 字节上限不适用于运行期。⑤ **常量池与 intern**——不要用 `intern()` 做"业务去重缓存"，桶数固定、有查找开销、池中对象生命周期与 GC 绑定（第 9 题）；海量重复字符串考虑 G1 `-XX:+UseStringDeduplication` 或业务侧字典化（把重复值映射成 ID）。⑥ **码点安全**——用户名/emoji 校验、截断、长度限制按 `codePointCount()` 与码点迭代，不要 `length()`/`charAt()` 硬切（第 10 题）。⑦ **文本块**（JDK 15 JEP 378 正式）写多行 SQL/JSON 模板更不易错，注意 incidental whitespace 剥离与结尾换行；字符串模板（JDK 21 JEP 430 预览）**已撤回**，别把 `STR."..."` 写进生产代码（与 #36 Java21 指南联动）。⑧ **敏感数据**——密码别用 String（不可变、无法擦除、可能进常量池/堆转储），用 `char[]` 并及时填充。反直觉点：**"String 不可变"本身也会制造安全问题**——它让敏感值无法被主动清零、只能等 GC，而常量池复用又延长了字面量的存活期；工程上"不可变"带来的是共享与缓存红利，代价是生命周期不完全由你控制。
- 评分：❌ 只答"用 StringBuilder、别用 ==" 3 / ⭕ 列 2~3 处 6 / ✅ 选型链 + 多处隐患 + 版本/编码/码点/安全边界 + 撤回特性 10

### 第五层：开放深潜【P7+ 区分度】

**15. String 相关的 JDK 版本演进主线怎么串？哪些特性被撤回或废弃？【P7】**
- 高分回答：按 **JEP / 版本** 串：JDK 1.0 `String` + `StringBuffer`；**JDK 5** 加 `StringBuilder`；**JDK 6u 系列** substring 共享数组时代（也是 PermGen 常量池时代）；**JDK 7** 常量池移入堆、`intern()` 改为记引用、`substring` 改复制、`StringTableSize` 默认 1009（7u40 起 60013，JDK 11 起 65536）；**JDK 8** 移除 PermGen 改 Metaspace（常量池仍在堆）、`StringJoiner`/`String.join`/`Collectors.joining`、G1 字符串去重（8u20+）；**JDK 9（JEP 254）Compact Strings**（`byte[]` + 编码标识）、**（JEP 280）invokedynamic 字符串拼接**、`Map.of` 等不可变工厂配套；**JDK 11** `isBlank` / `lines` / `strip` / `repeat`；**JDK 12** `indent` / `transform`；**JDK 15** `formatted` / `stripIndent` / `translateEscapes`（配合文本块）；**JDK 15（JEP 378）文本块正式**（13/14 预览）；**JDK 18（JEP 400）默认字符集 UTF-8**；**JDK 21（JEP 430）字符串模板预览，JDK 23 起撤回**（设计目标与社区反馈不匹配，不再提供）。边界：**撤回 ≠ 预览转正失败后仍可 `--enable-preview`**——字符串模板在 JDK 23+ 完全不可用，老教程里的 `STR."..."` 会直接编译失败；而文本块是正式特性，无需开关。反直觉点：**String 这个"从 JDK 1.0 就没变过的类"，在 JDK 7、9、18 各被改过一次底层存储/拼接/编码默认值**——三次都是"语义不变、实现大改"，所以靠背八股版本答案很容易过期；能按 JEP 编号讲清演进链，才是 P7+ 的持续学习能力证据。
- 评分：❌ 只答"JDK 9 改了 byte[]" 3 / ⭕ 知两三个版本说不清撤回 6 / ✅ 完整版本链 + JEP 编号 + 文本块/模板状态 + 语义不变实现大改 10

**16. 文本块、字符串模板与原始字符串的边界在哪？为什么模板会被撤回？【P7】**
- 高分回答：**文本块**（JEP 378，JDK 15 正式，13/14 预览）用三引号 `"""` 表达多行字符串，编译器自动做**incidental whitespace 剥离**（以最小缩进行为基准）、保留必要缩进、规范化换行，并提供 `\` 行尾续行与 `\s` 保尾空格转义；它解决的是"多行 SQL/JSON/HTML 里转义与缩进地狱"，\*\*不做插值\*\*。\*\*字符串模板\*\*（JEP 430，JDK 21 预览）试图把 `STR."Hello \{name}"` 这类插值做成语言+API 两层（`StringTemplate` 处理器可自定义，便于 SQL/JSON 安全转义），但因语法设计（`\{...}`）、与文本块/其他语言的协调、安全模型等反馈，在 \*\*JDK 23 被撤回（Withdrawn）\*\*，JDK 23+ 不再提供。所以当前工程的正确组合是：\*\*文本块排版 + `String.formatted` / `formatted` / 显式拼接 / 模板引擎（如专用 SQL 构造）\*\* 做插值，且插值进 SQL/JSON 必须走参数化或转义，别手写拼接（注入风险）。边界：`String.formatted` 是 JDK 15 加的普通方法（基于 `Formatter`），与字符串模板不是一回事；撤回只影响 `STR.` / `FMT.` 与 `StringTemplate` API 那套预览能力。反直觉点：\*\*撤回的原因不是"实现有 bug"而是"设计方向被否"\*\*——这类版本事实最能区分"看过 JEP 与 JDK 邮件列表"和"只刷过 JDK 21 新特性清单"，也是 #36 Java21 指南里"别再照抄 `STR.""`"的深层依据。
- 评分：❌ 把文本块与模板混为一谈 3 / ⭕ 知撤回说不清边界 6 / ✅ 文本块语义 + 模板两层设计 + 撤回状态 + 正确工程组合 + 注入边界 10

**17. 常量池、类加载与 GC 的可达性链条怎么串？`intern` 出来的对象何时能被回收？【P7】**
- 高分回答：`StringTable` 由 JVM 在**类加载的常量池解析阶段**填充字面量（`"abc"` 的 `ldc` 触发解析，池中有则复用、无则创建并登记），运行期则由 `intern()` 追加登记；表中持有的是对**堆中 String 对象的引用**（JDK 7+）。因此池中对象的可达性链条是 `StringTable（JVM 本地结构/根）→ String 对象 → byte[] value`；只要 `StringTable` 还登记着它，它就**强可达**，GC 不会回收；当类被卸载、且没有任何强引用指向该 String、且 `StringTable` 在 GC 中清理掉该条目（JDK 7+ 支持对无引用的池串回收）时，对象才变成不可达并被回收。相比之下，运行期 `new String()` / 拼接出的对象**不进表**，只由业务引用链决定生死；`intern()` 只是给它加了一条来自 `StringTable` 的根。这也解释了 JDK 6 的困境：池在 PermGen，PermGen 几乎不参与常规 GC、容量还受 `MaxPermSize` 限制，所以 intern 大量动态串会 `OutOfMemoryError: PermGen space`；JDK 7+ 挪进堆后改为堆 OOM 风险 + 桶数瓶颈（第 9 题）。边界：**"池里的字符串不会被 GC"是 JDK 6 时代的结论**，JDK 7 起已不成立；类卸载条件苛刻（需要该类加载器整体不可达），所以由系统类加载器加载的类里的字面量基本与进程同寿。反直觉点：**`intern()` 不是"把对象放进一块安全区"，而是"给对象加了一条 GC 根"**——这既可能延长生命周期，也可能因为池中对象可被回收而不再泄漏；判断依据始终是可达性分析（与 #34 垃圾判定与引用类型联动），不是"是不是常量池里的"。
- 评分：❌ 答"常量池对象永不回收" 3 / ⭕ 知可回收购说不清根与类卸载 6 / ✅ 解析/登记链 + 强可达 + 类卸载条件 + JDK6/7 差异 + 可达性判据 10

**18. 把 String 与 JMM、HashMap、synchronized、Java21 串成体系，说出不可变的三层价值。【P7】**
- 高分回答：**三层价值**——① **语义层**：String 的 `final` 类 + `final` 数组字段，配合 **JMM 的 final 字段内存语义**（构造函数内对 final 域的写入不得重排到"把引用赋值给变量"之后；首次读引用与随后读 final 域不得重排），保证**只要对象正确构造、this 未逸出**，其他线程无需同步就能看到初始化完成的字符数组，这是"不可变即天然线程安全"的规范依据（与 #30 volatile、JMM 与 happens-before 第 14 题联动）。② **数据层**：不可变 ⇒ hash 恒定 ⇒ 适合 `HashMap` key、可安全缓存 `hashCode`、可安全放进常量池共享；换成可变 key 就会出现 #15 HashMap 第 14 题的"改字段后 get/remove 双失效 + 强引用泄漏"。③ **运行时层**：可被 synchronized / AQS / CHM 自由共享而无需额外同步（#19 synchronized 三特性里 volatile 只管可见+有序，String 靠不可变绕开了整个同步问题）；JDK 9 Compact Strings 又在不改语义的前提下把堆占用减半（第 8 题）。**横向联动**：`synchronized ("lock")` 用字符串字面量做锁是**反例**——字面量常量池全局共享，不同代码可能锁到同一对象造成意外竞争甚至死锁（#19 synchronized 第 11 题）；Java 21 虚拟线程下 String 无锁无阻塞、不会 pin 载体线程，但 `synchronized` 字面量锁会（#36 Java21、#38 虚拟线程）。**版本闭环**：JDK 7 常量池入堆、JDK 9 JEP 254/280、JDK 15 文本块、JDK 18 JEP 400、JDK 21 模板预览→JDK 23 撤回，String 的演进史几乎就是"Java 平台如何在保持语义不变的前提下持续优化实现"的缩影。反直觉点：**String 的线程安全不来自任何同步原语，而来自"没有可写状态"+ final 语义这条规范保证**——所以 `synchronized`/`volatile`/`AQS` 那套工具在 String 上根本用不上；反倒是"拿 String 字面量当锁"会把常量池的共享性变成并发事故，同一个设计点既是最大优点也是经典陷阱。
- 评分：❌ 说不清联动 3 / ⭕ 能连 2~3 条 6 / ✅ 三层价值 + 五条联动 + final 语义依据 + 字面量锁反例 + 版本闭环 10

## 三、面试打分记录表（满分 180）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 不可变与四层手段 | P5 |  |  |
| 概念 | 2 | 常量池与位置演进 | P5 |  |  |
| 概念 | 3 | == vs equals | P5 |  |  |
| 机制 | 4 | new String 创建几个对象 | P6 |  |  |
| 机制 | 5 | 拼接与 JEP 280 | P6 |  |  |
| 机制 | 6 | intern 两代差异 | P6 |  |  |
| 机制 | 7 | hashCode 与 HashMap key | P6 |  |  |
| 底层 | 8 | Compact Strings | P7 |  |  |
| 底层 | 9 | StringTable/G1 去重/GC | P7 |  |  |
| 底层 | 10 | length/码点/编码/65535 | P7 |  |  |
| 底层 | 11 | substring 历史泄漏 | P7 |  |  |
| 实战 | 12 | 拼接类选型 | P6 |  |  |
| 实战 | 13 | 综合代码题 | P7 |  |  |
| 实战 | 14 | 综合场景题 | P7 |  |  |
| 开放 | 15 | 版本演进与撤回 | P7 |  |  |
| 开放 | 16 | 文本块与模板边界 | P7 |  |  |
| 开放 | 17 | 常量池/类加载/GC 链 | P7 |  |  |
| 开放 | 18 | 体系联动与三层价值 | P7 |  |  |
| **合计** |  |  |  | **/180** |  |

**关键拉分项**：第 6、10、13、14、18 题——最能区分"背过 String 八股"和"懂语义、版本与生产治理"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| String 不可变只因为 final 类 | ❌ 四层：final 类 + private final 数组 + 无修改入口 + 构造防御性拷贝；改引用不等于改对象 |
| JDK 8 常量池在元空间 | ❌ JDK 6 及以前在 PermGen，JDK 7 移到堆，JDK 8 只有类元数据进 Metaspace，字符串常量池仍在堆 |
| 常量池对象永不回收 | ❌ JDK 7 起池中 String 在堆、受 GC 管理；StringTable 持有强引用，类卸载/条目清理后才可回收 |
| == 比较字符串内容 | ❌ == 比引用，equals 比内容；只有字面量与编译期折叠结果因池复用才 == 为 true |
| new String("abc") 固定创建 2 个对象 | ❌ 1 或 2 个，取决于执行到该行时池中是否已有 "abc" 字面量 |
| final 变量拼接不会折叠 | ❌ final + 字面量初始化也是编译期常量，会折叠成字面量 |
| "a" + "b" 运行期用 StringBuilder | ❌ 编译期常量折叠，字节码是 ldc；运行期拼接 JDK 9 起是 invokedynamic + makeConcatWithConstants（JEP 280） |
| JDK 9 起循环里 += 也高性能 | ❌ JEP 280 优化单次拼接策略，改变不了每轮生成新串的 O(n²)，循环仍要复用 StringBuilder |
| intern() 总是复制字符串 | ❌ 仅 JDK 6 复制到 PermGen；JDK 7 起只登记堆对象引用并返回自身，故池中原无该串时 s == s.intern() |
| 31 是为了让 hash 唯一 | ❌ 31 是奇素数且可优化成 (i<<5)-i，分布仍可碰撞（"Aa" 与 "BB"），树化阈值兜底 |
| String 的 hash 缓存字段必须 final | ❌ 是非 final 的懒计算缓存，靠不可变保证幂等写入，仍线程安全 |
| length() 是字符数或字节数 | ❌ 是 UTF-16 code unit 数；补充平面字符占 2 char、1 码点，用 codePointCount |
| 字面量上限 65535 个字符 | ❌ 是 CONSTANT_Utf8 的 65535 字节（MUTF-8），中文约 3 字节/字；运行期 String 上限是 int 最大值 |
| getBytes() 默认编码一直不变 | ❌ JDK 18（JEP 400）起默认 UTF-8，此前随平台/地区；生产代码应显式传 StandardCharsets.UTF_8 |
| Compact Strings 是压缩算法 | ❌ JEP 254 改用 byte[] + 编码标识，Latin-1 每字符 1 字节、UTF-16 2 字节，无压缩解压；-XX:-CompactStrings 可关 |
| length()*2 就是内存占用 | ❌ JDK 9 后与字节数脱钩，Latin-1 串约省一半 |
| substring 仍共享大数组 | ❌ JDK 6 及以前用 offset/count 共享致泄漏，JDK 7 起复制新数组，substring 从 O(1) 变 O(n) |
| StringBuffer 比 StringBuilder 更该用 | ❌ StringBuffer 仅方法级 synchronized，局部拼接默认 StringBuilder（JDK 5）并预分配容量 |
| StringTableSize 会自动扩容 | ❌ 桶数固定（JDK 6 及 7u40 之前 1009，7u40 起 60013，JDK 11 起 65536），过多字面量/intern 使哈希链变长 |
| G1 去重合并 String 对象 | ❌ -XX:+UseStringDeduplication 去重的是底层 value 数组，有存活年龄门槛，JDK 8 时为 G1 专属（JDK 21 起 ZGC 也可启用）；与常量池去重互不替代 |
| intern() 可当业务去重缓存 | ❌ 有哈希表开销、桶数固定、生命周期受 StringTable 根影响；海量重复值宜字典化或 G1 去重 |
| 文本块就是字符串模板 | ❌ 文本块 JEP 378（JDK 15 正式）只管多行排版不做插值；字符串模板 JEP 430 在 JDK 23 撤回 |
| STR."..." 还能用 --enable-preview 打开 | ❌ 字符串模板已撤回，JDK 23+ 完全不可用；插值改用 formatted / 文本块 / 模板引擎 |
| 密码用 String 更安全 | ❌ 不可变、无法擦除、可能进常量池或堆转储，敏感值宜用 char[] 并及时填充 |
| synchronized("lock") 没问题 | ❌ 字面量常量池全局共享，不同代码可能锁同一对象造成意外竞争甚至死锁；应私有 final Object |
| 不可变对象天然线程安全靠同步 | ❌ 靠"无写状态"+ JMM final 字段重排序规则（且 this 未逸出），无需 volatile/synchronized |
| substring/concat/replace/trim 一定返回新对象 | ❌ 无变化时可能返回 this（JDK 8 的 substring(0,len)、trim 无空白、replace 无匹配），不影响不可变语义 |
| JDK 11 就加了 indent | ❌ indent / transform 是 JDK 12；JDK 11 只有 isBlank / lines / strip / repeat，formatted / stripIndent / translateEscapes 是 JDK 15 |
| JDK 6 下 s.intern() == s 恒为 false | ❌ 仅对 new / 运行期拼接产生的 s 成立（内容复制到 PermGen）；s 本身是字面量时返回自身、== 为 true |
| 字符串去重永远只能用 G1 | ❌ -XX:+UseStringDeduplication 在 JDK 8 时为 G1 专属；JDK 21 下配 -XX:+UseZGC 也能正常启用 |

---

> 考察逻辑：这是语言核心的**概念型元题**，**第一原理**是「不可变 + 常量池复用」——因为值不可改，所以能安全共享、缓存 hash、做 HashMap key、由 final 语义保证安全发布；因为字面量要复用，才有常量池、intern、== 陷阱与编译期折叠；因为实现可换而语义不变，才有 JDK 7/9/18 三次底层演进与 JEP 280/254/400。
> 不可变四层手段 → 常量池位置演进 → ==/equals → new String 计数 → 拼接与折叠 → intern 两代差异 → hashCode 与 key → Compact Strings → StringTable/G1 去重 → length/码点/编码 → substring 泄漏 → 拼接选型 → 综合代码/场景 → 版本演进与撤回 → 文本块边界 → 常量池与 GC 链 → 体系联动。
> 最能照妖的是 intern 的 JDK 6/7 差异、new String 的分情况计数、`length` 与码点/字节数/65535 的区分、综合代码题里五种身份路径——讲通就是 P6+；再能讲清 JEP 254/280/400/378/430 的演进与撤回、StringTable 桶数与 G1 去重的分工、final 字段的 JMM 依据、字面量锁反例，就是 P7+ 版本与体系视角。