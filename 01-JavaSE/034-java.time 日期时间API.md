# java.time 日期时间 API 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（全表 #45 归型）——以 API 语义、时间线划分、时区规则、格式化解析、与 JDBC/框架/序列化的边界、版本演进与选型为主；**不涉及 JDK 源码逐行流程**，`javap` 只用于核实方法归属，不考 `java.time` 实现类的字段行号。
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。
> **示例基线：JDK 11**（`JavaTimeDemo`，编译连跑 3 次输出逐字一致；全部用字面量构造时间、注入固定 `Clock`，**不依赖当前时间、默认时区与 TZDB 之外的外部状态**）。文中 JEP 编号以 OpenJDK JEP 清单为基线，版本口径截至 JDK 24。
> 第一原理：**"瞬间"与"本地日期时间"是两个不同的量**——`Instant` 是时间轴上的一个点，`LocalDateTime` 只是挂历上的一组数字，必须经 `ZoneId`/`ZoneRules` 才能互相映射；旧 API 把两者揉进一个可变的 `Date`，所以才有 1900 偏移、月份从 0、`SimpleDateFormat` 非线程安全这一串坑。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能说清旧 API 缺陷、三条时间线（Instant/LocalDateTime/ZonedDateTime）、不可变与线程安全、常用 `plus`/`with`/`of`/`now` |
| **P6（中级）** | 讲清 ZoneId/ZoneOffset/ZoneRules 与 DST gap/overlap、Duration vs Period、Temporal 五接口与 TemporalAdjusters、DateTimeFormatter 与 ResolverStyle、Clock 注入 |
| **P7+（高级/架构）** | 打通 Java 时间尺度与闰秒、JDBC 4.2 桥接、序列化/框架边界、跨时区翻车辨析、选型矩阵、TZDB 与时区数据治理、JEP 150/JSR 310 版本线与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（还在用 `Date` 存一切、以为 `LocalDateTime` 带时区）
- 第二层 4 题平均 < 7 分 → 会调 API、不懂时区规则与解析严格度
- 第三层 4 题偏低 → 不会按规范/版本坐标归因，上限 P6
- 第四层 4 题（尤其第 14 题综合代码、第 15 题线上排查）→ 有无真实跨时区/时间数据治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | 日期时间基础薄弱 |
| 56~90 | 名词背诵到位、机制不清，初级 |
| 91~126 | 时区/格式化/桥接扎实，P6 水平 |
| 127+ | 规范与 JEP 归因 + 治理经验 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. 旧 Date/Calendar/SimpleDateFormat 到底差在哪，JEP 150 的目标是什么？【P5】**
- 高分回答：三个坑同源——`Date` **可变**且把"瞬间"和"本地日历字段"揉在一起，年份从 1900 起算、月份从 0 起算，`Calendar` 状态复杂，`SimpleDateFormat` 非线程安全。JEP 150（Date & Time API）的 **Motivation（动机）段**写得很直白："The existing Java date and time classes are poor, mutable, and have unpredictable performance"；而 **Goals** 里对应的是 "Immutable implementations"、"Use relevant standards, including ISO-8601, CLDR, and BCP47"、"Be based on an explicit time-scale with a connection to UTC"（第 9 题归 Goals 正确）。目标是把 **JSR 310 / Joda-Time 经验**的参考实现整合进 JDK 8、支持 date/time/instant/time-zone 标准概念并与既有 JDK API 集成——**别把动机段的引文说成 Goals**。证据：① 段 `Date(120,0,1) 的年份偏移=2020 / 月份从 0 起=true / Date 可变=true`（`setTime` 直接改自身）。边界：JEP 150 明确"只有一份时区数据源、既有 formatter 也要支持新类"，旧 API **没有移除**、只是遗留兼容；别把 `java.time` 说成 Joda-Time 的直接拷贝（是参考实现整合）。
- 评分：❌ "Date 只是过时了" 3 / ⭕ 可变/偏移/非线程安全三坑 6 / ✅ 加 JEP 150 Motivation 原文与 Goals 口径的区分、JSR 310 与 ISO-8601/CLDR/BCP47、① 段证据与"未移除"边界 10

**2. Instant、LocalDateTime、ZonedDateTime 三条线怎么分？【P5】**
- 高分回答：`Instant` 是 UTC 时间轴上的一个**瞬间**（机器时间），`LocalDateTime` 是没有时区的挂历数字（`2020-01-01T08:00` 在东京和纽约是两个不同瞬间），`ZonedDateTime` = `LocalDateTime` + `ZoneId` + 解析后的 `ZoneOffset`，能唯一映射回 `Instant`。因为时区规则由 `ZoneRules` 提供，`LocalDateTime` 自身连"偏移"字段都不支持。证据：③ 段 `LocalDateTime 支持 OFFSET_SECONDS 字段=false`（用 `isSupported(ChronoField.OFFSET_SECONDS)` 实测，不是硬编码），`同一 LocalDateTime 在不同 ZoneId 的 Instant 不同=true`，`ZonedDateTime=2020-01-01T08:00+08:00[Asia/Shanghai]`。边界：`OffsetDateTime` 只有固定偏移、没有 ZoneId 规则（不处理 DST），`OffsetTime`/`LocalTime`/`LocalDate` 各是其中一维；③ 段的 `false` 说的是**不支持该字段**，不是"值为 0"。
- 评分：❌ "LocalDateTime 就是不带时区的 Date" 3 / ⭕ 三线与映射关系 6 / ✅ 加 ZoneRules/isSupported 证据、OffsetDateTime 划界与字段支持边界 10

