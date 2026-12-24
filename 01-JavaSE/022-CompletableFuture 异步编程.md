# CompletableFuture 异步编程 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**——实现即考点。必须覆盖核心字段/状态机（`result`/`stack`）、关键方法流程（`uniApply`/`unipush`/`postComplete`/`tryFire`）、CAS/依赖链路径、异常与执行器实现细节。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`CompletableFutureDemo`，编译连跑 3 次输出逐字一致；并发段用 `CountDownLatch` 对齐，不依赖 GC/调度时序）。**① 段的 `commonPool 并行度=2` 是本机 3 核的 `availableProcessors()-1`，随机器核数变化**，属环境取值而非固定断言。文中 JDK 源码坐标以 **OpenJDK 8u / JDK 11** 为基线，JDK 9（JEP 266）、JDK 12、JDK 21 及以后演进逐处标版本限定。
> 第一原理：**CompletableFuture 不是"一个跑线程的 Future"，而是一张由 `result` 与 `Completion` 栈驱动的无阻塞依赖图**——因为每个阶段只在依赖完成时被"触发"（tryFire），所以编排不占线程、回调链可一气呵成推进；而"谁去执行回调"被外置成 Executor 参数，于是**编排与执行载体解耦**，这也决定了它和 commonPool、虚拟线程、结构化并发的全部关系。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 知道 Future 阻塞取结果的局限、CF 可显式完成与链式编排；会写 `supplyAsync`/`thenApply`/`join`；分得清同步回调、`*Async`、指定 Executor 三种形态 |
| **P6（中级）** | 讲清 `result`/`stack` 两字段、Completion 栈与 `postComplete` 触发链、默认 `ForkJoinPool.commonPool()`、异常传播三件套（`exceptionally`/`handle`/`whenComplete`）、`allOf`/`anyOf` 语义、cancel 的异常完成本质、超时与显式 Executor 治理 |
| **P7+（高级/架构）** | 打通 `uniApply`/`unipush`/`tryFire` 逐行流程、CAS 与 VarHandle/Unsafe 演进、JMM 可见性凭据、JEP 266 子类化机制、commonPool 线程饥饿死锁、与虚拟线程/结构化并发的正交关系、体系联动与选型口径 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 CF 当成"更好用的 FutureTask"）
- 第二层 4 题平均 < 7 分 → 会用 API、不懂依赖图状态机
- 第三层 5 题偏低 → 不会按源码归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 14 题饥饿死锁）→ 有无真实异步编排治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 异步编排基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 依赖图与异常/执行器机制扎实，P6 水平 |
| 141+ | 源码逐行 + 饥饿治理 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. Future 的局限是什么？CompletableFuture 凭什么算"可编排"？【P5】**
- 高分回答：因为 **`Future` 只给出"任务在哪完成、结果在哪取"的契约**，取结果只能 `get()` 阻塞或 `isDone()` 轮询，没有"完成后接着做"的钩子，所以多个异步任务的组合只能靠手写线程/队列/回调嵌套；`CompletableFuture`（**JDK 8，@since 1.8**，Oracle《Concurrency Utilities Enhancements in Java SE 8》新增类之一）同时实现 `Future` 与 **`CompletionStage`**：既能被显式完成（`complete`/`completeExceptionally`/`cancel`），又能注册依赖动作，在**依赖完成时触发**而非等待时阻塞。它实现 **38 个** `CompletionStage` 方法（JDK 11 `CompletionStage.java` 声明数：4 单输入词干×3 + 3 双路×3 + 3 竞速×3 + `handle`/`whenComplete`×3 + `exceptionally` + `toCompletableFuture`），覆盖变换（`thenApply`）、消费（`thenAccept`）、扁平组合（`thenCompose`）、双路组合（`thenCombine`）、异常恢复（`exceptionally`/`handle`）、聚合（`allOf`/`anyOf`）等族。证据层：`Future` 接口的 5 个核心方法与 `CompletableFuture` 的 `CompletionStage` 实现是两套叠加契约；`cancel` 在 Javadoc 里被明确定义为 `completeExceptionally(new CancellationException())` 的等价形式。边界：CF **不持有/管理执行它的线程**（"this class has no direct control over the computation that causes it to be completed"，JDK 9 类文档原话），所以它不是 `FutureTask` 的增强版，而是**依赖图节点 + 显式完成契约**；`CompletableFuture` 类文档还说明所有 `CompletionStage` 方法彼此独立实现、不受子类覆写其他方法影响。反直觉点：**"Completable" 说的是"可被任何人显式完成"，不是"会自动把任务跑完"**——一个 `new CompletableFuture<>()` 如果没人 `complete()`、也没人注册的任务去完成它，`join()` 会永远挂住；把它当 `FutureTask` 用是概念起点就错。
- 评分：❌ 只答"Future 阻塞、CF 不阻塞" 3 / ⭕ 知显式完成与链式、说不清两套契约 6 / ✅ Future 局限 + Future/CompletionStage 双契约 + 38 方法族 + JDK 8 归属 + 不持有计算 + "Completable" 语义 10

**2. `CompletionStage` 的方法族有什么命名规律？怎么不背 API 也能选对？【P5】**
- 高分回答：因为**方法名本身编码了"输入形态 + 执行方式 + 结果形态"三段信息**，所以按规律推比背清单可靠：**① 前缀/词干** —— `thenApply`(Function→值)、`thenAccept`(Consumer→Void)、`thenRun`(Runnable→Void)、`thenCompose`(Function→`CompletionStage`，扁平化避免 `CompletableFuture<CompletableFuture<T>>`)、`thenCombine`/`thenAcceptBoth`(两路)、`applyToEither`/`acceptEither`(竞速)、`exceptionally`/`handle`/`whenComplete`(异常面)、`allOf`/`anyOf`(静态聚合)；**② 后缀** —— 无后缀由完成线程或任意调用 completion 方法的线程执行，`Async` 走默认执行器，`Async(…, Executor)` 走指定执行器；**③ 返回值** —— 每个方法都返回**新的** `CompletableFuture`（Javadoc 明确 "All CompletionStage methods return CompletableFutures"），构成不可变依赖图而非就地改状态。证据层：`CompletableFuture` 类文档列出 `AsynchronousCompletionTask` 标记接口（异步任务对象实现它，**CF 实例本身不实现**，实测 `CompletableFutureDemo` ① 段特意注明了这一点），以及 `minimalCompletionStage()`（JDK 9）为"只暴露 CompletionStage 方法"的受限视图。边界：不是每个词干都有全套三形态变体（`allOf`/`anyOf` 只有静态版）；`handle` 与 `whenComplete` 的回调参数都是 `(result, throwable)` 且**其一为 null**，不是"同时给值和异常"；`exceptionally` 在 JDK 12 才有 `exceptionallyAsync`/`exceptionallyCompose` 变体。反直觉点：**`thenApply` 返回新阶段，但注册动作并不"占用"原阶段**——同一个 `CompletableFuture` 上挂多个 `thenApply`，完成时它们都会被触发，形成一父多子的依赖图（源码里就是 `stack` 上压多个 Completion 节点）；把链想成"一条流水线"就解释不了扇出与 `allOf` 扇入。
- 评分：❌ 只背 thenApply/thenAccept 3 / ⭕ 知三段规律、说清 Async 与返回值 6 / ✅ 词干/后缀/返回值三规律 + 38 方法族 + 新阶段与扇出 + 标记接口边界 + JDK 12 变体 10

