# JPMS 模块系统面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（全表 #60 归型，主导档 P7，B 类升格）——不考 `java.lang.module` 的 JDK 源码行号，而以 `module-info` 语法、模块路径 vs 类路径、可读性/可访问性与强封装、JEP 261/396/403 三步收紧、自动模块与未命名模块、`provides`/`uses`、`jlink` 与运行时镜像、版本线撑起 20 题；`java --describe-module` 与 `javap -v module-info.class` 按 B 类节选给出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`JpmsModuleDemo`，编译连跑 3 次输出逐字一致；不打印对象地址、模块数量浮动值或耗时）。示例自身跑在 classpath 上（未命名模块），实测对象是 JDK 命名模块与 jrt 文件系统。
> 第一原理：**JPMS 在「包」之上加了一层显式依赖与导出边界**——`module-info.java` 声明 `requires`/`exports`，JVM 在编译期与运行期都强制可读性检查，强封装由此取代 `--illegal-access` 默认放开。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清 `module-info.java` 的 `requires`/`exports`/`opens`/`provides`/`uses`、命名模块与未命名模块 |
| **P6（中级）** | 讲清可读性 ≠ 可访问性、模块路径 vs 类路径、自动模块、`--add-opens` 与 JEP 396/403 两步走 |
| **P7+（高级/架构）** | 打通 `ModuleLayer`/`Configuration`、`ModuleDescriptor` 与 `module-info.class` 的 `Module` 属性、JEP 200/201/220/260/261/282 分工、与类加载/反射/SPI/字节码的体系联动、jlink 与规约 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把模块当包的别名）
- 第二层 5 题平均 < 7 分 → 会写 `module-info`、解释不了可读性/强封装
- 第三层 5 题偏低 → 不会按 JEP 版本与 JVM 层归因，上限 P6
- 第四层 5 题（尤其第 16 题综合代码、第 13 题误用排查）→ 有无真实工程经验的分水岭
- 第五层 2 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 70 | 模块系统基础薄弱 |
| 70~112 | 名词背诵到位、可读性/强封装不清，初级 |
| 113~160 | 语法/双路径/JEP 三步/自动模块/provides/uses 扎实，P6 水平 |
| 161+ | ModuleLayer/Configuration + class 文件 Module 属性 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. `module-info.java` 的五个关键声明各管什么？【P5】**
- 高分回答：`requires M` 声明**可读性依赖**（编译期与运行期都要能解析到 M）；`exports P` 把包 P 对**所有**读本模块的模块开放编译/运行期访问；`exports P to M` 是定向导出；`opens P` 额外放行**深度反射**（`setAccessible`），可用 `open module` 整体开放；`provides S with I` 与 `uses S` 把服务绑定从 `META-INF/services` 提升到模块声明层。`requires transitive` 还会把可读性**传递**给下游。证据：② 段 `java.sql requires java.base=true / java.sql exports java.sql=true / java.sql 有 transitive requires=true`、③ 段 `base.isExported(java.lang)=true / java.lang 未 opens=true`、⑦ 段 `java.sql uses java.sql.Driver=true`；B 类节选 1 的 `java --describe-module java.sql` 原文（含 `requires … mandated`/`transitive`、`uses`）。边界：`exports` 不等于 `opens`（前者管访问、后者额外放行反射）；`provides`/`uses` 不自动创建实例，实例化仍由 `ServiceLoader` 完成（《JDK 动态代理与 SPI》第 6 题）；`requires static` 是**编译期必需、运行期可选**的依赖（JLS 7.7.1，"mandatory at compile time, optional at run time"，常用于可选服务/编译期注解处理器），不是"编译期可选"——编译时缺该模块直接 `module not found`，运行时 module-path 不带它却可正常启动。
- 评分：❌ "exports 就是 opens" 3 / ⭕ 五个声明 + transitive 6 / ✅ 加 ②③⑦ 段与 B 类节选 1、定向导出/requires static 双阶段语义（JLS 7.7.1）/服务实例化边界 10

**2. 命名模块、未命名模块、自动模块三者怎么分？【P5】**
- 高分回答：**命名模块**有 `module-info.class`、由 `requires` 解析；**未命名模块**是 `--class-path` 上所有类的集合，`isNamed()==false`、可读所有模块但自身不被具名模块 `requires`；**自动模块**是 `--module-path` 上**没有** `module-info.class` 的普通 JAR 推导出的模块，`isAutomatic()==true`、名字来自文件名或 `Automatic-Module-Name`、隐式 `requires` 其它所有模块且导出自身所有包。证据：① 段 `本示例自身跑在未命名模块=true`、⑤ 段 `系统类加载器的未命名模块 isNamed=false / 未命名模块读所有模块=true / 自动模块 isAutomatic=true / 自动模块名=auto.demo / 自动模块 exports 为空=true / 隐式 requires java.base=true`。边界：自动模块是**迁移过渡形态**，不是长期依赖设计；未命名模块不能出现在具名模块的 `requires` 里；`ModuleDescriptor.newAutomaticModule` 构造出的 descriptor `exports` 为空是**描述符视图**，推导模块实际导出所有包，别混为一谈。
- 评分：❌ "classpath 上的 JAR 也是自动模块" 3 / ⭕ 三类定义 6 / ✅ 加 ①⑤ 段实测、过渡定位、不可被 requires 与描述符/推导视图边界 10

**3. 可读性（readability）与可访问性（accessibility）差在哪？【P5】**
- 高分回答：`requires` 建立**可读性**（`Module.canRead`，② 段 `sql.canRead(base)=true` 而 `base.canRead(sql)=false` 说明是单向图）；`exports`/`opens` 与 Java 语言自身的 `public`/`protected`/`private` 共同决定**可访问性**。JVM 在编译期与运行期都先查可读性再查访问控制，所以"包 public 且 requires 了"仍可能被未导出的包挡住。证据：② 段两项 `canRead`、③ 段 `base.isExported(java.lang)=true / 非导出包 sun.misc 不导出=true / getPackages() 含 java.lang=true`；B 类节选 2 的 `Module:` 属性里 `requires`/`exports`/`opens`/`uses` 四段。边界：可读性不是对称关系（② 段单向实测最直观）；`exports` 只对**读到该模块的模块**生效；`Module.canUse`/`canRead` 是运行期 API，`javac` 的模块图检查是编译期，两者依据同一份描述符。
- 评分：❌ "requires 了就能访问所有 public 包" 3 / ⭕ 可读性图 + 访问控制 6 / ✅ 加 ②③ 段与 B 类节选 2、单向性、编译/运行期双检查边界 10

### 第二层：核心机制【区分中级水平】