**3. "不可变、线程安全"在 java.time 里具体怎么体现？【P5】**
- 高分回答：`java.time` 的**值类型主类**（`Instant`/`LocalDate`/`LocalDateTime`/`ZonedDateTime`/`Duration`/`Period`/`DateTimeFormatter` 等）均为 `final` + 字段 `final`，所有"修改"型方法（`plusDays`/`withYear`/`atZone`/`truncatedTo`）**返回新实例**，原对象不变；因为没有可变状态，实例可自由共享、作为 `Map` key 或常量，无需同步。证据：② 段 `原对象=2020-02-29 / plusYears(1)=2021-02-28 / 同一实例=false`，顺带演示闰日调整：`2020-02-29` 加一年落到 `2021-02-28`（`Period` 与 `plusYears` 的日历语义见第 5 题）。边界："主类都 final"太绝对——**`Clock`、`ZoneId` 是抽象基类（扩展点），`Temporal`/`TemporalAccessor` 是接口，`ZoneOffset` 才是 `ZoneId` 的 final 子类，`ZoneRules` 是 `final` 类而非抽象基类**（JDK 11 `javap` 可核）；`Clock` 是可注入的外部状态来源，`ZonedDateTime` 的 `ZoneRules` 随 TZDB 数据更新而变（对象不可变、规则数据可升级），这与《String 不可变与常量池》指南的不可变四层手段、以及《JMM》指南的 `final` 安全发布是同一套语义。
- 评分：❌ "线程安全因为加了 synchronized" 3 / ⭕ 返回新实例、无可变状态 6 / ✅ 加值类型 final 类/字段与扩展点归属、② 段闰日证据、String/JMM 联动与 TZDB 边界 10

### 第二层：核心机制【区分中级水平】

**4. ZoneId 与 ZoneOffset 差在哪，夏令时的 gap / overlap 怎么处理？【P6】**
- 高分回答：`ZoneOffset` 只是与 UTC 的固定秒差（`+08:00`），`ZoneId` 是带**历史与未来规则**的区域标识，`ZoneRules` 提供 `getOffset(Instant)`、DST 转换列表与 `isFixedOffset()`；所以 `ZoneOffset.ofHours(8)` 不能替代 `Asia/Shanghai`（后者历史上有过夏令时）。`LocalDateTime.atZone` 遇到 **gap**（春季跳过的本地时间）会按规则前推，遇到 **overlap**（秋季重复的本地时间）默认取较早偏移，可显式 `withEarlierOffsetAtOverlap()` / `withLaterOffsetAtOverlap()`。证据：④ 段 `America/New_York` 的 `2021-03-14 02:30` 被调整到 `03:30 / -04:00`；`2021-11-07 01:30` 早偏移 `-04:00`、晚偏移 `-05:00`，且**两者 Instant 不同**（`false`）——重复的一小时是两个不同瞬间。边界：④ 段 `ny.getRules().isFixedOffset()` 用**纽约区规则**判断并得 `false`，这句是规则探测不是硬编码（打印标签现与探测对象一致）；JDK 11 另测 `ZoneId.of("Asia/Shanghai").getRules().isFixedOffset()` 同样为 `false`——**虽现在无夏令时，规则仍含历史转换**，所以布尔结论不变；跨时区存储必须用 `Instant` 或 `ZonedDateTime`，用 `LocalDateTime` 会在 gap/overlap 丢信息。
- 评分：❌ "ZoneId 就是偏移量别名" 3 / ⭕ 规则 vs 固定偏移 + gap/overlap 6 / ✅ 加 ZoneRules 三方法、④ 段四个实测值与"两个瞬间"反直觉点 10

**5. Duration 与 Period 的边界为什么这么硬？【P6】**
- 高分回答：`Duration` 是**基于秒/纳秒的精确时间量**（适合时间轴运算），`Period` 是**基于年/月/日的日历量**（受月份长度、闰年影响）；因为 `LocalDate` 只有日期字段、不支持秒级单位，用 `Duration` 加它会抛异常，反过来 `Instant.plus(Period)` 也因缺 ZoneId 而不成立。证据：⑤ 段 `Period.between(2020-02-29, 2021-02-28) = P11M30D`、`Duration.between(... 1 小时 30 秒) = PT1H30S / toSeconds=3630`、`LocalDate.plus(Duration.ofDays(1)) 抛 UnsupportedTemporalTypeException`。边界：`Duration.ofDays(1)` 严格等于 24 小时，跨 DST 的一天可能只有 23 小时——所以"一天以后"用 `Period.ofDays(1)` 配 `ZonedDateTime` 才符合日历直觉；`Period` 的 `P11M30D` 不能简单换算成秒。
- 评分：❌ "两者都能随便 plus" 3 / ⭕ 秒/纳秒 vs 年月日 6 / ✅ 加 ⑤ 段三实测、异常名与 DST 的 23 小时边界 10

**6. TemporalAccessor / TemporalField / TemporalUnit / TemporalAdjuster / TemporalQuery 怎么分工？【P6】**
- 高分回答：`TemporalAccessor` 是只读帧（`get`/`isSupported`/`query`），`Temporal` 扩展它加 `plus`/`minus`/`with`/`until`；`ChronoField`（`DAY_OF_MONTH` 等）与 `ChronoUnit`（`DAYS` 等）是字段/单位枚举，`TemporalAdjuster` 是"按日历规则改时间"的策略，`TemporalQuery<R>` 是"从时间里提取 R"的策略。因为 `with`/`plus` 都接 `TemporalAdjuster`/`TemporalAmount`，框架扩展不靠改核心类，而靠传策略。证据：⑥ 段 `with(TemporalAdjusters.lastDayOfMonth())=2021-02-28`、`with(TemporalAdjusters.next(DayOfWeek.MONDAY))=2021-02-15`、`query(TemporalQueries.localDate())=2021-02-10`；③ 段 `isSupported(ChronoField.OFFSET_SECONDS)` 也是 `TemporalAccessor` 的能力。边界：`TemporalAdjusters` 是静态工具集，业务可自定义 `TemporalAdjuster`（如"下一个工作日"）；`TemporalQueries.precision()`/`zone()` 这类查询在字段缺失时返回 `null`，别把 `query` 当 `get` 用；**"年中第几天"是 `ChronoField.DAY_OF_YEAR`（JDK 11 实测 `2021-02-10 → 41`），不是 `TemporalQueries.localDate()`**——⑥ 段打印标签正是按这个划界改的。
- 评分：❌ 只能说出 TemporalAdjuster 3 / ⭕ 五接口分工 + with/plus/query 6 / ✅ 加 ⑥ 段三实测、自定义扩展点与 query 可空边界 10