**3. 非 async、`*Async`、`*Async(…, Executor)` 三种形态的执行线程分别是什么？【P5】**
- 高分回答：因为**回调的"触发"与"执行"是两件事**，Javadoc 给出明确分野：**非 async** 依赖动作"may be performed by the thread that completes the current CompletableFuture, or by any other caller of a completion method"（由完成线程或任意调用完成方法的线程执行）；**带 `Async` 且未给 Executor** 一律走 `ForkJoinPool.commonPool()`（若其并行度不足 2，则"a new Thread is created to run each task"）；**带 `Async` 且给 Executor** 提交给该执行器。实测（`CompletableFutureDemo` ① 段）：主线程 `complete("A")` 后，`sync = A/main（含主名=true）`、`async = A/在commonPool=true`、`commonPool 并行度=2`——非 async 回调确实由完成线程（main）同步跑完，`*Async` 落在 commonPool 工作线程。证据层：JDK 9 类文档原话 *"All async methods without an explicit Executor argument are performed using the ForkJoinPool.commonPool()"（**规范/类文档节选 · `java.util.concurrent.CompletableFuture` 类 Javadoc，Oracle JDK 9*）；`defaultExecutor()`（JEP 266，JDK 9）可被子类覆写替换默认执行器。边界：非 async 的"完成线程执行"是**允许**而非**保证**——若阶段在注册前已完成，注册方线程可能直接执行回调；因此回调里不能假设线程身份、不能放阻塞 I/O（会拖住完成者）；`supplyAsync` 的"异步"指提交动作，不是"结果自动异步返回"。反直觉点：**`thenApply` 明明没带 Async，却可能跑在一个你完全没配置的线程上**——它是"被触发时顺手执行"，不是"在注册线程执行"；线上在回调里塞 RPC/DB 调用把 `complete()` 的线程（可能是 NIO event loop 或业务线程）堵死，就是从这个误解来的。
- 评分：❌ 只答"Async 用线程池" 3 / ⭕ 分得清三种、说不清非 async 的"允许"口径 6 / ✅ 三形态 + Javadoc 原话 + 实测证据 + 并行度不足 2 的例外 + 回调线程身份边界 10

### 第二层：核心机制【区分中级水平】

**4. `result` 与 `stack` 两个字段怎么撑起整个状态机？【P7】**
- 高分回答：因为**"结果是否完成"与"完成后要触发谁"必须能被不同线程原子地推进**，JDK 8u 的 `CompletableFuture` 只用两个 `volatile` 字段：`volatile Object result`（`null` 表示未完成；正常值或 `AltResult`——把异常/包装后的 `CompletionException` 装箱）与 `volatile Completion stack`（依赖动作的 **Treiber 栈**栈顶）。完成时用 CAS 把 `result` 从 `null` 改成结果（成功者唯一），随即 `postComplete()` 弹栈逐个 `tryFire`，每个 Completion 又写出自己依赖阶段的 `result` 并触发它的 `postComplete()`，于是整条依赖图可以在一次完成事件里被"一气呵成"推进。因为压栈靠 `tryPushStack`（CAS 改 `stack`）、弹栈靠 `postComplete`，**注册回调与完成任务全程无锁**。证据层（**源码节选 · `java.util.concurrent.CompletableFuture`，OpenJDK 8u，字段声明**）：
```java
volatile Object result;       // Either the result or boxed AltResult
volatile Completion stack;    // Top of Treiber stack of dependent actions
```
`AltResult` 是内部静态类；`Completion` 本身继承 `ForkJoinTask` 并实现 `Runnable`、`AsynchronousCompletionTask`，`next` 指向栈中下一个节点。边界：JDK 9 起 CAS 逐步由 `Unsafe` 迁到 **VarHandle**（`RESULT`/`STACK`/`NEXT`，JEP 193/JEP 266 同期实现改进），但**两字段的状态机模型没变**；"stack 是栈"意味着同层回调**后进先出**、不保证注册顺序，别把触发顺序当成契约。反直觉点：**CF 没有 `state` 状态位、没有 `waitStatus`、没有阻塞队列**——它靠"result 非空即完成 + 无锁栈存依赖"两件东西实现事件驱动；把它和 `FutureTask` 的 `state`/`WaitNode` 或 AQS 的 CLH 队列讲成一套，就答不出为什么百万级依赖阶段不需要额外线程。
- 评分：❌ 只答"有结果字段和回调链" 3 / ⭕ 知两字段与 CAS、说清 AltResult/栈 6 / ✅ 两字段 + Treiber 栈 + postComplete 链 + 无锁 + VarHandle 演进 + 栈顺序非契约 + 与 FutureTask/AQS 划界 10

**5. 从 `thenApply` 到 `postComplete`，把 Completion 链逐行走一遍。【P7】**
- 高分回答：因为**回调必须在"未完成"与"已完成"两种时序下都只执行一次**，流程被拆成入栈与触发两段：**① 注册** —— `thenApply(fn)` 先查 `fn` 非 null，若 `(r = result) != null` 直接 `uniApplyNow(r, fn)` 立即执行；否则构造 `UniApply` 节点（持有 `executor`、`dep` 下游、`fn`、源阶段），调 `unipush(c)` 自旋 `tryPushStack(c)` CAS 压入 `stack`——CAS 失败且 `result` 仍为 null 就重试，若发现 `result` 已非空则把 `c.next` 置空并 `c.tryFire(0)` 立即触发；**② 完成** —— `completeValue`/`completeThrowable` 用 CAS 写 `result`，成功即 `postComplete()`；**③ 触发** —— `postComplete` 循环从 `stack` 弹出节点、`tryFire` 执行，非 null 的 `executor` 决定"提交给执行器"还是"当前线程直接跑"，下游 `dep` 的 `result` 被写出后继续它自己的 `postComplete`。证据层：方法名坐标为 `java.util.concurrent.CompletableFuture.uniApply` / `unipush` / `tryPushStack` / `postComplete` / `UniApply.tryFire`（OpenJDK 8u）；`uniApply` 还负责把回调抛出的异常包装成 `AltResult(CompletionException)` 写进下游。边界：`tryFire` 带 mode 参数（同步/异步/嵌套），不同 Completion 子类（`UniApply`/`UniAccept`/`UniRun`/`UniCompose`/`BiApply`/`BiRelay`/`OrApply`/`AnyOf` 等（JDK 11 源码无 `AllOf` 类，and 树节点是 `BiRelay`、聚合完成类是 `AnyOf`））流程骨架相同、差别在 `fn` 与依赖个数；JDK 9+ 用 VarHandle 操作 `NEXT`，但 `unipush` 的自旋语义不变。反直觉点：**`postComplete` 是"完成者线程顺手把整条链跑完"，不是"线程池逐个调度"**——一个长 `thenApply` 链在非 async 形态下可能全在 `complete()` 那一线程上执行完；这也解释了为什么一个慢回调会拖住上游完成方，以及为什么 `*Async` 才真正把工作切出去。
- 评分：❌ 只答"注册回调、完成时调用" 3 / ⭕ 知入栈/触发两阶段、说清 unipush 时序 6 / ✅ 逐行走法 + 方法名坐标 + 两种时序只执行一次 + Completion 子类族 + 完成者线程连锁推进 10

**6. 默认执行器 `ForkJoinPool.commonPool()` 的线程模型是什么？为什么要显式给 Executor？【P6】**
- 高分回答：因为**CF 把"执行"外置**，默认执行器就成了全局共享资源：`ForkJoinPool.commonPool()` 自 **JDK 8** 提供（`ForkJoinPool.commonPool()` 与 `getCommonPoolParallelism()` 是 JDK 8 新增方法），工作线程**全是 daemon**，采用工作窃取；commonPool 默认并行度 = `Runtime.getRuntime().availableProcessors() - 1`（`ForkJoinPool.makeCommonPool()`，JDK 8），可用 `java.util.concurrent.ForkJoinPool.common.parallelism` 覆盖，并行度设 0 或不足 2 时 CF 的 Javadoc 说会"**为每个任务新建一个 Thread**"。它原本为 **CPU 密集的分治任务**设计，池子被**整个 JVM 共享**：并行流（`Stream.parallel()`）、未指定池的 `ForkJoinTask`、`*Async` 回调都挤在同一池。所以阻塞 I/O 或 `join()` 等待 CF 的任务放进去，会占满并行度并拖垮无关模块（第 14 题）。证据层：实测 `① commonPool 并行度=2`（**本机 3 核 → `availableProcessors()-1 = 2`，该值随机器核数变化**，16 核机器上为 15，属环境取值而非固定断言）、`⑥ 非 commonPool=true / 自定义池=true`——显式 `Executors.newFixedThreadPool(2)` 后 4 个阻塞任务都完成且不碰 commonPool；`ForkJoinPool` 类文档还列 `common.threadFactory`/`common.exceptionHandler`/`common.maximumSpares`（默认 256）等系统属性。边界：`newFixedThreadPool` 的线程**不是 daemon**、需 `shutdownNow()`（示例结尾做了）；`commonPool` 不响应 `shutdown()`；`ManagedBlocker` 是 FJP 对阻塞任务的补偿机制，但 CF 的普通 `supplyAsync` 不会自动用它。反直觉点：**"默认线程池"其实是"全局 CPU 池"**——它不是 CF 私有的线程池，也不按 CF 的使用量伸缩隔离；把 `supplyAsync` 当"提交到一个专用异步池"，等于把整个 JVM 的并行能力当自己的资源池，这是线上最常见的隐性耦合。
- 评分：❌ 只答"默认用 ForkJoinPool" 3 / ⭕ 知 daemon/并行度、说清共享与阻塞风险 6 / ✅ 线程模型 + 并行度实数与属性 + 并行度<2 例外 + 共享池实证 + ManagedBlocker 边界 10

