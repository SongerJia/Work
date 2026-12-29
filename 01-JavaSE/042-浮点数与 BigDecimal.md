# 浮点数与 BigDecimal 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（全表 #9 归型，主导档 P6，原有 44 个大问题之一）——不考 `BigDecimal.java` 的源码行号，而以 IEEE 754 二进制浮点、十进制标度表示、构造/舍入/比较语义与集合判重分野撑起 20 题。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`BigDecimalDemo`，编译连跑 3 次输出逐字一致；固定构造输入，不打印随 JDK 版本浮动的哈希/地址）。`javap -p -c` 位布局与舍入相关事实均在本沙盒实测核过。
> 第一原理：**二进制浮点无法精确表示十进制小数（IEEE 754），金额必须用十进制标度表示**——因为 double 的 53 位有效位是二进制的，0.1 这种十进制有限小数在二进制里是无限循环；`BigDecimal` 用「任意精度整数 + 十进制标度」绕开这个表示鸿沟，于是构造方式、舍入模式、`equals` vs `compareTo` 全都成了必考点。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 0.1+0.2≠0.3、金额不用 double、`new BigDecimal("0.1")` 优于 `new BigDecimal(0.1)`、`setScale` 要带 `RoundingMode` |
| **P6（中级）** | 讲清 `equals` 看 scale / `compareTo` 看数值、`divide` 必带舍入、八种 `RoundingMode`、scale/precision/unscaledValue、`valueOf` 缓存 |
| **P7+（高级/架构）** | 打通 IEEE 754 位布局与 ulp、内部紧凑表示、与 equals/hashCode 契约导致的 HashMap/TreeSet 判重分裂、JEP 306 与 IEEE 十进制浮点的划界、金额治理规约 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 0.1+0.2 当精度 bug、用 double 算钱）
- 第二层 4 题平均 < 7 分 → 会用 BigDecimal、解释不了 scale 与舍入
- 第三层 4 题偏低 → 不会按 IEEE 754 与契约坐标归因，上限 P6
- 第四层 5 题（尤其第 14 题综合代码、第 13 题翻车排查）→ 有无真实金额/结算经验的分水岭
- 第五层 4 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 浮点与金额基础薄弱 |
| 62~100 | 名词背诵到位、标度与舍入不清，初级 |
| 101~140 | 构造/比较/舍入/位布局扎实，P6 水平 |
| 141+ | IEEE 754 与契约归因 + 治理经验 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. `0.1 + 0.2` 为什么不是 `0.3`，这算 bug 吗？【P5】**
- 高分回答：不是 bug，是 **IEEE 754 二进制浮点的表示限制**：0.1 与 0.2 在二进制里都是无限循环小数（0.1 = 1.100110011…×2⁻⁴），double 只有 53 位有效位，存储时被舍入；两个已带误差的值相加，误差继续传播，`Double.toString` 按"最短往返表示"打出 `0.30000000000000004`。① 段实测 `0.1+0.2=0.30000000000000004 / ==0.3=false / Double.toString=0.30000000000000004（最短往返表示，非该 double 的精确十进制值）`。正确比较浮点用容差（`Math.abs(a-b) < eps`）或 `Math.ulp` 做相对误差，而不是 `==`。证据：①⑥ 段（⑥ 段 `doubleToLongBits(0.1)=0x3fb999999999999a`、指数域 1019 减偏置 1023 得 −4，与 ×2⁻⁴ 吻合）。边界：`Double.toString` 给的是**能往返回同一 double 的最短十进制串**，不是精确二进制值；该 double 的精确十进制值可用 `new BigDecimal(0.1+0.2)` 展开为 `0.3000000000000000444089209850062616169452667236328125`（本沙盒实测），① 段标签特意写 `Double.toString=` 而不是"精确十进制="；`0.1f` 的 float 版误差更大；`strictfp`/JEP 306 只约束求值严格性，不消除表示误差。
- 评分：❌ "JDK 浮点运算有 bug" 3 / ⭕ 二进制无法精确表示 0.1 6 / ✅ 加 53 位有效位、误差传播、最短往返表示与精确十进制值之分、①⑥ 段实测与容差比较/strictfp 边界 10

**2. 为什么 `double` 不能算钱，`BigDecimal` 凭什么可以？【P5】**
- 高分回答：金额要求**十进制有限小数精确可加、四舍五入可控、跨系统可复现**；double 的表示基数是 2，累加误差会随交易笔数漂移，且 `==`/`equals` 的判等口径不符合账务直觉。`BigDecimal` 用 `unscaledValue`（任意精度 `BigInteger` 或紧凑 long）+ `scale`（十进制标度）表示，即 `值 = unscaled × 10^(-scale)`，所有运算都在十进制整数上做，加减乘精确、`divide` 才需显式舍入。证据：⑧ 段 `1.2300E+3 scale=1 / precision=5 / unscaledValue=12300 / toPlainString=1230.0`；⑨ 段 `19.99 × 3 → 59.97 / 85 折后 50.97 / 结果与十进制精确值相等=true`。边界：`BigDecimal` 不是"任意精度浮点"，除不尽的除法仍要舍入；性能与内存成本高于 double，科学计算/图形仍用 double；数据库侧要配 `DECIMAL/NUMERIC`，别用 `DOUBLE`。
- 评分：❌ "BigDecimal 没有精度问题所以随便用" 3 / ⭕ 十进制表示 + 显式舍入 6 / ✅ 加标度公式、⑧⑨ 段实测、除不尽仍需舍入/DB 映射/性能边界 10

**3. 三种构造方式差在哪，哪个是陷阱？【P6】**
- 高分回答：`new BigDecimal(0.1)` 把 double 的二进制误差**原样展开**成十进制长串 `0.1000000000000000055511151231257827021181583404541015625`，是经典陷阱；`new BigDecimal("0.1")` 按字符解析十进制、精确；`BigDecimal.valueOf(0.1)` 等价于 `new BigDecimal(Double.toString(0.1))`，也精确（Javadoc 明确推荐）。整数用 `new BigDecimal(100)`/`valueOf(long)`/`BigDecimal.ONE` 等常量；`BigInteger` 也有对应构造。证据：② 段三行实测（`字符串与 valueOf 相等=true / double 构造与字符串构造相等=false`）、⑦ 段 `new BigDecimal(BigInteger.TEN)=10 / new BigDecimal(100)=100 / valueOf(1L, 2)=0.01`；⑪ 段版本台账。边界：`valueOf(double)` 依赖 `Double.toString` 的最短往返串，若上游 double 本身已带累加误差，转出来仍带误差——**根治是全程不用 double**；`new BigDecimal(char[])` 与 String 构造同族；金额从 JSON 入参进来要防 Jackson 先解析成 double。
- 评分：❌ "valueOf 和 double 构造一样" 3 / ⭕ 三种构造 + 陷阱 6 / ✅ 加 ②⑦⑪ 段实测、`valueOf = Double.toString` 路径、上游 double/Jackson 边界 10