**7. DateTimeFormatter 与 ResolverStyle：为什么 STRICT 要用 uuuu？【P6】**
- 高分回答：`DateTimeFormatter` 是不可变、线程安全的格式化器，预定义常量如 `DateTimeFormatter.ISO_LOCAL_DATE`；`ofPattern` 默认 `ResolverStyle.SMART`，会把越界字段**静默调整**（`2019-02-29` → `2019-02-28`）。切到 `STRICT` 后要求所有字段齐全且合法，而 `yyyy` 是 **year-of-era**（需要 era 才能定年），STRICT 下必须改用 `uuuu`（proleptic year）。证据：⑦ 段 `SMART 解析 2019-02-29=2019-02-28`、`STRICT 解析 2019-02-29 抛 DateTimeParseException`、`ISO_LOCAL_DATE 格式化=2021-03-05`。边界：`LENIENT` 更宽松（允许 `MonthOfYear=13` 往后滚）；`DateTimeFormatter` 不带时区，用 `format` 一个 `Instant` 会抛 `UnsupportedTemporalTypeException`，得先 `atZone`；⑧ 段的 `Clock` 注入与格式化器无关但常一起出现在测试里。
- 评分：❌ "解析格式写 yyyy 就行" 3 / ⭕ SMART/STRICT 与静默调整 6 / ✅ 加 uuuu vs year-of-era、⑦ 段三实测与 LENIENT/Instant 边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. Clock 注入解决了什么问题，精度口径怎么给？【P6】**
- 高分回答：`Clock` 把"现在"变成可替换的依赖，`LocalDate.now(clock)`/`Instant.now(clock)` 在测试里用 `Clock.fixed(...)` 得到确定值，还能用 `tickSeconds`/`tickMillis`（JDK 11 `javap java.time.Clock` 可核）把精度截断；生产用 `Clock.systemUTC()` 或 `system(ZoneId)`，避免代码里散落 `System.currentTimeMillis()`。证据：⑧ 段 `Clock.fixed 下 LocalDate.now=2021-06-01 / Instant.now(fixed)=2021-06-01T00:00:00Z`；⑩ 段 `getNano=123456789` 说明 `Instant` 有纳秒位。边界：`System.currentTimeMillis()` 只给毫秒且受系统时钟回拨影响，单调计时要用 `System.nanoTime()`（它是相对量、不是时间戳）；`Clock` 本身不保证单调，`Clock.fixed` 只是测试替身。
- 评分：❌ "测试里 sleep 一下就行" 3 / ⭕ Clock 注入 + fixed 6 / ✅ 加 tick* 方法、⑧/⑩ 段证据与 nanoTime/时钟回拨边界 10

**9. Java 时间尺度、闰秒与 Instant 的范围怎么讲才不翻车？【P7】**
- 高分回答：`java.time` 用**显式时间尺度**（JEP 150 的 Goals 写 "based on an explicit time-scale with a connection to UTC"）：一天被定义为 86400 秒，闰秒不表现为 `23:59:60`，而是由 UTC-SLS 一类方式摊到邻近秒上，因此 `Instant` 是**均匀可算**的秒/纳秒计数，不能拿它直接推闰秒公告。`Instant` 内部是 `long seconds`（相对 1970-01-01T00:00:00Z）+ `int nanos`，`getNano()` 返回 0~999,999,999，MIN/MAX 覆盖约 ±10 亿年。证据：⑩ 段 `Instant.parse("2020-01-01T00:00:00.123456789Z").getNano()=123456789`；JEP 150 目标里的 ISO-8601 / 显式时间尺度口径。边界：`Instant.parse` 要求 ISO-8601 形式，带本地偏移而无 `Z` 的字符串要 `OffsetDateTime.parse`；闰秒在 JDK 的 `Instant` 里没有第 60 秒，这正是"能安全做算术"的代价。
- 评分：❌ "java.time 支持 23:59:60" 3 / ⭕ 显式时间尺度 + 秒/纳秒结构 6 / ✅ 加 JEP 150 目标原文、⑩ 段证据、MIN/MAX 与 parse 边界 10

**10. JDBC 4.2 与 java.sql 桥接具体怎么做？【P7】**
- 高分回答：Java 8 起的 **JDBC 4.2** 允许 `PreparedStatement.setObject` / `ResultSet.getObject` 直接传 `LocalDate`/`LocalDateTime`/`LocalTime`/`OffsetDateTime` 等 java.time 类型；旧桥接方法也有 `java.sql.Timestamp.from(Instant)`、`Timestamp.toInstant()`、`java.sql.Date.valueOf(LocalDate)`、`Date.toLocalDate()`。因为 `java.sql.Timestamp` 只是 `Date` 的子类（带纳秒），来回转换要留意 `java.sql.Date` 会丢时间部分、`Time` 会丢日期部分。证据：⑨ 段 `Timestamp.from→toInstant 可逆=true`、`java.sql.Date.valueOf→toLocalDate=2020-01-02`，并明示 JDBC 4.2 条目是**口径台账、非本例运行时探测**（沙盒无 JDBC 驱动，不假装有实测）。边界：驱动/框架支持程度不一（如 Phoenix 的 JDBC 4.2 支持是后续 issue 补齐的），JPA 2.2 起才原生映射 java.time，老版本要 converter；`TIMESTAMP WITH TIME ZONE` 与 `OffsetDateTime` 的映射也看厂商。
- 评分：❌ "只能转成 java.util.Date 再存" 3 / ⭕ setObject/getObject + from/valueOf 6 / ✅ 加 JDBC 4.2 版本归属、⑨ 段两实测与"台账非实测"声明、JPA/驱动边界 10

**11. java.time 的序列化与框架边界是什么？【P7】**
- 高分回答：主类实现 `java.io.Serializable`，所以能进 JDK 序列化与很多 RPC/缓存框架；但**默认 Jackson 不认识 java.time**，不加 `jackson-datatype-jsr310` / 注册 `JavaTimeModule`，`LocalDateTime` 会被当普通 bean 序列化成一堆字段（`year`/`month`/...）或报错，加上模块后又受 `WRITE_DATES_AS_TIMESTAMPS` 影响在数组/时间戳之间切换。证据：⑪ 段 `java.time 类实现 Serializable=true`（`instanceof java.io.Serializable` 真实探测），并明确 Jackson 那行是**口径台账**。边界：《序列化》指南的 `serialVersionUID`、构造器不执行、`readObject` 回调等规则对 `java.time` 主类同样适用，但主类没有自定义字段可篡改；"实现 Serializable"≠"任何框架都自动正确"，跨语言/跨版本仍建议用 ISO-8601 字符串或 `Instant` 的 epoch 数值并显式约定时区。
- 评分：❌ "Serializable 就等于框架通吃" 3 / ⭕ JavaTimeModule 与序列化差异 6 / ✅ 加 ⑪ 段探测/台账分野、《序列化》规则联动与跨语言约定边界 10

