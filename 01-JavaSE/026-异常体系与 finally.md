# 异常体系与 finally 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**——不考 JDK 源码逐行流程，改以 **JLS 规范条款、字节码展开规则、编译期检查、版本演进与工程权衡** 撑起 20 题；示例全部为自定义可编译代码，用反射、`javax.tools.JavaCompiler` 内存编译与子进程给出可复现证据。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`ExceptionFinallyDemo`，编译连跑 3 次输出逐字一致；编译诊断只取"成功/失败 + 诊断码"、不打印本地化文案，子进程输出归纳成一句结论，故不受 JDK 版本文案与 JIT 状态影响）。文中规范口径以 JLS 11 / 14.20.2 / 14.20.3 与 JDK 11 Javadoc 为基线；JDK 7（JSR 334 Project Coin）、9（JEP 259）、14（JEP 358）、16（JEP 390）等演进逐处标版本限定。
> 第一原理：**异常是一张"方法契约上的分派表"**——`Throwable` 的两个分支决定编译器要不要管（`RuntimeException`/`Error` 免检），而 `finally` 不是一条指令，是编译器把清理代码**内联到每条退出路径**并用异常表兜底；于是"finally 里的 return 吞异常""try 的返回值先暂存""try-with-resources 把 close 异常挂 suppressed"全从这一条推出：**谁突然完成，谁接管这条路径**。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能画 `Throwable → Error/Exception → RuntimeException` 继承树、说清 checked/unchecked 与 throws/catch 契约；知道 finally 一定（几乎）执行、try-with-resources 自动关闭 |
| **P6（中级）** | 讲清 finally 的多份字节码副本与异常表、return 暂存与"突然完成"覆盖、suppressed 与逆序关闭、cause 链与栈轨迹成本、catch 顺序与精确重抛 |
| **P7+（高级/架构）** | 打通 JLS 11.2.3 编译期检查与覆写规则、athrow/栈展开、fast throw 与 helpful NPE 的版本线、异常 vs 错误码的控制流取舍、框架异常边界与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 checked 说成"运行时抛的异常"）
- 第二层 4 题平均 < 7 分 → 会写 try/catch、不懂编译展开
- 第三层 5 题偏低 → 不会按规范归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 14 题线上治理）→ 有无真实异常治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 异常基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 编译展开与 suppressed 扎实，P6 水平 |
| 141+ | 规范归因 + 治理经验 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 画出异常体系，checked 与 unchecked 的分界在哪？【P5】**
- 高分回答：因为**分界只看继承链、不看语义**，JLS 11.1.1 定义：根是 `Throwable extends Object`，直接子类 `Error` 与 `Exception`，`RuntimeException extends Exception`；**unchecked 异常类 = `RuntimeException` 及其子类 + `Error` 及其子类**，其余 `Throwable` 子类全是 checked（含 `Throwable` 本身、`Exception` 本身）。所以 `extends Exception` 得到 checked、`extends RuntimeException` 得到 unchecked、"Error 也是 unchecked"常被漏掉。JLS 11.2.3：方法体若"能抛出"checked 类型 `E`，而 `E` 不是 `throws` 子句中某类型的子类型，则**编译期错误**；`throws` 是方法契约的一部分，覆写方法不能声明比被覆写方法更宽的 checked 异常（JLS 9.4 / 11.2）。实测（`ExceptionFinallyDemo` ① 段）：`Throwable 的父类=Object / Error 父类=Throwable / Exception 父类=Throwable / RuntimeException 父类=Exception`；`IOException checked=true / NullPointerException checked=false / OutOfMemoryError checked=false / InterruptedException checked=true`。边界：**checked 不是"编译期抛出的异常"**——两类都在运行时抛，只是编译器在编译期检查有没有 handler/`throws`；unchecked 也可以 catch；`Error` 免检是因为"恢复困难或不可能"，`RuntimeException` 免检是因为"编译器信息不足以判定不会发生"——**这两句解释都在 JLS SE 11 的 11.2 正文（"Compile-Time Checking of Exceptions" 开场段，未编号）**：*"Error classes are exempted because they can occur at many points in the program and recovery from them is difficult or impossible."* 与 *"The information available to a Java compiler, and the level of analysis a compiler performs, are usually not sufficient to establish that such run-time exceptions cannot occur"*；**11.2 只有 11.2.1（Exception Analysis of Expressions）/ 11.2.2（Exception Analysis of Statements）/ 11.2.3（Exception Checking）三个编号小节，不存在 11.2.4 / 11.2.5**。反直觉点：**JLS 明文把 `Throwable` 自身列为 checked**（"that is, Throwable and all its subclasses other than RuntimeException and Error and their subclasses"），可自定义异常几乎不会直接继承 `Throwable`；面试里说"checked 就是继承 Exception 的"看似对，实际漏了 `Throwable` 这个特例，也说不出为什么 `Error` 同样免检。
- 评分：❌ 只答"Exception 分两种" 3 / ⭕ 能画继承树、说清两类 6 / ✅ JLS 11.1.1 定义 + 11.2.3 检查 + 覆写规则 + 实测 + "compile-time checking 不是 compile-time throw" 10

**2. `Error`、`Exception`、`RuntimeException` 各管什么？常见异常怎么归类？【P5】**
- 高分回答：因为**三层的语义是"能不能恢复"而非"严不严重"**：`Error` 表示合理应用不应尝试捕获的严重问题（`OutOfMemoryError`、`StackOverflowError`、`NoClassDefFoundError`、`ExceptionInInitializerError`、`LinkageError` 族），`Exception` 是普通程序可能想恢复的异常，`RuntimeException` 是编程错误/调用契约违反（`NullPointerException`、`ClassCastException`、`IllegalArgumentException`/`NumberFormatException`、`IndexOutOfBoundsException`、`ConcurrentModificationException`、JDK 14 起 helpful NPE 还给出"哪个表达式为 null"）。checked 常见：`IOException`/`FileNotFoundException`、`SQLException`、`InterruptedException`、`ClassNotFoundException`、`CloneNotSupportedException`。Oracle 官方口径："If a client can reasonably be expected to recover from an exception, make it a checked exception"。实测（① 段）：`OutOfMemoryError checked=false`、`InterruptedException checked=true`。边界：`Error` **可以被 catch**，只是 JLS 不要求、通常也不该 catch（尤其 OOM 后堆状态不可靠）；`NoClassDefFoundError` 与 `ClassNotFoundException` 名字像但分属 Error/checked Exception（《类加载与双亲委派》第 12 题）；`RuntimeException` 是 `Exception` 子类，所以"checked = extends Exception"仍不严谨（第 1 题）。反直觉点：**`InterruptedException` 是 checked，但 `Thread.sleep` 在 `run()` 里常常被迫吞掉**——正确姿势是恢复中断标志（第 6 题）；把它与 `IllegalMonitorStateException`（unchecked）混为一类，是"按名字猜受检性"的典型失误。
- 评分：❌ 只列异常名 3 / ⭕ 能分层、说清可恢复性 6 / ✅ 三层语义 + 常见类分表 + Oracle 官方口径 + Error 可 catch 边界 + 易混类对 10

**3. `throw`/`throws`/`catch`/`finally` 四个关键字与异常分派是什么关系？【P5】**
- 高分回答：因为**四个关键字分别在"抛出点、契约、分派点、清理点"**：`throw expr` 执行 `athrow` 触发**栈展开**（JLS 11.3，逐层完成未完成的表达式/语句/方法调用，直到找到 handler）；`throws E` 只是编译期契约声明，不"处理"异常；`catch` 按**源码顺序**匹配第一个 `E` 是 "异常类或其父类" 的子句，所以子类 catch 必须在父类前（否则 `compiler.err.except.already.caught`）；`finally` 保证无论 try 以何种原因完成都执行清理（第 4 题）。分派的运行时依据是 class 文件的**异常表**（`from/to/target/type`），不是源码里的一堆 if；找不到 handler 则由线程的未捕获异常处理器收尾。实测（② 段）：`未捕获未声明受检异常=FAIL:compiler.err.unreported.exception.need.to.catch.or.throw`、`throws 声明后=OK`、`覆写 throws 更宽=FAIL:compiler.err.override.meth.doesnt.throw`；⑦ 段 `catch 父类在子类前=FAIL:compiler.err.except.already.caught`。边界：`throw` 后同一方法内后续语句不可达（编译错误）；`throws` 对 unchecked 无意义（可不写）；`catch` 参数若用 multi-catch 联合类型则是隐式 final（第 8 题）；`finally` 里没有"finally 指令"。反直觉点：**`throws` 只是满足编译器，不是处理异常**——实测 `throws 声明后=OK` 只说明编译通过，异常仍会沿栈传播；把 `throws` 当"吞掉异常"或把 catch 顺序当成"优先级排序"而非"首个匹配"，都会在排查时找错方向。
- 评分：❌ 只答四个字面上有什么区别 3 / ⭕ 知契约/分派/清理三层、说清 catch 顺序 6 / ✅ 四角色 + athrow 栈展开 + 异常表 + 三段编译诊断 + "throws 不处理异常" 10