**4. 强封装三步收紧：JEP 261 → 396 → 403 各做了什么？【P6】**
- 高分回答：**JDK 9（JEP 261）** 引入模块系统与强封装，但为兼容留了 `--illegal-access=permit` 默认值——对 JDK 内部包的非法反射访问**只警告不拒绝**；**JDK 16（JEP 396）** 把默认值改成 `deny`，非法深度反射开始抛 `InaccessibleObjectException`；**JDK 17（JEP 403）** 彻底**移除** `--illegal-access` 开关，只剩 `--add-opens` 作为唯一显式开口。所以"JDK 9 就强封装了"与"JDK 16 才强封装"都不完整，是三步走。证据：⑥ 段台账 + 《反射》第 18 题（JEP 261→396→403）与第 13 题 ⑦ 段三组 JDK 11 子进程实测（默认成功 / `deny` 抛 `InaccessibleObjectException` / `--add-opens` 又成功）。边界：JEP 396 是"默认 deny"、JEP 403 是"移除开关"，两步不能合并；JDK 9~15 的 `--illegal-access=deny` 只是**提前 opt-in**、不是默认值；`--add-opens java.base/java.lang=ALL-UNNAMED` 开的是 `opens`、不是 `exports`。
- 评分：❌ "JDK 9 默认就拒绝非法反射" 3 / ⭕ 两步或三步 6 / ✅ 三步齐 + ⑥ 段与《反射》两题实测、permit→deny→移除的措辞与 add-opens 边界 10

**5. `exports` 与 `opens` 对 `setAccessible` 到底差在哪？【P6】**
- 高分回答：`exports` 允许其它模块**编译期与运行期按正常访问控制**访问 public 成员，但 **不允许**对非 public 成员做 `setAccessible(true)` 深度反射；`opens` 才额外放行深度反射（`Module.isOpen(pn)` 可查）。运行期 `setAccessible` 会检查调用者模块与被访问包的关系，未 `opens` 就抛 `InaccessibleObjectException`。证据：③ 段 `java.lang 未 opens=true / java.base descriptor 的 opens 数为 0=true`、⑥ 段 `对未 opens 的包做 setAccessible 受 JDK 9 起强封装约束=true`；《反射》第 8、10、13 题同源。边界：`open module` 等价于所有包都 `opens`；`opens P to M` 可定向开放；**`exports` 的同时再 `opens` 是允许的**，两者不是互斥；`--add-opens` 是启动参数层面的临时 `opens`，不改 `module-info`。
- 评分：❌ "exports 就够反射了" 3 / ⭕ 正常访问 vs 深度反射 6 / ✅ 加 ③⑥ 段实测、`isOpen`/open module/定向 opens 与 add-opens 边界 10

**6. `--module-path` 与 `--class-path` 的解析路径有什么不同？【P6】**
- 高分回答：`--module-path` 上的具名模块由 `ModuleFinder` → `Configuration` → `ModuleLayer` 解析成**模块图**（`requires` 逐条解析、缺模块启动即失败）；`--class-path` 上的类全部进**未命名模块**，没有 `requires`、按传统委派查找；普通 JAR 放在 module-path 上会被推导成**自动模块**（第 2 题）。证据：⑦ 段 `boot.configuration() 非空=true / ModuleLayer.boot().findModule(不存在) 为空=true`、⑧ 段模块路径/类路径台账、① 段 `ModuleLayer.boot() 能找到 java.base=true`。边界：`java -cp` 与 `-p/--module-path` 可同时给，但具名模块**不能读未命名模块**；`Configuration`/`ModuleLayer` 是运行期解析结果，`javac --module-path` 是编译期，二者依据同一份 `module-info.class`；`ModuleFinder.ofSystem()` 只找系统模块。
- 评分：❌ "只是路径写法不同" 3 / ⭕ 模块图 vs 未命名模块 6 / ✅ 加 ⑦⑧① 段证据、ModuleFinder/Configuration/Layer 三分层、具名不可读未命名与 javac 边界 10

**7. `provides`/`uses` 与 `ServiceLoader` 怎么接上？【P6】**
- 高分回答：模块声明 `uses S` 表示本模块会用 `ServiceLoader.load(S)` 找服务，`provides S with I` 表示本模块提供实现；模块系统把服务绑定纳入**模块图解析**（解析 `uses` 时会把 `provides` 的模块拉进图），`ServiceLoader` 在具名模块下走 `ModuleServicesLookupIterator`/`LayerLookupIterator` 等新查找链，与 classpath 的 `META-INF/services` 是**两条独立链**。证据：⑦ 段 `java.sql uses java.sql.Driver=true / java.sql 的 descriptor.provides 为空=true / 台账：provides/uses 与《JDK 动态代理与 SPI》第 6 题的 META-INF/services 是两条查找链`、④ 段 `ModuleDescriptor.read 解析名/uses/exports 一致=true`；B 类节选 2 的 `uses` 与 `provides` 段。边界：`ServiceLoader.load(Module, Class)` 在 **JDK 11 不是公开重载**（真实入口是 `load(ModuleLayer, Class)`，《JDK 动态代理与 SPI》第 8 题与速记卡已核）；《JDK 动态代理与 SPI》第 6 题已核 `iterator()` 与 `stream()` 两条独立查找链；`uses` 不自动实例化、也不做优先级排序；本沙盒无自定义模块，⑦ 段只读 descriptor、不假装跑过自定义 provides。
- 评分：❌ "provides 就是 META-INF/services" 3 / ⭕ 模块图绑定 + ServiceLoader 查找链 6 / ✅ 加 ⑦④ 段与 B 类节选 2、非公开重载、两条查找链与沙盒范围边界 10