### 第四层：实战应用【照妖镜区】

**12. 四类常见翻车分别错在哪？【P7】**
- 高分回答：① 用 `LocalDateTime` 存"下单时间"——跨时区/跨 DST 无法还原瞬间，应存 `Instant` 或带 `ZoneId` 的 `ZonedDateTime`；② 用 `ZoneOffset.ofHours(8)` 当 `Asia/Shanghai`——丢历史规则，④ 段 `isFixedOffset=false` 已提示区域规则不是固定偏移；③ 依赖 `SMART` 静默纠正非法日期（⑦ 段 `2019-02-29→2019-02-28`），把用户输入悄悄改了；④ 用 `LocalDateTime` 直接 `atZone` 后不做 gap/overlap 裁决（④ 段 02:30 → 03:30）。因为"瞬间"与"挂历数字"必须先分清（第一原理），这四类本质是同一个错误的四种外观。边界：`OffsetDateTime` 适合"只需要固定偏移"的日志/外部协议，但**不处理 DST**；生日/纪念日这类"无时区的日期"用 `LocalDate` 才对，不是所有场景都要 `Instant`。
- 评分：❌ 只说出"要用 Instant" 3 / ⭕ 两三类 + 原因 6 / ✅ 四类齐 + 第一原理归因 + ④/⑦ 段坐标与 LocalDate/OffsetDateTime 边界 10

**13. 给一个选型矩阵：时间戳、生日、跨时区排期、日志、定时任务各用什么？【P7】**
- 高分回答：按"是不是瞬间 / 要不要规则 / 要不要展示"三维切：**存储与传输的绝对时刻** → `Instant`（或 `long` epoch + 明确单位）；**生日/纪念日/到期日** → `LocalDate`（无时区、无时间）；**跨时区会议排期** → `ZonedDateTime`（带 `ZoneId` 才会在 DST 变化后仍指同一墙钟时间）+ 必要时另存 `Instant`；**日志/协议里只需偏移** → `OffsetDateTime` 或 `DateTimeFormatter.ISO_OFFSET_DATE_TIME`；**定时任务** → `Clock` 注入 + `Duration`/`Period` 计算，避免系统时钟回拨。证据：③ 段"同一 LocalDateTime 在不同 ZoneId 的 Instant 不同"、⑤ 段 Duration/Period 分野、⑧ 段 `Clock.fixed`。边界：矩阵是**语义选型**，与《运行时内存区域与 OOM 调优》的容器时区、`TZ` 环境变量无关；`Chronology`/`ChronoLocalDate` 支持非 ISO 历法（JEP 150 的 "limited set of calendar systems"），业务没要求别自作聪明用 `JapaneseDate`。
- 评分：❌ 一律用 LocalDateTime 3 / ⭕ 三到四类选型 6 / ✅ 五类齐 + 三维切分 + 三处实测回指与非 ISO 历法边界 10