### 第二层：核心机制【区分中级水平】

**4. `finally` 为什么"一定执行"？字节码里到底有没有 finally 指令？【P6】**
- 高分回答：因为**JLS 14.20.2 把 finally 定义为"内联到每条退出路径"**，javac 把 finally 体**复制多份**（正常路径一份、每条异常路径一份），再用 `Exception table` 的 `any` 条目兜住没被 catch 的异常：异常路径先 `astore` 存异常对象，执行 finally 副本，再 `athrow` 重新抛出；正常路径先求值/暂存返回值，执行 finally 副本，再 `ireturn`。所以 class 文件里**没有 finally 指令**，只有冗余字节码与异常表。字节码硬证据（**另用独立小类 `FnBytecode` 经 `javap -c` 观察**，它不属于第 13 题的 `ExceptionFinallyDemo`；等价写法为 `static int withCleanup() { try { return 1; } finally { System.out.print(""); } }`，**具体行号/槽位随异常构造写法变化，文中只作性质断言**）：`0: iconst_1 / 1: istore_0`（暂存返回值）→ `2..7` 打印（finally 副本一）→ `10: iload_0 / 11: ireturn`；`12: astore_1`（异常路径）→ `13..18` 同一段打印（finally 副本二）→ `21: aload_1 / 22: athrow`；异常表 `from 0 to 2 target 12 type any`。`withReturn()` 的性质是：异常路径上 `astore` 存下异常对象后 `athrow` 被 `ireturn` 替换，**异常对象存入局部槽后再没人读**，这就是"吞异常"的字节码根源（第 5 题）；本文所用写法实测为 `4: astore_1 / 5: iconst_2 / 6: ireturn`，而按另一种异常构造写法实测会得到 `10: astore_0 / 11: iconst_2 / 12: ireturn`、异常表 `from 0 to 11 target 10 any`——**行号与槽位不通用，可复现的只有"`astore` 后 `ireturn`、异常被丢弃"这一性质**。边界：`finally` 的"一定"是**语言语义层面的**，JVM 非正常终止（`System.exit`/`halt`、进程被 kill、JVM crash、无限循环）时不执行（第 10 题，实测 ⑧ 段）；`try` 里 `return` 前已完成求值（第 5 题）。反直觉点：**finally 的可靠性来自"代码复制"而不是运行时某个守护机制**——这解释了为什么 `-Xlint:finally` 能静态发现"finally 子句无法正常完成"，也解释了为什么 finally 里抛异常/return 会直接顶掉原来的完成原因；把它想象成"方法返回前回调一次"，就推不出异常路径上那份副本。
- 评分：❌ 只答"一定会执行" 3 / ⭕ 知道编译成多份、说清异常表 6 / ✅ JLS 14.20.2 + 两份副本逐行字节码 + athrow 被 ireturn 替换 + "没有 finally 指令" 10

**5. `try` 里有 `return`、`finally` 里也有 `return`，会发生什么？【P6】**
- 高分回答：因为**完成原因（completion reason）可以被 finally 覆盖**，JLS 14.20.2 的规则是：try 因原因 R 突然完成（return/throw/break/continue）→ 先执行 finally；finally 正常完成 → try 仍以 R 完成；**finally 因原因 S 突然完成 → 整个 try 改以 S 完成，R 被丢弃**。于是：`try { return 1 } finally { return 2 }` 返回 2；`int r=1; try { return r } finally { r=99 }` 返回 1（**返回值在 return 那一刻已求值并暂存到隐藏局部变量**，finally 改的是变量不是暂存值）；若返回的是**对象引用**，暂存的是引用、finally 改对象内容会被调用方看见；finally 里 `return`/`throw` 还会**吞掉正在传播的异常**（含 `Error`），且不留 cause/suppressed 痕迹。`javac -Xlint:finally` 对此报 "finally clause cannot complete normally"。实测（③④ 段）：`finally 只清理=1 / finally 里 return=2 / finally 改局部变量=1`、`return 对象引用后 finally 改内容=[a, b] / return 已求值的 toString 后改内容=[a]`、`-Xlint:finally 警告数=1`、`try 抛异常 + finally return=OK` vs `try 抛异常 + finally 只清理=IllegalStateException:boom`。边界：finally 只做清理、不写 `return`/`throw`/`break`/`continue`；`System.exit` 在 finally 之前调用则 finally 都不执行（第 10 题）；`try-with-resources` 用 suppressed 而不是覆盖（第 6 题）。反直觉点：**"finally 在 return 之前执行"与"finally 改不了返回值"并不矛盾**——前者是顺序，后者是求值时机；能同时讲清 `[a, b]` 与 `[a]` 这组对照（引用 vs 已求值 String），才算真懂"暂存的是值/引用，不是变量"。
- 评分：❌ 只答"finally 会覆盖" 3 / ⭕ 知覆盖与暂存、说清吞异常 6 / ✅ JLS 突然完成规则 + 四探针实测 + 引用/快照对照 + -Xlint 证据 + 规约 10

**6. try-with-resources 怎么处理"业务异常 + 关闭异常"？【P6】**
- 高分回答：因为**两个独立异常只能传播一个**，JLS 14.20.3 的翻译把资源声明展开成嵌套的 try-finally：编译器生成 `primaryExc` 变量保存 try 块抛出的异常；`close()` 再抛异常时，若 `primaryExc != null` 就 `primaryExc.addSuppressed(closeExc)`（**主异常传播、关闭异常挂 suppressed**），否则直接让 close 异常传播；资源为 `null` 时不做 close、不抛 NPE；多个资源**按声明逆序关闭**，且编译器用临时变量保存资源引用（try 块里给原变量重新赋值不影响要关闭的对象）。`AutoCloseable.close() throws Exception`、`Closeable.close() throws IOException`（JLS 14.20.3 与 JDK 7 的 `Throwable.addSuppressed` 同期引入），自定义资源实现前者即可。实测（⑤ 段）：`关闭轨迹=[body, B, A]`、`主异常=main-ex`、`suppressed 数=1 / suppressed[0]=close-A`、`null 资源=OK`。边界：suppressed 默认不打印在普通日志里，需 `getSuppressed()` 或统一日志格式；`addSuppressed(self)` 抛 `IllegalArgumentException: Self-suppression not permitted`（⑥ 段实测）；构造时若 `Throwable` 的 suppression 被禁用，`getSuppressed()` 返回空数组、`addSuppressed` 无效果（第 12 题）；`close()` 里抛 `InterruptedException` 会被挂成 suppressed 且中断标志语义不直观，不推荐。反直觉点：**try-with-resources 解决的不是"少写 finally"，而是"finally 覆盖异常"**——同样是清理时出错，手写 finally 会把业务根因顶掉，TWR 则保留主异常并把清理异常挂成 suppressed；把 TWR 只当语法糖，就答不出为什么 `close()` 异常方向是"挂到主异常"而不是反过来。
- 评分：❌ 只答"自动关闭" 3 / ⭕ 知 suppressed、说清主异常优先 6 / ✅ JLS 14.20.3 翻译 + 逆序关闭 + null 资源 + 实测 + 与 finally 覆盖对照 + 日志边界 10