### 第二层：核心机制【区分中级水平】

**4. `equals` 与 `compareTo` 为什么不一致？【P6】**
- 高分回答：`BigDecimal.equals` 要求**数值和 scale 都相同**（比较 `unscaledValue` 与 `scale`），`compareTo` 只按数值大小（先对齐标度再比）。故 `1.0.equals(1.00)=false` 但 `compareTo=0`，`hashCode` 也随之不同（③ 段实测）；`stripTrailingZeros()` 后两者 `equals=true`。Javadoc 明确写 "the BigDecimal class… its natural ordering is inconsistent with equals"，这正是 `Comparable` 文档允许但要求标注的情形。证据：③ 段四项实测；⑩ 段 `HashSet size=2 / TreeSet size=1 / 自然序与 equals 不一致（Javadoc 明示）致两类容器判重分裂=true`。边界：`HashSet`/`HashMap` 按 `equals`+`hashCode` 判重、`TreeSet`/`TreeMap` 按 `compareTo` 判重，所以同一组值在两类容器里个数不同（《TreeSet / TreeMap 与有序集合》）；`stripTrailingZeros` 对 `0` 有特殊行为（JDK 8 后 `0.00.stripTrailingZeros()` 的 scale 为 0），别当万能归一化；金额比较统一用 `compareTo` 或先 `setScale` 对齐。
- 评分：❌ "equals 和 compareTo 都是比数值" 3 / ⭕ equals 看 scale 6 / ✅ 加 ③⑩ 段实测、Javadoc 原话、两类容器判重分裂与 stripTrailingZeros 边界 10

**5. `setScale` 与八种 `RoundingMode` 怎么选？【P6】**
- 高分回答：`setScale(newScale, RoundingMode)` 改变标度并在必要时舍入；八种模式是 UP（远离 0）、DOWN（向 0）、CEILING（向 +∞）、FLOOR（向 −∞）、HALF_UP（四舍五入，**等距时**远离 0，如 `-1.5 → -2`；`-1.4 → -1` 是向 0 舍入）、HALF_DOWN、HALF_EVEN（银行家舍入，平分到偶数）、UNNECESSARY（断言无需舍入，否则 `ArithmeticException`）。④ 段实测 `2.345 HALF_UP=2.35 / HALF_EVEN=2.34 / 2.355 HALF_EVEN=2.36`、`-1.5 UP=-2 / CEILING=-1 / FLOOR=-2 / HALF_UP=-2`；UNNECESSARY 在 `1.20→1` 位无需舍入得"无异常"、`1.23→1` 位得 `ArithmeticException`。证据：④ 段两行；⑪ 段 `RoundingMode 枚举 @since 1.5（JDK 5 前用 BigDecimal.ROUND_* int 常量）`。边界：财务常用 HALF_UP 或按监管口径 HALF_EVEN，别默认信任系统默认；HALF_UP 对**所有负数**并非一律远离 0，只有落在两个相邻整数正中间时才按 `UP` 方向舍入（本沙盒补测 `-1.4 HALF_UP=-1 / -1.5 HALF_UP=-2 / -1.6 HALF_UP=-2`）；`new BigDecimal(double).setScale(...)` 是在错误值上舍入；`RoundingMode` 是枚举（JDK 5 起），旧代码里的 `BigDecimal.ROUND_HALF_UP` 等 int 常量仍可用但不推荐。
- 评分：❌ "setScale 一定四舍五入" 3 / ⭕ 八种模式 + UNNECESSARY 6 / ✅ 加 ④⑪ 段实测、HALF_EVEN 银行家舍入、HALF_UP 仅等距远离 0 的负数样本与旧 int 常量边界 10

**6. `divide` 为什么必须带舍入，有哪些重载？【P6】**
- 高分回答：十进制除法可能除不尽，JDK 选择**显式要求调用方决定精度与口径**而不是偷偷截断：`divide(divisor)` 遇到无限小数抛 `ArithmeticException`（不是"精确时抛"）；带 `scale + RoundingMode` 或带 `MathContext` 的重载才安全。⑤ 段实测 `1.divide(3) 抛=ArithmeticException / 给 HALF_UP 后=0.3333`。`MathContext` 把 precision 与 RoundingMode 打包，可作用于 `add`/`multiply`/`divide` 等；`divideToIntegralValue` 取整数商。证据：⑤ 段 + ④ 段 UNNECESSARY 同类"断言无需舍入"语义。边界：`1.divide(2)` 能精确不会抛，别把异常说成"调用就抛"；`divide(divisor, RoundingMode)` 保留被除数标度、`divide(divisor, scale, RoundingMode)` 指定结果标度，两者易混；`MathContext.DECIMAL64` 是 16 位精度的十进制上下文，不是 IEEE decimal64 浮点。
- 评分：❌ "divide 抛异常是 JDK bug" 3 / ⭕ 除不尽需显式舍入 6 / ✅ 加 ⑤ 段实测、MathContext/divideToIntegralValue、精确时不抛与两个 divide 重载边界 10