**14.【综合代码题】读 `JavaTimeDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.time.*;
import java.time.format.*;
import java.time.temporal.*;
import java.util.*;

/** java.time 综合演示；JDK 11 编译运行，输出全部确定性，不依赖 System.currentTimeMillis / 默认时区。 */
public class JavaTimeDemo {

    static String call(Runnable r) {
        try { r.run(); return "无异常"; }
        catch (Exception e) { return e.getClass().getSimpleName(); }
    }

    public static void main(String[] args) {
        // ① 旧 API 的三个经典缺陷（用字面量构造，不依赖当前时间）
        @SuppressWarnings("deprecation")
        Date legacy = new Date(120, 0, 1);   // 年份 = 1900 + 120，月份 0 = 一月
        Calendar cal = Calendar.getInstance(TimeZone.getTimeZone("UTC"));
        cal.clear(); cal.set(2020, Calendar.JANUARY, 1);
        long t0 = legacy.getTime();
        legacy.setTime(t0 + 1000);   // 直接改自身，证明可变
        System.out.println("① Date(120,0,1) 的年份偏移=" + (legacy.getYear() + 1900)
                + " / 月份从 0 起=" + (legacy.getMonth() == 0) + " / Date 可变=" + (legacy.getTime() != t0));
        System.out.println("① Calendar.JANUARY 常量值=" + Calendar.JANUARY + " / cal .getTimeInMillis=" + cal.getTimeInMillis());

        // ② 不可变：每个"修改"都返回新实例
        LocalDate d = LocalDate.of(2020, 2, 29);
        LocalDate d2 = d.plusYears(1);
        System.out.println("② 原对象=" + d + " / plusYears(1)=" + d2 + " / 同一实例=" + (d == d2));

        // ③ 三条时间线：Instant（机器时间）/ LocalDateTime（无时区）/ ZonedDateTime（带 ZoneId）
        Instant ins = Instant.parse("2020-01-01T00:00:00Z");
        LocalDateTime ldt = LocalDateTime.of(2020, 1, 1, 8, 0);
        ZonedDateTime zdt = ZonedDateTime.of(ldt, ZoneId.of("Asia/Shanghai"));
        System.out.println("③ Instant=" + ins + " / LocalDateTime 支持 OFFSET_SECONDS 字段=" + ldt.isSupported(ChronoField.OFFSET_SECONDS)
                + " / ZonedDateTime=" + zdt);
        System.out.println("③ 同一 LocalDateTime 在不同 ZoneId 的 Instant 不同="
                + !ldt.atZone(ZoneId.of("Asia/Shanghai")).toInstant().equals(ldt.atZone(ZoneId.of("UTC")).toInstant()));

        // ④ ZoneId / ZoneOffset 与 DST gap / overlap
        ZoneId ny = ZoneId.of("America/New_York");
        LocalDateTime gap = LocalDateTime.of(2021, 3, 14, 2, 30);
        ZonedDateTime gapResolved = gap.atZone(ny);
        LocalDateTime overlap = LocalDateTime.of(2021, 11, 7, 1, 30);
        ZonedDateTime early = overlap.atZone(ny).withEarlierOffsetAtOverlap();
        ZonedDateTime late = overlap.atZone(ny).withLaterOffsetAtOverlap();
        System.out.println("④ gap 02:30 被调整到=" + gapResolved.toLocalTime() + " / 偏移=" + gapResolved.getOffset());
        System.out.println("④ overlap 早偏移=" + early.getOffset() + " 晚偏移=" + late.getOffset()
                + " / 两者 Instant 相同=" + early.toInstant().equals(late.toInstant()));
        System.out.println("④ ZoneOffset.ofHours(8)=" + ZoneOffset.ofHours(8)
                + " / America/New_York 当前规则是固定偏移吗=" + (ny.getRules().isFixedOffset()));

        // ⑤ Duration（基于秒/纳秒）vs Period（基于日历日期）
        Period p = Period.between(LocalDate.of(2020, 2, 29), LocalDate.of(2021, 2, 28));
        Duration du = Duration.between(Instant.parse("2020-01-01T00:00:00Z"), Instant.parse("2020-01-01T01:00:30Z"));
        System.out.println("⑤ Period=" + p + " / Duration=" + du + " / Duration.toSeconds=" + du.getSeconds());
        System.out.println("⑤ LocalDate.plus(Duration.ofDays(1)) 抛=" + call(() -> LocalDate.of(2020,1,1).plus(Duration.ofDays(1))));

        // ⑥ TemporalAdjuster / TemporalField
        LocalDate base = LocalDate.of(2021, 2, 10);
        System.out.println("⑥ 月末=" + base.with(TemporalAdjusters.lastDayOfMonth())
                + " / 下个周一=" + base.with(TemporalAdjusters.next(DayOfWeek.MONDAY))
                + " / localDate() 查询=" + base.query(TemporalQueries.localDate()));

        // ⑦ DateTimeFormatter 与 ResolverStyle：yyyy 需要 era，STRICT 要用 uuuu
        DateTimeFormatter smart = DateTimeFormatter.ofPattern("yyyy-MM-dd");
        DateTimeFormatter strict = DateTimeFormatter.ofPattern("uuuu-MM-dd")
                .withResolverStyle(ResolverStyle.STRICT);
        System.out.println("⑦ SMART 解析 2019-02-29=" + LocalDate.parse("2019-02-29", smart));
        System.out.println("⑦ STRICT 解析 2019-02-29 抛=" + call(() -> LocalDate.parse("2019-02-29", strict)));
        System.out.println("⑦ 预定义常量 ISO_LOCAL_DATE 格式化=" + DateTimeFormatter.ISO_LOCAL_DATE.format(LocalDate.of(2021, 3, 5)));

        // ⑧ Clock 注入：让"当前时间"可测
        Clock fixed = Clock.fixed(Instant.parse("2021-06-01T00:00:00Z"), ZoneId.of("UTC"));
        System.out.println("⑧ Clock.fixed 下 LocalDate.now=" + LocalDate.now(fixed)
                + " / Instant.now(fixed)=" + Instant.now(fixed));

        // ⑨ JDBC 4.2 / java.sql 桥接
        java.sql.Timestamp ts = java.sql.Timestamp.from(ins);
        java.sql.Date sd = java.sql.Date.valueOf(LocalDate.of(2020, 1, 2));
        System.out.println("⑨ Timestamp.from→toInstant 可逆=" + ts.toInstant().equals(ins)
                + " / java.sql.Date.valueOf→toLocalDate=" + sd.toLocalDate());
        System.out.println("⑨ JDBC 4.2（Java 8 起）支持 setObject/getObject 直接传 java.time 类型：口径台账，非本例运行时探测");

        // ⑩ 精度与 Java 时间尺度
        Instant nano = Instant.parse("2020-01-01T00:00:00.123456789Z");
        System.out.println("⑩ getNano=" + nano.getNano() + " / Instant 纳秒位，currentTimeMillis 仅毫秒位（文本口径）");

        // ⑪ 序列化与框架边界（文本台账）
        System.out.println("⑪ java.time 类实现 Serializable=" + (nano instanceof java.io.Serializable));
        System.out.println("⑪ Jackson 需 jackson-datatype-jsr310 / JavaTimeModule，否则 LocalDateTime 序列化成 bean 属性：口径台账");

        // ⑫ 版本台账
        System.out.println("⑫ JDK 8：JEP 150 / JSR 310 引入 java.time（不可变、ISO-8601/CLDR/BCP47），同期的 JDBC 4.2 打通映射");
        System.out.println("⑫ JDK 9：补 LocalDate.ofInstant / Clock.tickMillis 等细粒度方法（JDK 11 javap 可核）；JEP 261 模块化后 java.time 由 java.base 导出");
        System.out.println("⑫ 旧 Date/Calendar/SimpleDateFormat 未被移除，属遗留兼容，新代码一律用 java.time");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① Date(120,0,1) 的年份偏移=2020 / 月份从 0 起=true / Date 可变=true
① Calendar.JANUARY 常量值=0 / cal .getTimeInMillis=1577836800000
② 原对象=2020-02-29 / plusYears(1)=2021-02-28 / 同一实例=false
③ Instant=2020-01-01T00:00:00Z / LocalDateTime 支持 OFFSET_SECONDS 字段=false / ZonedDateTime=2020-01-01T08:00+08:00[Asia/Shanghai]
③ 同一 LocalDateTime 在不同 ZoneId 的 Instant 不同=true
④ gap 02:30 被调整到=03:30 / 偏移=-04:00
④ overlap 早偏移=-04:00 晚偏移=-05:00 / 两者 Instant 相同=false
④ ZoneOffset.ofHours(8)=+08:00 / America/New_York 当前规则是固定偏移吗=false
⑤ Period=P11M30D / Duration=PT1H30S / Duration.toSeconds=3630
⑤ LocalDate.plus(Duration.ofDays(1)) 抛=UnsupportedTemporalTypeException
⑥ 月末=2021-02-28 / 下个周一=2021-02-15 / localDate() 查询=2021-02-10
⑦ SMART 解析 2019-02-29=2019-02-28
⑦ STRICT 解析 2019-02-29 抛=DateTimeParseException
⑦ 预定义常量 ISO_LOCAL_DATE 格式化=2021-03-05
⑧ Clock.fixed 下 LocalDate.now=2021-06-01 / Instant.now(fixed)=2021-06-01T00:00:00Z
⑨ Timestamp.from→toInstant 可逆=true / java.sql.Date.valueOf→toLocalDate=2020-01-02
⑨ JDBC 4.2（Java 8 起）支持 setObject/getObject 直接传 java.time 类型：口径台账，非本例运行时探测
⑩ getNano=123456789 / Instant 纳秒位，currentTimeMillis 仅毫秒位（文本口径）
⑪ java.time 类实现 Serializable=true
⑪ Jackson 需 jackson-datatype-jsr310 / JavaTimeModule，否则 LocalDateTime 序列化成 bean 属性：口径台账
⑫ JDK 8：JEP 150 / JSR 310 引入 java.time（不可变、ISO-8601/CLDR/BCP47），同期的 JDBC 4.2 打通映射
⑫ JDK 9：补 LocalDate.ofInstant / Clock.tickMillis 等细粒度方法（JDK 11 javap 可核）；JEP 261 模块化后 java.time 由 java.base 导出
⑫ 旧 Date/Calendar/SimpleDateFormat 未被移除，属遗留兼容，新代码一律用 java.time
```

