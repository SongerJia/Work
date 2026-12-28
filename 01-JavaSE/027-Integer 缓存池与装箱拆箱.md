# Integer 缓存池与装箱拆箱面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**——不考 JDK 源码逐行流程，改以 **JLS 转换规则、缓存契约、字节码证据、版本演进与工程选型** 撑起 20 题；示例全部为自定义可编译代码，用反射与子进程给出可复现证据。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`BoxingCacheDemo`，编译连跑 3 次输出逐字一致；缓存上限调参用**独立子进程**验证，父进程只读一行结论，不依赖 GC、计时、调度或 JIT 状态；编译时 stderr 会有 deprecated API 的 note，不进 stdout）。文中规范口径以 JLS 5.1.7 / 5.1.8 / 15.25 与 JDK 11 源码注释为基线；JDK 5、9（JEP 259 同期）、14（JEP 358）、16（JEP 390）及 Valhalla 方向逐处标版本限定。
> 第一原理：**`valueOf` 复用 −128~127 的缓存对象，`==` 比较引用而非值**——因为自动装箱就是 `Integer.valueOf`、拆箱就是 `intValue()`，所以"值相等"与"引用相等"在包装类上被撕成两套语义；缓存让小值 `==` 偶然成立，条件表达式的数值提升又悄悄插入拆箱，于是所有坑都落在**"编译器在哪一步替你做了转换"**。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 8 种基本类型与包装类、自动装箱拆箱、`valueOf` 默认 −128~127 缓存、`==` 与 `equals` 的区别、包装类比较要用 equals |
| **P6（中级）** | 讲清 `IntegerCache` 结构与两种可调上限、八种包装类缓存差异、`==` 的混合比较规则、条件表达式类型提升导致的 NPE、集合重载与拆箱 |
| **P7+（高级/架构）** | 打通 JLS 5.1.7 的常量表达式缓存保证与实现自由度、装箱字节码、构造器弃用与 JEP 390 value-based、装箱性能账、Valhalla 方向与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 `==` 当成值比较）
- 第二层 4 题平均 < 7 分 → 会用包装类、不懂转换时机
- 第三层 5 题偏低 → 不会按规范归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 14 题线上排查）→ 有无真实装箱踩坑经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 基本类型与包装类基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 缓存与转换规则扎实，P6 水平 |
| 141+ | 规范归因 + 线上排查 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 八种基本类型与包装类是什么？为什么需要自动装箱？【P5】**
- 高分回答：因为**Java 的泛型与集合以对象为核心，而基本类型不是对象**，需要一层"值 ↔ 对象"的桥：8 组对应 `byte/Byte`、`short/Short`、`int/Integer`、`long/Long`、`float/Float`、`double/Double`、`char/Character`、`boolean/Boolean`；包装类都是 `final`、`implements Serializable`/`Comparable`，并覆写 `equals`/`hashCode`（实测 ⑧ 段：`Integer 是 final=true / 覆写 equals=true / 覆写 hashCode=true`）。**JDK 5** 起编译器在需要对象处自动插入装箱（JLS 5.1.7），在需要基本类型处自动插入拆箱（5.1.8），让 `List<Integer> list = ...; list.add(1); int x = list.get(0);` 成立。装箱/拆箱都是**编译期语法糖**，不是运行时特性（第 3 题）。边界：`int` 不是 `Object`、不能进 `List<int>`（泛型擦除后类型参数是引用类型，《Java 泛型》第 2 题）；包装类字段允许 `null`（表达"未知/缺省"），基本类型有零值；`void`/`Void` 不是第 9 组基本类型包装（Void 不可实例化）。实测（③ 段）：`Integer.parseInt 返回基本类型=true / valueOf 返回包装对象=Integer`。反直觉点：**自动装箱解决的是"类型系统不统一"，代价是引入对象身份**——基本类型只有值、没有引用，装箱后突然有了 `==` 与 `null` 两套新语义；把它只当"少写几行代码"，就推不出后面所有缓存、NPE 与并发锁的坑。
- 评分：❌ 只列八组名字 3 / ⭕ 知 JDK 5 与集合/泛型动机、说清语法糖 6 / ✅ 八组 + JLS 条款 + final/覆写证据 + 实测 + "引入对象身份"代价 10

**2. `Integer.valueOf(127)` 与 `valueOf(128)` 的 `==` 为什么不同？【P5】**
- 高分回答：因为**`==` 在两个引用之间比较的是引用，而 `valueOf` 对默认区间复用同一个缓存对象**：`Integer.valueOf(i)` 在 `i ∈ [IntegerCache.low, IntegerCache.high]`（默认 `-128..127`）时返回 `cache[i + (-IntegerCache.low)]`（区间偏移，无位与取模），否则 `new Integer(i)`；两个 `valueOf(128)` 各建新对象，`==` 为 false，但 `equals` 按 `int value` 比较为 true。`new Integer(127)` 则**绕过缓存**、每次新建。实测（① 段）：`valueOf(127)==valueOf(127)=true / valueOf(128)==valueOf(128)=false / equals(128)=true`、`valueOf(-128)==valueOf(-128)=true / valueOf(-129)==valueOf(-129)=false`、`valueOf(127)==new Integer(127)=false / new Integer(127)==new Integer(127)=false`。证据层：JDK 11 `Integer.IntegerCache` 源码注释 *"range [-128, 127] must be interned (JLS7 5.1.7)"*；JLS 5.1.7 规定常量表达式求值结果落在 `-128..127` 等范围时任意两次装箱结果 `a == b`（第 12 题）。边界：缓存区间**可调**（第 4 题），所以"128 一定不等"只在默认参数下成立；`==` 一方是基本类型时会**触发拆箱**变成值比较（第 6 题）；跨类型 `equals` 一律 false（实测 ⑤ 段）。反直觉点：**"128 不相等"不是语言规范，是实现默认值**——`-XX:AutoBoxCacheMax=1000` 下 `valueOf(1000)==valueOf(1000)` 就是 true（实测 ④ 段）；面试里把缓存边界写成硬规则，等于把可调参数当 JLS 条款。
- 评分：❌ 只答"-128~127 有缓存" 3 / ⭕ 知 valueOf vs new、说清 equals 6 / ✅ 缓存结构 + 五组实测 + JLS 注释 + "128 只是默认值" 10

**3. 自动装箱与拆箱在字节码里到底变成了什么？【P5】**
- 高分回答：因为**javac 在赋值/传参/返回处插入转换调用**：装箱 = `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;`（JLS 5.1.7），拆箱 = `invokevirtual Integer.intValue:()I`（5.1.8，其他包装类对应 `xxxValue()`）。字节码硬证据（**另写独立小类 `BoxBytecode` 经 `javap -c` 观察**，它不属于第 13 题的 `BoxingCacheDemo`；等价写法为 `static Integer box(int i) { return i; }` 与 `static int unbox(Integer i) { return i; }`，**行号随写法变化，只作性质断言**）：`static Integer box(int)` 是 `0: iload_0 / 1: invokestatic #2 // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer; / 4: areturn`；`static int unbox(Integer)` 是 `0: aload_0 / 1: invokevirtual #3 // Method java/lang/Integer.intValue:()I / 4: ireturn`。`main` 里 `box(1) + unbox(...)` 的 `+` 前还插了一次 `intValue()`，说明**算术/比较运算前也会拆箱**。实测（③ 段）：`Integer a=10 与 valueOf(10) 同一引用=true / intValue()=10 / 拆箱结果=10`——引用相等证明 `Integer a = 10` 走的就是 `valueOf` 缓存路径；⑦ 段 `switch(Integer) 拆箱=two` 是 switch 前的拆箱证据。边界：装箱调用的是**静态工厂**而非构造器（构造器 JDK 9 起弃用，第 9 题）；拆箱对象为 `null` 时 `intValue()` 抛 NPE（第 7 题）；`valueOf(String)` 走 `parseInt` 再装箱，与 `parseInt` 返回 `int` 不同。反直觉点：**字节码里没有"自动"二字，全是显式方法调用**——所以 `null` 拆箱 NPE 的栈顶就是 `invokevirtual` 对 null 的调用，而不是 JVM 某个神秘的隐式转换；能用 `javap -c` 指出这两条指令，比背"语法糖"更能判 P6 起步。
- 评分：❌ 只答"编译器帮我们转" 3 / ⭕ 知 valueOf/intValue、说清语法糖 6 / ✅ JLS 5.1.7/5.1.8 + 两条字节码逐行 + 实测引用证据 + switch 拆箱 + null 边界 10

### 第二层：核心机制【区分中级水平】