**7. scale / precision / unscaledValue / stripTrailingZeros 各是什么？【P6】**
- 高分回答：`值 = unscaledValue × 10^(-scale)`；`precision` 是非标度值的十进制位数（零值特例为 1）；scale 可为负（表示 ×10^|scale|）；`stripTrailingZeros` 去掉尾部零、`toPlainString` 禁用科学计数、`toString` 可能在 scale 为负或超阈值时用 `E` 记法。⑧ 段 `1.2300E+3 → scale=1 / precision=5 / unscaledValue=12300 / toPlainString=1230.0 / stripTrailingZeros=1230`。证据：⑧ 段五项实测；② 段的 `new BigDecimal(0.1)` 长串就是 unscaled 很大、scale=55 的形态。边界：`precision()` 不是"小数位数"；`stripTrailingZeros()` 会让 scale 变化从而改变 `equals` 结果（第 4 题）；`toString` 的 `E` 记法阈值随 JDK 版本调整过，序列化给前端建议 `toPlainString` 或统一 `setScale`。
- 评分：❌ "precision 是小数位数" 3 / ⭕ 标度公式 + 三个方法 6 / ✅ 加 ⑧ 段五项、负 scale、E 记法与前端序列化边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. IEEE 754 double 的位布局与 ulp 怎么读？【P7】**
- 高分回答：double 是 1 位符号 + 11 位指数（偏置 1023）+ 52 位尾数（隐含前导 1，共 53 位有效位）；`Double.doubleToLongBits(0.1)=0x3fb999999999999a`，符号位 0、指数域 1019 → 真指数 −4、尾数 `999999999999a` 的无限循环 `100110011…` 被舍入到 53 位。`Math.ulp(x)` 是相邻可表示 double 的间距，随指数变化（`ulp(1.0)=2.22E-16`、`ulp(0.1)=1.39E-17`），可作为相对容差的依据。证据：⑥ 段两行实测与台账；`Float`/`Double` 的 `MIN_VALUE`/`MAX_VALUE`/`NaN`/`POSITIVE_INFINITY`、`Math.nextUp` 同族。边界：`0.1` 的十进制精确值是 0.1，但 double 存的是近似值；`Double.toString` 打最短往返串，所以 ① 段输出 `0.30000000000000004` 是**舍入后的真实 double 值的忠实表示**，不是打印误差；`BigDecimal.doubleValue()` 反过来也可能丢精度，别拿来"验算金额"。
- 评分：❌ "double 有位布局所以能精确存 0.1" 3 / ⭕ 三段位域 + ulp 6 / ✅ 加 ⑥ 段十六进制与两个 ulp、偏置/隐含位、最短往返串与 doubleValue 边界 10

**9. `valueOf` 的小常量缓存与 `BigDecimal` 常量有哪些？【P7】**
- 高分回答：`BigDecimal.valueOf(long unscaledVal, int scale)` 有**两条**缓存路径（JDK 11 `javap -p -c java.math.BigDecimal` 可核）：① `scale == 0` 直接转 `valueOf(long)`，其中 `0<=val<=10` 命中 `ZERO_THROUGH_TEN`（`ZERO`/`ONE`…`TEN` 静态常量）；② `scale != 0 && unscaledVal == 0` 走 **`zeroValueOf(scale)`**，`0 <= scale < ZERO_SCALED_BY.length` 时返回 `ZERO_SCALED_BY[scale]` 静态零值缓存（**JDK 11 该数组长度为 16，即 scale 0..15**，静态初始化字节码 `263: bipush 16 / 265: anewarray`）；两条都不命中才 `new BigDecimal(...)`。`valueOf(double)` 走 `Double.toString` 路径，不做上述缓存判断。⑦ 段实测 `valueOf(1)==BigDecimal.ONE=true / valueOf(10)==BigDecimal.TEN=true / 11 超出缓存范围故两次调用非同一实例=true`，并补了零值边界 `valueOf(0,15) 同一实例=true / valueOf(0,16) 超出 ZERO_SCALED_BY 范围=true`。类里还有 `ZERO`/`ONE`/`TEN` 三个 public 常量（其余通过 valueOf 拿），以及 `MathContext.DECIMAL32/64/128` 等精度常量。证据：⑦ 段四项实测 + `zeroValueOf(int)`/`valueOf(long,int)`/`static{}` 字节码坐标；《Integer 缓存池与装箱拆箱》第 1 题的 `IntegerCache` 是同族"小值复用"风格但机制不同。边界：缓存是**实现细节**且 `ZERO_SCALED_BY` 长度随 JDK 版本可能调整（本沙盒 JDK 11 的 `javap`/实测为 16，不给跨版本固定值），不要依赖 `==` 判等（缓存范围外就 false），一律用 `equals` 或 `compareTo`；`BigDecimal` 不可变，共享缓存实例是安全的；`new BigDecimal("1")` 不查缓存。
- 评分：❌ "所有 valueOf 都返回同一实例" 3 / ⭕ 0~10 缓存 + 常量 6 / ✅ 加 zeroValueOf/ZERO_SCALED_BY 第二条路径、⑦ 段四项与字节码坐标、valueOf(double) 不走缓存、与 IntegerCache 划界及别用 == 边界 10

**10. `BigDecimal` 内部表示与不可变性？【P7】**
- 高分回答：JDK 11 的 `BigDecimal` 用 `BigInteger intVal`（超 long 范围时）/ `long intCompact` 紧凑表示 + `int scale` + `transient int precision` 缓存，所有"运算"都返回**新实例**（`add`/`multiply`/`setScale`/`stripTrailingZeros` 不改原对象），类语义上不可变（`Number` 子类、`Comparable<BigDecimal>`）。⑨ 段 `19.99` 与 `59.97` 全程各自是独立实例。这与《String 不可变与常量池》《java.time 日期时间 API》的值类型设计同源：不可变 + 返回新值，天然线程安全、无需防御性拷贝。证据：⑨ 段金额链 + ⑧ 段 `unscaledValue` 实测 + 《Java 值传递》第 11 题。边界：`BigDecimal` 类本身**不是 final**（有 `java.math` 的子类扩展空间，但 JDK 官方不鼓励继承），不要说成"final class"；`precision` 是派生缓存字段，不是表示的第三个维度；不可变不等于"运算不产生对象"，高频计算有 GC 成本。
- 评分：❌ "BigDecimal 是 final 且运算改自己" 3 / ⭕ 整数+标度 + 不可变 6 / ✅ 加紧凑表示/派生 precision、⑨⑧ 段证据、非 final 类与 GC 成本边界 10

**11. 与 `equals`/`hashCode` 契约的冲突如何在容器里爆发？【P7】**
- 高分回答：`Comparable` 的 Javadoc 强烈建议（非强制）自然序与 equals 一致，`BigDecimal` 明确违反：`1.0` 与 `1.00` `compareTo==0` 但 `equals=false`、`hashCode` 不同。于是 ⑩ 段 `HashSet([1.0,1.00]).size=2`（按 equals/hashCode 判重）而 `TreeSet.size=1`（按 compareTo 判重）。这在金额去重、对账、作为 Map key 时会直接产生不一致结果。治理：入库前 `setScale(2)` 或 `stripTrailingZeros` 归一化、统一 `compareTo` 判等、或改用 `String` 规范化形式作 key。证据：③⑩ 段实测 + 《equals 与 hashCode》第 1 题（相等 ⇒ 哈希相等的单向蕴含）、《TreeSet / TreeMap 与有序集合》第 3 题（有序性与判重全交给 compare）。边界：违反的是 `Comparable` 的**建议**不是 Object 的 `equals`/`hashCode` 契约（BigDecimal 自身的 equals 与 hashCode 是自洽的）；`HashMap` 与 `TreeMap` 混用同一组 key 最容易暴露；`Collections.sort` 用自然序排序时"相等"含义也与 `List.contains` 不同。
- 评分：❌ "BigDecimal 破坏了 equals/hashCode 契约" 3 / ⭕ equals 看 scale 致两类容器个数不同 6 / ✅ 加 ③⑩ 段实测、Comparable 建议 vs Object 契约、归一化治理与混用容器边界 10