六问与归因：
① 为什么 `Date(120,0,1)` 的年份要 `+1900`、月份是 `0`，而 `Calendar.JANUARY=0`？→ 旧 API 的 1900 偏移与 0 基月份；`setTime` 后 `Date 可变=true` 直接证伪"Date 不可变"（第 1 题）。
② `plusYears(1)` 为什么从 `2020-02-29` 落到 `2021-02-28`？→ 不可变 + 日历语义，返回新实例 `同一实例=false`（第 3、5 题）。
③ ③ 段为什么用 `isSupported(ChronoField.OFFSET_SECONDS)` 而不是打印一句"不含时区"？→ 首版是硬编码文案，换成真实 API 探测才是可复核证据；同一 `LocalDateTime` 在两个 `ZoneId` 下 `Instant` 不同（第 2、6 题）。
④ gap 为什么被推到 03:30，overlap 的两个偏移为什么 `Instant 相同=false`？→ `ZoneRules` 的 DST 转换；重复的一小时是两个不同瞬间，`withEarlier/LaterOffsetAtOverlap` 是显式裁决（第 4 题）。
⑤ `SMART` 把 `2019-02-29` 解析成 `2019-02-28`，`STRICT` 为什么抛异常？→ 静默调整 vs 严格校验，`uuuu` 是 proleptic year（第 7 题）。
⑥ ⑨/⑪/⑫ 段哪些是"口径台账"、哪些是运行时实测？→ `Timestamp.from`/`valueOf`、`Serializable` 探测是实测；JDBC 4.2 的 setObject/getObject、Jackson 模块、版本演进线是**台账**，示例明确标注，不假装沙盒里有驱动和 Jackson（第 10、11、16 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ①②⑤ 6 / ✅ 六问全通 + ③ 的硬编码→API 探测修正 + ⑥ 的实测/台账分野 10

**15. 线上时区/时间数据错乱，排查路径是什么？【P7】**
- 高分回答：分四层：**进程层**看默认时区（`user.timezone`、`TZ`、容器镜像 `/etc/localtime`），别让代码依赖隐式默认值，一律显式 `ZoneId`/`Clock`；**数据层**看 TZDB 版本（`ZoneRulesProvider` 加载的规则随 JDK 更新，各国夏令时政策变更需要升级 JDK 或 `tzdb.dat`），同一批历史时间在新旧 TZDB 上 `getOffset` 可能不同；**存储层**看是否把 `LocalDateTime` 当时间戳落库（第 12 题）；**展示层**看 `DateTimeFormatter` 是否带 `withZone` 与 `Locale`。证据：④ 段规则探测与 ③ 段"同一 LocalDateTime 不同 ZoneId 得不同 Instant"；JEP 150 明确 "only one source of time-zone data in the JDK"。边界：`ZoneRulesProvider` 是可扩展 SPI（《类加载与双亲委派》指南的 SPI/TCCL 同源），但自定义 provider 会让"同一 ZoneId 在不同环境结果不同"，生产通常禁用；容器里 `availableProcessors()` 的错配（《Lambda 与 Stream》第 9 题）与时区无关，别混为一谈。
- 评分：❌ "统一用 UTC 字符串就完了" 3 / ⭕ 想到默认时区与 TZDB 6 / ✅ 四层排查 + JEP 150 单一数据源口径 + SPI/容器边界 10

### 第五层：开放深潜【P7+ 区分度】

**16. 把 java.time 的版本演进线讲清楚（含 JEP / JSR 与形态）。【P7】**
- 高分回答：**JDK 8** 是主干：JEP 150（Date & Time API）把 **JSR 310** 参考实现整合进 JDK 8，同期的 **JDBC 4.2**（Java 8 内置的 JDBC 维护版）打通 `setObject`/`getObject` 的 java.time 映射，JEP 150 的 **Goals** 要求 ISO-8601/CLDR/BCP47 与显式时间尺度，而 **Description** 段另明确 "there should be only one source of time-zone data in the JDK"（不是 Goals 条目）。**JDK 9** 补细粒度方法（`LocalDate.ofInstant`、`Clock.tickMillis` 等，JDK 11 `javap` 可核），JEP 261 模块化后 `java.time` 由 `java.base` 导出（不再是独立模块）。**之后**没有结构性重写：JEP 431 序列集合、虚拟线程、record 等都不改这套 API 的形态。证据：⑫ 段四行台账；JEP 150 页面 "integrate the JSR 310 reference implementation into JDK 8"。边界：Joda-Time 是**前身/灵感来源**不是 JDK 内的模块（JEP 150 原文 "based on the Joda-Time project"）；旧 `Date`/`Calendar`/`SimpleDateFormat` 至今未移除，只是遗留兼容；JDBC 4.3 属 Java 9，但对时间类型没有相关变更（见 OpenJDK 相关 issue 口径）。
- 评分：❌ "JDK 8 随便加了个新包" 3 / ⭕ JEP 150/JSR 310 + JDBC 4.2 6 / ✅ 加 JEP 150 Goals 与 Description 归属的区分、JDK 9 细粒度方法与 javap 坐标、java.base 归属、Joda-Time/未移除边界 10