**4. `IntegerCache` 结构是什么？上限能调到多大？【P6】**
- 高分回答：因为**缓存是类初始化时一次性建好的静态数组**：JDK 11 `Integer.IntegerCache` 是私有静态内部类，`static final int low = -128`、`static final int high`、`static final Integer cache[]`；静态块从 `jdk.internal.misc.VM.getSavedProperty("java.lang.Integer.IntegerCache.high")` 读配置：`h = 127` 默认，`i = Math.max(parseInt(prop), 127)`，**`h = Math.min(i, Integer.MAX_VALUE - (-low) - 1)`**（数组长度不能超 `Integer.MAX_VALUE`），然后 `cache = new Integer[(high-low)+1]`，`for` 循环 `cache[k] = new Integer(j++)`，末尾 `assert IntegerCache.high >= 127`（对应源码注释 "range [-128, 127] must be interned"）。两条调参路径：**`-XX:AutoBoxCacheMax=<size>`**（VM 初始化时把该值写入 saved property）与 **`-Djava.lang.Integer.IntegerCache.high=<size>`**；`low` 固定 −128 不可调，`high` 只增不减（低于 127 被 `max` 抬回），且**只影响 Integer**，其他包装类上限硬编码。实测（④ 段，独立子进程）：`父进程 valueOf(1000)==valueOf(1000)=false`、`-XX:AutoBoxCacheMax=1000 → child:true`、`-Djava.lang.Integer.IntegerCache.high=1000 → child:true`、`默认参数 → child:false`。边界：调大上限会**在首次使用时一次性分配更大的 `Integer[]` 和全部对象**，不是懒加载，堆占用随上限线性上升（《运行时内存区域与 OOM 调优》第 8 题）；缓存对象是普通堆对象、随 `Integer` 类存活（`Integer` 由 Bootstrap 加载，类卸载条件见《类加载与双亲委派》第 9 题）；**JDK 8 用 `sun.misc.VM`、JDK 9 起换成 `jdk.internal.misc.VM`**（JDK 11 `Integer.java` 的 `import jdk.internal.misc.VM` 可核），属性名 `java.lang.Integer.IntegerCache.high` 与语义未变。反直觉点：**"缓存复用省内存"只在小范围成立**——把上限调到几万，等于启动时预分配几万个永不释放的 Integer；面试官追问"调大有什么代价"，能答"数组上限受 `Integer.MAX_VALUE - 129` 约束 + 启动期一次性分配 + 只影响 Integer"，才是 P6→P7 的分野。
- 评分：❌ 只答"能调大" 3 / ⭕ 知两种参数、说清 low 固定 6 / ✅ 静态块逐行 + 上限约束公式 + 子进程实测 + 内存代价 + 只影响 Integer 10

**5. 八种包装类的缓存规则各是什么？【P6】**
- 高分回答：因为**只有整型小值适合做"预分配数组"**，各家策略不同：`Byte`/`Short`/`Integer`/`Long` 都有 `XxxCache`，默认 `-128..127`；`Character` 是 `0..127`（`'\u0000'..'\u007f'`），因为 char 无负数；`Boolean` 不建数组、直接两个静态常量 `TRUE`/`FALSE`；`Float`/`Double` **完全没有缓存**，`valueOf` 每次新建（浮点值域连续、复用收益低）。`Integer` 是唯一上限可调的（`AutoBoxCacheMax`），其余硬编码。实测（② 段）：`Byte -128~127=true / Short=true / Long=true / Long(128)=false`、`Character 127=true / Character 128=false`、`Boolean=true / Float=false / Double=false`。证据层：JDK 11 `ByteCache`/`ShortCache`/`LongCache`/`CharacterCache`/`Boolean` 源码；JLS 5.1.7 对 `'\u0000'..'\u007f'` 的常量表达式装箱结果要求 `a == b`，与 `CharacterCache` 范围一致。边界：`Boolean.valueOf(boolean)` 与自动装箱都返回 `Boolean.TRUE/FALSE`，所以 `Boolean` 的 `==` 反而**总是可靠**（但 JEP 390 的 value-based 语义仍不鼓励依赖身份，第 9 题）；`Float`/`Double` 的 `NaN`/`-0.0` 值语义另有 `equals` 特例（《equals 与 hashCode》第 7 题）；`Character` 的 128 恰好是 `\u0080`。反直觉点：**"包装类都有 -128~127 缓存"是最常见的过度泛化**——Character 从 0 开始、Boolean 根本没有 cache 数组、Float/Double 完全不缓存，且只有 Integer 可调；能逐类说出"为什么浮点不缓存、为什么 char 无负数"，比背一张统一表更判 P6。
- 评分：❌ 只答"都是 -128~127" 3 / ⭕ 能列差异、说清 Boolean/Float 6 / ✅ 八类逐条 + JLS 5.1.7 对应范围 + 实测 + "只有 Integer 可调" + 浮点/char 原因 10

**6. `==` 在包装类上到底怎么判？跨类型 `equals` 呢？【P6】**
- 高分回答：因为**JLS 15.21 的 `==` 有两个分支**：两边都是引用类型 → **引用比较**（可适用装箱/拆箱转换前先判定）；一边是数值基本类型、另一边可转成数值类型 → **二元数值提升 + 拆箱后值比较**。于是：`Integer(1000) == Integer(1000)` 比引用（false），`Integer(1000) == 1000` 拆箱（true），`Integer == Long` 因无适用转换直接**编译错误**（不是 false）；包装类之间想比值必须用 `equals`。`equals` 又是**类型敏感**的：`Integer.equals` 先判 `obj instanceof Integer`，所以 `Long(1).equals(Integer(1))` 与 `Integer(1).equals(Long(1))` 都是 false；数值相等但类型不同要统一到同一类型（或 `longValue()` 后比较）再判。实测（⑤ 段）：`两个 Integer(1000) 用 == 比引用=false / 一方是 int 触发拆箱=true / equals=true`、`Long(1).equals(Integer(1))=false / Integer(1).equals(Long(1))=false`。边界：`==` 两边都是引用但其中一个是 `null` 时不会拆箱（`== null` 是引用判断）；`equals` 对 `null` 返回 false，但 `null.equals(...)` 抛 NPE；`Integer` 与 `int` 混用时也可能触发**装箱而非拆箱**（如赋给 `Object`）；`compareTo` 只接受同类型包装类。反直觉点：**`==` 的结果取决于"操作数静态类型"而不是运行时的数值**——同样两个值 1000，写成 `Integer == Integer` 是 false、写成 `Integer == int` 是 true；能把这个判据说清，就不会再靠"背缓存范围"去猜 `==`。
- 评分：❌ 只答"== 比引用、equals 比值" 3 / ⭕ 知一方基本类型会拆箱、说清类型敏感 6 / ✅ JLS 15.21 两分支 + 跨类型编译错误 + 双向 equals 实测 + null 边界 + "静态类型判据" 10