**8. `module-info.class` 在 class 文件层长什么样？【P6】**
- 高分回答：它是带 **`ACC_MODULE`（0x8000）** 的特殊 class 文件：`this_class` 指向 `"module-info"`、`super_class` 为 0、`interfaces/fields/methods` 全 0，主体信息放在 **`Module` 属性**（`requires`/`exports`/`opens`/`uses`/`provides`）+ `ModulePackages`/`ModuleTarget`/`ModuleMainClass` 等属性里；常量池新增 `CONSTANT_Module`(19)/`CONSTANT_Package`(20) 两个 tag（JDK 9）。证据：④ 段 `jrt:/modules/java.sql/module-info.class 存在=true / ModuleDescriptor.read 解析名/uses/exports 一致=true`、B 类节选 2 的 `javap -v` 全文（`flags: (0x8000) ACC_MODULE`、`attributes: 4`、`Module:` 段、`#13 = Module` 等）。边界：**不打印 class 文件字节数与常量池条数**（随 JDK 版本变化，只做性质断言）；`ModuleDescriptor.read` 读的就是这份属性；与《class 文件结构与字节码指令集》第 9 题（四层属性表体系、tag 19/20 归 JDK 9）同源。
- 评分：❌ "module-info.class 就是普通类" 3 / ⭕ ACC_MODULE + Module 属性 6 / ✅ 加 ④ 段与 B 类节选 2、tag 19/20、ModulePackages/Target 与不打印浮动值边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. `ModuleLayer` / `Configuration` / `ModuleFinder` 三层怎么分？【P7】**
- 高分回答：`ModuleFinder` 按名字**找出**模块引用（`ModuleReference` → `ModuleDescriptor`）；`Configuration` 是**解析结果**（模块图 + 可读性边 + `resolveAndBind` 的服务绑定）；`ModuleLayer` 是**运行期实例化**（把 Configuration 映射到类加载器与实际 `Module` 对象，boot 层是 `ModuleLayer.boot()`）。`jlink` 正是用 `ModuleFinder`/`Configuration` 算出裁剪集合再生成镜像（⑧ 段台账）。证据：⑦ 段 `boot.configuration() 非空=true / ModuleLayer.boot().findModule(不存在) 为空=true`、① 段 `ModuleLayer.boot() 能找到 java.base=true`、④ 段 `ModuleDescriptor.read` 解析。边界：一个 Configuration 可创建**多个**层（插件/容器场景）；层与类加载器是**多对一/一对多**由 resolve 策略决定，别写成"一层一个加载器"；本沙盒只观察 boot 层，不假装创建过自定义层。
- 评分：❌ "ModuleLayer 就是 Configuration" 3 / ⭕ 三层职责 6 / ✅ 加 ⑦①④ 段证据、jlink 关联、多层与类加载器映射、沙盒范围边界 10

**10. 模块系统对类加载器与双亲委派有什么影响？【P7】**
- 高分回答：JDK 9 起加载器从"Bootstrap/Extension/Application"变成 **Bootstrap / Platform / Application** 三层；`java.base` 等平台模块由 Bootstrap/Platform 定义，**类到模块的归属由加载器与包共同决定**；双亲委派的**委派逻辑仍在**，但查找不再只沿 classpath 线性扫，而是先由模块图/包名定位到模块，再交给对应加载器。`Class.getModule()`、`ClassLoader.getUnnamedModule()` 是这一层的可观测面。证据：① 段 `String.class.getModule()=java.base / 命名模块 isNamed=true`、⑤ 段 `系统类加载器的未命名模块 isNamed=false`、③ 段 `getPackages() 含 java.lang=true`；与《类加载与双亲委派》第 10、17 题同源。边界：`getClassLoader()` 对**真正由 Bootstrap 定义的类**仍返回 null，不是"JDK 9 后都不返回 null"（《反射》第 10 题已收紧）；TCCL 破坏委派、SPI 的 `ServiceLoader` 上下文与模块系统是正交机制（《JDK 动态代理与 SPI》第 7 题，⑨ 段自包含实测）；模块系统**没有废除**双亲委派。
- 评分：❌ "JDK 9 废除了双亲委派" 3 / ⭕ 三层加载器 + 模块归属 6 / ✅ 加 ①⑤③ 段与三指南联动、Bootstrap 仍 null、TCCL 正交与委派仍在边界 10

**11. 强封装对反射框架与字节码增强意味着什么？【P7】**
- 高分回答：框架（Spring/MyBatis/序列化库、Agent、Mockito 等）常靠 `setAccessible` 进非 public 成员或 JDK 内部包，JEP 396/403 之后必须被 `opens` 或显式 `--add-opens` 放行，否则 `InaccessibleObjectException`；**JEP 451（JDK 21）** 又对动态加载 Agent 加了告警，走的是同一条"收口"方向。这也是 `--add-opens` 要写进启动脚本的原因（⑪ 段规约）。证据：③⑥ 段 + 《反射》第 8、13、18 题、`--add-opens` 三组子进程实测 + ⑨ 段版本台账。边界：`InaccessibleObjectException` 是 `RuntimeException`（JDK 9），不是 `IllegalAccessException`；`setAccessible` 对**本模块内**或已 `exports` 的 public 成员仍可用，别写成"反射全被禁"；JEP 451 是 JDK 21 的 Agent 告警、不属于 JEP 396/403 两步走。
- 评分：❌ "JDK 17 以后反射不能用了" 3 / ⭕ opens/add-opens + 框架影响 6 / ✅ 加 ③⑥⑨ 段与《反射》三题、异常类型、exports public 仍可用与 JEP 451 边界 10

**12. `jlink`、`jrt:/`、`--describe-module` 各自的可观测面是什么？【P7】**
- 高分回答：`jlink`（JEP 282）按 `ModuleFinder`/`Configuration` 把**用到的模块及其依赖**裁剪成自定义运行时镜像；`jrt:/` 是 JDK 9 起的 **NIO 文件系统**，把运行时镜像里的模块暴露成 `/modules/<name>/...` 路径；`java --describe-module <name>`（或 `jar --describe-module`）打印模块的 `requires`/`exports`/`uses`/`provides` 声明。证据：④ 段 `jrt:/modules/java.sql/module-info.class 存在=true`、⑧ 段 jlink/jrt 台账、B 类节选 1/2（`--describe-module java.sql` 与 `javap -v` 读出的 `Module:` 段一致）。边界：`--describe-module` 里的 `@11.0.33.1` 是**运行时版本号、`requires` 行序也随 JDK update 变化**（B 类节选 1 说明已给出 11.0.2 对照），示例只作性质对照不写死；`jrt:/` 是路径抽象、**不是**新的类加载器；本沙盒是完整 JDK 11 镜像、未跑 jlink（⑧ 段明示）。
- 评分：❌ "jlink 只是打包工具" 3 / ⭕ 三者可观测面 6 / ✅ 加 ④⑧ 段与 B 类节选 1/2、版本号浮动、jrt 非加载器与沙盒范围边界 10

**13. 四类线上误用怎么排查？【P6】**
- 高分回答：① **升级 JDK 16/17 后 `InaccessibleObjectException`** → 查 JEP 396/403，补 `opens` 或 `--add-opens`（③⑥ 段）；② **`module not found` / 启动失败** → 查 `--module-path` 与 `requires` 图、自动模块名是否稳定（⑥⑧ 段）；③ **`ServiceLoader` 找不到实现** → 查 `provides`/`uses` 与 `META-INF/services` 两条链是否选对（⑦ 段、《JDK 动态代理与 SPI》第 6 题）；④ **具名模块读不到 classpath 上的类** → 具名模块不能读未命名模块，改放 module-path 或下沉依赖（②⑤ 段）。证据：③⑥⑦⑧②⑤ 段与 ⑪⑫ 段规约。边界：第 ① 类在 JDK 9~15 默认只给警告、别误判为"一直会失败"；`--add-opens` 是**启动参数级开口**，改 `module-info` 才是长期方案；自动模块名来自文件名时**不稳定**，迁移期建议加 `Automatic-Module-Name`。
- 评分：❌ "一律加 --add-opens 就行" 3 / ⭕ 两三类症状 6 / ✅ 四类齐 + ③⑥⑦⑧②⑤⑪⑫ 段证据、警告期差异、参数级开口与自动模块名边界 10