**7. 异常链、栈轨迹与异常开销怎么讲？【P6】**
- 高分回答：因为**`Throwable` 同时保存"因果链"与"现场证据"**：`cause` 用 `initCause`/构造器表达"一个异常引发另一个"（JDK 1.4 引入异常链），`suppressed` 表达"兄弟代码块里独立发生、为传播主异常而被压下的异常"（JDK 7），`getStackTrace()`/`fillInStackTrace()` 记录栈帧，`printStackTrace()` 把 suppressed 缩进打印在 "Suppressed:" 行。开销主要来自 `fillInStackTrace()` 遍历调用栈 + 分配 `StackTraceElement[]`，加上栈展开与 JIT 去优化，所以**异常不该做常规控制流**。`Throwable` 的 protected 构造器 `Throwable(String, Throwable, boolean, boolean)` 可关闭 suppression 与 writableStackTrace，做高频信号/流控时可把栈深度降为 0；HotSpot 还有 `-XX:+OmitStackTraceInFastThrow` 的 fast-throw 优化（同一位置反复抛 NPE/ArrayIndexOutOfBoundsException 等内置异常时复用**预分配、无栈轨迹**的实例），线上"栈突然消失"多半是它，用 `-XX:-OmitStackTraceInFastThrow` 复现或诊断。实测（⑥ 段）：`writableStackTrace=false 的栈深度=0 / 普通异常栈深度>0=true`。边界：`initCause` 只能成功一次，二次调用抛 `IllegalStateException`（实测 `initCause 二次调用=IllegalStateException:Can't overwrite cause with ...`）；`addSuppressed(null)` 抛 NPE、自抑制抛 IAE（实测 `addSuppressed(self)=IllegalArgumentException:Self-suppression not permitted`）；`Throwable` 实现 `Serializable`，自定义异常要带 `serialVersionUID`（第 11 题）。反直觉点：**"栈轨迹为空"不一定是日志框架吃掉了异常**——可能是 `writableStackTrace=false` 的自定义异常，也可能是 fast-throw 的预分配实例；前者是设计、后者是 JIT 优化，排查方向完全不同，能主动区分这两种的候选人通常真处理过线上"无栈异常"。
- 评分：❌ 只答"异常很慢" 3 / ⭕ 知 cause/suppressed/栈轨迹、说清 fillInStackTrace 6 / ✅ 三机制 + 关闭栈的构造器 + fast-throw 版本口径 + 实测 + initCause/自抑制边界 + "无栈两种成因" 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. JLS 11.2.3 的编译期检查、精确重抛、multi-catch 到底改了什么？【P7】**
- 高分回答：因为**编译器的异常分析是"按表达式能抛出哪些 checked 类型"做静态推导**（JLS 11.2.1/11.2.3），JDK 7（JSR 334 Project Coin，JDK-6943289）在这个分析上做了三件事：**① multi-catch** `catch (IOException|SQLException e)` 把多个同构 catch 合成一个，联合类型的 catch 参数**隐式 final**、其静态类型是这些类型的"最小上界"；**② 精确重抛（precise rethrow）** —— 旧规则把 `catch (Exception e) { throw e; }` 当成抛 `Exception`，现在对（effectively）final 的 catch 参数，编译器能推导"只抛 try 块中实际可能抛出的、且是参数类型子类型、且未被前置 catch 捕获的 checked 类型"；**③ try-with-resources**（第 6 题）。实测（②⑦ 段）：`未捕获未声明受检异常=FAIL:compiler.err.unreported.exception.need.to.catch.or.throw`、`throws 声明后=OK`、`覆写 throws 更宽=FAIL:compiler.err.override.meth.doesnt.throw`；`multi-catch 联合类型=OK`；`JDK 7 精确重抛（try 只抛 IOException，方法只声明 IOException）=OK`——这正是 JDK 6 会编译失败、JDK 7 起能通过的片段。边界：Project Coin 是 **JSR 334 / JDK-6943289**，不是某个 JEP 编号（JEP 流程当时尚未覆盖这批改动），别硬挂 JEP；multi-catch 的各分支**不能互为子类**，且 catch 永不抛出的受检异常会报 `compiler.err.except.never.thrown.in.try`（示例首版用空 try 就踩到这个诊断，改成真的 `new FileReader("x")` 才 OK）；精确重抛要求 catch 参数不被重新赋值。反直觉点：**精确重抛是"编译器更聪明了"，不是"异常类型变了"**——同一个 `throw e;` 在 JDK 6 与 7 的运行时行为完全一样，差别只在 `throws` 子句能写多窄；把它讲成"JDK 7 新增了一种异常"，等于没读 JLS 11.2 的异常分析规则。
- 评分：❌ 只答"JDK 7 可以 multi-catch" 3 / ⭕ 知三项改进、说清 final 参数 6 / ✅ JLS 11.2 静态分析 + JSR 334 坐标 + 三段编译诊断 + never.thrown 边界 + "运行时行为没变" 10

**9. 异常表与 JVM 分派怎么工作？`catch` 为什么不能"先父后子"？【P7】**
- 高分回答：因为**分派是 class 文件里的表驱动查找**：`athrow` 触发后，JVM 在当前方法的 `exception_table` 中按条目顺序查 `[from, to)` 覆盖的 pc、`type` 是抛出异常类的同类或父类；命中即把操作数栈的异常引用压入并跳到 `target`（handler），未命中则**弹出当前栈帧**、回到调用者继续查表，直到找到或到线程顶部交由未捕获异常处理器。catch 子句编译成一条条 `type` 不同的异常表条目（顺序即源码顺序），所以父类在前会把子类条目全挡住，javac 直接报 `compiler.err.except.already.caught`（实测 ⑦ 段）；`finally` 的兜底条目 `type=any`（`java.lang.Throwable` 的任意子类，编译为 catch-all）。栈展开会逐层完成未完成的表达式/语句/调用，`finally` 副本就在这些路径上执行（第 4 题）。`StackWalker`（**JDK 9 / JEP 259**）提供比 `Throwable.fillInStackTrace()`/ `getStackTrace()` 更廉价、可按需裁剪的栈遍历能力，适合框架取调用方信息而非造异常。实测（④ 段）：`try 抛异常 + finally 只清理=IllegalStateException:boom`（异常确实传播到调用方）；③ 段字节码异常表 `from 0 to 2 target 12 type any`。边界：异常表匹配的是**编译期已知的静态类型**，运行时异常对象的实际类型决定 `instanceof` 式匹配；`-XX:-OmitStackTraceInFastThrow` 影响的是异常对象构造、不影响分派；`StackWalker` 需要 `RETAIN_CLASS_REFERENCE` 等 option 才能拿 `Class<?>`。反直觉点：**异常表是"按 pc 区间 + 类型"的静态表，不是运行时 try/catch 嵌套结构**——这解释了为什么 finally 必须靠复制代码覆盖所有 `from..to` 区间，也解释了为什么 JIT 内联后栈帧数会变、而异常传播语义不变；把分派想成"JVM 逐级看源码括号"就说不清 `any` 条目与 `-Xlint:finally` 的关系。
- 评分：❌ 只答"按顺序匹配" 3 / ⭕ 知异常表四字段、说清栈展开 6 / ✅ 表驱动分派 + any 条目 + 编译诊断 + StackWalker/JEP 259 + 实测 + "静态表非源码嵌套" 10

**10. `finally` 什么情况下不执行？【P7】**
- 高分回答：因为**finally 的保证是"try 语句以某种原因完成"时的语言语义，不是"进程退出前的钩子"**：① `System.exit(int)` / `Runtime.halt(int)` / `Runtime.getRuntime().exit()` —— `exit` 先跑 shutdown hook，但**当前 try 的 finally 不执行**；② 进程被 OS kill（SIGKILL）、`kill -9`、容器 OOMKilled、断电/JVM crash；③ 线程被 `Thread.stop()`（JDK 1.2 弃用，26 移除，`ThreadDeath` 属 Error）暴力终止或守护线程随 JVM 退出；④ try 块内**无限循环/永久阻塞**且无异常无 return，控制流根本没到"完成"那一步；⑤ JVM 在 `finally` 之前就没了（如本地代码崩溃）。实测（⑧ 段）：用 `ProcessBuilder` 启动自身执行 `try { System.exit(0); } finally { println("CHILD-FINALLY"); }`，父进程读回 `子进程输出含 CHILD-FINALLY=false / 退出码=0`——**用子进程隔离**保证不污染主流程，输出全确定。边界：shutdown hook 里能做的清理与 finally 不是一回事；`try-with-resources` 在这些场景同样不保证 close；`interrupt()` **不会**跳过 finally（协作式取消，《线程生命周期、创建方式与 wait / sleep》第 6 题）；"finally 一定执行"在面试里通常指 try 正常/异常/return 三条路径，答题时先说清这个前提再补例外。反直觉点：**`System.exit` 不是"抛异常"也不是"return"，它让整个 JVM 生命周期提前结束，栈展开根本不发生**——所以 `finally` 副本再怎么复制也轮不到执行；能举出"用子进程验证而不是在主进程里调 exit"这个实验设计，本身就说明懂为什么这条边界难测。
- 评分：❌ 只答"System.exit" 3 / ⭕ 能列三四类、说清语义前提 6 / ✅ 五类场景 + 子进程实测 + shutdown hook 区别 + "栈展开未发生"根因 + 协作式取消边界 10

**11. 自定义异常怎么设计？受检还是非受检？【P7】**
- 高分回答：因为**异常类型也是 API 契约**，判据沿用 Oracle 官方口径："客户端能合理恢复 → checked，不能 → unchecked"。工程五条：**① 命名与继承** —— `XxxException extends Exception`（checked）或 `extends RuntimeException`（业务异常/参数校验常用）；不要直接继承 `Throwable` 或 `Error`；**② 构造器四件套** —— 无参、`(String)`、`(String, Throwable)`、`(Throwable)`，把 cause 传下去别丢根因；**③ `serialVersionUID`** —— `Throwable implements Serializable`，跨进程/RPC/缓存时显式声明避免反序列化 `InvalidClassException`；**④ 不加无意义栈** —— 高频信号可考虑 `writableStackTrace=false` 的 protected 构造器（第 7 题）；**⑤ 异常转译（exception translation）** —— 底层 `SQLException`/`IOException` 在边界转成业务异常并保留 cause，避免上层接口被具体存储技术污染。自定义异常**不要在 finally 里 new/抛**（第 5 题）。实测（⑥ 段）：`initCause 二次调用=IllegalStateException:Can't overwrite cause with ...`，说明 cause 是一次性契约；② 段 `覆写 throws 更宽=FAIL:...` 说明接口/覆写也受 `throws` 约束。边界：`@SuppressWarnings` 与 `sneaky throw`（泛型擦除绕过受检检查）属技巧、不进规约；JEP 358（**JDK 14**，`-XX:+ShowCodeDetailsInExceptionMessages`，**JDK 15 起默认开启**，JDK-8233014）让 NPE 消息直指哪个表达式为 null，减少手写 `Objects.requireNonNull` 的一部分需求；`Objects.requireNonNull`/`requireNonNullElse`（JDK 9）仍是参数校验的 fail-fast 正规做法。反直觉点：**"业务异常都用 RuntimeException"不是规范，是一种架构取舍**——它把恢复决策从方法签名移到文档/全局 handler（Spring `@ExceptionHandler`）；能说清"checked 是编译期契约、unchecked 是把契约挪到框架层"，比争论哪种更好更判 P7。
- 评分：❌ 只答"继承 Exception 或 RuntimeException" 3 / ⭕ 能列构造器与 cause、说清可恢复性 6 / ✅ 官方判据 + 五条设计口径 + JEP 358 版本线 + 异常转译 + "契约挪到框架层" 10