**7. 三元表达式为什么会凭空抛出 NPE？【P6】**
- 高分回答：因为**条件表达式要先确定一个统一的结果类型（JLS 15.25），再做必要的拆箱/装箱**：若第二、三操作数分别是基本类型 `T` 与其装箱类型，结果类型取 `T`，包装类那一支被插入 `xxxValue()`；若两支都可转为数值类型，走**二元数值提升**（低于 int 升 int、有 long 升 long 等），同样可能拆箱。所以在 `true ? nullInteger : 0` 里，结果类型是 `int`，选中的 `nullInteger` 要 `intValue()` → NPE；`true ? nullBoolean : false` 同理。反过来 `true ? null : 1` 因 `null` 是编译期 null 类型、字面量 `1` 装箱为 `Integer`、结果类型是 `Integer`，直接得到 `null` 不抛。实测（⑥ 段）：`Object k = true ? null : 1 → null`、`int r = true ? (Integer)null : 0 → NullPointerException:null`、`boolean x = true ? (Boolean)null : false → NullPointerException:null`、`Integer 与 Integer 同类型给 Integer=null`。边界：条件表达式**只会求值被选中的那一支**（`?:` 右结合），但**类型对齐（拆箱插入）发生在编译期、两支都可能被插入转换**；`Object o = true ? null : 1` 的 `1` 会装箱，输出 `null`；阿里《Java 开发手册》把"三目运算符拆箱 NPE"列为规约项，实操建议是**两支保持同一类型**、赋值目标类型也一致。反直觉点：**NPE 不是"三元选到了 null"，而是"编译器为了对齐类型替你拆了箱"**——实测 `Object k = true ? null : 1 → null` 与 `true ? (Integer)null : 0 → NPE` 只差一个基本类型操作数，结论完全相反；能指出 JLS 15.25 的类型表是判据，就跳出了"背 NPE 例子"的层级。
- 评分：❌ 只答"包装类为 null 会 NPE" 3 / ⭕ 知类型提升、说清两支类型对齐 6 / ✅ JLS 15.25 + 二元数值提升 + 四组实测 + null 类型特例 + 规约 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. 缓存池、字符串常量池、运行时常量池是一回事吗？缓存对象在哪？【P7】**
- 高分回答：因为**三者分属不同层次**：`IntegerCache` 是 `Integer` 类的**静态 `Integer[]` 字段**，在 `Integer` 类初始化（`valueOf` 首次使用）时创建于**堆**上，由 `Integer` 类（Bootstrap 加载）强引用，普通 GC 不回收；字符串常量池在 JDK 7 移到堆、以 `StringTable` 哈希表 + 弱引用/懒清理管理，JDK 11 起默认桶数 65536（《String 不可变与常量池》第 2、9 题）；运行时常量池是*字节码中 CONSTANT_ 表的运行时表示，属方法区/Metaspace 范畴，JDK 8（JEP 122）随 PermGen 移除迁到堆/本地内存（《运行时内存区域与 OOM 调优》第 4 题）。缓存对象只是普通 `Integer` 实例，不进任何"池表"，`==` 成立完全靠 `valueOf` 复用同一引用。实测（④ 段）：默认参数下 `valueOf(1000)` 不复用、调大上限后子进程内 `valueOf(1000)==valueOf(1000)` 为 true，改变的是 `IntegerCache.high` 而非任何常量池；③ 段 `Integer a=10 与 valueOf(10) 同一引用=true` 是"同一数组元素"的证据。边界：`Integer` 由 Bootstrap 加载，其静态缓存几乎与 JVM 同生命周期；调大上限的代价是启动期堆分配（第 4 题），与 `StringTableSize`/Metaspace 参数不是一组；`intern()` 的"复制/记引用"两代差异（《String 不可变与常量池》第 6 题）与 `IntegerCache` 无对应关系。反直觉点：**"XX 缓存池"只是中文面试里的一个笼统叫法**——`IntegerCache` 连 `Map` 都不是、只是一段数组；把三种"池"混成"JVM 里有个统一常量池"，会在追问"缓存对象在堆还是方法区、谁持有它、能不能调"时全线崩。
- 评分：❌ 只答"都是缓存" 3 / ⭕ 能分两三种、说清缓存对象在堆 6 / ✅ 三层对照 + 生命周期/加载器 + 实测 + 版本参数区分 + "笼统叫法" 10

**9. 包装类构造器为什么弃用？value-based 与 `synchronized` 有什么风险？【P7】**
- 高分回答：因为**Valhalla 要把包装类迁移为无身份的 primitive/value class**：`new Integer(7)` 每次承诺一个新身份，与"值相同即可自由复制"冲突。**JDK 9** 起 8 个包装类构造器标 `@Deprecated(since="9")`（推荐 `valueOf`/自动装箱，JDK-8176335 的 release note 明确写"integral box types will generally cache and reuse instances"）；**JDK 16（JEP 390）** 把它们标 **forRemoval**、把包装类指定为 **value-based**，并新增 `-Xlint:synchronization` 编译警告与 `-XX:DiagnoseSyncOnValueBasedClasses=1/2` 的运行时 `monitorenter` 检测（1 致命、2 日志 + JFR）；`@jdk.internal.ValueBased` 还标注 `Optional`、`Runtime.Version` 等。迁移后：equals 的实例可能 `==` 也成立、`new Integer` 会 `LinkageError`、对包装类实例 `synchronized` 会抛异常。实测（⑧ 段，JDK 11）：`Integer(int) @Deprecated(since=9, forRemoval=false) / JDK 11 里仍可构造=true`、`Integer 是 final=true / 覆写 equals=true / 覆写 hashCode=true`——**正好证明 forRemoval 是 16 才加的**。边界：`synchronized(Integer.valueOf(1))` 现在就已经危险——缓存让全局所有用到 `1` 的地方可能锁到同一对象（第 16 题）；`Object o = Integer.valueOf(1); synchronized(o)` 的编译期警告靠静态类型，运行时检测才覆盖这种"擦成 Object"的情况；JEP 390 不改 JLS/JVMS，只改 JDK API 规范与 javac/HotSpot 诊断。反直觉点：**JEP 390 移除了 `Integer` 构造器，不是直接移除"对象身份"**——它先给一段预警期，让依赖 `new`/`==`/`synchronized` 的代码有版本窗口迁移；能说清"弃用→forRemoval→未来 primitive class"三步与 `@Deprecated.since=9 / forRemoval=false` 在 JDK 11 的实测，才不会把 JEP 390 错记成 JDK 9 的事。
- 评分：❌ 只答"不推荐 new Integer" 3 / ⭕ 知 JDK 9 弃用、说清 value-based 6 / ✅ 三步版本线 + JEP 390 诊断参数 + 实测 since/forRemoval + synchronized 双风险 + "预警期" 10

**10. 装箱的性能账怎么算？泛型与逃逸分析有什么关系？【P7】**
- 高分回答：因为**装箱把"栈上一个值"变成"堆上一个对象"**，成本分四笔：**① 分配与 GC** —— 缓存范围内 `valueOf` 命中数组不分配；范围外每次新建对象，热点循环里 `Long sum = 0L; sum += i;` 会产生大量短命对象；**② 拆箱调用** —— 每次 `intValue()` 是虚方法调用（通常内联）；**③ 泛型擦除** —— `List<Integer>` 运行时是 `List<Object>`，元素取出时 `checkcast` + 拆箱（《Java 泛型》第 2 题）；**④ JIT 优化** —— 逃逸分析 + 标量替换可能把"仅在方法内使用的装箱对象"完全消除，是否生效取决于编译层级与对象是否逃逸，所以微基准常被 JIT 骗；不能把"装箱一定慢"当定律。工程对策：热点路径用基本类型/基本类型数组、`IntStream`/`LongStream` 等原始流、`OptionalInt`/`OptionalLong`、专用集合库；`Map<String,Integer>` 计数热点可评估 `LongAdder`（《CAS 与原子类》第 10 题）。实测（③ 段）：`Integer a=10 与 valueOf(10) 同一引用=true` 说明缓存命中零分配；⑦ 段 `switch(Integer) 拆箱=two` 与 `List<Integer>` 的 `remove(Integer.valueOf(2))` 说明泛型集合里装箱/拆箱成对出现。边界：缓存**只覆盖 −128~127（默认）**，把上限调大是拿启动期堆换运行时分配（第 4 题）；`-XX:+EliminateAutoBox` 一类具体选项名不要写成稳定口径，讲"逃逸分析/标量替换"概念即可；`Integer` 是 value-based，JIT 对身份不敏感的代码更容易优化（第 9 题）。反直觉点：**"包装类比基本类型慢"的判据是"对象是否逃逸 + 是否命中缓存"，不是类型名**——`Integer a = 10; int b = a;` 在缓存 + 内联后可能零额外分配，而 `List<Integer>` 里每个元素都是实打实的堆对象；能按"分配/调用/擦除/JIT"四笔账拆开，才不会用一句"少用包装类"糊过去。
- 评分：❌ 只答"装箱慢、有 GC" 3 / ⭕ 能列两三笔、说清缓存与泛型 6 / ✅ 四笔账 + 逃逸分析/标量替换 + 原始流/专用集合 + 实测 + "判据是逃逸与命中" 10

**11. `remove(1)`、`parseInt`、`switch` 里的重载与拆箱边界是什么？【P7】**
- 高分回答：因为**重载解析优先选"不需要装箱/拆箱"的候选**（JLS 15.12.2 三阶段：严格调用 → 宽松基本类型调用 → 允许装箱拆箱的方法调用），所以 `List<Integer>.remove(1)` 选中 `remove(int index)`（**按索引删**），而 `remove(Integer.valueOf(1))` 选中 `remove(Object)`（**按值删**）；想按值删必须显式传包装对象，不能靠自动装箱——`list.remove(1)` 永远不会按值。`Integer.parseInt(String)` 返回 `int`、`Integer.valueOf(String)` 返回 `Integer`（内部 `parseInt` 后 `valueOf`），`NumberFormatException` 是 unchecked；`switch` 的表达式在 JDK 5 起支持包装类，编译器先拆箱（JLS 14.11，实测 ⑦ 段 `switch(Integer) 拆箱=two`）。实测（⑦ 段）：`remove(1) 按索引后=[1, 3, 4, 2]`、`remove(Integer.valueOf(2)) 按值后=[1, 3, 4]`、`int c = map.get("k") → NullPointerException:null`、`switch(Integer) 拆箱=two`；③ 段 `Integer.parseInt 返回基本类型=true / valueOf 返回包装对象=Integer`。边界：`List<Integer>` 上 `remove(1)` 与 `remove(Integer.valueOf(1))` 是**最经典的重载事故**（JDK-8176335 的 release note 专门举 `intList.remove(new Integer(347))` → 改成 `intList.remove(347)` 会按索引删，正确改法是 `Integer.valueOf(347)`）；`Map.get` 返回 `null` 后赋给 `int` 是拆箱 NPE（实测），数据库/RPC 反序列化缺字段同理；JDK 21 的 pattern matching for switch（JEP 441）不改变"先拆箱"的既有规则。反直觉点：**"自动装箱会帮我选对重载"恰好相反**——javac 刻意把装箱/拆箱放到重载解析的**最后一阶段**，因此 `remove(1)` 永远是索引；能引用三阶段规则与 JDK 官方 release note 的 `347` 例子，比背"remove 有坑"高一个层级。
- 评分：❌ 只答"remove 有重载" 3 / ⭕ 知索引/按值、说清 Map.get NPE 6 / ✅ JLS 15.12.2 三阶段 + 官方 347 例子 + parseInt/valueOf/switch 边界 + 实测 10