**17. java.time 与已有指南的联动主线怎么串？【P7】**
- 高分回答：至少六条。①《String 不可变与常量池》：值类型主类 `final` 类 + `final` 字段的不可变四层手段同源，`DateTimeFormatter` 也不可变线程安全；②《JMM》：`final` 字段的安全发布语义，让不可变实例跨线程共享无需同步；③《equals 与 hashCode》：java.time 是**值语义**，`2020-01-01` 的两个 `LocalDate` 相等可安全作 key，与《String不可变与常量池》的 `==`/equals 分层呼应；④《序列化》：`Serializable` 与 `readObject`/`serialVersionUID` 规则、以及第 11 题的框架边界；⑤《类加载与双亲委派》：`ZoneRulesProvider` 是 SPI、时区数据由 JDK 单一数据源提供，与 TCCL 破坏委派的动因同源；⑥《Java21 新特性》/《运行时内存区域与 OOM 调优》：record/文本块不影响本 API，容器的默认时区是部署层问题。边界：联动讲的是语义与部署依赖，不要为了凑联动把《Integer 缓存池与装箱拆箱》的缓存或《虚拟线程与结构化并发》的调度硬拉进来——本示例 ⑫ 段写"JEP 431 等不影响本 API 形态"正是这种划界。
- 评分：❌ 只能举一两个 3 / ⭕ 四到五条 6 / ✅ 六条齐 + 每条给具体机制 + 反向划界 10

**18. 团队时间规约怎么写才不返工？【P7】**
- 高分回答：六条可落地：① 存储/传输绝对时刻一律 `Instant`（或明确单位的 epoch），展示时才 `atZone`；② 禁止隐式默认时区，统一显式 `ZoneId`/注入 `Clock`；③ 用户输入解析用 `STRICT` + `uuuu`，不让 SMART 静默改日期；④ 生日/到期日用 `LocalDate`，排期用 `ZonedDateTime` 并显式处理 DST gap/overlap；⑤ 框架侧注册 `JavaTimeModule`、JDBC 侧确认驱动支持 4.2，跨语言用 ISO-8601 字符串并带偏移；⑥ 测试用 `Clock.fixed`，不 `sleep`、不依赖 `System.currentTimeMillis()`。证据：③/④/⑦/⑧ 段分别给这六条提供可复现实测；第 12、13、15 题是违规后的典型症状。边界：规约是**一致性约定**，不是"java.time 有缺陷"；遗留 `Date` 接口在边界处用 `Timestamp.from/toInstant` 桥接即可，不必全量重写。
- 评分：❌ "统一用 LocalDateTime" 3 / ⭕ 三四条规约 6 / ✅ 六条齐 + 实测回指 + 遗留桥接边界 10