**12. `Throwable` 的 cause / suppressed / 栈轨迹有哪些硬边界？【P7】**
- 高分回答：因为**这三条链路各自有不可违反的自洽规则**：`cause` —— `initCause` 只能成功一次（未初始化的 cause 才允许设置），二次调用抛 `IllegalStateException`；构造器 `(Throwable cause)` 等价于初始化后不可再改；`cause` 不成环（构造时检查）。`suppressed` —— `addSuppressed` 线程安全、由 try-with-resources 自动调用；**不能自抑制**（`IllegalArgumentException: Self-suppression not permitted`）、参数不能是 null；若异常用 `enableSuppression=false` 的 protected 构造器创建，则 `getSuppressed()` 恒为空数组且 `addSuppressed` 无效果。栈轨迹 —— `fillInStackTrace()` 可重填、`setStackTrace()` 可改写；`writableStackTrace=false` 时 `getStackTrace()` 返回零长数组，且 `fillInStackTrace`/`setStackTrace` 都不生效。实测（⑥ 段）：`writableStackTrace=false 的栈深度=0 / 普通异常栈深度>0=true`、`addSuppressed(self)=IllegalArgumentException:Self-suppression not permitted`、`initCause 二次调用=IllegalStateException:Can't overwrite cause with ...`。边界：一个异常可以**同时有 cause 和多个 suppressed**，`printStackTrace()` 把 suppressed 缩进在 "Suppressed:" 行；`getSuppressed()` 返回数组副本；日志框架若只打 `e.getMessage()` 会丢掉 suppressed 与栈（第 14 题）。反直觉点：**cause 与 suppressed 是两种正交关系，不是"高级版 cause"**——cause 是因果链（A 引发 B），suppressed 是兄弟分支里为传播主异常而被压下的独立异常（TWR 的 try 块 vs 编译器生成的 finally）；JDK 11 `Throwable.addSuppressed` 源码只校验 `exception == this`（自抑制，抛 `IllegalArgumentException: Self-suppression not permitted`）与 `exception == null`（NPE），**完全不检查与 cause 的关系**；Javadoc 原话 *"An exception may have suppressed exceptions while also being caused by another exception"*，并在 `printStackTrace` 文档给出"一个异常同时带 cause 与多个 suppressed"的样例。探针实测（`CauseSuppressedProbe`）：把一个异常的 **cause 本身** `addSuppressed` 进去，得到 `cause=c / suppressed 数=1 / suppressed[0]==cause=true`，只有 `addSuppressed(e)` 才抛 IAE——**只有自抑制才抛 IAE；cause 与 suppressed 是正交维度、可同时存在**，把两者混用不会触发任何异常。
- 评分：❌ 只答"都能附加异常" 3 / ⭕ 知 cause 一次、自抑制非法 6 / ✅ 三条硬边界 + 构造器开关 + 实测 + "cause 与 suppressed 正交、可共存" + 日志影响 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `ExceptionFinallyDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次输出逐字一致**；内存编译用 `javax.tools.JavaCompiler`，`System.exit` 段用子进程隔离，输出不依赖本地化诊断文案、GC、计时或 JIT 状态）
> 六问：① ① 段如何由继承链推出 checked/unchecked 判定？② ② 段三段内存编译分别验证 JLS 11.2 的哪条规则？③ ③ 段为什么 `[a, b]` 与 `[a]` 会同时出现，④ 段又如何体现"完成原因覆盖"？④ ⑤ 段 `suppressed[0]=close-A` 与"关闭轨迹 `[body, B, A]`"说明什么？⑤ ⑥ 段三条 `Throwable` 边界各对应哪个规范约束？⑥ ⑦⑧ 段为什么用子进程和内存编译，而不直接打印诊断文案？

```java
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.OutputStream;
import java.net.URI;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import javax.tools.Diagnostic;
import javax.tools.DiagnosticCollector;
import javax.tools.JavaCompiler;
import javax.tools.JavaFileObject;
import javax.tools.SimpleJavaFileObject;
import javax.tools.ToolProvider;

/**
 * 异常体系与 finally 机制演示（JDK 11 可编译运行）。
 *
 * 概念型示例：全部为自定义代码。用反射核对 Throwable 继承链、用 javax.tools.JavaCompiler
 * 在内存中验证"编译期检查 / -Xlint:finally / catch 顺序 / 精确重抛"，
 * 用运行时探针验证 finally 与 return、吞异常、try-with-resources 的 suppressed 与逆序关闭、
 * Throwable 栈轨迹开关、以及 System.exit 下 finally 不执行（子进程隔离）。
 *
 * 输出全确定性：不依赖 GC、计时、调度顺序或 JIT 状态；编译诊断只取"成功/失败 + 诊断码"，
 * 不打印本地化完整文案；子进程输出按行读取后归纳成一句结论。
 */
public class ExceptionFinallyDemo {

    static final JavaCompiler COMPILER = ToolProvider.getSystemJavaCompiler();

    /** 内存源码对象 */
    static class Src extends SimpleJavaFileObject {
        final String code;
        Src(String name, String code) {
            super(URI.create("string:///" + name.replace('.', '/') + ".java"), Kind.SOURCE);
            this.code = code;
        }
        @Override public CharSequence getCharContent(boolean ignoreEncodingErrors) { return code; }
    }

    /** 返回 "OK" 或 "FAIL:<诊断码>"，不做本地化文案断言 */
    static String compile(String name, String body, List<String> options) {
        DiagnosticCollector<JavaFileObject> dc = new DiagnosticCollector<>();
        JavaCompiler.CompilationTask task = COMPILER.getTask(null, null, dc,
                options == null ? Arrays.asList("-proc:none", "-d", "_verify/ecomp") : options,
                null, Arrays.asList(new Src(name, body)));
        boolean ok = task.call();
        if (ok) return "OK";
        for (Diagnostic<? extends JavaFileObject> d : dc.getDiagnostics()) {
            if (d.getKind() == Diagnostic.Kind.ERROR) return "FAIL:" + d.getCode();
        }
        return "FAIL";
    }