**12. JLS 5.1.7 到底"保证"了哪些值缓存？实现可以自由到什么程度？【P7】**
- 高分回答：因为**规范给的是下限保证、不是实现约束**：JLS SE 11 5.1.7 原文——*"If the value p being boxed is the result of evaluating a constant expression (§15.28) of type boolean, char, short, int, or long, and the result is true, false, a character in the range '\u0000' to '\u007f' inclusive, or an integer in the range -128 to 127 inclusive, then let a and b be the results of any two boxing conversions of p. It is always the case that a == b."* 也就是**常量表达式求值结果**落在这些范围时，任意两次装箱必须拿到不可区分的引用；规范同时说 *"Ideally, boxing a primitive value would always yield an identical reference. In practice, this may not be feasible"*、*"This allows (but does not require) sharing of some or all of these references"*、*"Less memory-limited implementations might, for example, cache all char and short values, as well as int and long values in the range of -32K to +32K"*。所以**范围外实现可自由共享**（`AutoBoxCacheMax` 正是这条自由度的产物），JDK 11 `IntegerCache` 用 `assert IntegerCache.high >= 127` 落实下限。实测（④ 段）：默认 `valueOf(1000)` 不复用、调大上限后同一值两次 `valueOf` 为 true，都符合规范（规范既不要求 1000 复用，也不禁止）；② 段 `Character 127=true / Character 128=false` 与 `'\u0000'..'\u007f'` 的规范范围一致。边界：规范限定的是**常量表达式**（编译期可折叠），不是"任意运行时 int 变量在这范围内必须复用"——不过 JDK 的 `valueOf` 实现按值查数组，实际对所有落入 `[low, high]` 的值都复用，比规范要求更强；`boolean`/`char`/`short`/`long` 的常量表达式也在保证内（实测 ② 段 Boolean/Short/Long/Character 的缓存命中）；`float`/`double` 不在保证列表里。反直觉点：**"−128~127 缓存"是 JLS 强制的最低线，而"128 一定不复用"不是**——规范明确允许实现缓存到 ±32K，JDK 也提供了开关；面试里把 `valueOf(128)==valueOf(128)==false` 说成"语言规定"，等于把实现默认值误读成规范，正是 P7 要纠正的那类口径。
- 评分：❌ 只答"规范要求 -128~127" 3 / ⭕ 知是下限保证、说清实现自由度 6 / ✅ JLS 原文四句 + 常量表达式限定 + ±32K 例子 + 实测 + "128 非语言规定" 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `BoxingCacheDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次输出逐字一致**；缓存调参与 `System.exit` 无关，用独立子进程读回一行结论，编译期 deprecated note 走 stderr 不进 stdout）
> 六问：① ① 段为什么 `127` 与 `128`、`-128` 与 `-129` 的 `==` 结果相反？② ② 段哪些包装类不遵守 −128~127？③ ④ 段两种调参为什么必须用子进程，且父进程值仍是 false？④ ⑥ 段 `null` 与 `NPE` 两种结果的分界是什么？⑤ ⑦ 段两次 remove 各删了什么？⑥ ⑧ 段的 `since=9, forRemoval=false` 说明哪些版本事实？

```java
import java.io.File;
import java.lang.reflect.Constructor;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * Integer 缓存池与装箱拆箱演示（JDK 11 可编译运行）。
 *
 * 概念型示例：全部为自定义代码。覆盖 valueOf 缓存边界、八种包装类的缓存差异、
 * 自动装箱=Integer.valueOf 的引用证据、缓存上限的两种调参方式（子进程隔离）、
 * == 与拆箱的边界、跨类型 equals、条件表达式类型提升导致的 NPE、
 * 集合重载与 Map.get 拆箱、构造器弃用注解与 value-based 语义。
 *
 * 输出全确定性：不依赖 GC、计时、调度或 JIT；缓存上限用独立子进程验证，父进程只读
 * 子进程的一行结论；所有异常按 "异常类:消息" 归纳，不打印栈轨迹。
 */
public class BoxingCacheDemo {