## 三、面试打分记录表（满分 180）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | 旧 API 缺陷与 JEP 150 动机/目标 | P5 |  |  |
| 一 | 2 | 三条时间线 | P5 |  |  |
| 一 | 3 | 不可变与线程安全 | P5 |  |  |
| 二 | 4 | ZoneId/ZoneOffset 与 DST gap/overlap | P6 |  |  |
| 二 | 5 | Duration vs Period | P6 |  |  |
| 二 | 6 | Temporal 五接口与 Adjusters | P6 |  |  |
| 二 | 7 | DateTimeFormatter 与 ResolverStyle | P6 |  |  |
| 三 | 8 | Clock 注入与精度口径 | P6 |  |  |
| 三 | 9 | Java 时间尺度、闰秒与 Instant 范围 | P7 |  |  |
| 三 | 10 | JDBC 4.2 / java.sql 桥接 | P7 |  |  |
| 三 | 11 | 序列化与框架边界 | P7 |  |  |
| 四 | 12 | 四类常见翻车辨析 | P7 |  |  |
| 四 | 13 | 五类场景选型矩阵 | P7 |  |  |
| 四 | 14 | 综合代码 JavaTimeDemo 六问 | P7 |  |  |
| 四 | 15 | 线上时区/TZDB 排查 | P7 |  |  |
| 五 | 16 | 版本演进线（JEP 150 / JSR 310 / JDBC 4.2） | P7 |  |  |
| 五 | 17 | 六指南体系联动 | P7 |  |  |
| 五 | 18 | 团队时间规约 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 4 题（gap/overlap 与"两个瞬间"）、第 7 题（SMART 静默调整 + uuuu）、第 10 题（JDBC 4.2 与实测/台账分野）、第 12 题（四类翻车同一根因）、第 14 题（六问 + ③ 硬编码→API 探测修正），这五题决定 P6 → P7+ 的分水岭。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| Date 只是"过时"、没什么硬伤 | ❌ 可变、年份 1900 偏移、月份从 0 起、SimpleDateFormat 非线程安全；JEP 150 Motivation 原文称其 "poor, mutable" |
| "poor, mutable" 是 JEP 150 的 Goals | ❌ 出自 Motivation 段；Goals 里是 "Immutable implementations" 与 ISO-8601/CLDR/BCP47；"只有一份时区数据源" 出自 Description 段 |
| JEP 150 把旧 Date/Calendar 删除了 | ❌ 只整合 JSR 310 参考实现进 JDK 8；旧 API 至今未移除，属遗留兼容 |
| java.time 是 Joda-Time 的直接拷贝 | ❌ 基于 Joda-Time 项目经验、整合 JSR 310 RI，并遵循 ISO-8601/CLDR/BCP47 |
| LocalDateTime 带时区/能映射回瞬间 | ❌ 只是挂历数字；③ 段 isSupported(OFFSET_SECONDS)=false，同一值在不同 ZoneId 下 Instant 不同 |
| OffsetDateTime 等价于 ZonedDateTime | ❌ 只有固定偏移、无 ZoneId 规则，不处理 DST |
| 不可变是因为加了 synchronized | ❌ 值类型主类 final 类/字段 + 所有 plus/with 返回新实例；② 段同一实例=false；Clock/ZoneId 是抽象扩展点，ZoneRules 是 final 类 |
| java.time 所有主类都是 final | ❌ 值类型主类（Instant/LocalDate/ZonedDateTime/Duration/Period/DateTimeFormatter 等）是 final；Clock/ZoneId 是抽象基类，Temporal 系是接口，ZoneOffset 是 ZoneId 的 final 子类 |
| ZoneOffset.ofHours(8) 可以替代 Asia/Shanghai | ❌ ZoneId 有历史与未来 ZoneRules；④ 段以纽约规则实测 isFixedOffset=false，上海规则实测同样 false（含历史转换） |
| DST gap 的本地时间会原样保留 | ❌ 2021-03-14 02:30 被 atZone 调整到 03:30 / -04:00 |
| overlap 的早晚偏移是同一个瞬间 | ❌ ④ 段两者 Instant 相同=false；重复的一小时是两个不同瞬间 |
| Duration.ofDays(1) 永远等于日历上的一天 | ❌ 严格 24 小时；跨 DST 可能 23 小时，日历"一天以后"用 Period 配 ZoneId |
| LocalDate 能 plus 一个 Duration | ❌ 只有日期字段，⑤ 段抛 UnsupportedTemporalTypeException |
| Period 可以直接换算成秒数 | ❌ 年月日是日历量，⑤ 段 P11M30D 无固定秒数 |
| TemporalAdjuster 是接口之一、不能自定义 | ❌ 是策略接口，业务可写"下一个工作日"；TemporalQueries 的 query 可能返回 null |
| TemporalQueries.localDate() 返回"年中第几天" | ❌ 返回 LocalDate 本身（⑥ 段 2021-02-10）；年中第几天是 ChronoField.DAY_OF_YEAR（实测 41） |
| 解析格式写 yyyy 总没错 | ❌ yyyy 是 year-of-era，STRICT 下必须 uuuu；⑦ 段 STRICT 解析 2019-02-29 抛 DateTimeParseException |
| SMART 会把非法日期报错 | ❌ 静默调整，⑦ 段 2019-02-29 被解析成 2019-02-28；STRICT/LENIENT 才是另两种口径 |
| DateTimeFormatter 能直接 format 一个 Instant | ❌ 不带时区，需先 atZone/withZone；否则 UnsupportedTemporalTypeException |
| 测试靠 sleep 等"当前时间" | ❌ 注入 Clock.fixed；⑧ 段 LocalDate.now(fixed)=2021-06-01，生产用 systemUTC/system(zone) |
| System.nanoTime() 是纳秒时间戳 | ❌ 相对单调量，不是墙上时间；Instant 才是秒+纳秒时间戳（⑩ 段 getNano=123456789） |
| java.time 支持 23:59:60 闰秒 | ❌ 显式时间尺度把一天定为 86400 秒，闰秒不表现为第 60 秒 |
| 存数据库必须先转 java.util.Date | ❌ JDBC 4.2 起 setObject/getObject 直接支持 java.time；⑨ 段 Timestamp.from/toInstant 可逆、Date.valueOf/toLocalDate 可用 |
| java.sql.Date 保留时间部分 | ❌ 只保留日期；Time 只保留时间，Timestamp 才有纳秒 |
| 实现 Serializable 就等于框架自动正确 | ❌ Jackson 需 jackson-datatype-jsr310 / JavaTimeModule；⑪ 段 Serializable=true 是实测，Jackson 那行是台账 |
| 用 LocalDateTime 存"下单时间"没问题 | ❌ 跨时区/DST 无法还原瞬间；应存 Instant 或带 ZoneId 的 ZonedDateTime |
| 所有场景都该用 Instant | ❌ 生日/到期日用 LocalDate，排期用 ZonedDateTime，日志/协议用 OffsetDateTime |
| 默认时区不会变，不用显式写 | ❌ 进程/容器/镜像层都可能变；TZDB 升级还会改历史偏移，JEP 150 要求 JDK 只有一份时区数据源 |
| JEP 150 是 JDK 9 的 | ❌ JEP 150 / JSR 310 交付于 JDK 8，同期 JDBC 4.2 打通映射；JDK 9 只是补 ofInstant/tickMillis 等细粒度方法 |
| java.time 是独立 JDK 模块 | ❌ JEP 261 后由 java.base 导出；ZoneRulesProvider 是可扩展 SPI，生产通常禁用自定义 provider |
| 容器 CPU 核数错配会影响时区计算 | ❌ 那是 availableProcessors()/并行度问题；时区是默认时区与 TZDB 版本问题 |

---

> 考察逻辑：这是"分清瞬间与挂历数字"的题，**第一原理**是 Instant 是时间轴上的点、LocalDateTime 只是挂历数字，必须经 ZoneId/ZoneRules 才能互相映射；旧 API 把两者揉进可变的 Date，才生出 1900 偏移、0 基月份与 SimpleDateFormat 非线程安全这一串坑。
> 旧 API 缺陷与 JEP 150 → 三条时间线 → 不可变 → ZoneId/ZoneOffset 与 gap/overlap → Duration vs Period → Temporal 五接口 → ResolverStyle 与 uuuu → Clock/时间尺度/JDBC 4.2/框架边界 → 四类翻车 → 选型矩阵 → 综合代码六问 → 线上排查 → 版本线 → 体系联动 → 团队规约 → 四类判据。
> 最能照妖的是"gap 的 02:30 被推到 03:30"、"overlap 的两个偏移 Instant 不同"、"SMART 会把 2019-02-29 静默改成 2019-02-28"、"⑨/⑪/⑫ 段哪些是台账哪些是实测"、"JEP 150 是 JDK 8 而非 9"——讲通就是 P6+；再能讲清"四类翻车是同一个错误的四种外观"、"时区数据由 JDK 单一数据源提供并随 TZDB 演进"的体系划界，就是 P7+ 架构视角。