### 第四层：实战应用【照妖镜区】

**12. 金额计算与跨系统治理怎么做？【P7】**
- 高分回答：五层。① **入口**：JSON/HTTP 参数用 String 接收或配置 Jackson `USE_BIG_DECIMAL_FOR_FLOATS`，避免先变 double；② **构造**：`new BigDecimal(String)` / `valueOf(long)` / 常量；③ **运算**：`add`/`multiply` 精确，`divide` 必带 `scale+RoundingMode`，每步按业务口径 `setScale` 对齐；④ **存储**：DB 用 `DECIMAL/NUMERIC` 并指定精度标度，JDBC `setBigDecimal`/`getBigDecimal`；⑤ **出口**：`toPlainString` 或统一 `setScale` 后序列化，别让 `E` 记法窜到前端。⑨ 段给出可复现的完整链。证据：⑨③⑤⑦⑫ 段 + ⑪ 段版本台账。边界：`doubleValue()`/`floatValue()` 会丢精度，只用于与遗留 API 对接；`BigDecimal` 与 `java.time` 的 `Duration`/`Period` 精度模型不同，别混用；不同语言/数据库的十进制实现（如 IEEE decimal128）舍入细节可能不同，跨系统要对账。
- 评分：❌ "全程 new BigDecimal(double) 就行" 3 / ⭕ 构造 + 除法舍入 + DB 6 / ✅ 五层齐 + ⑨③⑤⑦⑫ 段证据、doubleValue 与跨系统对账边界 10

**13. 常见翻车怎么定位？【P7】**
- 高分回答：按"表示 → 比较 → 舍入 → 容器"四步。① **数值莫名带长尾**：查是否为 `new BigDecimal(double)` 或上游 double/Jackson 已污染（② 段长串）；② **相等判断失败**：查是否用了 `equals` 而非 `compareTo`、scale 是否一致（③ 段）；③ **线上偶发 `ArithmeticException`**：查 `divide` 是否漏舍入、`UNNECESSARY` 是否遇到真需舍入的值（④⑤ 段）；④ **去重/Map 个数不对**：查 `HashMap` vs `TreeMap` 判重口径（⑩ 段）；⑤ **金额对不上**：查中间某步 `setScale` 时机与 `RoundingMode`、以及 `doubleValue` 过渡。证据：②③④⑤⑩ 段分别对应症状，⑫ 段给规约。边界：`ArithmeticException` 来自"除不尽/UNNECESSARY"，不是 JDK bug；`equals` 失败也可能是没归一化而非逻辑错；压测里 `BigDecimal` 的高对象分配率是性能问题而非精度问题。
- 评分：❌ "加 try-catch 兜住 ArithmeticException" 3 / ⭕ 想到构造与除法 6 / ✅ 五步排查 + ②③④⑤⑩⑫ 段证据、异常归因与性能/精度边界 10