### 第四层：实战应用【照妖镜区】

**14. 框架与库里的模块痕迹？【P7】**
- 高分回答：至少五处。① **JDK 自身**：`java.sql` 的 `uses java.sql.Driver` 把 JDBC 4.0 的 SPI 接进模块图（⑦ 段、B 类节选 1）；② **`Automatic-Module-Name`**：迁移期库在 MANIFEST 里给稳定模块名；③ **反射框架 / Agent**：靠 `opens`/`--add-opens` 与 JEP 451 告警（第 11 题）；④ **构建工具**：Maven/Gradle 的 module-path 与 `--add-modules`/`--add-opens` 参数模板；⑤ **jlink / 容器镜像**：裁剪运行时以缩小体积（⑧⑫ 段）。证据：⑦④⑧⑫ 段 + 《JDK 动态代理与 SPI》《反射》《类加载与双亲委派》三份对应题。边界：这些是**契约痕迹**不是"框架改了模块解析规则"；`--add-modules` 是把未进根集的模块加入解析，与 `--add-opens` 不同；本沙盒未跑自定义模块与 jlink，②④⑤ 只作口径辨析。
- 评分：❌ "框架自己定义模块图" 3 / ⭕ 两三处痕迹 6 / ✅ 五处齐 + 每处给机制解释 + add-modules/add-opens 划界与沙盒范围 10

**15. 与已有指南怎么分工？【P7】**
- 高分回答：至少六条。①《类加载与双亲委派》：三层加载器、模块归属、TCCL 破坏委派；②《反射》：`setAccessible`、JEP 261/396/403、第 13 题 ⑦ 段三组子进程实测；③《JDK 动态代理与 SPI》：`provides`/`uses`、`ServiceLoader` 的两条查找链与 `newLookupIterator()`；④《class 文件结构与字节码指令集》：`ACC_MODULE`、`Module` 属性、tag 19/20；⑤《注解》《Java21 新特性》：JDK 23 处理器发现策略（JDK-8321314）与 JEP 版本线纪律；⑥《IO 流体系》《运行时内存区域与 OOM 调优》：`java.base` 导出 `java.io`、堆外内存边界。证据：⑩⑫ 段台账 + ①②③④⑤⑦ 段实测 + B 类节选 1/2。边界：联动讲的是"显式依赖与导出边界"在不同主题的投影，不是"模块系统管所有 JDK 能力"；JEP 400（默认 UTF-8）、JEP 290/415（反序列化过滤器）属各自版本线，别挂在 261 上。
- 评分：❌ 只能举一两个 3 / ⭕ 三到四条 6 / ✅ 六条齐 + 每条给具体机制 + JEP 归口边界 10