    public static void main(String[] args) throws Exception {
        if (args.length > 0 && "--exit-child".equals(args[0])) {
            try { System.exit(0); } finally { System.out.println("CHILD-FINALLY"); }
            return;
        }

        new File("_verify/ecomp").mkdirs();
        System.out.println("① 异常体系：继承链与 checked/unchecked 判定：");
        System.out.println("  Throwable 的父类=" + Throwable.class.getSuperclass().getSimpleName()
                + " / Error 父类=" + Error.class.getSuperclass().getSimpleName()
                + " / Exception 父类=" + Exception.class.getSuperclass().getSimpleName()
                + " / RuntimeException 父类=" + RuntimeException.class.getSuperclass().getSimpleName());
        System.out.println("  IOException checked=" + isChecked("java.io.IOException")
                + " / NullPointerException checked=" + isChecked("java.lang.NullPointerException")
                + " / OutOfMemoryError checked=" + isChecked("java.lang.OutOfMemoryError")
                + " / InterruptedException checked=" + isChecked("java.lang.InterruptedException"));

        System.out.println("② 编译期检查（JLS 11.2.3，内存编译三段）：");
        List<String> opts = Arrays.asList("-proc:none", "-d", "_verify/ecomp");
        System.out.println("  未捕获未声明受检异常=" + compile("C1",
                "import java.io.*; class C1 { void m(){ new FileReader(\"x\"); } }", opts));
        System.out.println("  throws 声明后=" + compile("C2",
                "import java.io.*; class C2 { void m() throws IOException { new FileReader(\"x\"); } }", opts));
        System.out.println("  覆写 throws 更宽=" + compile("C3",
                "import java.io.*; class C3 { static class P { void m() throws java.io.FileNotFoundException {} } "
                + "static class S extends P { void m() throws IOException {} } }", opts));

        System.out.println("③ finally 与 return 的四组探针：");
        System.out.println("  finally 只清理=" + f1() + " / finally 里 return=" + f2()
                + " / finally 改局部变量=" + f3());
        System.out.println("  return 对象引用后 finally 改内容=" + f4()
                + " / return 已求值的 toString 后改内容=" + f5());
        System.out.println("  -Xlint:finally 警告数=" + countFinallyWarnings());

        System.out.println("④ finally 的 return 吞异常：");
        System.out.println("  try 抛异常 + finally return=" + swallow()
                + " / try 抛异常 + finally 只清理=" + call(() -> rethrow()));

        System.out.println("⑤ try-with-resources：suppressed 与逆序关闭：");
        List<String> order = new ArrayList<>();
        try (Res a = new Res("A", order, true); Res b = new Res("B", order, false)) {
            order.add("body");
            throw new IllegalStateException("main-ex");
        } catch (IllegalStateException e) {
            System.out.println("  关闭轨迹=" + order + " / 主异常=" + e.getMessage());
            System.out.println("  suppressed 数=" + e.getSuppressed().length
                    + " / suppressed[0]=" + e.getSuppressed()[0].getMessage());
        }
        System.out.println("  null 资源=" + call(() -> { try (Res n = null) {} return "OK"; }));

        System.out.println("⑥ Throwable 的栈轨迹与抑制机制：");
        NoStack ns = new NoStack("no-stack");
        System.out.println("  writableStackTrace=false 的栈深度=" + ns.getStackTrace().length
                + " / 普通异常栈深度>0=" + (new IllegalStateException("x").getStackTrace().length > 0));
        IllegalStateException self = new IllegalStateException("self");
        System.out.println("  addSuppressed(self)=" + call(() -> { self.addSuppressed(self); return "OK"; }));
        System.out.println("  initCause 二次调用=" + call(() -> {
            IllegalStateException e = new IllegalStateException("e");
            e.initCause(new RuntimeException("c")); e.initCause(new RuntimeException("c2")); return "OK";
        }));

        System.out.println("⑦ catch 顺序、multi-catch 与精确重抛（内存编译）：");
        System.out.println("  catch 父类在子类前=" + compile("C4",
                "class C4 { void m(){ try{} catch(Exception e){} catch(IllegalArgumentException e){} } }", opts));
        System.out.println("  multi-catch 联合类型=" + compile("C5",
                "import java.io.*; class C5 { void m(){ try{ new FileReader(\"x\"); } "
                + "catch(IOException|IllegalArgumentException e){ e.getMessage(); } } }", opts));
        System.out.println("  JDK 7 精确重抛（try 只抛 IOException，方法只声明 IOException）=" + compile("C6",
                "import java.io.*; class C6 { void m() throws IOException { "
                + "try { new FileReader(\"x\"); } catch (Exception e) { throw e; } } }", opts));

        System.out.println("⑧ finally 并非绝对执行（子进程 System.exit）：");
        System.out.println("  " + exitChildFinally());
    }

    static boolean isChecked(String cn) throws ClassNotFoundException {
        Class<?> c = Class.forName(cn);
        return !RuntimeException.class.isAssignableFrom(c) && !Error.class.isAssignableFrom(c);
    }

    static int f1() { try { return 1; } finally { /* 只清理 */ } }
    static int f2() { try { return 1; } finally { return 2; } }
    static int f3() { int r = 1; try { return r; } finally { r = 99; } }
    static List<String> f4() {
        List<String> r = new ArrayList<>(Arrays.asList("a"));
        try { return r; } finally { r.add("b"); }
    }
    static String f5() {
        List<String> r = new ArrayList<>(Arrays.asList("a"));
        try { return r.toString(); } finally { r.add("b"); }
    }
    /** -Xlint:finally 对 "finally 子句无法正常完成" 的警告条数 */
    static int countFinallyWarnings() {
        DiagnosticCollector<JavaFileObject> dc = new DiagnosticCollector<>();
        COMPILER.getTask(null, null, dc,
                Arrays.asList("-proc:none", "-Xlint:finally", "-d", "_verify/ecomp"), null,
                Arrays.asList(new Src("F1", "class F1 { int m(){ try { return 1; } finally { return 2; } } }"))).call();
        int n = 0;
        for (Diagnostic<? extends JavaFileObject> d : dc.getDiagnostics())
            if (d.getKind() == Diagnostic.Kind.WARNING || d.getKind() == Diagnostic.Kind.MANDATORY_WARNING) n++;
        return n;
    }
    static String swallow() { try { throw new IllegalStateException("boom"); } finally { return "OK"; } }
    static String rethrow() { throw new IllegalStateException("boom"); }

    interface Body { String run() throws Exception; }
    static String call(Body b) {
        try { return b.run(); } catch (Exception e) { return e.getClass().getSimpleName() + ":" + e.getMessage(); }
    }