**7. `exceptionally`、`handle`、`whenComplete` 有什么本质区别？异常怎么在链上传播？【P6】**
- 高分回答：因为**异常在 CF 里被当作一种 `result`（`AltResult`）沿依赖图传播**，所以每个阶段要么消费它、要么改写它、要么原样放行：下游的 `thenApply`/`thenCompose` 在异常完成时不执行，直接把异常传给自己的下游；**`exceptionally`** 仅在上游异常时触发，正常返回即**终止传播**并给出兜底值；**`handle`** 成功/异常都触发，返回值直接成为新结果，可转换也可再抛；**`whenComplete`** 两者都触发但**返回值被忽略**，新阶段镜像原结果，**异常继续向下游传播**。包装规则：链上以 `CompletionException` 传递，`join()`/`getNow()` 直接抛 `CompletionException`（cause 为原异常），`get()` 抛 `ExecutionException`（cause 与 CompletionException 的 cause 相同，JDK 9 类文档原话）。实测（`CompletableFutureDemo` ② 段）：`whenComplete 观察到 ex=CompletionException`、`exceptionally=fallback:java.lang.IllegalStateException: boom / handle=handled:CompletionException`、`whenComplete 链的 join 抛=CompletionException / cause=boom`。边界：回调自己抛异常会让新阶段异常完成（`whenComplete` 的回调异常会覆盖原阶段正常结果）；`exceptionally` 的入参是**包装后的** `CompletionException`，`getMessage()` 带 `java.lang.IllegalStateException: boom` 前缀（实测可见），要 `getCause()` 拿根因；JDK 12 才有 `exceptionallyAsync`/`exceptionallyCompose`。反直觉点：**`whenComplete` 不是 catch**——注册了日志/清理回调，链尾 `join()` 照样抛异常；把它当异常出口是线上 500 的常见来源，而真正的"消费"只有 `exceptionally` 与正常返回的 `handle`。
- 评分：❌ 三者混为一谈 3 / ⭕ 分得清、说不出包装与 join/get 差异 6 / ✅ 三语义 + AltResult 传播 + CompletionException/ExecutionException 口径 + 实测 + 回调异常覆盖 + JDK 12 变体 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. `allOf`/`anyOf` 是怎么实现的？为什么说 `allOf` 会"丢结果"？【P7】**
- 高分回答：因为**聚合阶段本身也是一个 CompletableFuture**，JDK 8 用 **`BiRelay`（源码注释 `// for And`）与 `andTree` 递归构造二叉树**、`AnyOf` 类（anyOf）把 N 个源挂成一棵**二叉树式依赖图**（JDK 8/11/17 源码中**不存在** `AndCompletion`/`OrCompletion` 类），每个内部节点等两个子阶段完成、最后一个节点完成时写出聚合阶段的 `result`。`allOf` 返回 `CompletableFuture<Void>`：它只是**完成屏障**，结果必须事后逐项 `join()` 取；任一源异常完成即整链异常，但**不告诉你哪个源失败**（外层只收到 `CompletionException`），"失败归属"要自己在进屏障前用 `handle` 给每个任务打标签。`anyOf` 返回 `CompletableFuture<Object>`（类型被擦成 Object），取**最先完成**的那个源的结果，异常完成也算"完成"。实测（③ 段）：`allOf.get()=null / 逐项=ok=OK,bad=CompletionException`、`anyOf.join()=first-value（返回类型 CompletableFuture<Object>）`；用 `handle` 把成功值与根异常转成 `TaskResult` 再 `allOf`，就能保住失败任务名。边界：`allOf` 不保证"全部成功后才逐项 join"的代码自动安全——`join` 仍可能因某项异常抛 CompletionException；`anyOf` 的"最先"是**完成时刻**而非注册顺序，多个同时完成时取哪个由 `stack`/触发顺序决定，不是契约。反直觉点：**`allOf` 的返回值是 `Void`，不是"结果列表"**——它把"聚合"与"取值"刻意分开，因为不同源类型不同、无法给统一 `List<T>`；以为 `allOf(...).join()` 能拿到列表，本质上还是把 CF 当 `Future<List>` 用。
- 评分：❌ 只答"等所有/任一完成" 3 / ⭕ 知 Void、说不清失败归属 6 / ✅ andTree/Completion 子类 + Void/Object 返回 + 屏障取值 + handle 标签 + 完成时刻非顺序 10

**9. `complete`/`completeExceptionally`/`cancel`/`obtrudeValue` 的语义差别在哪？【P7】**
- 高分回答：因为 **`result` 的 CAS 只允许一次成功**，四类方法按"是否常规、是否可覆盖、算不算异常完成"分：`complete(T)` 与 `completeExceptionally(Throwable)` 用 `completeValue`/`completeThrowable` CAS 写 `result`（成功者唯一，Javadoc："only one of them succeeds"）；**`cancel(boolean)`** 被定义为 `completeExceptionally(new CancellationException())`，`mayInterruptIfRunning` 参数**无效**（CF 不管理计算线程，无法中断它），故 `isCancelled()` 为真、`isCompletedExceptionally()` 也为真；**`obtrudeValue`/`obtrudeException`** 是不经 CAS 的**强制覆盖**（"obtrude"），专为错误恢复设计，会无视已有结果改写 `result` 且不触发正常的完成路径语义，生产代码基本不该用。实测（④ 段）：`cancel 返回=true / isCancelled=true / isCompletedExceptionally=true`、`join 抛=CancellationException（裸 CancellationException，不是 CompletionException 包装）`、`get 抛=CancellationException`。边界：**cancel 后 `join()` / `get()` / `getNow()` 都抛裸 `CancellationException`**——因为 `result` 里存的就是 `AltResult(CancellationException)`，`reportGet` 与 `reportJoin` 都有 `if (x instanceof CancellationException) throw (CancellationException)x` 的**原样抛**分支（`getNow` 内部也走 `reportJoin`），不包 `ExecutionException`；这与"链上 CompletionException 包装、get 抛 ExecutionException"是两套口径，是易错特例；`obtrude*` 可在子类里覆写禁用（JEP 266 示例）。反直觉点：**CF 的取消既不中断任务、也不释放资源**，只是把结果改成"异常完成"——`cancel(true)` 里的 `true` 完全是摆设；把它和 `FutureTask.cancel(true)` 的中断语义等同，就会以为下游任务真的停了。
- 评分：❌ 只答"cancel 取消任务" 3 / ⭕ 知 CAS 一次、说不清 cancel 等价形式 6 / ✅ 四方法分野 + Javadoc 原话 + mayInterruptIfRunning 无效 + join 裸 CancellationException 特例 + obtrude 边界 10

**10. CF 的线程安全与可见性靠什么保证？和 JMM 怎么对上？【P7】**
- 高分回答：因为**依赖动作可能在任意线程注册、在另一个线程触发**，必须给出 happens-before 凭据：`result` 与 `stack` 都是 `volatile`，完成写 `result` 与读 `result` 构成 volatile 写/读的 happens-before（**《JMM》第 3 题 8 条规则之一**），所以完成前对业务数据的写入，对 `postComplete` 触发的回调线程可见；`stack` 的 CAS 压栈/弹栈提供原子性，`compareAndSet` 失败自旋保证不丢节点。JDK 8 底层用 `sun.misc.Unsafe`（`U.compareAndSwapObject` 等），JDK 9 起随 JEP 193/266 迁到 **VarHandle**（`RESULT`/`STACK`/`NEXT` 由 `findVarHandle` 取得）；源码调用点只有 `RESULT.compareAndSet`/`STACK.compareAndSet`/`STACK.weakCompareAndSet`/`NEXT.weakCompareAndSet` 与 `NEXT.set(c, …)`，**没有显式调用 `getAcquire`/`setRelease`**——`result` 直接按 volatile 字段读（`getNow` 里 `r = result`），`NEXT.set` 作为 volatile 字段的 VarHandle `set` 隐式具备 release 语义（《CAS 与原子类》第 12 题）。证据层：Javadoc 明确"所有生成的异步任务都是 `AsynchronousCompletionTask` 实例"、CF 允许 null 作为**结果值**但其它参数为 null 会抛 NPE；`postComplete` 的弹栈与 `tryFire` 之间无额外锁。边界：**volatile 只保证"完成事件 → 回调"这一段可见性**，若回调内部再修改非 volatile 共享状态、或业务对象在完成后被别的线程修改，仍需自己的同步；`AltResult` 装箱异常同样通过 `result` 发布。反直觉点：**"无锁编排"不等于"无 JMM 约束"**——CF 的整个正确性建立在 volatile + CAS 上；以为"异步回调天然能看到最新数据"而不理解 `result` 的 volatile 写，遇到 `getNow(T)`、自定义 Executor 或反射改字段时就会答不出可见性从哪来。
- 评分：❌ 只答"线程安全" 3 / ⭕ 知 volatile/CAS、说清 hb 链 6 / ✅ 两字段 volatile + hb 凭据 + Unsafe→VarHandle + acquire/release + 边界与 getNow 10