**16.【综合代码题】读 `JpmsModuleDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.io.*;
import java.lang.module.*;
import java.nio.file.*;
import java.util.*;

/** JPMS 模块系统综合演示；JDK 11 编译运行。
 *  全部输出为确定性断言：不打印对象地址、模块数量浮动值或耗时。
 *  示例自身跑在 classpath 上（未命名模块），实测对象为 JDK 命名模块与 jrt 文件系统。 */
public final class JpmsModuleDemo {

    public static void main(String[] args) throws Exception {
        ModuleLayer boot = ModuleLayer.boot();
        Module base = boot.findModule("java.base").get();
        Module sql = boot.findModule("java.sql").get();

        // ① module-info 之上的运行时视图：Class.getModule() 与 ModuleLayer.boot()
        System.out.println("① ModuleLayer.boot() 能找到 java.base=" + boot.findModule("java.base").isPresent()
                + " / String.class.getModule()=" + String.class.getModule().getName()
                + " / 命名模块 isNamed=" + base.isNamed()
                + " / 本示例自身跑在未命名模块=" + !JpmsModuleDemo.class.getModule().isNamed());

        // ② requires / exports 是编译期与运行期都强制的可读性边界
        ModuleDescriptor bd = base.getDescriptor();
        ModuleDescriptor sd = sql.getDescriptor();
        System.out.println("② java.base requires 数=0=" + (bd.requires().isEmpty())
                + " / java.sql requires java.base=" + sd.requires().stream().anyMatch(r -> r.name().equals("java.base"))
                + " / java.sql exports java.sql=" + sd.exports().stream().anyMatch(e -> e.source().equals("java.sql"))
                + " / java.sql 有 transitive requires=" + sd.requires().stream().anyMatch(r -> r.modifiers().stream().anyMatch(m -> m.name().equals("TRANSITIVE")))
                + " / sql.canRead(base)=" + sql.canRead(base)
                + " / base.canRead(sql)=" + base.canRead(sql));

        // ③ 可读性 ≠ 可访问性：exports 与 opens 两条边界
        System.out.println("③ base.isExported(java.lang)=" + base.isExported("java.lang")
                + " / java.lang 未 opens=" + !base.isOpen("java.lang")
                + " / base.isExported(java.lang.invoke)=" + base.isExported("java.lang.invoke")
                + " / java.base descriptor 的 opens 数为 0=" + bd.opens().isEmpty()
                + " / 非导出包 sun.misc 不导出=" + !base.isExported("sun.misc")
                + " / getPackages() 含 java.lang=" + base.getPackages().contains("java.lang"));

        // ④ jrt 文件系统与 ModuleDescriptor.read：module-info.class 是真实字节
        FileSystem jrt = FileSystems.getFileSystem(java.net.URI.create("jrt:/"));
        Path mi = jrt.getPath("/modules/java.sql/module-info.class");
        boolean readOk;
        try (InputStream in = Files.newInputStream(mi)) {
            ModuleDescriptor rd = ModuleDescriptor.read(in);
            readOk = rd.name().equals("java.sql")
                    && rd.uses().contains("java.sql.Driver")
                    && rd.exports().stream().anyMatch(e -> e.source().equals("java.sql"));
        }
        System.out.println("④ jrt:/modules/java.sql/module-info.class 存在=" + Files.exists(mi)
                + " / ModuleDescriptor.read 解析名/uses/exports 一致=" + readOk
                + " / java.sql uses java.sql.Driver=" + sd.uses().contains("java.sql.Driver")
                + " / 台账：module-info.class 的 class 文件带 ACC_MODULE 与 Module 属性（《class 文件结构》第 9 题）");

        // ⑤ 未命名模块与自动模块：两条"非显式模块"路径
        Module unnamed = ClassLoader.getSystemClassLoader().getUnnamedModule();
        ModuleDescriptor auto = ModuleDescriptor.newAutomaticModule("auto.demo").build();
        System.out.println("⑤ 系统类加载器的未命名模块 isNamed=" + unnamed.isNamed()
                + " / 未命名模块读所有模块=" + unnamed.canRead(base)
                + " / 自动模块 isAutomatic=" + auto.isAutomatic()
                + " / 自动模块名=" + auto.name()
                + " / 自动模块 exports 为空=" + auto.exports().isEmpty()
                + " / 隐式 requires java.base=" + auto.requires().stream().anyMatch(r -> r.name().equals("java.base")));

        // ⑥ 强封装与反射：isOpen 决定 setAccessible 能否越过导出边界
        System.out.println("⑥ 对未 opens 的包做 setAccessible 受 JDK 9 起强封装约束=" + !base.isOpen("java.lang")
                + " / 台账：JDK 9 JEP 261 默认 --illegal-access=permit（仅警告）→ JDK 16 JEP 396 默认 deny → JDK 17 JEP 403 彻底移除该开关，只剩 --add-opens"
                + " / 反射指南 ⑦ 段已给出 JDK 11 三组子进程实测");

        // ⑦ provides / uses 与 ServiceLoader：模块声明接管服务绑定
        System.out.println("⑦ java.sql uses java.sql.Driver=" + sd.uses().contains("java.sql.Driver")
                + " / java.sql 的 descriptor.provides 为空=" + sd.provides().isEmpty()
                + " / ModuleLayer.boot().findModule(不存在) 为空=" + !boot.findModule("no.such.module").isPresent()
                + " / boot.configuration() 非空=" + (boot.configuration() != null)
                + " / 台账：provides/uses 与《JDK 动态代理与 SPI》第 6 题的 META-INF/services 是两条查找链");

        // ⑧ 模块路径与运行时镜像（口径台账，非运行时探测）
        System.out.println("⑧ 模块路径 vs 类路径：--module-path 上的具名模块走 requires 解析；--class-path 上的类全部进未命名模块；自动模块由 --module-path 上的普通 JAR 推导");
        System.out.println("⑧ jlink 用 ModuleFinder/Configuration 生成裁剪后的运行时镜像；jrt:/ 文件系统把模块镜像暴露成路径；本沙盒是 JDK 11 完整镜像、未跑 jlink");

        // ⑨ 强封装三步收紧与 JEP 版本线（口径文本，非运行时探测）
        System.out.println("⑨ 版本线：JDK 9（JEP 200 模块化 JDK / 201 模块化源码 / 220 模块化运行时镜像 / 260 封装内部 API / 261 模块系统 / 282 jlink）→ JDK 16（JEP 396 默认强封装）→ JDK 17（JEP 403 移除 --illegal-access）");
        System.out.println("⑨ 版本线：JDK 9 的 --illegal-access=permit 只是过渡；JEP 396/403 两步走完才让 --add-opens 成为唯一显式开口；JEP 261 同时定义 provides/uses 与层/配置");

        // ⑩ 与已有指南的联动台账（口径文本，非运行时探测）
        System.out.println("⑩ 联动：#32 类加载与双亲委派（JDK 9 起三层加载器与模块归属）、#10 反射 setAccessible、#58 provides/uses 与 ServiceLoader、#53 class 文件 Module 属性、#40 模块导入声明");
        System.out.println("⑩ 联动：#59 IO 流体系（java.base 导出 java.io）、#8 try-with-resources、#14 序列化；JEP 400（JDK 18 默认 UTF-8）与 #52 字符集属另一条版本线，别挂在模块系统上");

        // ⑪ 规约台账
        System.out.println("⑪ 规约：库与框架优先显式 module-info.java；确需反射进 JDK 内部包用 --add-opens 且写进启动脚本，别靠 --illegal-access 默认值");
        System.out.println("⑪ 规约：拆模块时先划 exports/opens 边界，再定 requires transitive；自动模块只作迁移过渡，不要作为长期依赖形态");

        // ⑫ 四类错配判据（口径文本，非运行时探测）
        System.out.println("⑫ 错配：exports 等于 opens（前者管编译/运行期访问，后者额外放行深度反射）；requires transitive 等于普通 requires（前者传递可读性）");
        System.out.println("⑫ 错配：自动模块等于未命名模块（前者在 module-path 且隐式 requires 全部，后者在 classpath 且可读所有模块）；JEP 396 等于 JEP 403（默认 deny 与移除开关是两步）");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① ModuleLayer.boot() 能找到 java.base=true / String.class.getModule()=java.base / 命名模块 isNamed=true / 本示例自身跑在未命名模块=true
② java.base requires 数=0=true / java.sql requires java.base=true / java.sql exports java.sql=true / java.sql 有 transitive requires=true / sql.canRead(base)=true / base.canRead(sql)=false
③ base.isExported(java.lang)=true / java.lang 未 opens=true / base.isExported(java.lang.invoke)=true / java.base descriptor 的 opens 数为 0=true / 非导出包 sun.misc 不导出=true / getPackages() 含 java.lang=true
④ jrt:/modules/java.sql/module-info.class 存在=true / ModuleDescriptor.read 解析名/uses/exports 一致=true / java.sql uses java.sql.Driver=true / 台账：module-info.class 的 class 文件带 ACC_MODULE 与 Module 属性（《class 文件结构》第 9 题）
⑤ 系统类加载器的未命名模块 isNamed=false / 未命名模块读所有模块=true / 自动模块 isAutomatic=true / 自动模块名=auto.demo / 自动模块 exports 为空=true / 隐式 requires java.base=true
⑥ 对未 opens 的包做 setAccessible 受 JDK 9 起强封装约束=true / 台账：JDK 9 JEP 261 默认 --illegal-access=permit（仅警告）→ JDK 16 JEP 396 默认 deny → JDK 17 JEP 403 彻底移除该开关，只剩 --add-opens / 反射指南 ⑦ 段已给出 JDK 11 三组子进程实测
⑦ java.sql uses java.sql.Driver=true / java.sql 的 descriptor.provides 为空=true / ModuleLayer.boot().findModule(不存在) 为空=true / boot.configuration() 非空=true / 台账：provides/uses 与《JDK 动态代理与 SPI》第 6 题的 META-INF/services 是两条查找链
⑧ 模块路径 vs 类路径：--module-path 上的具名模块走 requires 解析；--class-path 上的类全部进未命名模块；自动模块由 --module-path 上的普通 JAR 推导
⑧ jlink 用 ModuleFinder/Configuration 生成裁剪后的运行时镜像；jrt:/ 文件系统把模块镜像暴露成路径；本沙盒是 JDK 11 完整镜像、未跑 jlink
⑨ 版本线：JDK 9（JEP 200 模块化 JDK / 201 模块化源码 / 220 模块化运行时镜像 / 260 封装内部 API / 261 模块系统 / 282 jlink）→ JDK 16（JEP 396 默认强封装）→ JDK 17（JEP 403 移除 --illegal-access）
⑨ 版本线：JDK 9 的 --illegal-access=permit 只是过渡；JEP 396/403 两步走完才让 --add-opens 成为唯一显式开口；JEP 261 同时定义 provides/uses 与层/配置
⑩ 联动：#32 类加载与双亲委派（JDK 9 起三层加载器与模块归属）、#10 反射 setAccessible、#58 provides/uses 与 ServiceLoader、#53 class 文件 Module 属性、#40 模块导入声明
⑩ 联动：#59 IO 流体系（java.base 导出 java.io）、#8 try-with-resources、#14 序列化；JEP 400（JDK 18 默认 UTF-8）与 #52 字符集属另一条版本线，别挂在模块系统上
⑪ 规约：库与框架优先显式 module-info.java；确需反射进 JDK 内部包用 --add-opens 且写进启动脚本，别靠 --illegal-access 默认值
⑪ 规约：拆模块时先划 exports/opens 边界，再定 requires transitive；自动模块只作迁移过渡，不要作为长期依赖形态
⑫ 错配：exports 等于 opens（前者管编译/运行期访问，后者额外放行深度反射）；requires transitive 等于普通 requires（前者传递可读性）
⑫ 错配：自动模块等于未命名模块（前者在 module-path 且隐式 requires 全部，后者在 classpath 且可读所有模块）；JEP 396 等于 JEP 403（默认 deny 与移除开关是两步）
```