**14.【综合代码题】读 `BigDecimalDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.math.*;
import java.util.*;

/** 浮点数与 BigDecimal 综合演示；JDK 11 编译运行。
 *  全部输出为确定性断言：固定构造输入，不打印随 JDK 版本浮动的哈希/地址。 */
public final class BigDecimalDemo {

    static String call(Runnable r) {
        try { r.run(); return "无异常"; }
        catch (Throwable e) { return e.getClass().getSimpleName(); }
    }

    public static void main(String[] args) {
        // ① 二进制浮点无法精确表示十进制小数
        double d = 0.1 + 0.2;
        System.out.println("① 0.1+0.2=" + d + " / ==0.3=" + (d == 0.3)
                + " / Double.toString=0.30000000000000004（最短往返表示，非该 double 的精确十进制值）");

        // ② 三种构造方式：double 构造把二进制误差原样带进来
        BigDecimal fromDouble = new BigDecimal(0.1);
        BigDecimal fromString = new BigDecimal("0.1");
        BigDecimal viaValueOf = BigDecimal.valueOf(0.1);
        System.out.println("② new BigDecimal(0.1)=" + fromDouble);
        System.out.println("② new BigDecimal(\"0.1\")=" + fromString + " / BigDecimal.valueOf(0.1)=" + viaValueOf
                + " / 字符串与 valueOf 相等=" + fromString.equals(viaValueOf)
                + " / double 构造与字符串构造相等=" + fromString.equals(fromDouble));

        // ③ equals 看 scale，compareTo 只看数值
        BigDecimal a = new BigDecimal("1.0"), b = new BigDecimal("1.00");
        System.out.println("③ 1.0.equals(1.00)=" + a.equals(b) + " / compareTo=" + a.compareTo(b)
                + " / 1.0.hashCode==1.00.hashCode=" + (a.hashCode() == b.hashCode())
                + " / stripTrailingZeros 后 equals=" + a.stripTrailingZeros().equals(b.stripTrailingZeros()));

        // ④ setScale 与 RoundingMode
        System.out.println("④ 2.345 setScale(2, HALF_UP)=" + new BigDecimal("2.345").setScale(2, RoundingMode.HALF_UP)
                + " / HALF_EVEN=" + new BigDecimal("2.345").setScale(2, RoundingMode.HALF_EVEN)
                + " / 2.355 HALF_EVEN=" + new BigDecimal("2.355").setScale(2, RoundingMode.HALF_EVEN));
        System.out.println("④ -1.5 setScale(0, UP)=" + new BigDecimal("-1.5").setScale(0, RoundingMode.UP)
                + " / CEILING=" + new BigDecimal("-1.5").setScale(0, RoundingMode.CEILING)
                + " / FLOOR=" + new BigDecimal("-1.5").setScale(0, RoundingMode.FLOOR)
                + " / HALF_UP=" + new BigDecimal("-1.5").setScale(0, RoundingMode.HALF_UP)
                + " / UNNECESSARY 无需舍入=" + call(() -> new BigDecimal("1.20").setScale(1, RoundingMode.UNNECESSARY))
                + " / UNNECESSARY 需舍入抛=" + call(() -> new BigDecimal("1.23").setScale(1, RoundingMode.UNNECESSARY)));

        // ⑤ divide 除不尽必须给舍入模式
        System.out.println("⑤ 1.divide(3) 抛=" + call(() -> BigDecimal.ONE.divide(new BigDecimal("3")))
                + " / 给 HALF_UP 后=" + BigDecimal.ONE.divide(new BigDecimal("3"), 4, RoundingMode.HALF_UP));

        // ⑥ IEEE 754 位布局与 ulp
        long bits = Double.doubleToLongBits(0.1);
        System.out.println("⑥ doubleToLongBits(0.1)=0x" + Long.toHexString(bits)
                + " / 符号位=" + (bits >>> 63) + " / 指数域(11bit)=" + ((bits >>> 52) & 0x7FF)
                + " / Math.ulp(1.0)=" + Math.ulp(1.0) + " / 0.1 的 ulp=" + Math.ulp(0.1));
        System.out.println("⑥ 0.1 的二进制是无限循环：1.100110011...×2^-4，double 只有 53 位有效位，故带截断误差");

        // ⑦ 构造方式与 valueOf 的小常量缓存
        System.out.println("⑦ BigDecimal.valueOf(1)==BigDecimal.ONE=" + (BigDecimal.valueOf(1) == BigDecimal.ONE)
                + " / valueOf(10)==BigDecimal.TEN=" + (BigDecimal.valueOf(10) == BigDecimal.TEN)
                + " / 11 超出缓存范围故两次调用非同一实例=" + (BigDecimal.valueOf(11) != BigDecimal.valueOf(11)));
        System.out.println("⑦ 零值缓存：valueOf(0,15) 同一实例=" + (BigDecimal.valueOf(0L, 15) == BigDecimal.valueOf(0L, 15))
                + " / valueOf(0,16) 超出 ZERO_SCALED_BY 范围=" + (BigDecimal.valueOf(0L, 16) != BigDecimal.valueOf(0L, 16)));
        System.out.println("⑦ new BigDecimal(BigInteger.TEN)=" + new BigDecimal(BigInteger.TEN)
                + " / new BigDecimal(100)=" + new BigDecimal(100)
                + " / valueOf(1L, 2)=" + BigDecimal.valueOf(1L, 2));

        // ⑧ 标度、精度、非标度值、去尾零与科学计数
        BigDecimal e = new BigDecimal("1.2300E+3");
        System.out.println("⑧ 1.2300E+3 scale=" + e.scale() + " / precision=" + e.precision()
                + " / unscaledValue=" + e.unscaledValue() + " / toPlainString=" + e.toPlainString()
                + " / stripTrailingZeros=" + e.stripTrailingZeros().toPlainString());

        // ⑨ 金额计算链
        BigDecimal price = new BigDecimal("19.99"), qty = new BigDecimal("3");
        BigDecimal total = price.multiply(qty).setScale(2, RoundingMode.HALF_UP);
        BigDecimal discount = total.multiply(new BigDecimal("0.85")).setScale(2, RoundingMode.HALF_UP);
        System.out.println("⑨ 单价=" + price + " × 数量=" + qty + " → 小计=" + total + " / 85 折后=" + discount
                + " / 结果与十进制精确值相等=" + (total.equals(new BigDecimal("59.97")) && discount.equals(new BigDecimal("50.97"))));

        // ⑩ 与 equals/hashCode 契约、HashMap/TreeSet 的冲突
        Set<BigDecimal> hs = new HashSet<>(), ts = new TreeSet<>();
        hs.add(new BigDecimal("1.0")); hs.add(new BigDecimal("1.00"));
        ts.add(new BigDecimal("1.0")); ts.add(new BigDecimal("1.00"));
        System.out.println("⑩ HashSet([1.0,1.00]).size=" + hs.size() + " / TreeSet.size=" + ts.size()
                + " / 自然序与 equals 不一致（Javadoc 明示）致两类容器判重分裂=" + (hs.size() != ts.size()));

        // ⑪ 版本与 API 台账（口径文本，非运行时探测）
        System.out.println("⑪ BigDecimal @since 1.1（java.math 包随 JDK 1.1 加入）；RoundingMode 枚举 @since 1.5（JDK 5 前用 BigDecimal.ROUND_* int 常量）");
        System.out.println("⑪ JEP 306（JDK 17）恢复 always-strict 浮点语义，但 double 仍是 IEEE 754 二进制浮点，不改变金额口径");
        System.out.println("⑪ IEEE 754-2008 的 decimal64/decimal128 是十进制浮点格式，Java BigDecimal 是任意精度十进制标度整数（不是 IEEE 十进制浮点）");

        // ⑫ 联动与规约台账
        System.out.println("⑫ 联动：#3 String 构造 BigDecimal、#6 装箱与缓存、#9 与 equals/hashCode 契约、#45 java.time 精度、#57 集合判重");
        System.out.println("⑫ 规约：金额一律 new BigDecimal(String) / valueOf(long) / valueOf(double 先 toString)；除法必带 scale+RoundingMode；比较用 compareTo；DB 用 DECIMAL 映射");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① 0.1+0.2=0.30000000000000004 / ==0.3=false / Double.toString=0.30000000000000004（最短往返表示，非该 double 的精确十进制值）
② new BigDecimal(0.1)=0.1000000000000000055511151231257827021181583404541015625
② new BigDecimal("0.1")=0.1 / BigDecimal.valueOf(0.1)=0.1 / 字符串与 valueOf 相等=true / double 构造与字符串构造相等=false
③ 1.0.equals(1.00)=false / compareTo=0 / 1.0.hashCode==1.00.hashCode=false / stripTrailingZeros 后 equals=true
④ 2.345 setScale(2, HALF_UP)=2.35 / HALF_EVEN=2.34 / 2.355 HALF_EVEN=2.36
④ -1.5 setScale(0, UP)=-2 / CEILING=-1 / FLOOR=-2 / HALF_UP=-2 / UNNECESSARY 无需舍入=无异常 / UNNECESSARY 需舍入抛=ArithmeticException
⑤ 1.divide(3) 抛=ArithmeticException / 给 HALF_UP 后=0.3333
⑥ doubleToLongBits(0.1)=0x3fb999999999999a / 符号位=0 / 指数域(11bit)=1019 / Math.ulp(1.0)=2.220446049250313E-16 / 0.1 的 ulp=1.3877787807814457E-17
⑥ 0.1 的二进制是无限循环：1.100110011...×2^-4，double 只有 53 位有效位，故带截断误差
⑦ BigDecimal.valueOf(1)==BigDecimal.ONE=true / valueOf(10)==BigDecimal.TEN=true / 11 超出缓存范围故两次调用非同一实例=true
⑦ 零值缓存：valueOf(0,15) 同一实例=true / valueOf(0,16) 超出 ZERO_SCALED_BY 范围=true
⑦ new BigDecimal(BigInteger.TEN)=10 / new BigDecimal(100)=100 / valueOf(1L, 2)=0.01
⑧ 1.2300E+3 scale=1 / precision=5 / unscaledValue=12300 / toPlainString=1230.0 / stripTrailingZeros=1230
⑨ 单价=19.99 × 数量=3 → 小计=59.97 / 85 折后=50.97 / 结果与十进制精确值相等=true
⑩ HashSet([1.0,1.00]).size=2 / TreeSet.size=1 / 自然序与 equals 不一致（Javadoc 明示）致两类容器判重分裂=true
⑪ BigDecimal @since 1.1（java.math 包随 JDK 1.1 加入）；RoundingMode 枚举 @since 1.5（JDK 5 前用 BigDecimal.ROUND_* int 常量）
⑪ JEP 306（JDK 17）恢复 always-strict 浮点语义，但 double 仍是 IEEE 754 二进制浮点，不改变金额口径
⑪ IEEE 754-2008 的 decimal64/decimal128 是十进制浮点格式，Java BigDecimal 是任意精度十进制标度整数（不是 IEEE 十进制浮点）
⑫ 联动：#3 String 构造 BigDecimal、#6 装箱与缓存、#9 与 equals/hashCode 契约、#45 java.time 精度、#57 集合判重
⑫ 规约：金额一律 new BigDecimal(String) / valueOf(long) / valueOf(double 先 toString)；除法必带 scale+RoundingMode；比较用 compareTo；DB 用 DECIMAL 映射
```