**11. JEP 266（JDK 9）给 CompletableFuture 补了什么？子类化机制怎么工作？【P7】**
- 高分回答：因为 **JDK 8 版 CF 缺少超时、延迟与"可替换默认执行器"的扩展点**，**JEP 266 "More Concurrency Updates"（Doug Lea，Fix Version 9）** 集成 jsr166 CVS 的实现改进，新增 **8 个实例方法**：`defaultExecutor()`、`newIncompleteFuture()`、`copy()`、`minimalCompletionStage()`、`completeAsync(Supplier)`/`completeAsync(Supplier, Executor)`、`orTimeout(long, TimeUnit)`、`completeOnTimeout(T, long, TimeUnit)`；以及 **5 个静态方法**（`delayedExecutor` 两个重载、`completedStage`、`failedFuture`、`failedStage`）。子类化靠"**虚拟构造器**" `newIncompleteFuture()`：所有 `CompletionStage` 方法用它创建返回的新阶段，配合覆写 `defaultExecutor()` 就能整体换执行器——Javadoc 给的示例正是 `class MyCompletableFuture extends CompletableFuture` 同时覆写两者并禁用 `obtrude*`。实测（⑤ 段）：`子类 defaultExecutor=M@my-cf-executor`（`MyCF` 自定义单线程执行器生效）、`copy().join()=X`、`minimalCompletionStage 类=MinimalStage`。边界：`copy()` 是**独立副本**（不共享结果），`minimalCompletionStage()` 返回只暴露 `CompletionStage` 方法的 `MinimalStage`（`toCompletableFuture()` 会给出新 CF），二者目的不同；`defaultExecutor()` 只影响**非静态**方法；JEP 266 同期还交付了 `Flow`/`SubmissionPublisher` 与 ForkJoinPool 增强，别都算到 CF 头上。反直觉点：**"换默认线程池"不需要重写任何链式方法**——只覆写 `newIncompleteFuture()` + `defaultExecutor()` 两个钩子，整个 38 方法族的返回类型与执行器就一起变了；这正是 CF"编排与执行解耦"在 API 层的兑现，也是 P7 会追问的设计点。
- 评分：❌ 只答"加了超时" 3 / ⭕ 知 8 方法、说清子类化钩子 6 / ✅ JEP 266 + 8 实例/5 静态 + 虚拟构造器 + 实测 + copy/minimal 边界 + Flow 排除 10