六问与归因：
① ① 段为什么特意打印 `本示例自身跑在未命名模块=true`？→ 示例在 classpath 上编译运行，它**没有** `module-info.class`；若不加这一句，读者会误以为后面 `Class.getModule()`/`ModuleLayer.boot()` 的实测依赖于示例自身是具名模块。性质上这是"观察 JDK 命名模块"而非"演示自定义模块"（第 2、6 题）。
② ② 段 `sql.canRead(base)=true / base.canRead(sql)=false` 证明什么？→ 可读性图是**单向**的，`requires` 加的是一条有向边；把"可读"当成对称关系，后面 `exports`/`opens` 的边界就全乱了（第 3 题）。
③ ④ 段为什么要用 `jrt:/` 读 `module-info.class` 再交给 `ModuleDescriptor.read`？→ 这把"声明语法 → class 文件 → 运行期描述符"三段闭合：jrt 路径证明字节真实存在、`ModuleDescriptor.read` 证明 JVM 能解析回 `name`/`uses`/`exports`；与 B 类节选 2 的 `javap -v` 属性段互相印证，不是硬编码文案（第 8、12 题）。
④ ⑤ 段 `自动模块 exports 为空=true` 会不会与"自动模块导出所有包"矛盾？→ 不矛盾：这是 `ModuleDescriptor.newAutomaticModule(...).build()` 造出的**描述符视图**，而推导出的真实自动模块由模块系统按 JAR 内容导出所有包；示例把两者分开表述，正是为了避免把描述符视图当成运行期行为（第 2 题）。
⑤ ⑥ 段为什么只写台账、不在本示例里再跑一次子进程？→ 强封装的三组子进程实测已在《反射》第 13 题 ⑦ 段给出（默认 / `--illegal-access=deny` / `--add-opens`）；本份是概念型，跨指南引用比复制一套进程代码更稳，也避免中文/编码环境差异进 stdout（第 4、11 题）。
⑥ ⑧~~⑫ 段与 ①~~⑦ 段的证据性质有何不同？→ ①~~⑦ 是运行时实测（`Module`/`ModuleDescriptor`/`ModuleLayer` API、`jrt` 文件、`canRead`/`isExported`/`isOpen`），⑧~~⑫ 是**模块路径、jlink、版本、联动、规约与错配台账**（文本口径，非运行时探测；本沙盒是 JDK 11 完整镜像、未跑 jlink、未跑 JDK 16/17 的强封装默认值）；示例逐行标注，不假装外部版本进过 stdout（第 12、19 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ①②⑥ 6 / ✅ 六问全通 + ② 的单向可读性 + ③ 的三段闭合 + ④ 的描述符/推导视图划界 + ⑤ 的跨指南引用 + ⑥ 的实测/台账分野 10

**17. 团队模块化规约怎么写？【P6】**
- 高分回答：六条。① 库与框架优先提供显式 `module-info.java`，`exports` 收窄到真正 API 包、内部包不导出；② 深度反射需求用 `opens P to M` 或显式 `--add-opens` 并写进启动脚本，别靠 `--illegal-access` 默认值；③ 拆模块时先划 `exports`/`opens` 边界，再定 `requires transitive`，避免传递可读性扩散；④ 自动模块只作迁移过渡，迁移期给稳定 `Automatic-Module-Name`；⑤ 服务用 `provides`/`uses`，别与 `META-INF/services` 混用导致查找链混乱；⑥ 升级 JDK 时按 JEP 396/403 检查一次非法反射访问清单。证据：②③⑤⑥⑦⑪⑫ 段分别给这些规则提供实测或台账；第 13 题是违规症状清单。边界：规约是**一致性约定**，不是"所有项目都必须模块化"；classpath 上的传统应用不受模块图约束；`--add-opens` 是参数级开口、改 `module-info` 才是长期方案。
- 评分：❌ "一律 --add-opens 兜底" 3 / ⭕ 三四条规约 6 / ✅ 六条齐 + 实测回指 + classpath 例外与参数级开口边界 10

### 第五层：开放深潜【P7+ 区分度】

**18. JEP 版本线怎么把"模块化"拆开讲？【P7】**
- 高分回答：**JDK 9** 是一组 JEP 打包落地——**JEP 200**（模块化 JDK）、**201**（模块化源码）、**220**（模块化运行时镜像）、**260**（封装 JDK 内部 API）、**261（模块系统本身：`module-info`、`requires`/`exports`、层与配置、`provides`/`uses`）**、**282**（`jlink`）；强封装以 `--illegal-access=permit` 默认放开的**过渡形态**登场。**JDK 16（JEP 396）** 默认改 `deny`；**JDK 17（JEP 403）** 移除该开关、`--add-opens` 成为唯一显式开口；**JDK 21（JEP 451）** 对动态 Agent 加载加告警，属同一收口方向但**不是** 396/403 两步之一。证据：⑨ 段版本台账 + ⑥ 段三步收紧 + 《反射》第 18 题 + B 类节选 1/2。边界：别把"模块化"只写成一个 JEP 261，也别把 `--illegal-access` 的移除算到 JDK 9/16；JEP 290（JDK 9 反序列化过滤器）、JEP 415（JDK 17 上下文过滤器工厂）、JEP 400（JDK 18 默认 UTF-8）**与模块系统同版本但互不相干**（《深拷贝 vs 浅拷贝》第 17 题、《IO 流体系》第 17 题同纪律）；给"某能力从哪版开始"必须带版本限定，本沙盒是 JDK 11。
- 评分：❌ "JDK 9 一个 JEP 就搞定模块化" 3 / ⭕ 261/396/403 三点 6 / ✅ 加 JEP 200/201/220/260/282 分工、451 划界、290/415/400 不串台、⑨⑥ 段与 B 类节选、沙盒版本边界 10