    /** 自定义资源：close 可抛异常，轨迹写入共享 list */
    static class Res implements AutoCloseable {
        final String name; final List<String> order; final boolean failClose;
        Res(String name, List<String> order, boolean failClose) { this.name = name; this.order = order; this.failClose = failClose; }
        @Override public void close() throws Exception {
            order.add(name);
            if (failClose) throw new Exception("close-" + name);
        }
    }
    /** 关闭 writableStackTrace 的自定义异常 */
    static class NoStack extends RuntimeException {
        NoStack(String msg) { super(msg, null, true, false); }
    }
    /** 子进程验证 System.exit 下 finally 不执行 */
    static String exitChildFinally() throws Exception {
        String cp = System.getProperty("java.class.path");
        String java = System.getProperty("java.home") + File.separator + "bin" + File.separator + "java";
        Process p = new ProcessBuilder(java, "-cp", cp, "ExceptionFinallyDemo", "--exit-child")
                .redirectErrorStream(true).start();
        String out;
        try (java.io.InputStream in = p.getInputStream()) {
            out = new String(readAll(in), StandardCharsets.UTF_8).trim();
        }
        p.waitFor();
        return "子进程输出含 CHILD-FINALLY=" + out.contains("CHILD-FINALLY") + " / 退出码=" + p.exitValue();
    }
    static byte[] readAll(java.io.InputStream in) throws Exception {
        ByteArrayOutputStream bos = new ByteArrayOutputStream();
        byte[] buf = new byte[1024]; int n;
        while ((n = in.read(buf)) != -1) bos.write(buf, 0, n);
        return bos.toByteArray();
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致；下列为按段归纳，完整 stdout 见代码块运行结果）：`① Throwable 的父类=Object / Error 父类=Throwable / Exception 父类=Throwable / RuntimeException 父类=Exception`、`IOException checked=true / NullPointerException checked=false / OutOfMemoryError checked=false / InterruptedException checked=true`；`② 未捕获未声明受检异常=FAIL:compiler.err.unreported.exception.need.to.catch.or.throw / throws 声明后=OK / 覆写 throws 更宽=FAIL:compiler.err.override.meth.doesnt.throw`；`③ finally 只清理=1 / finally 里 return=2 / finally 改局部变量=1`、`return 对象引用后 finally 改内容=[a, b] / return 已求值的 toString 后改内容=[a]`、`-Xlint:finally 警告数=1`；`④ try 抛异常 + finally return=OK / try 抛异常 + finally 只清理=IllegalStateException:boom`；`⑤ 关闭轨迹=[body, B, A] / 主异常=main-ex`、`suppressed 数=1 / suppressed[0]=close-A`、`null 资源=OK`；`⑥ writableStackTrace=false 的栈深度=0 / 普通异常栈深度>0=true`、`addSuppressed(self)=IllegalArgumentException:Self-suppression not permitted`、`initCause 二次调用=IllegalStateException:Can't overwrite cause with java.lang.RuntimeException: c2`；`⑦ catch 父类在子类前=FAIL:compiler.err.except.already.caught / multi-catch 联合类型=OK / JDK 7 精确重抛（try 只抛 IOException，方法只声明 IOException）=OK`；`⑧ 子进程输出含 CHILD-FINALLY=false / 退出码=0`。逐问归因：① `isChecked` 直接实现 JLS 11.1.1：`!RuntimeException.isAssignableFrom(c) && !Error.isAssignableFrom(c)`，四个样例覆盖 checked 的 `IOException`/`InterruptedException` 与两类 unchecked（第 1、2 题）。② 依次验证 11.2.3「能抛出的 checked 必须 catch 或 throws」、11.2.3 的豁免（声明后通过）、9.4/11.2 的覆写 `throws` 不能更宽；诊断码是稳定的编译器 key，避免本地化文案差异（第 8、9 题）。③ `[a, b]` 是 `return r` 暂存**引用**后 finally `r.add("b")` 改对象内容，调用方看到修改后的 List；`[a]` 是 `return r.toString()` 在 return 处**已求值成 String 快照**，finally 改不到；`1/2/1` 分别对应"finally 正常完成保留 R"、"finally 的 return 改以 S 完成"、"暂存值不受变量改写影响"（JLS 14.20.2，第 4、5 题）。④ 多资源按声明**逆序**关闭（B 后 A）；A 的 `close()` 抛 `close-A`，但主异常仍是 `main-ex`，关闭异常经 `addSuppressed` 挂到主异常；`null 资源=OK` 证明编译器生成的 finally 对 null 资源跳过 close 且不抛 NPE（JLS 14.20.3，第 6 题）；同段之外的 `④ try 抛异常 + finally return=OK` 则是 finally 的 return 改以 S 完成、吞掉 R 的直接样本（第 5 题）。⑤ 分别对应"writableStackTrace=false 关闭栈记录"、`addSuppressed` 禁止自抑制、`initCause` 一次性契约（第 7、12 题）。⑥ 内存编译只取"成功/失败 + 诊断码"，`System.exit` 段用子进程隔离，都是为了让**八段输出全确定**；若直接打印 `Diagnostic.getMessage(Locale)`，不同 JDK/中文 locale 会变；若在主进程调 `exit`，后面的段根本跑不到（第 10 题）。边界：本例**没有**跑 fast-throw（需高频触发 + JIT 重编译）、没有跑 JDK 14+ 的 helpful NPE、没有验证 `Error` 被 catch 后的恢复路径；② 段编译出的 class 落在 `_verify/ecomp`（示例开头 `mkdirs`），不写系统临时目录；编译诊断码属 javac 实现细节但跨本机 3 次稳定，文中只作性质断言。反直觉点：**八段输出里没有一次真实 OOM、没有打印一行栈轨迹、没有浮点耗时，却把"继承树 → 编译期检查 → 字节码展开 → suppressed → Throwable 边界 → 精确重抛 → 进程终止例外"整条主线证明完了**——面试官给一段全确定性示例，考的是能否把每个现象归到 JLS 条款与编译器协作，而不是找异常栈；能同时说清 `[a, b]` 与 `[a]` 的分野、以及"为什么用诊断码而不是诊断文案"，才与背八股的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清 finally 与 suppressed 6 / ✅ 六问全对 + 实测输出逐条归因 + 内存编译/子进程设计取舍 + 字节码坐标 + 边界诚实 10

**14. 线上异常治理怎么做？"吞异常"有哪些具体形态？【P7】**
- 高分回答：因为**异常的代价集中在"证据丢失"而非"抛的那一下"**，治理分四层：**① 不吞** —— `catch (Exception e) {}`、`catch` 只打 `e.getMessage()`（丢栈、丢 suppressed）、`finally { return ...; }`（实测 ④ 段吞掉 `IllegalStateException`）、`throws` 当处理、异常转译不带 cause；**② 保留现场** —— 统一日志格式打印完整栈 + `getSuppressed()` 与 `getCause()`，MDC 带 traceId，业务异常带错误码与上下文但不把敏感数据塞 message；**③ 边界转译与重试** —— 底层技术异常转业务异常保留 cause，可重试异常与不可重试异常分类，重试要有退避与上限；`InterruptedException` 必须恢复中断标志（《线程生命周期、创建方式与 wait / sleep》第 6 题）；**④ 成本与可观测** —— 异常不做常规控制流（第 15 题），`fillInStackTrace()` 与栈展开是主要开销；对"日志里栈突然消失"要想到 `-XX:+OmitStackTraceInFastThrow` 的预分配异常，用 `-XX:-OmitStackTraceInFastThrow` 或查早期同类日志定位（第 7 题）；监控侧按异常类型/数量/首次栈深度告警。实测（④ 段 `try 抛异常 + finally return=OK`、⑤ 段 `suppressed[0]=close-A`、⑥ 段 `writableStackTrace=false 的栈深度=0`）分别给出吞异常、suppressed 被静默、无栈异常三种"证据丢失"的可观察样本。边界：`@ExceptionHandler`/全局 handler 不是"吞"，它要有明确的响应契约；`CompletableFuture` 会把链上异常包成 `CompletionException`（`join` 抛裸 `CancellationException` 是特例，《CompletableFuture 异步编程》第 9 题）；Spring 声明式事务默认只对 `RuntimeException`/`Error` 回滚，checked 需 `rollbackFor`（第 16 题）。反直觉点：**线上最难查的不是"异常没打日志"，而是"打了日志但根因被替换"**——finally 的 return、异常转译丢 cause、fast-throw 的无栈实例，三种都会留下一条"看起来正常"的异常记录；能把这三个成因归并到"证据链"一条主线，才是 P7 的治理视角。
- 评分：❌ 只答"别吞异常、打日志" 3 / ⭕ 能列四层、说清 cause/suppressed 6 / ✅ 四层治理 + 五类吞异常形态 + fast-throw 诊断 + 三种证据丢失实测 + 框架边界 10

**15. 异常 vs 返回码 / `Optional` 怎么选？为什么不能用异常做控制流？【P6】**
- 高分回答：因为**异常路径的成本与语义都和普通分支不对等**：`throw` 要构造 `Throwable` + `fillInStackTrace()` 遍历栈 + JVM 栈展开逐层查异常表 + 可能触发 JIT 去优化，而 `if`/返回值是可预测分支；更关键的是语义——异常表达"这条路走不通"，把正常的"查不到/校验不通过"做成异常，会让调用契约、日志与监控都被噪音污染。分维度：**可预期的"无结果"** → `Optional<T>`（JDK 8）/ 返回 `null` 需显式约定；**可恢复的业务分支** → 结果对象/错误码 + 明确枚举；**契约违反/不可继续** → unchecked（`IllegalArgumentException`、`Objects.requireNonNull`）；**调用方可合理恢复的外部失败** → checked 或带 cause 的业务异常；**跨进程/跨层** → 错误码 + 异常转译，别把栈轨迹当协议传输。《Integer 缓存池与装箱拆箱》**第 11 题（重载、parseInt、switch 边界）与第 13 题 ⑦ 段**的实测给出两个可对照样本（**不是本指南第 13 题的 ⑦ 段**，本指南那一段是 catch 顺序/multi-catch/精确重抛的内存编译）：`int c = map.get("k") → NullPointerException:null` 是"用 null 表达无结果 + 自动拆箱"翻车，`switch(Integer) 拆箱=two` 说明包装类型参与分支前也会拆箱。边界：`Optional` 不是"到处都用"——JDK 设计初衷是返回类型提示，不建议做字段/参数/序列化（`Optional` 是 value-based class，JEP 390 相关口径）；异常在极冷路径上开销可接受，别用微基准否定异常机制本身；`Integer.parseInt` 失败抛 `NumberFormatException`（unchecked）属于"契约违反"的典型。反直觉点：**判据不是"性能"而是"发生频率 + 是否可预期"**——同一段代码里 1% 的失败用异常合适，50% 的"查不到"用异常就是控制流滥用；能同时指出 `Optional` 自身的 value-based 边界和 fast-throw 只影响高频内置异常，才不会把结论说成"异常一律慢/一律别用"。
- 评分：❌ 只答"异常慢" 3 / ⭕ 能列维度、说清可预期性 6 / ✅ 五维度选型 + 成本四段 + 实测样本 + Optional value-based 边界 + "频率/可预期性"判据 10

**16. 框架里异常边界怎么处理？受检异常在 lambda / 事务 / 异步里会怎样？【P7】**
- 高分回答：因为**框架把"谁来处理异常"从方法调用者挪到了容器层**，四组典型：**① 函数式接口** —— `java.util.function` 的 `Function`/`Consumer`/`Supplier` 不声明 checked 异常，lambda 里抛受检异常要么包成 unchecked 保留 cause、要么写支持受检的自定义函数式接口；这是"JDK 8 lambda 与 checked 契约不兼容"的直接后果。**② Spring 事务** —— `@Transactional` 默认只对 `RuntimeException`/`Error` 回滚，checked 异常不回滚，需 `@Transactional(rollbackFor = ...)`；且异常若在方法内被 catch 吞掉，事务拦截器看不到就不会回滚（第 14 题）。**③ 全局 handler** —— `@ControllerAdvice`/`@ExceptionHandler` 把异常映射成 HTTP 状态与错误体，是"unchecked 契约挪到框架层"的落地（第 11 题）。**④ 异步编排** —— `CompletableFuture` 把链上异常包成 `CompletionException`，`exceptionally`/`handle`/`whenComplete` 三件套分工（`whenComplete` 不改结果），`cancel` 后 `join`/`get`/`getNow` 抛**裸** `CancellationException`（《CompletableFuture 异步编程》第 9 题）；异常在异步栈里会丢失提交点上下文，需要显式传 traceId。实测（② 段 `未捕获未声明受检异常=FAIL:...` 与 ⑥ 段异常链边界）分别给出"契约检查"与"cause 不能丢"的最小证据；本例未跑 Spring/CF 代码（沙盒只有 JDK 11，按"未验证的代码不进文档"只给语义与版本口径）。边界：`sneaky throw` 绕过受检检查属技巧、会误导调用者；`@Transactional` 的 rollbackFor 是框架语义不是 JLS 规则；CF 的 `join` 与 `get` 包装差异在 JDK 11 源码里已核过（文档《CompletableFuture 异步编程》第 9 题）。反直觉点：**"框架帮我处理异常"往往等于"框架替我决定回滚与响应码"**——同一个 checked 异常，在普通方法里由编译器逼调用者处理，在 lambda 里被包装、在事务里不回滚、在 CF 链里变 `CompletionException`；能按"契约在谁手里"把四种场景串起来，比背框架注解更判 P7。
- 评分：❌ 只答"Spring 会处理" 3 / ⭕ 能列三四组、说清 checked 与 lambda 6 / ✅ 四组边界 + Spring 回滚口径 + CF 包装特例 + 沙盒诚实性 + "契约在谁手里" 10

**17. 重构一段"finally 里 return"的代码，给出可写进规约的口径。【P7】**
- 高分回答：因为**这类代码把"清理"与"决定返回值"耦合在同一块**，重构三步：**① 拆开路径** —— finally 只放幂等的清理（释放锁/关闭连接/清 ThreadLocal），返回值由 try/catch 正常路径或方法末尾统一给出；**② 保留证据** —— 清理本身可能失败时，用 try-with-resources 让 close 异常进 suppressed，或 catch 后 `primary.addSuppressed(cleanupExc)`，绝不 `throw` 新异常顶掉原异常；**③ 显式兜底** —— 需要"无论如何都返回统一结果"时用 `try { ... } catch (Exception e) { log(e); return fallback; } finally { cleanup(); }`，让 `return` 在 finally 之外；清理失败要影响结果时，把布尔状态带出 finally 再在正常路径判断。规约六条：`finally` 无 return/throw/break/continue；开 `-Xlint:finally`（实测 `-Xlint:finally 警告数=1`）；资源用 TWR；catch 只转译不吞、保留 cause；异常日志打全栈 + suppressed；`InterruptedException` 恢复中断标志。实测（③ 段 `finally 里 return=2`、④ 段 `try 抛异常 + finally return=OK`、⑤ 段 `suppressed[0]=close-A`）分别是"返回值被顶掉""异常被吞""正确保留证据"三种可对照样本。边界：`-Xlint:finally` 是编译期警告、默认构建常未开启，CI 应显式加；清理动作要**幂等**（TWR 的 close 可能被多条路径触发）；`System.exit` 场景 TWR 也不保证 close（第 10 题）。反直觉点：**重构的杠杆不是"换个写法"，而是把"完成原因"的唯一决定权交还给正常路径**——finally 一旦能突然完成，JLS 14.20.2 就允许它顶掉 R，任何代码审查都救不回来；能把这条规范理由写进规约，比列十条"不要写 return"更经得住追问。
- 评分：❌ 只答"把 return 移出去" 3 / ⭕ 能列规约、说清 suppressed 替代 6 / ✅ 三步重构 + 六条规约 + 三组实测对照 + JLS 14.20.2 根因 + 幂等/System.exit 边界 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把异常体系的版本演进串成一条线，标出 JEP / JSR 与形态。【P7】**
- 高分回答：**因为 `Throwable` 继承树与异常表分派从 JDK 1.0 到 21 几乎未变、后续改动全落在证据链与契约落点上，所以**版本线要按"体系 → 异常链 → 语言层 → 诊断/预警"串：主线是「**JDK 1.0 立体系 → 1.4 立异常链 → 5/7 补语言层 → 9/14/16 补可观测与迁移预警**」：**JDK 1.0** `Throwable`/`Error`/`Exception`/`RuntimeException` 继承树、checked 编译期检查、`try/catch/finally`、`Thread.stop` 的 `ThreadDeath`（JLS 11.1 列的异步异常成因之一，JDK 26 移除 stop）；**JDK 1.4** 引入**异常链**（`Throwable(Throwable)`/`initCause`/`getCause`）与 `StackTraceElement`/`getStackTrace()`，从"只有消息"到"可追溯因果与栈"；**JDK 5** 泛型/枚举/自动装箱（异常类本身无结构性重写，`@Deprecated` 注解化）；**JDK 7（JSR 334 Project Coin，JDK-6943289）** multi-catch、精确重抛、try-with-resources，同期 `Throwable.addSuppressed`/`getSuppressed` 与 "Suppressed:" 打印格式（实测 ⑦ 段 `精确重抛=OK`、⑤ 段 `suppressed 数=1`）；**JDK 8** lambda/`CompletableFuture`/`Optional`，把异常契约推向"函数式接口不声明 checked"的新问题（第 16 题）；**JDK 9（JEP 259）** `StackWalker` 提供比 `fillInStackTrace()` 更轻的栈遍历，同时包装类构造器首次 `@Deprecated(since="9")`；**JDK 14（JEP 358）** Helpful NullPointerExceptions（`-XX:+ShowCodeDetailsInExceptionMessages`，**JDK 15 起默认开启**，JDK-8233014）；**JDK 16（JEP 390）** 把 8 个包装类列为 value-based、构造器 deprecated for removal、`-Xlint:synchronization` 与 `-XX:DiagnoseSyncOnValueBasedClasses` 预警；**JDK 21（JEP 444）** 虚拟线程仍沿用同一 `Throwable`/异常表模型，`StructuredTaskScope` 把失败传播收进作用域；**JDK 26（JDK-8368226）** 移除 `Thread.stop()`，异步异常成因里那条历史遗留项退场。边界：Project Coin 是 **JSR 334 / JDK-6943289** 而非 JEP 编号；`Throwable` 的继承树与 checked/unchecked 定义从 JDK 1.0 到 21 **无结构性重写**（与 AQS 在 JDK 14 的 JDK-8229442 重写形成对照，《AQS》第 18 题）；截至 JDK 25 结构化并发仍是预览（JEP 505）。反直觉点：**演进了二十多年，`Throwable` 四类完成原因与异常表分派几乎原封不动**——变的全在"证据链"（cause → suppressed → helpful NPE → StackWalker）与"契约落点"（方法签名 → lambda/框架/异步作用域）；能按"这次改动落在 JLS 哪一条 / 哪个 JDK 类的哪个字段"串版本线，比按年份背新特性更能判 P7+。
- 评分：❌ 只答 JDK 7 的 TWR 3 / ⭕ 知六七节点、分清形态 6 / ✅ 完整演进线 + JSR/JEP/issue 坐标 + 内核未重写 + 对照 AQS + "证据链与契约落点" 10

**19. 把本指南与类初始化顺序、类加载、String、equals/hashCode、线程生命周期、JMM、CompletableFuture、Integer 缓存、运行时内存与 OOM、Java 21 串成体系。【P7】**
- 高分回答：主线是「**异常是"路径突然完成"的载体，其余指南决定了这些路径从哪里来**」：① **《类初始化与对象初始化顺序》** —— `<clinit>` 抛异常包成 `ExceptionInInitializerError`（Error 族），首次之后变 `NoClassDefFoundError`，正是"cause 链 + 状态不可逆"的实例（第 2、12 题）。② **《类加载与双亲委派》** —— `ClassNotFoundException`（checked）与 `NoClassDefFoundError`（Error）分属两类、四级异常归因把 `LinkageError` 族从 `Exception` 里分出来。③ **《String 不可变与常量池》** —— `NumberFormatException`、`StringIndexOutOfBoundsException` 是 unchecked，`substring`/`replace` 无变化时可能返回 this；文本块/缩进方法的版本批次与本指南的 JEP 线同构。④ **《equals 与 hashCode》** —— `equals` 契约要求对称/一致，异常不该从 `equals` 里抛；`BigDecimal.equals` 看 scale 的语义分层与"异常语义分层"同源。⑤ **《线程生命周期、创建方式与 wait / sleep》** —— `InterruptedException` 是 checked 且抛 IE 时**中断标志被清除**，`IllegalMonitorStateException` 是 unchecked；`Thread.stop` 的 `ThreadDeath` 是 Error（第 10 题）。⑥ **《JMM》** —— 异常不改变 happens-before 规则；`final` 域语义与"构造期 this 逸出"反而会让异常现场更难复现。⑦ **《CompletableFuture 异步编程》** —— `CompletionException` 包装、`CancellationException` 裸抛特例、`exceptionally`/`handle`/`whenComplete` 是"异常契约挪到异步链"（第 16 题）。⑧ **《Integer 缓存池与装箱拆箱》** —— 拆箱 NPE、条件表达式类型提升 NPE、`NumberFormatException` 都属于 unchecked；JEP 358 的 helpful NPE 与 JEP 390 的 value-based 预警在两份指南里共用版本线。⑨ **《运行时内存区域与 OOM 调优》** —— `OutOfMemoryError` 是 Error、OOM 归因矩阵里 98%/2% 阈值与 heap dump 是"异常之后的排查"，cgroup OOMKilled 则**连异常栈都没有**（第 10 题的进程终止例外）。⑩ **《Java21 新特性》** —— JEP 441 `when`/穷尽性、JEP 440 记录模式的形态错配，与本指南第 20 题"版本/形态错配"判据同构。统一取舍：**本指南管"路径怎么突然完成、证据怎么保留"，其余指南管"路径由哪条初始化/类加载/拆箱/线程/异步/内存规则触发"**。反直觉点：**`Throwable` 树是整套体系的交叉点，却是最不适合单独背的知识点**——同样一条 NPE，源头可能是拆箱、条件表达式类型提升、`Map.get` 返回 null、构造期半初始化或 helpful NPE 的消息差异，归因全在另外十份指南里；能指出"异常是症状、触发规则在别处"，才是 P7+ 的体系视角。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清异常归因 6 / ✅ 十点联动 + 统一取舍 + 硬联动坐标 + "异常是症状" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**规范条款 + 版本 + 实现坐标 + 语义**"四元组做统一判据，四类最典型：① **体系错配** —— "checked 异常是编译期抛出的"（编译期只做检查，JLS 11.2）、"checked 就是 extends Exception"（`Throwable` 自身也是 checked，第 1 题）、"Error 不能被 catch"（能，只是不该）、"NPE 是 checked"（unchecked）；判据是回 JLS 11.1.1/11.2.3 与继承链。② **展开错配** —— "finally 是方法返回前的回调"（无 finally 指令、多份副本 + 异常表）、"finally 改不了返回值所以改对象也没用"（引用 vs 已求值快照，实测 `[a, b]` vs `[a]`）、"finally 绝对执行"（`System.exit` 反例，实测 ⑧ 段）、"try-with-resources 只是语法糖"（suppressed 与逆序关闭是语义）；判据是回 JLS 14.20.2/14.20.3 与 `javap -c`。③ **版本/形态错配** —— "Project Coin 是某个 JEP"（JSR 334 / JDK-6943289）、"helpful NPE 是 JDK 14 默认开启"（14 需 `-XX:+ShowCodeDetailsInExceptionMessages`，**15 起默认**）、"精确重抛改变了运行时行为"（只放宽 `throws` 推导）、"StackWalker 属于异常体系"（JDK 9 / JEP 259 的独立 API）；判据是核 JEP History/Status、JSR 与 `@Deprecated.since()`。④ **同版误并** —— 把 JEP 390 的 value-based 预警、JDK 14 的 AQS 重写、JDK 21 虚拟线程都算进"异常体系的演进"（同期/同 umbrella 但不同组件）；判据是"改动是否落在 `Throwable`/`javac` 异常分析/JLS 第 11、14.20 章"。设计口径：**状态台账（版本/坐标）+ finally 只清理 + TWR + 保留 cause/suppressed + 异常不做控制流 + 全局日志与 fast-throw 诊断**，六条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 26 的 `Thread.stop` 移除）；`Throwable` 内核 1.0→21 未变。反直觉点：**这四类错误没有一类是"API 用错"，全是"体系、展开、版本形态、组件归属记混"**——面试官追问 finally 时真正照妖的从来不是能不能背"一定会执行"，而是能不能把现象钉到 JLS 条款与异常表条目；能给出"核 JLS/JSR-JEP History + 回实现坐标 + 看 `javap -c`"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + JLS/JSR/JEP 出处 + 实测反例 + 设计六口径 + 数据截止 + "错在语义非 API" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | Throwable 体系与 checked 分界 | P5 |  |  |
| 概念 | 2 | Error/Exception/Runtime 语义 | P5 |  |  |
| 概念 | 3 | 四关键字与异常分派 | P5 |  |  |
| 机制 | 4 | finally 的字节码展开 | P6 |  |  |
| 机制 | 5 | return 暂存与突然完成覆盖 | P6 |  |  |
| 机制 | 6 | TWR 与 suppressed | P6 |  |  |
| 机制 | 7 | 异常链、栈轨迹与开销 | P6 |  |  |
| 底层 | 8 | 编译期检查与精确重抛 | P7 |  |  |
| 底层 | 9 | 异常表与 JVM 分派 | P7 |  |  |
| 底层 | 10 | finally 不执行的场景 | P7 |  |  |
| 底层 | 11 | 自定义异常设计 | P7 |  |  |
| 底层 | 12 | cause/suppressed/栈硬边界 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 线上异常治理 | P7 |  |  |
| 实战 | 15 | 异常 vs 返回码/Optional | P6 |  |  |
| 实战 | 16 | 框架异常边界 | P7 |  |  |
| 实战 | 17 | 重构 finally return | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP/JSR | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 4、5、6、8、13、19 题——最能区分"会写 try/catch"和"懂编译展开、suppressed、精确重抛与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| checked 异常在编译期抛出 | ❌ 两类都在运行时抛；JLS 11.2 只做编译期 handler/throws 检查 |
| checked = extends Exception | ❌ unchecked 是 RuntimeException 与 Error 的子类；`Throwable` 自身也算 checked |
| Error 不能被 catch | ❌ 能 catch，只是 JLS 不要求、通常也不该（OOM 后状态不可靠） |
| throws 是处理异常 | ❌ 只是编译期契约，异常仍沿栈传播 |
| catch 按"优先级"选择 | ❌ 按源码顺序首个类型匹配；父类在前报 `except.already.caught` |
| class 文件里有 finally 指令 | ❌ 无；JLS 14.20.2 内联到每条退出路径 + 异常表 `any` 兜底 |
| finally 绝对执行 | ❌ `System.exit`/`halt`、进程被 kill、JVM crash、无限循环时不执行（实测子进程） |
| finally 改了返回值 | ❌ 返回值在 return 处已求值暂存；改局部变量无效 |
| finally 改不了返回值所以改对象也没用 | ❌ 暂存引用时改对象内容生效（`[a, b]`），已求值的 String 快照不变（`[a]`） |
| finally 里 return 只是"最后返回" | ❌ 突然完成 S 顶掉原因 R：吞异常（含 Error）、不留 cause/suppressed |
| -Xlint:finally 能报出来 | ✅ 对"finally 子句无法正常完成"给警告（实测 1 条） |
| try-with-resources 只是少写 finally | ❌ 主异常优先、close 异常 `addSuppressed`；手写 finally 会覆盖根因 |
| 多个资源按声明顺序关闭 | ❌ 逆序关闭（实测 `[body, B, A]`） |
| null 资源在 TWR 里会 NPE | ❌ 编译器生成的 finally 跳过 null 资源（实测 `null 资源=OK`） |
| suppressed 会默认打印 | ❌ 需 `getSuppressed()` 或统一日志格式；`printStackTrace` 才带 "Suppressed:" |
| cause 与 suppressed 是一回事 | ❌ cause 是因果链、suppressed 是兄弟分支被压下的独立异常；二者正交、可同时存在（Javadoc "may have suppressed exceptions while also being caused by another exception"） |
| 把 cause 加进 suppressed 会抛 IAE | ❌ addSuppressed 只禁自抑制与 null；把 cause 本身 addSuppressed 进去实测成功 |
| addSuppressed(自己) 可以 | ❌ `IllegalArgumentException: Self-suppression not permitted` |
| initCause 可以改多次 | ❌ 一次性契约，二次调用抛 IllegalStateException |
| 栈为空一定是日志丢了 | ❌ 可能是 `writableStackTrace=false`，也可能是 fast-throw 预分配异常（`-XX:-OmitStackTraceInFastThrow`） |
| 精确重抛改变了运行时 | ❌ JDK 7/JSR 334 只让 `throws` 推导更精确，运行时行为不变 |
| Project Coin 有 JEP 编号 | ❌ JSR 334 / JDK-6943289（multi-catch、TWR、精确重抛） |
| helpful NPE 是 JDK 14 默认开启 | ❌ JEP 358 在 14 需 `-XX:+ShowCodeDetailsInExceptionMessages`，JDK 15 起默认 |
| StackWalker 是异常体系的一部分 | ❌ JDK 9 / JEP 259 的独立栈遍历 API |
| JEP 390 / JDK 14 AQS 重写属于异常演进 | ❌ 分属 value-based 预警与 AQS Node/status 重写，改动未落在 Throwable/JLS 11、14.20 |
| finally 里写 throw/break/continue 没事 | ❌ 同属突然完成，会顶掉原完成原因；规约只放幂等清理 |

---

> 考察逻辑：这是"路径怎么突然完成、证据怎么保留"的题，**第一原理**是异常是一张"方法契约上的分派表"——`Throwable` 的两个分支决定编译器要不要管（`RuntimeException`/`Error` 免检），而 `finally` 不是一条指令，是编译器把清理代码内联到每条退出路径并用异常表兜底；于是"finally 里的 return 吞异常""try 的返回值先暂存""try-with-resources 把 close 异常挂 suppressed"全从这一条推出：谁突然完成，谁接管这条路径。
> 继承树与 checked 分界 → 三层语义与常见异常 → 四关键字与异常表 → finally 字节码展开 → return 暂存与覆盖 → suppressed 与逆序关闭 → cause/栈开销 → 编译期检查与精确重抛 → 异常表分派 → 进程终止例外 → 自定义异常 → Throwable 硬边界 → 综合代码六问 → 线上治理 → 异常 vs 返回码 → 框架边界 → 重构规约 → 版本演进 → 十指南体系联动 → 四类张冠李戴判据。
> 最能照妖的是 checked 只是编译期检查、Error 同样免检、class 文件里没有 finally 指令、返回值在 return 处已暂存、引用与已求值快照的分野、主异常优先而 close 异常挂 suppressed、精确重抛只改 `throws` 推导、System.exit 下栈展开根本不发生——讲通就是 P6+；再能讲清异常表 `any` 条目与 `-Xlint:finally` 的关系、cause 与 suppressed 的正交性、fast-throw 与 helpful NPE 的版本收口、"异常是症状、触发规则在别处"的体系划界，就是 P7+ 架构视角。