**12. `orTimeout`/`completeOnTimeout` 与延迟执行器的实现代价是什么？【P7】**
- 高分回答：因为**CF 本身不管理时间**，JEP 266 用"**至多一个 daemon 线程**"触发与取消定时动作（类文档原话："this class maintains at most one daemon thread for triggering and cancelling actions, **not for running them**"）：`orTimeout` 到点若未完成就 `completeExceptionally(new TimeoutException())`，`completeOnTimeout(T)` 到点用给定值完成；`delayedExecutor(timeout, unit)` 返回一个把任务延迟提交的 `Executor`，可与 `supplyAsync(supplier, delayedExecutor(...))` 组合。`AsynchronousCompletionTask` 标记接口便于监控/调试区分这些异步任务对象。实测（⑤ 段）：`orTimeout 后 get 抛=ExecutionException/TimeoutException`（`get` 抛 ExecutionException、cause 为 TimeoutException；`join` 则是 `CompletionException`/cause=TimeoutException）、`completeOnTimeout=timeout-default`。边界：**超时不会取消已经在跑的任务**——CF 不持有计算线程，`orTimeout` 只是把 future 置为异常完成，底层线程可能继续跑（与第 9 题 cancel 同因）；定时线程只负责触发，不执行用户任务；JDK 12 另补 `exceptionallyAsync`/`exceptionallyCompose`/`exceptionallyComposeAsync`（异步恢复，避免恢复逻辑压在完成者线程上），别挂到 JEP 266。反直觉点：**"给 CF 加超时"并不等于"给下游调用加超时"**——超时的只是编排节点，RPC/DB 连接仍要自己的超时与取消；把 `orTimeout(3, SECONDS)` 当全链路超时治理，会在压测里发现连接照样被占满。
- 评分：❌ 只答"超时抛异常" 3 / ⭕ 知两方法、说清 daemon 线程不执行任务 6 / ✅ 单 daemon 定时线程 + 两方法语义 + 实测异常链 + 不取消底层任务 + JDK 12 异步恢复 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `CompletableFutureDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次输出逐字一致**；并发段用 `CountDownLatch` 对齐起点，不依赖 GC/调度时序）
> 六问：① 为什么 `sync` 跑在 main、`async` 跑在 commonPool？② `whenComplete` 观察后 `join()` 为什么还抛异常？③ `allOf` 为什么返回 `null`、失败归属怎么补？④ cancel 后 `join`/`get` 为什么都抛裸 `CancellationException`、而链上普通异常却是 CompletionException 包装？⑤ `MyCF` 只覆写两个方法为什么整条链换了执行器？⑥ ⑥ 段为什么不制造死锁却仍能证明"显式 Executor 隔离"？

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Executor;

/**
 * CompletableFuture 编排机制演示（JDK 11 可编译运行）。
 *
 * 源码型示例：全部为自定义代码，演示 Completion 链的执行线程、异常传播三件套、
 * allOf 的 Void 语义与失败归属、cancel 的异常完成本质、JEP 266(JDK 9) 的超时与
 * 子类化 API、以及显式 Executor 与 commonPool 的隔离。
 *
 * 输出全确定性：并发段用 CountDownLatch 对齐起点，不依赖 GC、调度时序或浮点数值。
 * 注意：① 段的 commonPool 并行度 = availableProcessors() - 1，随机器核数变化
 * （本沙盒 3 核 → 2），文中把它当"环境取值"而非固定断言；⑥ 的线程池名称后缀同理。
 */
public class CompletableFutureDemo {

    /** JEP 266 子类化：换默认执行器（JDK 9 起 defaultExecutor/newIncompleteFuture 可覆写） */
    static class MyCF<T> extends CompletableFuture<T> {
        static final ExecutorService MY = Executors.newSingleThreadExecutor(r -> {
            Thread t = new Thread(r, "my-cf-executor");
            t.setDaemon(true);
            return t;
        });
        @Override public Executor defaultExecutor() { return MY; }
        @Override public <U> CompletableFuture<U> newIncompleteFuture() { return new MyCF<>(); }
    }

    public static void main(String[] args) throws Exception {
        System.out.println("① 非 async 回调由完成线程执行，async 回调走 commonPool：");
        CompletableFuture<String> src = new CompletableFuture<>();
        String mainName = Thread.currentThread().getName();
        CompletableFuture<String> sync = src.thenApply(s -> s + "/" + Thread.currentThread().getName());
        CompletableFuture<String> async = src.thenApplyAsync(s -> s + "/在commonPool=" + Thread.currentThread().getName().contains("commonPool"));
        src.complete("A");
        System.out.println("  sync  = " + sync.join() + "（含主名=" + sync.join().contains(mainName) + "）");
        System.out.println("  async = " + async.join());
        System.out.println("  commonPool 并行度=" + ForkJoinPool.getCommonPoolParallelism()
                + "（异步任务对象实现 AsynchronousCompletionTask 标记接口，CompletableFuture 实例本身不实现）");

        System.out.println("② 异常传播三件套：");
        CompletableFuture<String> boom = CompletableFuture.supplyAsync(() -> { throw new IllegalStateException("boom"); });
        CompletableFuture<String> recovered = boom.exceptionally(ex -> "fallback:" + ex.getMessage());
        CompletableFuture<String> mapped = boom.handle((r, ex) -> ex == null ? r : "handled:" + ex.getClass().getSimpleName());
        CompletableFuture<String> observed = boom.whenComplete((r, ex) -> System.out.println("  whenComplete 观察到 ex=" + (ex == null ? "null" : ex.getClass().getSimpleName())));
        System.out.println("  exceptionally=" + recovered.join() + " / handle=" + mapped.join());
        try { observed.join(); } catch (CompletionException e) {
            System.out.println("  whenComplete 链的 join 抛=" + e.getClass().getSimpleName() + " / cause=" + e.getCause().getMessage());
        }
        System.out.println("  boom.isCompletedExceptionally()=" + boom.isCompletedExceptionally());

        System.out.println("③ allOf 返回 Void 且不带结果表，失败归属要自己留：");
        CompletableFuture<String> ok = CompletableFuture.completedFuture("OK");
        CompletableFuture<String> bad = CompletableFuture.supplyAsync(() -> { throw new IllegalArgumentException("bad"); });
        CompletableFuture<String> taggedOk = ok.handle((r, ex) -> "ok=" + r);
        CompletableFuture<String> taggedBad = bad.handle((r, ex) -> "bad=" + (ex == null ? r : ex.getClass().getSimpleName()));
        CompletableFuture<Void> barrier = CompletableFuture.allOf(taggedOk, taggedBad);
        System.out.println("  allOf.get()=" + barrier.get() + " / 逐项=" + taggedOk.join() + "," + taggedBad.join());
        CompletableFuture<Object> first = CompletableFuture.anyOf(
                CompletableFuture.completedFuture("first-value"), CompletableFuture.completedFuture(42));
        System.out.println("  anyOf.join()=" + first.join() + "（返回类型 CompletableFuture<Object>）");

        System.out.println("④ cancel 等价于异常完成：");
        CompletableFuture<Integer> c = new CompletableFuture<>();
        System.out.println("  cancel 返回=" + c.cancel(true) + " / isCancelled=" + c.isCancelled()
                + " / isCompletedExceptionally=" + c.isCompletedExceptionally());
        try { c.join(); } catch (RuntimeException e) {
            System.out.println("  join 抛=" + e.getClass().getSimpleName()
                    + "（裸 CancellationException，不是 CompletionException 包装）");
        }
        CompletableFuture<Integer> c2 = new CompletableFuture<>();
        c2.cancel(true);
        System.out.println("  get 抛=" + call(c2::get));

        System.out.println("⑤ JEP 266(JDK 9) 的超时、拷贝与子类化：");
        CompletableFuture<String> slow = new CompletableFuture<>();
        System.out.println("  orTimeout 后 get 抛=" + call(() -> slow.orTimeout(30, TimeUnit.MILLISECONDS).get()));
        CompletableFuture<String> timed = new CompletableFuture<String>().completeOnTimeout("timeout-default", 30, TimeUnit.MILLISECONDS);
        System.out.println("  completeOnTimeout=" + timed.get());
        CompletableFuture<String> copy = CompletableFuture.completedFuture("X").copy();
        System.out.println("  copy().join()=" + copy.join());
        MyCF<String> my = new MyCF<>();
        CompletableFuture<String> chained = my.thenApplyAsync(s -> s + "@" + Thread.currentThread().getName());
        my.complete("M");
        System.out.println("  子类 defaultExecutor=" + chained.join());
        System.out.println("  minimalCompletionStage 类=" + CompletableFuture.completedFuture("X").minimalCompletionStage().getClass().getSimpleName());

        System.out.println("⑥ 显式 Executor 隔离阻塞任务（不依赖 commonPool）：");
        ExecutorService ioPool = Executors.newFixedThreadPool(2);
        CountDownLatch start = new CountDownLatch(1);
        CompletableFuture<String>[] tasks = new CompletableFuture[4];
        for (int i = 0; i < tasks.length; i++) {
            final int idx = i;
            tasks[i] = CompletableFuture.supplyAsync(() -> {
                try { start.await(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                return "io" + idx + "@" + Thread.currentThread().getName();
            }, ioPool);
        }
        start.countDown();
        CompletableFuture<Void> all = CompletableFuture.allOf(tasks);
        all.get(10, TimeUnit.SECONDS);
        System.out.println("  4 个任务都完成=" + all.isDone() + " / 首任务=" + tasks[0].join().split("@")[0]
                + " / 非 commonPool=" + !tasks[0].join().contains("commonPool")
                + " / 自定义池=" + tasks[0].join().contains("pool-"));
        System.out.println("  示例边界：本例不制造线程饥饿死锁，只证明阻塞任务可交给显式 Executor");
        ioPool.shutdownNow();
        MyCF.MY.shutdownNow();
    }

    /** 统一把受检异常转成可读字符串，保持输出确定性 */
    static String call(Callable<Object> c) {
        try { return "value=" + c.call(); }
        catch (ExecutionException e) {
            Throwable x = e.getCause();
            return "ExecutionException/" + (x == null ? "null" : x.getClass().getSimpleName());
        }
        catch (TimeoutException e) { return "TimeoutException"; }
        catch (InterruptedException e) { Thread.currentThread().interrupt(); return "InterruptedException"; }
        catch (Exception e) { return e.getClass().getSimpleName(); }
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致）：`① sync = A/main（含主名=true）`、`async = A/在commonPool=true`、`commonPool 并行度=2`；`② whenComplete 观察到 ex=CompletionException`、`exceptionally=fallback:java.lang.IllegalStateException: boom / handle=handled:CompletionException`、`whenComplete 链的 join 抛=CompletionException / cause=boom`、`boom.isCompletedExceptionally()=true`；`③ allOf.get()=null / 逐项=ok=OK,bad=CompletionException`、`anyOf.join()=first-value`；`④ cancel 返回=true / isCancelled=true / isCompletedExceptionally=true`、`join 抛=CancellationException`、`get 抛=CancellationException`；`⑤ orTimeout 后 get 抛=ExecutionException/TimeoutException`、`completeOnTimeout=timeout-default`、`copy().join()=X`、`子类 defaultExecutor=M@my-cf-executor`、`minimalCompletionStage 类=MinimalStage`；`⑥ 4 个任务都完成=true / 首任务=io0 / 非 commonPool=true / 自定义池=true`。逐问归因：① 主线程 `complete("A")` 后，非 async 的 `UniApply` 由完成线程 `postComplete`/`tryFire` 顺手跑完（第 3、5 题），`*Async` 提交 `ForkJoinPool.commonPool()`，`commonPool 并行度=2` 与 `availableProcessors()-1` 一致（第 6 题）；② 异常以 `AltResult(CompletionException)` 沿链传播，`whenComplete` 只观察、返回值被忽略，`join()` 的 `reportJoin` 直接抛 `CompletionException`（cause=`boom`），只有 `exceptionally` 正常返回才终止传播、`handle` 可改写（第 7 题，实测 `fallback:` 带 `java.lang.IllegalStateException: boom` 前缀正是包装后的 message）；③ `allOf` 是 `CompletableFuture<Void>` 完成屏障，`get()` 只能是 `null`，`bad` 的 `handle` 收到的是 `CompletionException`，故要在进屏障前给每项打标签才能保住失败归属（第 8 题）；④ `cancel` = `completeExceptionally(new CancellationException())`，`result` 存的就是裸 `CancellationException`，`reportGet`/`reportJoin` 对 `CancellationException` 都**原样抛**（`getNow` 也走 `reportJoin`），故 `join`/`get`/`getNow` 三者都抛裸 `CancellationException`（第 9 题，这是"链上异常一律 CompletionException 包装、get 抛 ExecutionException"的例外）；⑤ JEP 266 的 `newIncompleteFuture()` 是虚拟构造器、`defaultExecutor()` 是执行器钩子，`thenApplyAsync` 返回的阶段由前者创建、由后者执行，故 `M@my-cf-executor`（第 11 题）；⑥ 4 个任务交给 `Executors.newFixedThreadPool(2)`，`CountDownLatch` 对齐起点后全部完成且线程名不含 `commonPool`，证明阻塞任务可隔离到专用池，而**没有演示"父任务在 commonPool 里 join 子任务"的自锁形态**（《死锁》第 9、13 题已有专门演示），所以是隔离证据而非死锁证据。边界：本例**没有**验证 `AsynchronousCompletionTask` 标记接口的实现对象（它标记异步任务对象、不是 CF 实例），① 段文字特意注明；`commonPool 并行度=2`、`pool-` 前缀属本沙盒取值，换机器会变，故只做"是否含 commonPool"这类性质断言。反直觉点：**六段输出里没有一段出现 `OutOfMemoryError`、死锁或超时失控，却把"编排与执行解耦"整条主线证明完了**——面试官给一段全确定性的示例，考的是能否把现象逐条归到 `result`/`stack`、CompletionException 包装、JEP 266 钩子与 Executor 边界，而不是找异常栈；能同时说清"cancel 的裸 CancellationException"与"whenComplete 不是 catch"，才与背 API 的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清执行器与异常 6 / ✅ 六问全对 + 实测输出逐条归因 + 包装/裸异常分野 + 虚拟构造器 + 隔离证据非死锁证据 10

**14. commonPool 上跑阻塞 I/O 会出什么事？和"线程饥饿死锁"怎么区分？【P7】**
- 高分回答：因为**commonPool 是全 JVM 共享的 CPU 池、并行度约等于核数-1**，`supplyAsync` 里做 RPC/DB/文件 I/O 或 `join()` 等待其它 CF 时，工作线程被占住却不释放，池子无法靠更多线程补偿（FJP 只对 `ManagedBlocker` 申报的阻塞做补偿），于是**吞吐塌陷**，并连累并行流、其它 `*Async` 回调。更进一步：若**父任务在 commonPool 内 `join()` 自己提交到同一池的子任务**，父子形成环、并行度耗尽，就是《死锁》第 9、13 题的**线程饥饿死锁**（Coffman 环等待，但资源是"池里的执行槽位"而非锁）；单纯"阻塞 I/O 太多"则是**饥饿/吞吐问题**，未必成环。治理口径：**按任务性质分池**——CPU 密集留 commonPool，阻塞 I/O 交给显式 `Executor`（专用固定池、有界队列 + 拒绝策略）或连接池/`Semaphore` 限流；`thenApplyAsync(fn, ioExecutor)` 逐阶段指定；JDK 21 后可评估虚拟线程执行器（`newVirtualThreadPerTaskExecutor`，不是池化）。实测（⑥ 段）：4 个用 `CountDownLatch` 对齐的阻塞任务交给 `newFixedThreadPool(2)` 全部完成、`非 commonPool=true`。边界：FJP 文档写明 "no such adjustments are guaranteed in the face of blocked I/O or other unmanaged synchronization"；虚拟线程不解决"下游连接池被打满"（《虚拟线程与结构化并发》第 10 题），限流仍要单独做。反直觉点：**"加线程"治不了 commonPool 的饥饿死锁**——并行度是池的构造参数，任务全在同一池里排队；真正的解法是打破"父在同一池等子"的环或分池，而不是调 `java.util.concurrent.ForkJoinPool.common.parallelism`。
- 评分：❌ 只答"会慢" 3 / ⭕ 知阻塞风险、分不清饥饿与环 6 / ✅ 共享 CPU 池根因 + 饥饿 vs 成环分野 + ManagedBlocker + 分池/限流 + 实测 + "加线程无效" 10

**15. 生产里异步链路的异常与超时怎么治理？给出可执行口径。【P6】**
- 高分回答：因为**异常传播是隐式的、而失败归属是显式的**，治理要按五条落：**① 每条链有唯一出口** —— 用 `exceptionally` 兜底或 `handle` 统一改写，别把 `whenComplete` 当 catch（第 7 题，实测 `whenComplete 链的 join` 仍抛）；**② 失败归属前置** —— 进 `allOf` 屏障前用 `handle` 把每项转成带任务名的 `TaskResult`，否则只拿到一个 `CompletionException`（第 8 题）；**③ 全链路超时** —— `orTimeout`/`completeOnTimeout` 管的是 CF 节点，**RPC/DB 连接仍要各自超时**，并配 `delayedExecutor`/重试退避（第 12 题）；**④ 异步恢复不压完成者** —— JDK 12 的 `exceptionallyAsync`/`exceptionallyComposeAsync` 把恢复逻辑切到执行器，避免长回调拖住非 async 的 `postComplete` 链（第 5 题）；**⑤ 可观测** —— `whenComplete` 只做日志/指标/清理，回调内部自 try 住，避免回调异常覆盖原结果；用 `AsynchronousCompletionTask` 标记、JFR 与执行器指标看排队。边界：`completeOnTimeout` 给的是兜底值，可能掩盖下游故障；`obtrude*` 不用于业务恢复（第 9 题）；超时后底层任务继续跑，要有取消/幂等设计。反直觉点：**"加了 whenComplete 打日志"之后异常并不会消失**——这条链上最贵的坑不是异常没捕获，而是以为捕获了；真正决定 SLA 的是"唯一出口 + 失败归属 + 全链路超时"三件事，日志只是旁证。
- 评分：❌ 只答"加 try-catch" 3 / ⭕ 列三四条、说清唯一出口 6 / ✅ 五条口径 + whenComplete 边界 + handle 标签 + 节点超时 ≠ 链路超时 + 异步恢复 10

**16. CompletableFuture 与虚拟线程、结构化并发是什么关系？【P7】**
- 高分回答：因为**CF 是"依赖图编排"、虚拟线程是"执行载体"、结构化并发是"任务生命周期约束"**，三者正交而非替代：**① 虚拟线程（JEP 444，JDK 21 正式）** 让阻塞式 `thread-per-request` 可规模化，CF 的编排逻辑不变，只是 `Executor` 可换 `Executors.newVirtualThreadPerTaskExecutor()`；但虚拟线程**不池化**、不提供限流阀，下游连接池仍要 `Semaphore`/连接池（第 14 题与《虚拟线程与结构化并发》第 10 题）；**② 结构化并发（JEP 453，21 首预览 → JEP 505，25 仍预览）** 用 `StructuredTaskScope` 把分叉子任务约束进词法作用域，作用域退出前统一等待/取消、失败传播清晰，补的正是 CF **依赖图没有"作用域生命周期"** 这一面；**③ CF 自身** 的长处是跨阶段数据依赖与组合（`thenCompose`/`allOf`），结构化并发的长处是"一组子任务共生死"，Javadoc 与 JEP 都未把它们定为竞争关系。选型口径：纯 I/O 扇出且要统一取消 → 结构化并发（或虚拟线程 + 同步写法）；多阶段数据依赖/流式变换 → CF；两者可嵌套但别指望一方替另一方做取消。边界：结构化并发截至 JDK 25 仍是**预览**（`--enable-preview`），不可进生产基线（《Java21 新特性》第 14 题）；`join()` 在虚拟线程里阻塞是**卸载而非 pin**（JEP 491 后 synchronized pin 也已消除，《虚拟线程与结构化并发》第 6 题）。反直觉点：**虚拟线程没有让 CF 过时，反而让"CF 默认 commonPool"的旧经验更危险**——虚拟线程把阻塞成本降到近乎零，但 CF 的默认执行器仍是 CPU 池；把"用了虚拟线程"当成"不用管 Executor"，等于把两个正交维度混成一条线。
- 评分：❌ 只答"虚拟线程更快" 3 / ⭕ 知三者、说清正交 6 / ✅ 三定位 + JEP 版本 + 作用域生命周期缺口 + 选型口径 + 预览边界 + 旧经验失效 10

**17. CF、并行流、线程池、响应式、虚拟线程怎么选？给出维度而非结论。【P7】**
- 高分回答：因为**五个工具解决的是不同维度的问题**，对比必须给维度：**① 编排能力** —— CF 有跨阶段数据依赖与 38 方法族；并行流是"同一数据源的并行计算"（默认也用 commonPool，《JavaSE 大知识点全表》#36）；线程池只有提交/等待；响应式（Flow/Reactor）有背压与流控；虚拟线程是同步写法下的海量并发。**② 执行载体** —— CF 外置 Executor；并行流锁死 commonPool；线程池自带池；虚拟线程 `newVirtualThreadPerTaskExecutor` 每任务一线程、非池化。**③ 取消/生命周期** —— CF 的 cancel 只是异常完成（第 9 题）、结构化并发/线程池有明确的取消与关闭；响应式有 `Subscription.cancel`；虚拟线程靠作用域与中断。**④ 背压/限流** —— CF 无背压，要 `Semaphore`/连接池/有界队列补；Flow（JEP 266 同期）与响应式有；线程池靠队列与拒绝策略。**⑤ 可观测与调试** —— 同步虚拟线程栈最直观，CF 的异步任务靠 `AsynchronousCompletionTask`/JFR。口径：**先按"有没有跨阶段数据依赖"和"要不要统一取消/背压"切，再定执行器与限流**；不要按"哪个更快"选。边界：JEP 266 的 `Flow`/`SubmissionPublisher` 是 JDK 9 的 JDK 内响应式接口，不等于第三方 Reactor/RxJava；`ForkJoinPool` 的 `ManagedBlocker` 只补偿 FJP 内的阻塞。反直觉点：**"性能"几乎从来不是这五者的分界线**——同一台机上 CF 与虚拟线程的吞吐差异，多半来自"阻塞任务放错了池"而不是编排抽象本身；能按依赖/取消/背压/执行器四个维度切，比给一句"高并发用虚拟线程"更判 P7+。
- 评分：❌ 只给一句结论 3 / ⭕ 能列工具、说清维度 6 / ✅ 五维度对比 + Flow 归属 + 限流缺口 + 决策次序 + "性能非分界" 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把 CompletableFuture 的版本演进串成一条线，标出 JEP 与形态。【P7】**
- 高分回答：**因为 CF 在 JDK 8 之后只做增量 API 补充、内核的 `result`/`stack` 状态机从未重写，所以**版本线要按"骨架 → 增量 → 执行载体迁移"串：主线是「**JDK 8 立骨架 → JDK 9 补超时/子类化 → JDK 12 补异步恢复 → JDK 21 之后换执行载体**」：**JDK 8** 新增 `CompletableFuture`、`CompletionStage`、`CompletionException`、`AsynchronousCompletionTask`，`ForkJoinPool.commonPool()` 与 `getCommonPoolParallelism()` 同期加入，`StampedLock`、`LongAdder` 等并发增强也在这一版（Oracle《Concurrency Utilities Enhancements in Java SE 8》；**JEP 155** 是 "Concurrency updates (jsr166e)" 的 umbrella，其子任务含 "Add StampedLock"、CHM v8、atomic 内在化、FJP.commonPool 支持）；**JDK 9（JEP 266）** 8 实例 + 5 静态方法、`Flow`/`SubmissionPublisher`，并将内部 CAS 由 `Unsafe` 迁向 VarHandle（JEP 193 同期）；**JDK 12** `exceptionallyAsync`/`exceptionallyCompose`/`exceptionallyComposeAsync`；**JDK 21** 虚拟线程（JEP 444）与结构化并发首预览（JEP 453）提供了新的执行载体与生命周期约束，但 **CF 本身没有结构性重写**——`result`/`stack` 两字段状态机、Completion 栈与 `postComplete` 模型从 8 到 21 一脉相承；**JDK 25** 结构化并发仍在预览（JEP 505）。边界：JEP 155 是 umbrella 而非"CompletableFuture 专属 JEP"，别把 CF 的归属写成 "JEP 155 引入 CompletableFuture" 这种一对一归因；JDK 9 之后 VarHandle 化的是**内部 CAS 实现**（`RESULT`/`STACK`/`NEXT`），不是对外 API；AQS 在 JDK 14 经 JDK-8229442 整体重写（《AQS》第 18 题），与 CF 无关。反直觉点：**"JDK 21 的异步编程"并没有换掉 CF 的内核**——换的是执行载体（虚拟线程）与生命周期约束（结构化并发）；能说清"8u 的 `uniApply` 在 JDK 21 仍认得出来、但谁跑它变了"，比罗列新 JEP 更能判 P7+。
- 评分：❌ 只答 JDK 8 引入 3 / ⭕ 知 8/9/21、分清形态 6 / ✅ 完整演进线 + JEP 155 umbrella 口径 + VarHandle 内部化 + 内核未重写 + AQS 重写排除 + 载体迁移 10

**19. 把 CF 与线程池、AQS、CAS、JMM、死锁、虚拟线程、Java21、类加载串成体系。【P7】**
- 高分回答：**因为 CF 只管依赖图的触发，线程、队列、内存语义、失败定级与上下文都由别的组件提供，所以**体系联动要按"编排层 ↔ 底座"串：主线是「**CF 是编排层，其余指南各自解释它依赖的一块底座**」：① **《线程池》** —— `Executor` 参数的实体往往是 `ThreadPoolExecutor`（`ctl` 高低 29/3 位、五态、`execute` 三步），CF 不自己管线程；② **《AQS》** —— CF **不用 AQS 队列**（它没有 `state`/CLH/`waitStatus`，走 `result` + Treiber 栈），但 **`ForkJoinPool` 不用 AQS**（源码无 `AbstractQueuedSynchronizer`/`AbstractOwnableSynchronizer`，底座是 `AtomicLong ctl` 状态控制 + `WorkQueue[]` 工作窃取队列）；`ReentrantLock`/`Semaphore`/`CountDownLatch` 等限流/同步工具的底座才是 AQS，JDK 14 的 JDK-8229442 重写 AQS 不影响 CF 内核；③ **《CAS 与原子类》** —— `tryPushStack`/`result` CAS 与 VarHandle 同源（`RESULT`/`STACK`/`NEXT` 的 `compareAndSet`/`weakCompareAndSet` + `NEXT.set`，**无显式 `getAcquire`/`setRelease`**），JDK 9 起 CF 内部也走 VarHandle；④ **《JMM》** —— `result`/`stack` volatile 写/读建立 happens-before，保证完成前写入对回调可见（第 10 题）；⑤ **《死锁》** —— commonPool 里的 `join()` 环是**线程饥饿死锁**（第 9、13 题的 ④ 段），与 monitor 环、`ownable synchronizers` 环分属不同检测口径；⑥ **《虚拟线程与结构化并发》** —— 提供新执行载体与词法作用域取消，补 CF 的生命周期缺口（第 16 题）；⑦ **《Java21 新特性》** —— 15 个 JEP 的形态台账与预览/撤回机制，决定"能否把结构化并发写进生产"；⑧ **《类加载与双亲委派》** —— commonPool 工作线程的 TCCL 由 system class loader 提供（`ForkJoinPool` 类文档口径），异步回调里做 `Class.forName`/SPI 加载时要留意线程上下文加载器。统一取舍：**CF 管"依赖图怎么触发"，其余管"任务由谁跑、状态怎么同步、失败怎么定级、上下文从哪来"**。反直觉点：**CF 与 AQS 是 JDK 并发包里两条完全独立的无锁路线**——一个用 Treiber 栈做事件驱动，一个用 CLH 变体队列做排队；把"异步编排"讲成"AQS 的共享模式应用"，会同时错在数据结构、状态位和 JDK 14 重写这条线上。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清底座 6 / ✅ 八点联动 + 统一取舍 + 与 AQS 划界 + VarHandle/hb 硬联动 + TCCL + "两条无锁路线" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**JEP 编号 + 版本 + 形态 + 实现坐标**"四元组做统一判据，四类最典型：① **版本错配** —— "`orTimeout` 是 JDK 8 就有"（实为 JEP 266/JDK 9）、"`exceptionallyAsync` 是 JEP 266"（实为 JDK 12）、"CF 是 JEP 155 专属交付"（155 是 umbrella，CF 见 JDK 8 官方 Enhancements 清单）；判据是核 JEP 的 Fix Version 与 `@since`。② **形态错配** —— "结构化并发 JDK 21 转正"（453 首预览、25 的 505 仍预览）、"虚拟线程改写了 CF 内核"（只换执行载体）；判据是看 Status/是否需要 `--enable-preview`，以及 `result`/`stack` 模型是否变化。③ **归属错配** —— "非 async 回调在注册线程跑"（Javadoc 是完成线程或任意调用 completion 方法的线程）、"`cancel(true)` 会中断任务"（参数无效、不管理线程）、"`allOf` 返回结果列表"（`CompletableFuture<Void>` 屏障）、"`whenComplete` 能消费异常"（只观察）；判据是回到类文档原话与 `uniApply`/`postComplete` 坐标。④ **同版误并** —— 把 `Flow`/`SubmissionPublisher`、AQS 的 JDK 14 重写（JDK-8229442）、JEP 155 的 StampedLock 都算进"CF 的演进"（同批/同期但分属不同组件）；判据是"这条改动是否落在 `java.util.concurrent.CompletableFuture` 的字段或方法上"。设计口径：**状态台账（JEP/版本/开关）+ 编排与执行器分离 + 唯一异常出口 + 显式限流 + 可观测**，五条写进规约再谈性能。边界：判据本身带数据截止口径（截至 JDK 25）；`defaultExecutor()` 只影响非静态方法。反直觉点：**这四类错误没有一类是"API 用错"，全是"版本、形态、组件归属记混"**——面试官追问异步编排时真正照妖的从来不是能不能写 `thenCompose`，而是能不能把四元组钉死；能给出"核 Fix Version/@since/Status + 回类文档原话 + 看改动落在哪个类"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + Fix Version/@since/Status + 设计五口径 + 数据截止 + "错在版本非 API" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | Future 局限与 CF 定位 | P5 |  |  |
| 概念 | 2 | CompletionStage 方法族规律 | P5 |  |  |
| 概念 | 3 | 同步/异步/指定 Executor 三形态 | P5 |  |  |
| 机制 | 4 | result/stack 状态机 | P7 |  |  |
| 机制 | 5 | Completion 链逐行流程 | P7 |  |  |
| 机制 | 6 | commonPool 线程模型 | P6 |  |  |
| 机制 | 7 | 异常传播三件套 | P6 |  |  |
| 底层 | 8 | allOf/anyOf 与 andTree | P7 |  |  |
| 底层 | 9 | complete/cancel/obtrude | P7 |  |  |
| 底层 | 10 | JMM 可见性凭据 | P7 |  |  |
| 底层 | 11 | JEP 266 与子类化 | P7 |  |  |
| 底层 | 12 | 超时与延迟执行器 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | commonPool 饥饿治理 | P7 |  |  |
| 实战 | 15 | 异常与超时治理口径 | P6 |  |  |
| 实战 | 16 | 虚拟线程/结构化并发关系 | P7 |  |  |
| 实战 | 17 | 五工具选型维度 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 4、5、9、13、14、19 题——最能区分"会用 API"和"懂无锁依赖图、异常包装特例、饥饿治理与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| CompletableFuture 是 FutureTask 的增强版 | ❌ 实现 Future + CompletionStage 双契约，是依赖图节点；不持有/管理执行它的线程 |
| "Completable" 指任务会自动跑完 | ❌ 指可被显式完成；没人 complete 且无异步任务写入时 join 永远挂住 |
| thenApply 在注册线程执行 | ❌ 非 async 回调由完成线程或任意调用 completion 方法的线程执行；Javadoc 是"允许"口径 |
| *Async 用 CF 私有线程池 | ❌ 走全 JVM 共享的 ForkJoinPool.commonPool()；并行度约 availableProcessors()-1，工作线程 daemon |
| commonPool 并行度不足 2 会报错 | ❌ Javadoc 明确此时为每个任务新建一个 Thread；可用 common.parallelism 属性覆盖 |
| AsynchronousCompletionTask 是 CF 实现的接口 | ❌ 标记的是生成的异步任务对象，CompletableFuture 实例本身不实现 |
| CF 有 state 状态位和等待队列 | ❌ 只有 volatile result（null/值/AltResult）与 volatile Completion stack（Treiber 栈），无锁、无 AQS 队列 |
| 回调按注册顺序触发 | ❌ stack 是栈，同层回调后进先出；触发顺序不是契约 |
| thenApply 返回的是原对象 | ❌ 每个 CompletionStage 方法返回新的 CompletableFuture；同一 CF 可扇出多个下游 |
| 异常在链上以原异常传播 | ❌ 包装成 AltResult(CompletionException)；join/getNow 抛 CompletionException，get 抛 ExecutionException(同 cause) |
| whenComplete 是 catch | ❌ 只观察、返回值被忽略，异常继续向下游；消费需 exceptionally 或正常返回的 handle |
| exceptionally 的入参是根异常 | ❌ 是包装后的 CompletionException，getMessage 带根异常类名前缀，要 getCause() 拿根因 |
| allOf 返回结果列表 | ❌ 返回 CompletableFuture<Void> 完成屏障，结果需逐项 join；失败归属要在屏障前用 handle 打标签 |
| anyOf 按注册顺序取 | ❌ 取最先完成者的结果，返回 CompletableFuture<Object>；异常完成也算完成 |
| cancel(true) 会中断任务 | ❌ 等价于 completeExceptionally(new CancellationException())，参数无效；不中断、不释放底层任务 |
| cancel 后 get 抛 ExecutionException | ❌ reportGet 对 CancellationException 原样抛；join/get/getNow 都抛裸 CancellationException，与链上 CompletionException 包装是两套口径 |
| orTimeout 会取消下游调用 | ❌ 只把 CF 节点置为异常完成；RPC/DB 连接仍需各自超时与取消 |
| 定时线程负责跑用户任务 | ❌ 至多一个 daemon 线程只负责触发与取消动作，不执行任务 |
| orTimeout 是 JDK 8 的 | ❌ JEP 266(JDK 9) 新增 8 实例 + 5 静态方法；exceptionallyAsync 是 JDK 12 |
| "换默认线程池"要重写链式方法 | ❌ JEP 266 的 newIncompleteFuture() 虚拟构造器 + defaultExecutor() 两个钩子即可 |
| copy() 与 minimalCompletionStage() 一样 | ❌ copy 是独立副本；minimalCompletionStage 返回只暴露 CompletionStage 的 MinimalStage 视图 |
| JEP 155 是 CompletableFuture 专属 JEP | ❌ 155 是 "Concurrency updates (jsr166e)" umbrella；CF 见 JDK 8 官方 Enhancements 清单 |
| JDK 21 虚拟线程重写了 CF 内核 | ❌ 只换执行载体；result/stack 与 postComplete 模型从 8 到 21 未结构性重写 |
| CF 底层用了 AQS 共享模式 | ❌ 独立无锁路线（Treiber 栈 + CAS/VarHandle）；AQS 的 JDK 14 重写(JDK-8229442)与 CF 无关 |
| 阻塞 I/O 放 commonPool 只是慢一点 | ❌ 全 JVM 共享 CPU 池，连累并行流与其它 *Async；父等子成环即线程饥饿死锁，加并行度治不了 |
| 虚拟线程让 Executor 不用管了 | ❌ 虚拟线程不池化、不提供限流阀；下游连接池仍需 Semaphore/连接池，且默认执行器仍是 commonPool |
| 结构化并发 JDK 21 已转正 | ❌ JEP 453 首预览，JEP 505(JDK 25) 仍预览；与 CF 是正交关系非替代 |

---

> 考察逻辑：这是"编排与执行解耦"的题，**第一原理**是 CompletableFuture 不是跑线程的 Future，而是一张由 result 与 Completion 栈驱动的无阻塞依赖图——因为每个阶段只在依赖完成时被触发，所以编排不占线程、回调链可一气呵成推进；而"谁去执行回调"被外置成 Executor 参数，于是编排与执行载体解耦，这也决定了它和 commonPool、虚拟线程、结构化并发的全部关系。
> Future 局限与双契约 → 方法族三规律 → 三形态执行线程 → result/stack 状态机 → uniApply/unipush/postComplete 逐行 → commonPool 线程模型 → 异常传播三件套 → allOf/anyOf 与 andTree → complete/cancel/obtrude → JMM 可见性 → JEP 266 子类化 → 超时与延迟执行器 → 综合代码六问 → commonPool 饥饿治理 → 异常与超时口径 → 虚拟线程/结构化并发关系 → 五工具选型 → 版本演进 → 八指南体系联动 → 四类张冠李戴判据。
> 最能照妖的是"Completable"的显式完成语义、非 async 回调由完成线程跑、stack 是栈而非队列、异常一律 CompletionException 包装而 cancel 是裸例外、allOf 返回 Void、cancel 不中断任务、commonPool 是全局 CPU 池——讲通就是 P6+；再能讲清 uniApply/unipush/tryFire 逐行、JEP 266 虚拟构造器与 VarHandle 内部化、"CF 与 AQS 是两条独立无锁路线"的体系划界，以及"JDK 21 换的是执行载体不是 CF 内核"的版本视野，就是 P7+ 架构视角。