六问与归因：
① ① 段 `0.30000000000000004` 与 ② 段 `new BigDecimal(0.1)` 的长串是同一个原因吗？→ 是，都是 double 的二进制表示误差：前者是两个近似值相加后 `Double.toString` 的最短往返串，后者是把那个近似 double **原样展开**成十进制（scale 很大）；⑥ 段的位布局与 ulp 给出机器级依据（第 1、3、8 题）。
② ③ 段 `stripTrailingZeros 后 equals=true` 为什么不能当"通用归一化"？→ 它只去尾部零、会改 scale，且对零值有历史特例；金额场景应统一 `setScale(2)` 再比较，或一律 `compareTo`（第 4、7、11 题）。
③ ④ 段为什么给 UNNECESSARY 两个样本？→ 首版只测 `1.20→1` 位得"无异常"，标签却写"抛"，属误导性输出；补 `1.23→1` 位才拿到 `ArithmeticException`。这与 ⑤ 段 `divide` 的"除不尽才抛"是同一条原则：**异常由数据决定，标签必须跟实测对齐**（第 5、6、13 题）。
④ ⑦ 段 `11 超出缓存范围…` 与 `零值缓存：valueOf(0,15) 同一实例=true / valueOf(0,16) 超出 ZERO_SCALED_BY 范围=true` 合起来想证明什么？→ `valueOf(long,int)` 有两条独立缓存路径：`ZERO_THROUGH_TEN`（0~~10）与 `zeroValueOf(scale)` 的 `ZERO_SCALED_BY`（JDK 11 为 0..15）；两条都不命中才新建，所以 `==` 不能用来判等 BigDecimal，一律 `equals`/`compareTo`（第 9 题）。
⑤ ⑩ 段 `HashSet.size=2 / TreeSet.size=1` 的冲突从哪来？→ `equals` 看 scale、`compareTo` 看数值，Javadoc 明示自然序与 equals 不一致；`HashMap`/`HashSet` 按 equals+hashCode 判重、`TreeSet`/`TreeMap` 按 compareTo 判重（第 4、11 题）。
⑥ ⑪⑫ 段与 ①~~⑩ 段的证据性质有何不同？→ ①~⑩ 是运行时实测（含 `Double.doubleToLongBits` 位布局），⑪⑫ 是**版本、规范与规约台账**（文本口径，非运行时探测，沙盒未跑 JDK 17 的 JEP 306 或 JDBC 驱动）；示例逐行标注，不假装测过外部系统（第 12、17、19 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ①②⑥ 6 / ✅ 六问全通 + ③ 的标签/实测对齐原则 + ④ 的缓存范围 + ⑥ 的实测/台账分野 10

**15. 与已有指南怎么分工？【P7】**
- 高分回答：至少六条。①《String 不可变与常量池》：字符串构造 BigDecimal、不可变与返回新值；②《Integer 缓存池与装箱拆箱》：valueOf 小值缓存与 `==` 陷阱同族；③《equals 与 hashCode》：单向蕴含契约与 HashMap 判重；④《TreeSet / TreeMap 与有序集合》：compareTo 判重与"排序与 equals 一致"的契约后果；⑤《Java 值传递》与《class 文件结构与字节码指令集》：不可变值类型、`javap` 与位布局的证据风格；⑥《java.time 日期时间 API》《Lambda / Stream》：值类型设计、JEP 版本线口径。证据：⑫ 段联动台账 + ③⑩ 段实测 + 《Java 值传递》B 类节选 1 的字节码风格。边界：联动讲的是"十进制精确表示与不可变值语义"在不同主题的投影，不是说这些指南互相包含。
- 评分：❌ 只能举一两个 3 / ⭕ 三到四条 6 / ✅ 六条齐 + 每条给具体机制 + 语义依赖边界 10

**16. 团队金额规约怎么写才不返工？【P6】**
- 高分回答：六条。① 金额类型统一 `BigDecimal`、DB `DECIMAL`，禁用 `double`/`float`；② 构造统一 `new BigDecimal(String)`/`valueOf(long)`，禁止 `new BigDecimal(double)`；③ 比较统一 `compareTo` 或先 `setScale` 对齐，禁止 `equals` 混 scale；④ 除法必带 `scale+RoundingMode`，团队写明舍入口径（HALF_UP / HALF_EVEN）；⑤ JSON 入参用 String/`USE_BIG_DECIMAL_FOR_FLOATS`，出口 `toPlainString` 或统一标度；⑥ 作为 Map key 或去重前先归一化，别混 `HashMap` 与 `TreeMap`。证据：②③⑤⑦⑨⑩⑫ 段分别给这些规则提供实测或台账；第 13 题是违规症状清单。边界：规约是**一致性约定**，不是"IEEE 754 有缺陷"；科学计算、图形、ML 仍用 double；`MathContext.DECIMAL64` 是精度上下文不是金额默认解。
- 评分：❌ "一律 MathContext.DECIMAL64" 3 / ⭕ 三四条规约 6 / ✅ 六条齐 + 实测回指 + 科学计算例外与 DECIMAL64 边界 10