    public static void main(String[] args) throws Exception {
        if (args.length > 0 && "--cache-child".equals(args[0])) {
            System.out.println("child:" + (Integer.valueOf(1000) == Integer.valueOf(1000)));
            return;
        }

        System.out.println("① Integer.valueOf 缓存边界：");
        System.out.println("  valueOf(127)==valueOf(127)=" + (Integer.valueOf(127) == Integer.valueOf(127))
                + " / valueOf(128)==valueOf(128)=" + (Integer.valueOf(128) == Integer.valueOf(128))
                + " / equals(128)=" + Integer.valueOf(128).equals(Integer.valueOf(128)));
        System.out.println("  valueOf(-128)==valueOf(-128)=" + (Integer.valueOf(-128) == Integer.valueOf(-128))
                + " / valueOf(-129)==valueOf(-129)=" + (Integer.valueOf(-129) == Integer.valueOf(-129)));
        System.out.println("  valueOf(127)==new Integer(127)=" + (Integer.valueOf(127) == new Integer(127))
                + " / new Integer(127)==new Integer(127)=" + (new Integer(127) == new Integer(127)));

        System.out.println("② 八种包装类的缓存差异：");
        System.out.println("  Byte -128~127=" + (Byte.valueOf((byte) 127) == Byte.valueOf((byte) 127))
                + " / Short=" + (Short.valueOf((short) 127) == Short.valueOf((short) 127))
                + " / Long=" + (Long.valueOf(127L) == Long.valueOf(127L))
                + " / Long(128)=" + (Long.valueOf(128L) == Long.valueOf(128L)));
        System.out.println("  Character 127=" + (Character.valueOf('\u007f') == Character.valueOf('\u007f'))
                + " / Character 128=" + (Character.valueOf('\u0080') == Character.valueOf('\u0080')));
        System.out.println("  Boolean=" + (Boolean.valueOf(true) == Boolean.TRUE)
                + " / Float=" + (Float.valueOf(1.0f) == Float.valueOf(1.0f))
                + " / Double=" + (Double.valueOf(1.0d) == Double.valueOf(1.0d)));

        System.out.println("③ 自动装箱就是 valueOf，拆箱就是 intValue：");
        Integer boxed = 10;
        Integer factory = Integer.valueOf(10);
        int unboxed = boxed;
        System.out.println("  Integer a=10 与 valueOf(10) 同一引用=" + (boxed == factory)
                + " / intValue()=" + boxed.intValue() + " / 拆箱结果=" + unboxed);
        System.out.println("  Integer.parseInt 返回基本类型=" + (Integer.parseInt("10") == 10)
                + " / valueOf 返回包装对象=" + Integer.valueOf("10").getClass().getSimpleName());

        System.out.println("④ 缓存上限的两种调参（独立子进程，父进程默认不变）：");
        System.out.println("  父进程 valueOf(1000)==valueOf(1000)=" + (Integer.valueOf(1000) == Integer.valueOf(1000)));
        System.out.println("  -XX:AutoBoxCacheMax=1000 → " + child(Arrays.asList("-XX:AutoBoxCacheMax=1000")));
        System.out.println("  -Djava.lang.Integer.IntegerCache.high=1000 → "
                + child(Arrays.asList("-Djava.lang.Integer.IntegerCache.high=1000")));
        System.out.println("  默认参数 → " + child(Arrays.asList()));

        System.out.println("⑤ == 与拆箱、跨类型 equals：");
        Integer five = Integer.valueOf(1000);
        System.out.println("  两个 Integer(1000) 用 == 比引用=" + (five == Integer.valueOf(1000))
                + " / 一方是 int 触发拆箱=" + (five == 1000)
                + " / equals=" + five.equals(Integer.valueOf(1000)));
        System.out.println("  Long(1).equals(Integer(1))=" + Long.valueOf(1L).equals(Integer.valueOf(1))
                + " / Integer(1).equals(Long(1))=" + Integer.valueOf(1).equals(Long.valueOf(1L)));

        System.out.println("⑥ 条件表达式的类型对齐与 NPE：");
        System.out.println("  Object k = true ? null : 1 → " + condNull());
        System.out.println("  int r = true ? (Integer)null : 0 → " + call(() -> { Integer v = null; return true ? v : 0; }));
        System.out.println("  boolean x = true ? (Boolean)null : false → " + call(() -> {
            Boolean v = null; return true ? v : false;
        }));
        System.out.println("  Integer 与 Integer 同类型给 Integer=" + call(() -> {
            Integer v = null; Integer r = true ? v : Integer.valueOf(1); return String.valueOf(r);
        }));
        System.out.println("⑦ 集合、重载与 Map.get 拆箱：");
        List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 2));
        list.remove(1);                                   // 按索引 remove(int)
        System.out.println("  remove(1) 按索引后=" + list);
        list.remove(Integer.valueOf(2));                  // 按对象 remove(Object)
        System.out.println("  remove(Integer.valueOf(2)) 按值后=" + list);
        Map<String, Integer> map = new HashMap<>();
        System.out.println("  int c = map.get(\"k\") → " + call(() -> { int c = map.get("k"); return String.valueOf(c); }));
        System.out.println("  switch(Integer) 拆箱=" + call(() -> {
            Integer v = Integer.valueOf(2); switch (v) { case 2: return "two"; default: return "other"; }
        }));

        System.out.println("⑧ 构造器弃用与 value-based 语义：");
        Constructor<Integer> ctor = Integer.class.getConstructor(int.class);
        Deprecated d = ctor.getAnnotation(Deprecated.class);
        System.out.println("  Integer(int) @Deprecated(since=" + d.since() + ", forRemoval=" + d.forRemoval() + ")"
                + " / JDK 11 里仍可构造=" + (new Integer(7).intValue() == 7));
        System.out.println("  Integer 是 final=" + java.lang.reflect.Modifier.isFinal(Integer.class.getModifiers())
                + " / 覆写 equals=" + declares(Integer.class, "equals", Object.class)
                + " / 覆写 hashCode=" + declares(Integer.class, "hashCode"));
    }

    interface Body { Object run() throws Exception; }
    static String call(Body b) {
        try { return String.valueOf(b.run()); }
        catch (Exception e) { return e.getClass().getSimpleName() + ":" + e.getMessage(); }
    }
    static Object condNull() { return true ? null : 1; }
    static boolean declares(Class<?> c, String name, Class<?>... ps) {
        try { c.getDeclaredMethod(name, ps); return true; } catch (NoSuchMethodException e) { return false; }
    }
    /** 用不同 VM 参数启动自身，读回 "child:true/false" 一行 */
    static String child(List<String> vmOpts) throws Exception {
        List<String> cmd = new ArrayList<>();
        cmd.add(System.getProperty("java.home") + File.separator + "bin" + File.separator + "java");
        cmd.addAll(vmOpts);
        cmd.addAll(Arrays.asList("-cp", System.getProperty("java.class.path"), "BoxingCacheDemo", "--cache-child"));
        Process p = new ProcessBuilder(cmd).redirectErrorStream(true).start();
        String out;
        try (java.io.InputStream in = p.getInputStream()) {
            java.io.ByteArrayOutputStream bos = new java.io.ByteArrayOutputStream();
            byte[] buf = new byte[1024]; int k;
            while ((k = in.read(buf)) != -1) bos.write(buf, 0, k);
            out = new String(bos.toByteArray(), StandardCharsets.UTF_8).trim();
        }
        p.waitFor();
        return out + " (退出码=" + p.exitValue() + ")";
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致；下列为按段归纳，完整 stdout 见高分回答逐段清单）：`① valueOf(127)==valueOf(127)=true / valueOf(128)==valueOf(128)=false / equals(128)=true`、`valueOf(-128)==valueOf(-128)=true / valueOf(-129)==valueOf(-129)=false`、`valueOf(127)==new Integer(127)=false / new Integer(127)==new Integer(127)=false`；`② Byte -128~127=true / Short=true / Long=true / Long(128)=false`、`Character 127=true / Character 128=false`、`Boolean=true / Float=false / Double=false`；`③ Integer a=10 与 valueOf(10) 同一引用=true / intValue()=10 / 拆箱结果=10`、`Integer.parseInt 返回基本类型=true / valueOf 返回包装对象=Integer`；`④ 父进程 valueOf(1000)==valueOf(1000)=false`、`-XX:AutoBoxCacheMax=1000 → child:true (退出码=0)`、`-Djava.lang.Integer.IntegerCache.high=1000 → child:true (退出码=0)`、`默认参数 → child:false (退出码=0)`；`⑤ 两个 Integer(1000) 用 == 比引用=false / 一方是 int 触发拆箱=true / equals=true`、`Long(1).equals(Integer(1))=false / Integer(1).equals(Long(1))=false`；`⑥ Object k = true ? null : 1 → null`、`int r = true ? (Integer)null : 0 → NullPointerException:null`、`boolean x = true ? (Boolean)null : false → NullPointerException:null`、`Integer 与 Integer 同类型给 Integer=null`；`⑦ remove(1) 按索引后=[1, 3, 4, 2]`、`remove(Integer.valueOf(2)) 按值后=[1, 3, 4]`、`int c = map.get("k") → NullPointerException:null`、`switch(Integer) 拆箱=two`；`⑧ Integer(int) @Deprecated(since=9, forRemoval=false) / JDK 11 里仍可构造=true`、`Integer 是 final=true / 覆写 equals=true / 覆写 hashCode=true`。逐问归因：① `valueOf` 命中 `IntegerCache.cache` 同一元素则引用相等；`128`/`-129` 越界各建新对象，而 `equals` 按 `int value` 比，故 true；`new Integer` 绕过缓存（第 2、4 题）。② `Character` 是 0~127、`Boolean` 是静态常量、`Float`/`Double` 完全不缓存（第 5 题）。③ `IntegerCache` 是**类初始化时一次性建好的静态数组**，参数必须在 JVM 启动前给；父进程已初始化完毕所以恒 false，`ProcessBuilder` 起独立子进程才能读到 `high=1000` 的新缓存，且两种参数最终都写进 saved property（第 4 题）。④ 分界是 **JLS 15.25 的结果类型**：`true ? null : 1` 的 null 是编译期 null 类型、字面量 1 装箱为 `Integer`、结果 `Integer`，不拆箱；`true ? (Integer)null : 0` 结果类型 `int`，要 `intValue()` → NPE；两支同为 `Integer` 时结果 `Integer`，可安全为 null（第 7 题）。⑤ `remove(1)` 走重载解析 `remove(int)` 删索引 1（值 2），`remove(Integer.valueOf(2))` 走 `remove(Object)` 删首个值 2；`Map.get` 的 null 赋给 `int` 是拆箱 NPE，`switch` 前也会拆箱（第 11 题）。⑥ `since="9"` 说明构造器 JDK 9 弃用，`forRemoval=false` 说明 **JEP 390（JDK 16）的 forRemoval 尚未发生**，所以 JDK 11 里仍能构造（第 9 题）。边界：本例**没有**跑 JDK 16+ 的 `-Xlint:synchronization`/`-XX:DiagnoseSyncOnValueBasedClasses`、没有跑 Valhalla 预览特性、没有做装箱微基准（受逃逸分析/JIT 影响，不作数值承诺）；④ 段的 `child:true/false` 与退出码是子进程结论，不是父进程缓存值；编译时 `uses or overrides a deprecated API` 的 note 走 stderr，不影响 stdout 逐字一致。反直觉点：**八段输出里没有一次 `System.gc()`、没有浮点耗时、没有随机对象地址，却把"缓存边界 → 八类差异 → 装箱字节码 → 启动期参数 → `==` 规则 → 条件表达式 → 重载解析 → 弃用版本线"整条主线证明完了**——面试官给一段全确定性示例，考的是能否把每个现象归到 JLS 条款、静态缓存数组与编译器插入的转换，而不是找异常栈；能同时说清"为什么调参要起子进程"与"`forRemoval=false` 意味着什么"，才与背缓存范围的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清缓存与拆箱 6 / ✅ 六问全对 + 实测输出逐条归因 + 子进程设计取舍 + 字节码坐标 + 边界诚实 10

**14. 线上"包装类 NPE / 值不对"怎么排查？【P7】**
- 高分回答：因为**这类故障多是"编译器插入的转换"而非业务判空漏了**，按症状分：**① NPE 出现在赋值/算术/比较/switch/条件表达式** → 想拆箱（`intValue()`），查 `Map.get`、RPC 反序列化缺字段、数据库 `NULL` 映射成包装类、Optional 误用；**JDK 14（JEP 358）** 的 helpful NPE 会直接指出"哪个表达式为 null"，**JDK 15 起默认开启**，JDK 14 需 `-XX:+ShowCodeDetailsInExceptionMessages`（JDK-8233014），排查时先确认版本与开关。实测（⑥⑦ 段）：`int r = true ? (Integer)null : 0 → NullPointerException:null`、`int c = map.get("k") → NullPointerException:null`；本例 JDK 11 的 NPE 消息为 `null`，正好与 15+ 的详细消息形成版本对照。**② 值/相等性不对** → `==` 比了引用（换成 `equals`/`compareTo`，注意跨类型 equals 恒 false）、`remove(1)` 按索引删了数据（第 11 题）、`Long.equals(Integer)` 型不对。**③ 同一段代码不同环境结果不同** → 检查 `-XX:AutoBoxCacheMax` 或 `-Djava.lang.Integer.IntegerCache.high`（实测 ④ 段子进程差异），别把缓存边界写进业务断言。**④ 并发隐患** → `synchronized(Integer.valueOf(1))` 命中全局缓存对象，导致不相干代码互锁（第 9 题）。工具链：`jcmd`/日志、`javap -c` 看 `valueOf`/`intValue` 插入点、`jdeprscan` 查构造器弃用、堆 dump 看短命 Integer 实例（《运行时内存区域与 OOM 调优》第 10 题）。边界：JEP 358 的详细消息**不改变 NPE 类型与栈**，只改 message；fast-throw 的预分配异常可能让反复出现的 NPE 连栈都没有（`-XX:-OmitStackTraceInFastThrow`，《异常体系与 finally》第 7 题）；`@Nullable`/`Objects.requireNonNull` 是防线不是排查工具。反直觉点：**最容易误判的不是 NPE，而是"`==` 在本地 true、线上 false"**——本地若加了 `AutoBoxCacheMax` 或数据恰好落在缓存内，测试永远发现不了；能把"缓存参数属于环境配置"写进排查清单，比逐行找判空更判 P7。
- 评分：❌ 只答"加判空" 3 / ⭕ 能分症状、说清 helpful NPE 6 / ✅ 四类症状 + JEP 358 版本开关 + 实测对照 + 缓存参数排查 + fast-throw 边界 + "环境配置" 10

**15. 热点代码里怎么在基本类型与包装类之间选型？【P6】**
- 高分回答：因为**选型的判据是"是否需要表达 null / 是否需要进泛型容器 / 是不是热点"**，四条口径：**① 能表达 null 才用包装类**（数据库可空字段、DTO、RPC 可选字段），否则基本类型有天然零值、无 NPE 面；**② 集合/泛型必须包装类**（擦除后类型参数是引用类型），但可用 `int[]`/`long[]`、原始流 `IntStream`/`LongStream`、`OptionalInt`/`OptionalLong`、专用集合库把装箱成本从热点里拿掉（第 10 题）；**③ 相等与容器 key** —— 包装类覆写 `equals`/`hashCode`（实测 ⑧ 段），可作 `HashMap` key，但要记住缓存区间外 `==` 不可靠、`equals` 跨类型 false（第 6 题）；**④ 计数与并发** —— `Map<String, Integer>` 的 `++` 是"拆箱→加→装箱"，热点可用 `LongAdder`（《CAS 与原子类》第 10 题）。实测（③ 段缓存命中零分配、⑦ 段 `List<Integer>` 里 remove/switch 的成对拆箱、⑤ 段 `Integer(1000) == 1000` 触发拆箱）分别对应三种成本形态。边界：**不要靠调大 `AutoBoxCacheMax` 做性能优化**——那是启动期一次性预分配（第 4 题），只改变"哪些值复用"，不改变泛型容器里每元素一个对象的事实；`Optional<T>` 是 value-based class，别用作字段/序列化（第 9 题）；`BigDecimal` 用于精确小数，与"包装类选型"是两条线（《浮点数与 BigDecimal》）。反直觉点：**"用包装类是为了能存 null"这句话同时是功能需求和成本来源**——有 null 就必然有拆箱 NPE 与对象分配，能表达"我接受这个代价是因为字段语义可空、且这段不在热点"，比单纯说"性能不好用 int"更贴近架构决策。
- 评分：❌ 只答"热点用 int" 3 / ⭕ 能列维度、说清 null 与泛型 6 / ✅ 四口径 + 缓存零分配/成对拆箱实测 + 原始流/专用集合 + "调大上限不是优化" + null 是成本来源 10

**16. 写进编码规约的包装类口径有哪些？【P7】**
- 高分回答：因为**绝大多数事故都来自"隐式转换"而非 API 用错**，规约六条：**① 包装类比较值一律 `equals`/`compareTo`，禁止 `==`**（除 `== null`、`Boolean` 常量判断等有明确引用语义的场景），且注意跨类型 equals 恒 false；**② 拆箱前显式判空或保证来源非空**（`Map.get`、DB/RPC 字段、Optional）；**③ 条件表达式两支类型一致**，赋值目标类型也一致，避免 JLS 15.25 的隐式拆箱（第 7 题）；**④ 集合按值删除显式传包装对象** `remove(Integer.valueOf(x))`，不依赖自动装箱选重载（第 11 题）；**⑤ 用 `valueOf`/自动装箱，不用 `new Integer`**（JDK 9 弃用、JDK 16 forRemoval，实测 ⑧ 段）；**⑥ 不对包装类实例 `synchronized`**（缓存复用 + JEP 390 的 value-based 预警），需要身份用 `Object`/`AtomicReference`。实测（①⑤⑥⑦ 段）各给一条反例证据：`new Integer(127)==new Integer(127)=false`、`Integer(1000)==Integer(1000)=false`、`int r = true ? (Integer)null : 0 → NPE`、`remove(1) 按索引后=[1, 3, 4, 2]`。边界：`== null` 是引用判断、不触发拆箱，属合规；`Boolean` 的两个静态常量使 `==` 可靠，但 JEP 390 仍不鼓励依赖身份；`Objects.equals(a,b)` 可省一层判空；序列化/RPC 字段的 `null` 语义要与数据库约束对齐。反直觉点：**规约里最值钱的不是"用 equals"，而是"别让编译器替你决定类型"**——条件表达式、重载解析、拆箱插入都是编译期动作，review 时看不出 `intValue()`；能把六条口径统一到"显式化隐式转换"这一条，比列十条禁令更能防住新场景。
- 评分：❌ 只答"用 equals" 3 / ⭕ 能列四五条、说清拆箱与重载 6 / ✅ 六条规约 + 四组实测反例 + 合规例外 + JEP 390 身份边界 + "显式化隐式转换" 10

**17. 如果让你重新设计"基本类型的对象化"，会改哪三处？【P7】**
- 高分回答：因为**现有包装类的三个代价都来自"用有身份的普通类模拟值"**，改进要对着根因：**① 去掉身份** —— 把包装类变成**无身份的 value/primitive class**（Valhalla 方向），让"值相等"与"引用相等"不再冲突，`==` 按值比较、可被内联/扁平化存储；JEP 390 的 value-based 标注与构造器 forRemoval 就是这条路的预警期（第 9 题）。**② 统一泛型** —— 让泛型能直接接基本类型（避免 `List<Integer>` 每元素一个堆对象 + 擦除后的 checkcast/拆箱），这正是 Valhalla 里"primitive classes 与泛型统一"的目标；当前工程替代是原始流/专用集合（第 10、15 题）。**③ 显式化转换** —— 把"缓存区间""隐式拆箱时机""条件表达式类型表"从编译器黑盒变成可表达、可校验的规则（在规约与 IDE 检查层面），减少 `true ? nullInteger : 0` 这类静默 NPE（第 7 题）。可保留的：`−128~127` 缓存带来的**零分配快路径**、`equals`/`hashCode` 的值语义、与既有集合/序列化生态的兼容（JEP 390 明确只是预警、不强制迁移）。实测（③ 段缓存命中零分配、⑦ 段条件表达式 NPE、⑧ 段 final + 覆写 equals/hashCode）正是前两处要改与要保留的动机。边界：这不是"重写 JDK"的提案题，考的是**能否把缺点归因到设计决策**；Valhalla 的 primitive/value classes 到 JDK 25 仍是研究与预览方向（《Java 泛型》第 18 题口径），不要把未来特性写成已交付；无身份后 `synchronized(wrapper)`、`identityHashCode` 依赖身份的代码会失效，迁移成本要认。反直觉点：**三条改进没有一条是"把缓存范围调大"或"去掉自动装箱语法糖"**——前者只挪动阈值、后者只把转换写回源码，都没碰"对象有身份"这个根因；真正的杠杆是让值的对象化不再需要身份，这也正好解释 JEP 390 为什么不直接删构造器而是先加警告。
- 评分：❌ 只答"调大缓存/取消语法糖" 3 / ⭕ 能提两三处、说清根因 6 / ✅ 三处对着根因 + 保留项 + 实测动机 + Valhalla 版本边界 + "杠杆是去掉身份" 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把装箱/缓存体系的版本演进串成一条线，标出 JEP 与形态。【P7】**
- 高分回答：**因为 `IntegerCache` 与 JLS 5.1.7/5.1.8 的转换规则从 JDK 5 到 21 未结构性重写、后续改动全落在诊断与身份语义预警上，所以**版本线要按"包装类 → 语法糖/缓存 → 弃用构造器 → 诊断/value-based → Valhalla 方向"串：主线是「**JDK 1.0 有包装类 → 5 立自动装箱与缓存 → 9 弃用构造器 → 14/16 补诊断与 value-based → Valhalla 未交付**」：**JDK 1.0** 8 个包装类作为普通 `final` 类存在，无语法糖；**JDK 5** 引入**自动装箱/拆箱**（JLS 5.1.7/5.1.8）、泛型、枚举、`Integer.valueOf` 的 `IntegerCache`（源码注释 "range [-128, 127] must be interned (JLS7 5.1.7)" 只是 JDK 7 时**更新了规范版本引用**：**JLS 3（JDK 5）5.1.7 就已规定** −128~127 的装箱同一性保证 *"It is always the case that r1 == r2"*，并非后续才 JLS 化；"常量表达式"措辞的收紧是更后续 JLS 版本的事（JDK-7190924，Fix Version 9），第 12 题引的 JLS SE 11 原文即其定型形态）；**JDK 7（JSR 334 Project Coin）** 语言层小改与 `switch` 对 String 的支持，包装类本身无结构性重写；**JDK 8** lambda/Stream，配套 `IntStream`/`LongStream`/`OptionalInt` 等**原始类型特化 API** 以规避装箱开销（第 15 题）；**JDK 9** 8 个包装类构造器标 `@Deprecated(since="9")`（JDK-8176335 release note 推荐 `valueOf`/自动装箱），同期 JEP 259 `StackWalker`、`Objects.requireNonNullElse` 等；**JDK 14（JEP 358）** Helpful NullPointerExceptions（`-XX:+ShowCodeDetailsInExceptionMessages`），**JDK 15 起默认开启**（JDK-8233014），让拆箱 NPE 的诊断信息从"只有 null"变成"哪个表达式为 null"；**JDK 16（JEP 390）** 包装类列为 value-based、构造器 **forRemoval**、`-Xlint:synchronization` 与 `-XX:DiagnoseSyncOnValueBasedClasses`（实测 ⑧ 段 JDK 11 的 `since=9, forRemoval=false` 正好卡在这两个节点之间）；**JDK 21** 虚拟线程/JEP 441 等不改动装箱模型；**Valhalla 的 primitive/value classes 与泛型统一**到 JDK 25 仍是研究与预览方向，未交付。边界：JSR 334 不是 JEP 编号；`IntegerCache` 的 `-XX:AutoBoxCacheMax` 是 HotSpot 实现参数、不是 JLS/JEP 特性；`Throwable` 体系与 `Thread.State` 六态同样从 JDK 5 起未结构性重写，可对照《AQS》第 18 题的 JDK 14 重写说明"未变"是什么量级。反直觉点：**演进的主角不是缓存数组，而是"对象身份还要不要"**——JDK 5 用缓存缓解分配、JDK 9/16 逐步劝退 `new` 与 `synchronized`、Valhalla 打算直接取消身份；能按"这次改动落在哪个类/规范条款/诊断参数"串版本线，比按年份背新 API 更能判 P7+。
- 评分：❌ 只答 JDK 5 自动装箱 3 / ⭕ 知六七节点、分清形态 6 / ✅ 完整演进线 + JEP/JSR/issue 坐标 + 实测卡点 + Valhalla 未交付 + "主角是对象身份" 10

**19. 把本指南与 String 常量池、equals/hashCode、泛型、HashMap、CAS、JMM、异常体系、Java21、运行时内存与 OOM、类加载串成体系。【P7】**
- 高分回答：主线是「**包装类把"值"变成"对象"，其余指南决定这个对象怎么比、怎么存、怎么传、怎么被回收**」：① **《String 不可变与常量池》** —— 两者都靠"复用同一引用"省分配，但 String 池是 `StringTable` 哈希 + `intern()` 两代语义，`IntegerCache` 是静态数组；JEP 254 Compact Strings、StringTableSize 版本线与 `AutoBoxCacheMax` 不是一组参数（第 8 题）。② **《equals 与 hashCode》** —— 包装类覆写二者，`Integer.equals` 类型敏感（实测 `Long(1).equals(Integer(1))=false`），缓存决定 `==` 而 equals 决定值语义；`BigDecimal` 看 scale 的"相等语义分层"同源。③ **《Java 泛型》** —— 擦除使 `List<Integer>` 元素取出时 `checkcast` + 拆箱；类型擦除、桥接方法与"装箱是编译期插入"同属 javac 的隐式转换层。④ **《HashMap》** —— 包装类可作 key（不可变 + 覆写 hashCode），`Integer.hashCode` 就是 `int value`；`HashMap` 的桶定位 `& (len-1)` 与 `IntegerCache` 的**区间偏移 `i + (-low)`**（JDK 11 源码 `IntegerCache.cache[i + (-IntegerCache.low)]`，即 `i + 128`）是两种不同索引用途——**缓存是连续区间数组，根本不做位与取模**。⑤ **《CAS 与原子类》** —— `AtomicInteger` 内部 `volatile int value` 用 `Unsafe.compareAndSetInt`，与 `Integer` 不可变 + 缓存是两条路；`LongAdder` 的 `Cell`/`@Contended` 用于共享热点计数，不是"包装类缓存"。⑥ **《JMM》** —— 包装类不可变使 `final` 域语义下的安全发布变得廉价；`volatile Integer` 是引用可见、不是值可变。⑦ **《异常体系与 finally》** —— 拆箱 NPE 是 unchecked，JEP 358 的 helpful NPE 与 JEP 390 的 value-based 预警在两份指南里共用版本线；`NumberFormatException` 属"契约违反"。⑧ **《Java21 新特性》** —— JEP 441 的 `when`/穷尽性、JEP 440 记录模式的形态错配，与本指南第 20 题"版本/形态错配"判据同构；Valhalla 在两份里都标为未交付方向。⑨ **《运行时内存区域与 OOM 调优》** —— 缓存数组与短命装箱对象都在堆上，`AutoBoxCacheMax` 是启动期一次性分配，NMT/heap dump 口径可对照。⑩ **《类加载与双亲委派》** —— `Integer` 由 Bootstrap 定义（JDK 9+ 的 `java.base` 及核心模块清单），其静态缓存随类加载器生命周期存活，与类卸载三条件直接相连。统一取舍：**本指南管"值怎么被对象化、编译器在哪插入转换"，其余指南管"对象怎么比、怎么哈希、怎么发布、怎么回收、由谁加载"**。反直觉点：**`IntegerCache` 是整套体系的交叉点，却最不该被单独背成"一个常量范围"**——它同时牵动 JLS 5.1.7 的规范下限、javac 的装箱调用、堆上静态数组的生命周期、Bootstrap 类加载器、以及 JEP 390 要取消的身份；能指出"缓存只是实现，规范与身份才是主线"，才是 P7+ 的体系视角。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清相等与哈希 6 / ✅ 十点联动 + 统一取舍 + 硬联动坐标 + "缓存只是实现" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**规范条款 + 版本 + 实现坐标 + 语义**"四元组做统一判据，四类最典型：① **结构错配** —— "IntegerCache 是常量池/Map"（实为 `Integer` 的静态 `Integer[]`，堆上、Bootstrap 加载）、"包装类缓存都在方法区"（在堆，第 8 题）、"八种包装类都缓存 -128~~127"（Character 0~~127、Boolean 常量、Float/Double 无缓存，第 5 题）；判据是回 JDK 11 `Integer.IntegerCache` 与各 `XxxCache` 源码坐标。② **语义错配** —— "`==` 比值"（两引用比引用）、"128 不相等是语言规定"（实现默认值，JLS 5.1.7 只是下限保证，第 12 题）、"三元里 NPE 是选到了 null"（是 JLS 15.25 类型对齐插入拆箱）、"`remove(1)` 会按值删"（JLS 15.12.2 三阶段先选 `remove(int)`，第 11 题）、"`valueOf` 就是 `new`"（缓存路径，第 2 题）；判据是回 JLS 5.1.7/15.21/15.25/15.12.2 与 `javap -c`。③ **版本/形态错配** —— "`new Integer` 是 JDK 16 才弃用"（9 弃用、16 forRemoval，实测 `since=9, forRemoval=false`）、"helpful NPE 是 JDK 14 默认开启"（JEP 358 在 14 需开关、15 起默认）、"JEP 390 已把包装类变成 value/primitive class"（只是预警与标注，Valhalla 未交付）、"Project Coin 有 JEP 编号"（JSR 334）；判据是核 JEP History/Status 与 `@Deprecated.since()/forRemoval()`。④ **同版误并** —— 把 JEP 259 StackWalker、JDK 14 的 AQS 重写、JDK 21 虚拟线程都算进"装箱体系的演进"（同期/同 umbrella 但不同组件）；判据是"改动是否落在包装类/JLS 5.1.7/15.25 或 javac 装箱分析"。设计口径：**状态台账（版本/坐标）+ equals 不用 == + 拆箱前判空 + 两支类型一致 + 显式 valueOf 与按值 remove + 不对包装类 synchronized**，六条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 25 的 Valhalla 状态）；`IntegerCache` 内核 JDK 5→21 未结构性重写，不要把"承载方式/身份语义要变"说成"已经变了"。反直觉点：**这四类错误没有一类是"API 用错"，全是"结构、转换时机、版本形态、组件归属记混"**——面试官追问 `==` 时真正照妖的从来不是能不能背 −128~127，而是能不能把现象钉到 JLS 条款与 `javap -c` 的 `valueOf`/`intValue`；能给出"核 JLS/JEP History + 回源码坐标 + 看字节码"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + JLS/JEP 出处 + 实测反例 + 设计六口径 + 数据截止 + "错在语义非 API" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | 八组类型与装箱动机 | P5 |  |  |
| 概念 | 2 | 缓存边界与 == / equals | P5 |  |  |
| 概念 | 3 | 装箱拆箱字节码 | P5 |  |  |
| 机制 | 4 | IntegerCache 与可调上限 | P6 |  |  |
| 机制 | 5 | 八种包装类缓存差异 | P6 |  |  |
| 机制 | 6 | == 混合规则与跨类型 equals | P6 |  |  |
| 机制 | 7 | 条件表达式与 NPE | P6 |  |  |
| 底层 | 8 | 缓存池与常量池辨析 | P7 |  |  |
| 底层 | 9 | 构造器弃用与 value-based | P7 |  |  |
| 底层 | 10 | 装箱性能账 | P7 |  |  |
| 底层 | 11 | 重载、parseInt、switch 边界 | P7 |  |  |
| 底层 | 12 | JLS 5.1.7 保证与实现自由度 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 线上 NPE / 值不对排查 | P7 |  |  |
| 实战 | 15 | 基本类型 vs 包装类选型 | P6 |  |  |
| 实战 | 16 | 编码规约六条 | P7 |  |  |
| 实战 | 17 | 重新设计对象化 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP/JSR | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 4、7、11、12、13、19 题——最能区分"会背缓存范围"和"懂转换时机、重载解析、规范下限与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| == 比较包装类的值 | ❌ 两引用比引用；一方是基本类型才触发拆箱做值比较 |
| 128 不相等是 JLS 规定 | ❌ JLS 5.1.7 只保证常量表达式落在 -128~127 等范围时 a == b；实现可缓存更多 |
| 自动装箱是运行时特性 | ❌ 编译期语法糖：`invokestatic Integer.valueOf` / `invokevirtual intValue`（javap -c 可见） |
| valueOf 等价于 new Integer | ❌ valueOf 命中 IntegerCache 复用；构造器 JDK 9 弃用、JDK 16 forRemoval |
| 八种包装类都缓存 -128~127 | ❌ Character 0~127、Boolean 静态常量、Float/Double 完全不缓存；只有 Integer 上限可调 |
| low 也能调 | ❌ IntegerCache.low = -128 固定；high = max(配置,127) 且 ≤ Integer.MAX_VALUE - 129 |
| -Djava.lang.Integer.IntegerCache.high 不生效 | ❌ JDK 11 实测与 -XX:AutoBoxCacheMax=1000 都能让 valueOf(1000) 复用（需 JVM 启动前给） |
| 调大上限是性能优化 | ❌ 类初始化时一次性分配更大数组与全部对象；只改变哪些值复用 |
| IntegerCache 是常量池 / 在方法区 | ❌ 是 Integer 的静态 Integer[]，在堆上、由 Bootstrap 加载的类强引用 |
| IntegerCache 用 & (len-1) 定位缓存 | ❌ 不做位与取模；用区间偏移 cache[i + (-low)]，& (len-1) 是 HashMap 桶定位 |
| Long(1).equals(Integer(1)) 为 true | ❌ 类型敏感，双向都是 false；数值比较先统一类型 |
| Integer == Long 会得到 false | ❌ 无适用转换，编译错误 |
| 三元 NPE 是"选到了 null" | ❌ JLS 15.25 结果类型对齐插入拆箱；两支同为 Integer 时可安全为 null |
| true ? null : 1 会 NPE | ❌ null 是编译期 null 类型，1 装箱为 Integer、结果 Integer，输出 null（实测） |
| list.remove(1) 按值删 | ❌ JLS 15.12.2 三阶段先选 remove(int)：按索引；按值用 remove(Integer.valueOf(x)) |
| Integer.parseInt 返回 Integer | ❌ 返回 int；valueOf(String) 才返回 Integer，失败抛 NumberFormatException |
| switch(Integer) 不做转换 | ❌ 编译期先拆箱（实测 switch(Integer) 拆箱=two） |
| Map.get 返回 null 赋给 int 没事 | ❌ 拆箱 NPE（实测），DB/RPC 可空字段同理 |
| new Integer 是 JDK 16 才弃用 | ❌ @Deprecated(since=9)；JEP 390 在 16 加 forRemoval 与 value-based 预警 |
| JEP 390 已把包装类变成 value class | ❌ 只是预警/标注 + 诊断参数；Valhalla 的 primitive/value classes 到 JDK 25 未交付 |
| helpful NPE 是 JDK 14 默认开启 | ❌ JEP 358 在 14 需 -XX:+ShowCodeDetailsInExceptionMessages，JDK 15 起默认 |
| synchronized(Integer.valueOf(1)) 安全 | ❌ 缓存让全局可能锁同一对象；JEP 390 的 -Xlint:synchronization 与运行时诊断会警告 |
| 缓存范围调大能减少 List<Integer> 分配 | ❌ 泛型擦除后每元素仍是堆对象；用原始流/专用集合 |
| StackWalker / AQS 重写属于装箱演进 | ❌ 分属 JDK 9 / JEP 259 与 JDK 14 JDK-8229442，改动未落在包装类或 JLS 5.1.7 |

---

> 考察逻辑：这是"值怎么被对象化"的题，**第一原理**是 `valueOf` 复用 −128~127 的缓存对象，`==` 比较引用而非值——因为自动装箱就是 `Integer.valueOf`、拆箱就是 `intValue()`，所以"值相等"与"引用相等"在包装类上被撕成两套语义；缓存让小值 `==` 偶然成立，条件表达式的数值提升又悄悄插入拆箱，于是所有坑都落在"编译器在哪一步替你做了转换"。
> 八组类型与装箱动机 → 缓存边界与 == / equals → 装箱拆箱字节码 → IntegerCache 与两种调参 → 八类缓存差异 → == 混合规则 → 条件表达式 NPE → 缓存池与常量池辨析 → 构造器弃用与 value-based → 性能四笔账 → 重载/parseInt/switch → JLS 5.1.7 下限保证 → 综合代码六问 → 线上排查 → 选型 → 编码规约 → 重新设计 → 版本演进 → 十指南体系联动 → 四类张冠李戴判据。
> 最能照妖的是 == 只比引用、128 不是语言规定、装箱是 valueOf/intValue 两条字节码、Character 从 0 起而浮点不缓存、调参必须在 JVM 启动前、三元 NPE 来自类型对齐、remove(1) 按索引、JLS 5.1.7 只是下限保证、since=9 与 forRemoval=false 两个版本事实——讲通就是 P6+；再能讲清缓存数组在堆上由 Bootstrap 类持有、JEP 390 的预警期与 Valhalla 边界、逃逸分析/标量替换对装箱成本的影响、"缓存只是实现、规范与身份才是主线"的体系划界，就是 P7+ 架构视角。