**19. 为什么概念型 P7 主导还要区分实测与台账？【P7】**
- 高分回答：P7 深度来自**给出处、给坐标、给反例**，而不是堆名词。本份把可核证据分成两类：① **运行时实测**——`Module`/`ModuleDescriptor`/`ModuleLayer` API、`jrt:/` 文件、`java --describe-module`、`javap -v module-info.class`（①~~⑦ 段与 B 类节选）；② **口径台账**——模块路径/jlink、JEP 版本线、跨指南联动、规约与错配判据（⑧~~⑫ 段），明确标注"非运行时探测、本沙盒未跑 JDK 16/17/21 环境"。这个分野本身就是面试判据：能把"我实测过什么"与"我引用了哪份规范/JEP"分开说清的，才是 P7+。证据：第 8、9、12、16、18 题的坐标与实测，B 类节选 1/2，⑧~⑫ 段台账。边界：P7 主导**不意味着**要考 `java.lang.module` 的 HotSpot/类加载器 C++ 源码行号（那是《类加载与双亲委派》《class 文件结构与字节码指令集》的活）；也别把台账里的 JDK 16/17 行为写成"本示例已实测"。
- 评分：❌ "P7 就是多背 JEP 编号" 3 / ⭕ 能说出两三级追问 6 / ✅ 加实测/台账分野、五题坐标、B 类节选、六问设计与概念型边界 10

**20. 举出四类常见"张冠李戴"，并给出判据。【P7】**
- 高分回答：按"**规范条款 + 版本 + 源码/属性坐标 + 语义**"四元组做统一判据。① **机制错配**："exports 等于 opens"（前者管编译/运行期访问、后者额外放行深度反射，③⑥ 段）、"`requires transitive` 等于普通 requires"（前者传递可读性）；② **形态错配**："自动模块等于未命名模块"（前者在 module-path 且隐式 requires 全部、后者在 classpath 且可读所有模块，⑤ 段）、"module-info.class 是普通类"（`ACC_MODULE` + 无方法字段，B 类节选 2）；③ **版本错配**："JEP 396 等于 JEP 403"（默认 deny 与移除开关是两步）、"JEP 415 在 JDK 15"（实际 17，与模块系统无关）、"--illegal-access 在 JDK 9 默认 deny"（实际 permit）；④ **归口错配**："JEP 290/415/400 属于模块系统版本线"（分别是反序列化过滤器、过滤器工厂、默认 UTF-8）、"JDK 9 废除了双亲委派"（第 10 题）、"JEP 451 属于 396/403 两步走"（JDK 21 Agent 告警）。证据：③⑤⑥⑨⑫ 段 + B 类节选 1/2 + 《反射》《类加载与双亲委派》《JDK 动态代理与 SPI》《class 文件结构与字节码指令集》四份对应题。边界：判据的价值在于**可反查**（给出 JEP 编号、属性名或段号），不是罗列结论；本沙盒是 JDK 11，台账里的 16/17/21 行为属规范引用而非本地实测。
- 评分：❌ 只举一两个 3 / ⭕ 两三类 + 大致判据 6 / ✅ 四类齐 + 四元组判据 + 每类给坐标/段号 + 跨指南联动与沙盒边界 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | module-info 五个声明 | P5 |  |  |
| 一 | 2 | 三类模块形态 | P5 |  |  |
| 一 | 3 | 可读性与可访问性 | P5 |  |  |
| 二 | 4 | 强封装三步收紧 | P6 |  |  |
| 二 | 5 | exports 与 opens | P6 |  |  |
| 二 | 6 | 模块路径 vs 类路径 | P6 |  |  |
| 二 | 7 | provides/uses 与 ServiceLoader | P6 |  |  |
| 二 | 8 | module-info.class 结构 | P6 |  |  |
| 三 | 9 | ModuleLayer/Configuration/ModuleFinder | P7 |  |  |
| 三 | 10 | 类加载器与双亲委派影响 | P7 |  |  |
| 三 | 11 | 强封装对反射框架与 Agent | P7 |  |  |
| 三 | 12 | jlink/jrt/describe-module | P7 |  |  |
| 三 | 13 | 四类误用排查 | P6 |  |  |
| 四 | 14 | 框架痕迹 | P7 |  |  |
| 四 | 15 | 六指南分工联动 | P7 |  |  |
| 四 | 16 | 综合代码 JpmsModuleDemo 六问 | P7 |  |  |
| 四 | 17 | 团队模块化规约 | P6 |  |  |
| 五 | 18 | JEP 版本线 | P7 |  |  |
| 五 | 19 | 实测与台账分野 | P7 |  |  |
| 五 | 20 | 四类张冠李戴判据 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 3 题（单向可读性）、第 4 题（261→396→403 三步）、第 8 题（`ACC_MODULE` 与 `Module` 属性）、第 9 题（三层解析）、第 10 题（双亲委派仍在、Bootstrap 仍 null）、第 16 题（六问 + 描述符/推导视图划界）、第 18 题（JEP 分工不串台）、第 20 题（四元组判据），这八组决定 P6 → P7+ 的分水岭。

### B 类节选（`java --describe-module` 与 `javap -v` 实测摘录，OpenJDK 11u）

**节选 1 · `java --describe-module java.sql`**
```
java.sql@11.0.33.1
exports java.sql
exports javax.sql
requires java.base mandated
requires java.transaction.xa transitive
requires java.logging transitive
requires java.xml transitive
uses java.sql.Driver
```
> `mandated` 对应 `java.base` 的隐式必需依赖，`transitive` 对应传递可读性（`requires transitive`）；`uses` 把 JDBC 4.0 的 `Driver` SPI 提升进模块声明。**`@11.0.33.1` 是运行时版本号、`requires` 行序也随 JDK update 变化**（JDK 11.0.2 实测为 `java.xml` / `java.logging` / `java.transaction.xa` / `java.base mandated`，集合完全一致），故版本号与行序均不作跨环境承诺，只作性质对照。