### 第五层：开放深潜【P7+ 区分度】

**17. 版本演进线怎么讲清楚？【P7】**
- 高分回答：**JDK 1.1** `java.math` 包加入 `BigDecimal`/`BigInteger`（@since 1.1），JEP 流程尚未覆盖这批改动；**JDK 5（1.5）** `RoundingMode` 枚举取代 `BigDecimal.ROUND_*` int 常量、`MathContext` 体系与泛型/注解同版；**JDK 8** `stripTrailingZeros` 对零值行为修正、`BigDecimal` 内部引入紧凑 `long` 表示等性能改进；**JDK 9（JEP 280）** 字符串拼接改 `invokedynamic`，影响的是打印/日志侧而非 BigDecimal；**JDK 17（JEP 306）** 恢复 always-strict 浮点语义，只约束 `float`/`double` 表达式求值的严格性；**JDK 21+** 无金额表示层的机制性变化。证据：⑪ 段三行台账 + ⑥ 段位布局 + ④ 段 RoundingMode 实测。边界：JEP 306 常被误读成"double 变精确了"，实际与金额口径无关；`strictfp` 是 JDK 1.2 引入的修饰符，JEP 306 让它成为默认并废弃该关键字的必要性；给"某 API 从哪版开始"必须带版本限定。
- 评分：❌ "BigDecimal 是 JDK 8 才有" 3 / ⭕ 1.1/5/17 三节点 6 / ✅ 加 @since 坐标、JEP 280/306 的正确归因、⑪ 段证据、strictfp 历史与"double 没变精确"边界 10

**18. IEEE 十进制浮点与 `BigDecimal` 怎么划界？【P7】**
- 高分回答：IEEE 754-2008 定义了 `decimal32`/`decimal64`/`decimal128` 等**十进制浮点**格式（有固定精度、指数、舍入模式与 NaN/∞），Java 没有对应的原生类型；`BigDecimal` 是「任意精度整数 + 十进制标度」，**没有固定字长、没有 NaN/∞，也没有 IEEE 的指数域**，`MathContext.DECIMAL64` 只是借用了 16 位精度 + HALF_EVEN 的**上下文**，不是 decimal64 浮点实现。⑪ 段台账明确这一点。证据：⑪ 段 + ⑧ 段 `unscaledValue=12300 / scale=1` 的整数标度形态 + ⑥ 段 double 的三段位域对照。边界：别把 `MathContext.DECIMAL64` 说成"Java 的 decimal64"；`BigDecimal` 无法表示 NaN/∞，遇到除零走 `ArithmeticException`；跨系统若对方用 IEEE decimal128，舍入与特殊值处理要额外对齐。
- 评分：❌ "MathContext.DECIMAL64 就是 IEEE decimal64" 3 / ⭕ 固定精度浮点 vs 任意精度标度 6 / ✅ 加 ⑥⑧⑪ 段证据、无 NaN/∞、除零异常与跨系统对齐边界 10

**19. JEP 306 / `strictfp` 到底改了什么？【P7】**
- 高分回答：JDK 1.2 曾允许 x87 扩展精度导致同一表达式在不同平台结果有细微差异，`strictfp` 用来强制严格 IEEE 754 求值；JEP 306（JDK 17）恢复并统一 **always-strict** 浮点语义——所有 `float`/`double` 表达式求值一律严格，`strictfp` 修饰符变得多余但保留兼容。这只约束**求值过程**，不改变 ① 段的表示误差、`Double.toString` 的最短往返串，也不改变 `BigDecimal` 的任何行为。证据：①⑥⑪ 段 + 第 17 题版本线。边界：JEP 306 不是 JEP 280，别与字符串拼接的 `invokedynamic` 混；`Math.ulp`/`Math.nextUp` 是 IEEE 754 工具方法、不受 JEP 306 改变；Valhalla/Vector API 的浮点向量化另有精度口径，不提前下结论。
- 评分：❌ "JDK 17 之后 0.1+0.2 就等于 0.3" 3 / ⭕ always-strict 求值 + strictfp 历史 6 / ✅ 加 JEP 280 划界、①⑥⑪ 段证据、求值 vs 表示与向量化边界 10