**节选 2 · `javap -v -p module-info.class`（`java.sql`，自 jrt 导出）**
```
  major version: 55
  flags: (0x8000) ACC_MODULE
  this_class: #2                          // "module-info"
  super_class: #0
  interfaces: 0, fields: 0, methods: 0, attributes: 4
Constant pool:
   #5 = Module             #4             // "java.sql"
   #9 = Package            #8             // "java/sql"
  #13 = Module             #12            // "java.base"
  #20 = Utf8               java/sql/Driver
  #21 = Class              #20            // java/sql/Driver
  #23 = Utf8               Module
{
}
Module:
  #5,0                                    // "java.sql"
  4                                       // requires
    #13,8000                                // "java.base" ACC_MANDATED
    #15,20                                  // "java.logging" ACC_TRANSITIVE
    #17,20                                  // "java.transaction.xa" ACC_TRANSITIVE
    #19,20                                  // "java.xml" ACC_TRANSITIVE
  2                                       // exports
    #9,0                                    // java/sql
    #11,0                                   // javax/sql
  0                                       // opens
  1                                       // uses
    #21                                     // java/sql/Driver
  0                                       // provides
ModulePackages:
  #9                                      // java.sql
  #11                                     // javax.sql
```
> 精简摘录（省略 `Last modified`/`size`/`MD5 checksum`/`SourceFile`/`ModuleTarget`、部分常量池行与各行 requires 后的 `#0` 版本槽）；`4 // requires` 下四行已全部列出，与计数对齐。`ACC_MODULE=0x8000`、`super_class=0`、无字段方法；常量池 tag `Module`/`Package` 是 JDK 9 新增的 19/20。这与《class 文件结构与字节码指令集》第 9 题的四层属性表体系同源。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| exports 等于 opens | ❌ 前者管编译/运行期访问，后者额外放行深度反射（③⑥ 段） |
| requires 是对称的 | ❌ ② 段 `sql.canRead(base)=true / base.canRead(sql)=false`，可读性图单向 |
| requires static 是编译期可选依赖 | ❌ JLS 7.7.1 是编译期必需、运行期可选；编译缺模块直接 `module not found`，运行 module-path 不带它仍可启动 |
| requires transitive 等于普通 requires | ❌ 前者传递可读性给下游（`ACC_TRANSITIVE`，B 类节选 2） |
| requires 了就能访问所有 public 包 | ❌ 还要 `exports`；③ 段 `非导出包 sun.misc 不导出=true` |
| classpath 上的 JAR 是自动模块 | ❌ 进未命名模块；自动模块来自 module-path 上无 module-info 的 JAR（⑤⑧ 段） |
| 自动模块 descriptor 的 exports 为空说明它不导包 | ❌ 那是描述符视图；推导出的模块导出所有包（第 16 题④） |
| 具名模块能 requires 未命名模块 | ❌ 不能；未命名模块可读所有模块但不出现在 requires 里 |
| JDK 9 默认就拒绝非法反射 | ❌ JEP 261 默认 `--illegal-access=permit` 仅警告；396 默认 deny、403 移除开关（⑥⑨ 段） |
| JEP 396 等于 JEP 403 | ❌ 16 默认 deny 与 17 移除开关是两步（《反射》第 18 题） |
| --add-opens 开的是 exports | ❌ 开的是 `opens`，放行深度反射；参数级开口不改 module-info |
| JDK 17 以后反射不能用了 | ❌ 已 exports 的 public 成员、本模块内、add-opens 后都可用；抛的是 `InaccessibleObjectException` |
| JEP 451 属于 396/403 两步走 | ❌ JDK 21 动态 Agent 加载告警，独立 JEP |
| module-info.class 是普通类 | ❌ `ACC_MODULE`、super_class=0、无字段方法；主体在 `Module` 属性（B 类节选 2） |
| 常量池 tag 19/20 是 JDK 11 加的 | ❌ `CONSTANT_Module`/`Package` 随 JDK 9 JEP 261 引入 |
| provides 就是 META-INF/services | ❌ 模块声明层绑定；`ServiceLoader` 在具名模块下走独立查找链（⑦ 段、《JDK 动态代理与 SPI》第 6 题） |
| ServiceLoader.load(Module, Class) 是公开重载 | ❌ JDK 11 的 `javap` 只有四个公开 `load` |
| JDK 9 废除了双亲委派 | ❌ 委派逻辑仍在，只是查找先由模块图/包名定位（《类加载与双亲委派》第 10 题） |
| JDK 9 后所有平台类 getClassLoader 都不返回 null | ❌ 真正由 Bootstrap 定义的类（如 `String`）仍返回 null（《反射》第 10 题） |
| ModuleLayer 就是 Configuration | ❌ Finder 找出、Configuration 解析、Layer 实例化；一个 Configuration 可建多层 |
| jrt:/ 是新的类加载器 | ❌ 是 NIO 文件系统，把运行时镜像暴露成路径（④⑧ 段） |
| jlink 只是打包工具 | ❌ 按 ModuleFinder/Configuration 裁剪模块集合生成运行时镜像（JEP 282） |
| --add-modules 等于 --add-opens | ❌ 前者把模块加入解析根集，后者放行深度反射 |
| 模块化只有 JEP 261 一个 JEP | ❌ 9 还有 200/201/220/260/282；16 是 396、17 是 403（⑨ 段） |
| JEP 290/415/400 属于模块系统版本线 | ❌ 分别是 JDK 9 反序列化过滤器、17 过滤器工厂、18 默认 UTF-8，同版本但互不相干 |
| JEP 415 在 JDK 15 | ❌ Release 17（《序列化》第 8、17、18 题） |
| 本示例实测过 JDK 16/17 的强封装默认值 | ❌ 沙盒是 JDK 11；⑥⑨ 段是规范/版本台账，实测在《反射》第 13 题 ⑦ 段 |

---

> 考察逻辑：这是"在包之上加一层显式依赖与导出边界"的题，**第一原理**是 `module-info.java` 声明 requires/exports、JVM 在编译期与运行期都强制可读性检查，强封装由此取代 `--illegal-access` 默认放开；这条决定了模块图形态、可读性/可访问性、JEP 三步收紧与体系联动的全部答案。
> module-info 语法 → 三类模块形态 → 可读性与可访问性 → JEP 261/396/403 → exports/opens 与 setAccessible → 模块路径/类路径与三层解析 → provides/uses → ACC_MODULE 与 Module 属性 → 类加载器影响 → 反射框架与 Agent → jlink/jrt → 四类误用排查 → 框架痕迹 → 综合代码六问 → 体系联动 → 团队规约 → 版本线 → 实测/台账分野 → 四类判据。
> 最能照妖的是"可读性单向且 exports 不等于 opens"、"JEP 261/396/403 是三步"、"自动模块与未命名模块不是一回事"、"module-info.class 的 ACC_MODULE 与 Module 属性"、"双亲委派没有被废除"——讲通就是 P6+；再能讲清"JEP 200/201/220/260/261/282 分工"、"290/415/400 不串台"与"实测 vs 台账"的体系划界，就是 P7+ 架构视角。