**20. 为什么概念型 P6 主导仍能问出 P7 深度？【P7】**
- 高分回答：门槛（"金额用 BigDecimal"）低，但**追问链**直通规范与架构：0.1+0.2 → IEEE 754 位布局与 ulp → 标度表示与紧凑内部 → 三种构造与 `Double.toString` → `equals` 看 scale / `compareTo` 看数值 → Javadoc 明示 natural ordering inconsistent with equals → HashMap/TreeSet 判重分裂 → 八种 RoundingMode 与 `UNNECESSARY`/`divide` → 金额治理五层与跨系统对账 → JEP 306 / IEEE decimal128 划界。考察的是**能否给出处、给位布局坐标、给反例**，而不是背一句"别用 double"。证据：第 8、11、14、18 题的坐标与实测，⑪⑫ 段台账。边界：P6 主导意味着**不考 `BigDecimal.java` 源码行号与 JIT 优化细节**（那是《class 文件结构与字节码指令集》《JIT、逃逸分析与方法内联》的活），也别把 Jackson/JDBC 实现细节当成 JDK 规范结论。
- 评分：❌ "BigDecimal 只有初级题" 3 / ⭕ 能说出两三级追问 6 / ✅ 加完整追问链、位布局/契约坐标、六问设计与概念型边界 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | 0.1+0.2 与 IEEE 754 | P5 |  |  |
| 一 | 2 | double 为何不能算钱 | P5 |  |  |
| 一 | 3 | 三种构造方式 | P6 |  |  |
| 二 | 4 | equals vs compareTo | P6 |  |  |
| 二 | 5 | setScale 与 RoundingMode | P6 |  |  |
| 二 | 6 | divide 与 UNNECESSARY | P6 |  |  |
| 二 | 7 | scale/precision/unscaledValue | P6 |  |  |
| 三 | 8 | IEEE 754 位布局与 ulp | P7 |  |  |
| 三 | 9 | valueOf 小常量缓存 | P7 |  |  |
| 三 | 10 | 内部表示与不可变性 | P7 |  |  |
| 三 | 11 | equals/hashCode 契约与容器冲突 | P7 |  |  |
| 四 | 12 | 金额计算与跨系统治理 | P7 |  |  |
| 四 | 13 | 常见翻车定位 | P7 |  |  |
| 四 | 14 | 综合代码 BigDecimalDemo 六问 | P7 |  |  |
| 四 | 15 | 六指南分工联动 | P7 |  |  |
| 四 | 16 | 团队金额规约 | P6 |  |  |
| 五 | 17 | 版本演进线 | P7 |  |  |
| 五 | 18 | IEEE 十进制浮点划界 | P7 |  |  |
| 五 | 19 | JEP 306 与 strictfp | P7 |  |  |
| 五 | 20 | 概念型 P6 主导的 P7 深度 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 3 题（`valueOf = Double.toString` 路径）、第 4 题（scale 与两类容器）、第 5/6 题（舍入与异常由数据决定）、第 8 题（位布局与 ulp）、第 14 题（六问 + 标签/实测对齐）、第 18/19 题（decimal64 与 JEP 306 划界），这七组决定 P6 → P7+ 的分水岭。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 0.1+0.2≠0.3 是 JDK 的 bug | ❌ IEEE 754 二进制浮点的表示限制；0.1 的二进制无限循环，53 位有效位截断 |
| Double.toString 打错了 | ❌ 给的是最短往返表示；① 段输出是舍入后真实 double 值的最短往返串，不是精确十进制值 |
| 0.30000000000000004 是该 double 的精确十进制值 | ❌ 只是 Double.toString 的最短往返表示；精确值是 0.3000000000000000444089209850062616169452667236328125（new BigDecimal(0.1+0.2) 实测） |
| strictfp / JEP 306 让 double 变精确 | ❌ 只统一表达式求值的严格性，不消除表示误差（第 19 题） |
| BigDecimal 是任意精度浮点 | ❌ 任意精度整数 + 十进制标度，`值 = unscaled × 10^(-scale)` |
| BigDecimal 可以随便除法不算舍入 | ❌ 除不尽必须 `scale+RoundingMode` 或 `MathContext`，否则 ArithmeticException |
| divide 一调用就抛 ArithmeticException | ❌ 只在除不尽时抛；`1.divide(2)` 精确不抛（⑤ 段） |
| new BigDecimal(0.1) 等于 0.1 | ❌ 把 double 误差原样展开成长串；用 `new BigDecimal("0.1")` 或 `valueOf(0.1)` |
| BigDecimal.valueOf(double) 与 double 构造一样 | ❌ valueOf 走 `Double.toString(0.1)` 最短往返串，精确 |
| 上游已是 double 时 valueOf 能修复 | ❌ 只能忠实转出上游已污染的近似值；根治是全程不用 double |
| equals 与 compareTo 都是比数值 | ❌ equals 看数值+scale、compareTo 只看数值；1.0 与 1.00 口径分裂（③ 段） |
| BigDecimal 破坏了 equals/hashCode 契约 | ❌ 自身契约自洽；违反的是 Comparable "自然序与 equals 一致"的建议 |
| HashSet 与 TreeSet 对同一组值个数相同 | ❌ ⑩ 段 `HashSet.size=2 / TreeSet.size=1`，判重口径不同 |
| stripTrailingZeros 是通用归一化 | ❌ 只去尾零、改 scale，对零值有历史特例；金额应统一 setScale 或 compareTo |
| precision 是小数位数 | ❌ 非标度值的十进制位数；scale 才管小数位，且可为负 |
| setScale 默认四舍五入 | ❌ 必须给 RoundingMode；八种模式含 HALF_EVEN 银行家舍入与 UNNECESSARY |
| UNNECESSARY 一定抛异常 | ❌ 无需舍入时正常返回，真需舍入才 ArithmeticException（④ 段两个样本） |
| 所有 valueOf 都返回缓存实例 | ❌ 两条路径：`ZERO_THROUGH_TEN`（0~10）+ `zeroValueOf` 的 `ZERO_SCALED_BY`（JDK 11 为 scale 0..15）；11 与 valueOf(0,16) 都新建（⑦ 段） |
| HALF_UP 对所有负数一律远离 0 | ❌ 仅等距时远离 0：-1.5 → -2，但 -1.4 → -1 是向 0 舍入 |
| 可以用 == 判等 BigDecimal | ❌ 缓存范围外失效；一律 equals（对齐 scale）或 compareTo |
| BigDecimal 是 final 类且运算改自己 | ❌ 类非 final；不可变、所有运算返回新实例，高频计算有 GC 成本 |
| MathContext.DECIMAL64 是 IEEE decimal64 | ❌ 只是 16 位精度 + HALF_EVEN 的上下文；BigDecimal 无固定字长、无 NaN/∞ |
| BigDecimal 有 NaN / 无穷大 | ❌ 没有；除零走 ArithmeticException |
| doubleValue() 可用来验算金额 | ❌ 反向也可能丢精度，只用于对接遗留 API |
| JEP 280 改了 BigDecimal 的构造 | ❌ 只改字符串拼接的 invokedynamic，与金额表示无关 |
| 金额差异加 try-catch 就行 | ❌ 按"构造→比较→舍入→容器"四步定位，异常多来自漏舍入或 scale 不齐 |

---

> 考察逻辑：这是"十进制精确表示"的题，**第一原理**是二进制浮点无法精确表示十进制小数（IEEE 754）、金额必须用十进制标度表示；这条决定了构造方式、舍入模式与全部比较/容器口径。
> 0.1+0.2 → 位布局与 ulp → 标度表示 → 三种构造 → equals/compareTo → setScale/RoundingMode → divide/UNNECESSARY → scale/precision → valueOf 缓存 → 内部紧凑表示 → 契约与容器冲突 → 金额治理五层 → 翻车四步 → 综合代码六问 → 体系联动 → 团队规约 → 版本线 → IEEE 十进制浮点划界 → JEP 306 → P6 主导的 P7 深度 → 四类判据。
> 最能照妖的是"valueOf 走 Double.toString"、"equals 看 scale 而 compareTo 看数值"、"UNNECESSARY 与 divide 的异常由数据决定"、"MathContext.DECIMAL64 不是 IEEE decimal64"、"JEP 306 没让 double 变精确"——讲通就是 P6+；再能讲清"不可变值类型与返回新值"、"Comparable 建议 vs Object 契约"的体系划界，就是 P7+ 架构视角。