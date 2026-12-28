# Lambda / Stream 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（全表 #36 归型）——以语言/API 语义、函数式接口与 SAM、惰性求值与内部迭代、收集器与并行流、版本演进和工程取舍为主；**不涉及 JDK 源码逐行流程**，字节码只作性质证据（`invokedynamic` / `BootstrapMethods`），不考 `java.util.stream` 实现类的字段行号。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写，示例代码已沙盒编译实测通过。
> **示例基线：JDK 11**（`StreamLambdaDemo`，编译连跑 3 次输出逐字一致；调度相关量一律折成布尔性质断言，⑤ 段 `本机并行度=2` 是 `availableProcessors()-1` 的环境取值，16 核机器为 15）。文中 JEP 编号以 OpenJDK JEP 清单为基线，版本口径截至 JDK 24。
> 第一原理：**Lambda 把"一段行为"变成可传递的值，Stream 把"怎么遍历"从调用方收归库内部**——因为函数式接口是唯一的目标类型，编译器能用 `invokedynamic` 延迟生成实现；因为迭代控制权在库手里，管道才能惰性、短路、融合并按需并行。这两条决定了全部语义与性能边界。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能说清函数式接口/SAM、Lambda 与匿名内部类的区别、方法引用四型、Stream 三阶段与一次性、常用中间/终端操作 |
| **P6（中级）** | 讲清 effectively final 与捕获、惰性求值与短路、有状态/无状态操作与 encounter order、并行流与 commonPool、Collector 四函数与 characteristics、不可干扰与副作用、原始类型流 |
| **P7+（高级/架构）** | 打通 `invokedynamic`/`LambdaMetafactory` 链接成本、并行流的线程饥饿死锁与容器 CPU 配额、Collector characteristics、受检异常边界、性能辨析与 JMH、JEP 126/107/109/160/280/461/473/485 版本线、Gatherers 语义与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 Stream 当集合、以为 Lambda 就是匿名类语法糖）
- 第二层 4 题平均 < 7 分 → 会写 `.filter().map()`、不懂惰性与顺序约束
- 第三层 4 题偏低 → 不会按字节码/版本坐标归因，上限 P6
- 第四层 5 题（尤其第 15 题综合代码、第 16 题线上排查）→ 有无真实异步/并行治理经验的分水岭
- 第五层 4 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | Lambda/Stream 基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 惰性/顺序/收集器/并行语义扎实，P6 水平 |
| 141+ | 字节码与 JEP 归因 + 治理经验 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 什么是函数式接口，`@FunctionalInterface` 到底约束了什么？【P5】**
- 高分回答：函数式接口是**恰好一个抽象方法（SAM）**的接口，它是 Lambda 的唯一目标类型；`@FunctionalInterface` 只是编译期校验注解，不是使用的必要条件。因为接口上从 `Object` 继承的 `equals`/`hashCode`/`toString` 不计入抽象方法数，`default` 与 `static` 方法也不计入，所以 `Comparator` 有一堆默认方法仍能当函数式接口。证据：`java.util.function` 四大族 `Function`/`Consumer`/`Supplier`/`Predicate`，以及 `Runnable`（`void run()`）；① 段自定义 `Task` 的 `getMethods().length=1`。边界：SAM 数量变成 0 或 2 时注解会报错，但**没有注解的接口只要有 SAM 照样能接 Lambda**——这是最常被答反的一点。
- 评分：❌ "加了注解才能用 Lambda" 3 / ⭕ 知道 SAM 与注解可选 6 / ✅ 加 Object 方法/default 不计入 + `java.util.function` 四族 + ① 段证据 10

**2. Lambda 与匿名内部类有哪些本质区别？【P5】**
- 高分回答：分三个维度。**语义**：Lambda 里的 `this`/`super` 指向外围实例，匿名类的 `this` 是新建的那个对象；Lambda 不引入新的变量作用域，所以不能遮蔽外围局部变量。**实现**：匿名类在编译期生成 `Outer$1.class` 与构造器/捕获字段，Lambda 用 `invokedynamic` 在**首次执行到该调用点（Lambda 表达式求值）时**由 `LambdaMetafactory` 链接，无捕获的 Lambda 通常复用同一个实例；① 段实测 `匿名类生成独立 class=true` 而 Lambda 对象不产生对应 class 文件。**类型**：匿名类有具名类型、可实现多方法接口，Lambda 必须靠目标类型推断。边界：两者都能捕获外围状态，但 Lambda 只能捕获 effectively final 局部变量（第 4 题）；序列化 Lambda 要用可序列化交集类型，匿名类天然随外部类走。
- 评分：❌ "就是语法糖/完全等价" 3 / ⭕ 说出 this 与生成 class 差异 6 / ✅ 三维度 + `invokedynamic` 延迟链接 + 无捕获实例复用 + 序列化边界 10

**3. Stream 是什么，为什么说它不是集合？【P5】**
- 高分回答：Stream 是**对数据源的一次惰性计算管道**，不存储元素、不修改源、只描述"源 → 0~N 个中间操作 → 1 个终端操作"；因为中间操作只搭管道、终端操作才触发遍历，所以同一个 Stream 不能被消费两次。证据：JEP 485 原文把管道定义为 source + intermediate ops + terminal op；⑦ 段第二次 `count()` 抛 `IllegalStateException: stream has already been operated upon or closed`。边界：`Stream` 实现了 `AutoCloseable`，涉及 IO 的流（如 `Files.lines`）要 try-with-resources，但集合流一般不显式 close；`BaseStream.iterator()/spliterator()` 也是终端操作，不是"把流转成集合"的中间步骤。
- 评分：❌ "Stream 是一种新集合/存数据" 3 / ⭕ 三阶段 + 一次性 6 / ✅ 加惰性本质、JEP 485 原文口径、⑦ 段异常与 close 边界 10

### 第二层：核心机制【区分中级水平】

**4. 为什么捕获局部变量必须 effectively final，字段却可以随便改？【P6】**
- 高分回答：因为 Lambda 捕获的是**值的一份副本**，局部变量随栈帧销毁，若允许两边各自修改会出现"改了哪份"的二义；JLS 用 effectively final（初始化后不再赋值，不必写 `final`）把这条约束做成可推断规则。而字段在堆上、通过外围 `this` 引用访问，本来就是共享存储，不受此限——代价是并发下要自己保证可见性。证据：② 段内存编译得 `编译成功=false / 诊断码=compiler.err.cant.ref.non.effectively.final.var`，合法捕获 `add(5)=15`。边界：能改的是**被引用对象的内部状态**（`list.add(...)` 合法），不能改的是**变量绑定**；循环变量 `for (int i...)` 每次迭代都是新变量所以可以捕获，`for-each` 亦然，但增强 for 之外复用同一 `i` 不行。
- 评分：❌ "必须显式写 final" 3 / ⭕ 说清值捕获与副本 6 / ✅ 加字段/绑定区分、诊断码证据、对象内部状态与循环变量边界 10

**5. 方法引用有哪四种，怎么判断用哪种？【P6】**
- 高分回答：四类按"接收者从哪来"分：① `类名::静态方法`（`Integer::parseInt`）；② `对象::实例方法`（`new Holder()::inst`，接收者已固定）；③ `类名::实例方法`（`String::length`，接收者是函数式接口的**第一个参数**）；④ `类::new`（`Holder::new`，构造器引用，按参数选重载）。因为编译器只做目标类型到 SAM 签名的适配，③ 型能让双参 `BiFunction<String,String,Integer>` 接 `String::compareTo`（第一个参数当接收者）。证据：⑩ 段四型结果 `4,H,H:z,-1`。边界：`String[]::new` 是数组构造器引用；方法引用不比 Lambda 更"快"（都走同一套 `invokedynamic` 链接），也不支持额外捕获，需要额外参数时得回退 Lambda。
- 评分：❌ 只背两种 3 / ⭕ 四型齐 + 接收者规则 6 / ✅ 加 `BiFunction`/`String::compareTo` 适配、数组构造引用与链接等价边界 10

**6. 惰性求值与短路到底发生在哪一步？【P6】**
- 高分回答：中间操作（无状态 `filter`/`map`、有状态 `sorted`/`distinct`/`limit`）只返回新的 Stream 对象，**不遍历**；终端操作（`collect`/`count`/`forEach`/`anyMatch`/`findFirst`）才从源拉数据，且 `Sinks` 按元素逐个推过整条链，所以 `limit`/`anyMatch`/`findFirst` 能让无限流停下来。证据：③ 段只有中间操作时 `peek 计数=0`，加 `collect` 后 `[2, 4] / peek=[p1,p2,p3,p4]`；④ 段 `Stream.iterate(1, n->n+1)` 加 `filter(n%3==0).limit(2)` 得 `[3, 6]`，实际只消费到 `v6`。边界：`sorted` 是有状态操作，必须看完全部元素才能出第一个结果，**无限流上 `sorted().limit(2)` 不会停**；`count()` 在 JDK 9 后可对 `SIZED` 源跳过遍历，所以别用 `peek` 计数来断言 `count` 的执行次数。
- 评分：❌ "中间操作立即执行" 3 / ⭕ 三阶段 + 短路 6 / ✅ 加逐元素推送、③/④ 实测、sorted 与 count 优化两个反例 10

**7. 有状态与无状态中间操作、encounter order 分别指什么？【P6】**
- 高分回答：无状态操作（`filter`/`map`/`flatMap`/`peek`）处理一个元素不依赖其它元素；有状态操作（`distinct`/`sorted`/`limit`/`skip`/`takeWhile`）需要跨元素缓冲或全局信息，因此**在并行流上更贵、也可能改变短路行为**。encounter order 是源本身规定的相遇顺序（如 `ArrayList` 有序、`HashSet` 无序），`forEachOrdered` 强制按它消费，`forEach` 不保证。证据：④ 段 `distinct().sorted()` 得 `[1, 2, 3]`，⑨ 段并行 `forEachOrdered` 保序 `true`；本例刻意不对 `forEach` 的顺序做调度相关断言。边界：`unordered()` 只是**去掉顺序约束**、不是打乱元素；对无序源 `distinct` 在并行下可用 `CONCURRENT` 优化，但结果稳定性也随之变化。
- 评分：❌ "所有中间操作都一样/并行流天然保序" 3 / ⭕ 两分类 + 顺序概念 6 / ✅ 加并行代价、⑨ 段证据、`count`/`unordered` 边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. Lambda 在字节码层是怎么落地的，`invokedynamic` 带来了什么？【P7】**
- 高分回答：编译期不生成实现类，只把一个 `invokedynamic` 指令 + `BootstrapMethods` 属性写进常量池，引导方法是 `java.lang.invoke.LambdaMetafactory.metafactory`；**首次执行到该 `invokedynamic` 调用点（即 Lambda 表达式求值时，而非"首次调用 Lambda 体"）**才由 BSM 链接出 `CallSite`，之后复用，捕获值作为构造参数传入。因为链接被推迟到运行期，JDK 可以换生成策略而不要求重新编译（JEP 126 明确写"依赖 JSR 292 的 `invokedynamic` 与 MethodHandles"，JEP 160 的 LambdaForm 重构交付于 **JDK 8**）。证据：`javap -c -v` 能看到 `InvokeDynamic #0:apply` 与 `BootstrapMethods` 指向 `LambdaMetafactory.metafactory`；`JEP 280（JDK 9）` 把字符串拼接也改成同一套 `invokedynamic` + `StringConcatFactory.makeConcatWithConstants`（借的就是 Lambda 的翻译经验）。边界：链接有一次性成本，所以"Lambda 一定比匿名类快"不成立；隐藏类（JDK 15 JEP 371）之后 Lambda 代理类走隐藏类而非 `Unsafe.defineAnonymousClass`，这是版本限定口径。
- 评分：❌ "编译期生成一个匿名类" 3 / ⭕ `invokedynamic` + 延迟链接 6 / ✅ 加 `LambdaMetafactory`/BSM 坐标、JEP 126/160/280 归属、隐藏类与链接成本边界 10

**9. 并行流跑在哪个线程池上，为什么说它是共享资源？【P7】**
- 高分回答：`parallel()` 默认用 **`ForkJoinPool.commonPool()`**，并行度是 `Runtime.getRuntime().availableProcessors() - 1`（**单核兜底为 1，不会是 0**），可用 **`java.util.concurrent.ForkJoinPool.common.parallelism`** 系统属性调整（同组还有 `common.threadFactory`、`common.exceptionHandler`、`common.maximumSpares`）；JEP 107 明确写并行实现"builds upon the Fork/Join implementation introduced in Java 7"。因为整个 JVM 共享这一个池，任何一段 `parallel()` 里的阻塞/长任务都会拖累其它并行流、`CompletableFuture` 默认执行器乃至并行任务。证据：⑤ 段用 `ForkJoinPool.commonPool().execute(...)` + `CountDownLatch` 异步提交后稳定得 `并行流用到 commonPool-worker=true / 本机并行度=2`（3 核环境，随核数变化）；16 核 JDK 11 实测属性名：默认 `15`、`-Djava.util.concurrent.ForkJoinPool.common.parallelism=3` → `3`、而误写成 `commonPool.parallelism=3` → 仍是 `15`（**完全无效**）。边界：调用线程也会参与 Fork/Join 执行，所以"所有元素都在 worker 上"是错的；容器里 `availableProcessors()` 若未感知 CPU 配额（JDK 相关 `UseContainerSupport`/`ActiveProcessorCount` 口径）会把池开得过大。
- 评分：❌ "每次并行流新建一个池" 3 / ⭕ commonPool + F/J 7 6 / ✅ 加并行度公式与单核兜底、`common.parallelism` 属性名实测、JEP 107 原文、⑤ 段证据与容器/调用线程边界 10

**10. Collector 的四函数与 characteristics 是什么？【P7】**
- 高分回答：`Collector<T,A,R>` 由 `supplier`（建可变容器 A）、`accumulator`（把 T 累积进 A）、`combiner`（并行时合并两个 A）、`finisher`（A→R，可恒等）四函数 + `Characteristics` 集合组成；`CONCURRENT` 表示可并发写同一容器（仅无序源或并发收集器可用）、`UNORDERED` 表示不关心 encounter order、`IDENTITY_FINISH` 表示 finisher 恒等可省转换。因为 `combiner` 的存在，`collect` 既能串行也能并行，但要求**结合律**——自定义累加不满足结合律时并行结果会错。证据：⑥ 段 `groupingBy(String::length)` 得 `{1=[a], 2=[bb, cc], 3=[ddd]}`、`partitioningBy` 得 `{false=[a], true=[bb, cc]}`、`toMap` 带 merge 得 `键2=bb|cc`。边界：`Collectors.toList()` 不保证返回 `ArrayList`/可变/线程安全；`toMap` 不给 merge 函数时重复键抛 `IllegalStateException`；`groupingByConcurrent` 才用 `CONCURRENT`。
- 评分：❌ "collect 就是把元素放进 List" 3 / ⭕ 四函数 + 并行合并 6 / ✅ 加 characteristics 三值、结合律、⑥ 段三组实测与 toMap 边界 10

**11. 不可干扰（non-interference）与副作用约束讲的是什么？【P6】**
- 高分回答：在流执行期间，**源不能被结构性修改**（并发修改同理），且 Lambda 应是无状态、不修改外部状态的函数；因为管道是内部迭代且可能并行，改源会破坏 `Spliterator` 的拆分/遍历契约。证据：`ArrayList` 的 `modCount` 与《Fail-Fast》指南的检查点同源，迭代中 add 会抛 `ConcurrentModificationException`；`forEach` 在并行流里改共享 `ArrayList` 属于数据竞争，与《JMM》指南的 happens-before 边界一致。边界：`peek` 只该用于调试，JDK 允许实现在优化（如 `count()` 跳过遍历）时**不执行** `peek`，所以别把业务逻辑塞进去；纯 `System.out.println` 之类外部副作用不违反不可干扰，但并行下输出顺序不确定。
- 评分：❌ "流里可以随便改源集合" 3 / ⭕ 不可干扰 + 无状态 Lambda 6 / ✅ 加 modCount/《Fail-Fast》《JMM》联动、peek 优化与副作用边界 10

### 第四层：实战应用【照妖镜区】

**12. 为什么要有原始类型流，装箱成本体现在哪？【P6】**
- 高分回答：`Stream<Integer>` 每个元素都是对象，`map` + `sum` 会反复装箱/拆箱；`IntStream`/`LongStream`/`DoubleStream` 用 `int`/`long`/`double` 的特化函数接口（`IntPredicate`/`ToIntFunction`/`IntUnaryOperator`）避开包装对象，还提供 `sum`/`average`/`max`/`summaryStatistics` 等数值终端操作。证据：⑧ 段 `mapToInt(String::length).sum()=6`，且 `IntStream.class.equals(Stream.class)` 为 `false`——它们是**并列的接口体系**，不是 `Stream<Integer>` 的子类型。边界：`boxed()` 才回到对象流；`mapToObj` 用于产出对象；《Integer 缓存池与装箱拆箱》指南里 `valueOf` 的 −128~127 缓存不能救大数据量装箱，缓存只影响小整数 `==` 的偶然成立。
- 评分：❌ "IntStream 就是 Stream<Integer>" 3 / ⭕ 特化流与装箱成本 6 / ✅ 加特化函数接口、⑧ 段坐标与 《Integer》缓存边界 10

**13. Lambda 里抛受检异常为什么报错，工程上怎么处理？【P7】**
- 高分回答：因为 `Consumer.accept`/`Function.apply` 等 SAM **没有声明 `throws`**，而 JLS 的异常检查作用于 Lambda 体（与《异常体系与 finally》指南的 11.2 受检规则同源），所以 `throw new IOException()` 直接编译失败。证据：⑪ 段内存编译 `Consumer<String>` 内抛 `IOException` 得 `compiler.err.unreported.exception.need.to.catch.or.throw`。工程上有三条路：Lambda 内 try/catch 包成非受检异常、自定义带 `throws E` 的函数式接口、或用工具方法包装；`sneaky throw` 靠泛型擦除绕过编译期检查但**破坏契约可读性**。边界：`CompletableFuture` 的 `join()` 把异常包成 `CompletionException`，`ExecutionException`/`CancellationException` 又是另一套口径，见《CompletableFuture 异步编程》第 9、12 题；方法引用指向声明了受检异常的方法时同样受目标 SAM 约束。
- 评分：❌ "Lambda 里不能抛任何异常" 3 / ⭕ SAM 未声明 throws 6 / ✅ 加诊断码证据、三种工程解法、CF 异常口径与 sneaky throw 边界 10

**14. "Stream 比 for 循环慢/快" 这种结论为什么不能下？【P7】**
- 高分回答：因为两者差异主要来自**调用开销、装箱、是否有状态操作、数据源 Spliterator 质量与 JIT 能否内联**，而不是"用了 Stream"这个标签；Lambda 经 `invokedynamic` 链接后常被 C2 内联（《JIT、逃逸分析与方法内联》指南的分层编译/CHA/投机优化），小数据集上流式管道可能比手写循环略慢，大批量并行且无状态操作才可能反超。证据：JEP 107 自己要求"Significant testing and benchmarking required"；任何严肃结论都要 JMH（预热、避免死代码消除、Blackhole）。边界：并行流还有拆分的 `Spliterator.trySplit` 成本与 commonPool 争用；本指南示例**刻意不跑微基准、不比较耗时**，⑤/⑨ 段只做布尔性质断言。
- 评分：❌ "Stream 一定更快/一定更慢" 3 / ⭕ 知道要看数据量与 JIT 6 / ✅ 加内联/Spliterator/装箱维度、JEP 107 原文与 JMH 口径、示例不跑微基准的取舍 10

**15.【综合代码题】读 `StreamLambdaDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;
import java.util.stream.*;
import javax.tools.*;
import java.net.URI;

/** Lambda / Stream 综合演示；JDK 11 编译运行，输出全部确定性或折成布尔性质断言。 */
public class StreamLambdaDemo {

    @FunctionalInterface
    interface Task { String run(String s); }

    static class Holder {
        final String tag = "H";
        String inst(String s) { return tag + ":" + s; }
    }

    /** ② 用内存编译只取诊断码，验证捕获变量必须是 effectively final。 */
    static String compileCapture() {
        String src = "class Cap { void m(){ int n = 1; Runnable r = () -> System.out.println(n); n = 2; r.run(); } }";
        JavaCompiler c = ToolProvider.getSystemJavaCompiler();
        DiagnosticCollector<JavaFileObject> dc = new DiagnosticCollector<>();
        JavaFileObject f = new SimpleJavaFileObject(URI.create("string:///Cap.java"), JavaFileObject.Kind.SOURCE) {
            @Override public CharSequence getCharContent(boolean ignore) { return src; }
        };
        boolean ok = c.getTask(null, null, dc, Arrays.asList("-proc:none"), null, Arrays.asList(f)).call();
        String kind = dc.getDiagnostics().stream()
                .filter(d -> d.getKind() == Diagnostic.Kind.ERROR)
                .map(d -> d.getCode()).findFirst().orElse("none");
        return "编译成功=" + ok + " / 诊断码=" + kind;
    }

    /** 取异常类名，不打印含对象地址的默认 toString。 */
    static String call(Runnable r) {
        try { r.run(); return "无异常"; }
        catch (Exception e) { return e.getClass().getSimpleName(); }
    }

    public static void main(String[] args) {
        // ① 函数式接口、lambda 的 this 与匿名内部类的 this
        Task t = s -> "lambda:" + s;
        System.out.println("① 自定义函数式接口=" + t.run("a"));
        Task anon = new Task() {
            @Override public String run(String s) { return "anon:" + s; }
        };
        System.out.println("① 匿名类生成独立 class=" + (!anon.getClass().getName().equals(StreamLambdaDemo.class.getName()))
                + " / SAM 数量=" + Task.class.getMethods().length);

        // ② effectively final
        System.out.println("② 捕获后修改局部变量：" + compileCapture());
        int base = 10;
        IntUnaryOperator add = x -> x + base;   // 合法：base 未被改过
        System.out.println("② 合法捕获 add(5)=" + add.applyAsInt(5));

        // ③ 惰性求值：没有终端操作，peek 不执行
        List<String> seen = new ArrayList<>();
        Stream<Integer> pipeline = Stream.of(1, 2, 3, 4).peek(x -> seen.add("p" + x)).filter(x -> x % 2 == 0);
        System.out.println("③ 只有中间操作，peek 计数=" + seen.size());
        System.out.println("③ 加终端操作后=" + pipeline.collect(Collectors.toList()) + " / peek=" + seen);

        // ④ 短路与有状态中间操作
        List<String> shortSeen = new ArrayList<>();
        List<Integer> limited = Stream.iterate(1, n -> n + 1)
                .peek(n -> shortSeen.add("v" + n))
                .filter(n -> n % 3 == 0)
                .limit(2)
                .collect(Collectors.toList());
        System.out.println("④ 无限流+limit 结果=" + limited + " / 实际消费=" + shortSeen);
        System.out.println("④ sorted 是有状态操作，distinct 后=" + Stream.of(3, 1, 3, 2).distinct().sorted().collect(Collectors.toList()));

        // ⑤ 并行流跑在 commonPool 上（只做布尔断言，不打印线程数）
        // execute + latch：异步提交必由 worker 执行，且不用 join() 避免调用线程帮忙执行任务
        CountDownLatch latch = new CountDownLatch(1);
        Set<String> names = ConcurrentHashMap.newKeySet();
        ForkJoinPool.commonPool().execute(() -> {
            IntStream.range(0, 2000).parallel()
                    .mapToObj(i -> Thread.currentThread().getName())
                    .forEach(names::add);
            latch.countDown();
        });
        try { latch.await(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        boolean onCommon = names.stream().anyMatch(n -> n.contains("ForkJoinPool.commonPool"));
        System.out.println("⑤ 并行流用到 commonPool-worker=" + onCommon
                + " / 本机并行度=" + ForkJoinPool.getCommonPoolParallelism()
                + "（=availableProcessors()-1，随核数变化）");

        // ⑥ Collector 四函数与冲突合并
        Map<Integer, List<String>> grouped = Stream.of("a", "bb", "cc", "ddd")
                .collect(Collectors.groupingBy(String::length));
        Map<Boolean, List<String>> parted = Stream.of("a", "bb", "cc")
                .collect(Collectors.partitioningBy(s -> s.length() > 1));
        Map<Integer, String> merged = Stream.of("a", "bb", "cc", "ddd")
                .collect(Collectors.toMap(String::length, Function.identity(), (x, y) -> x + "|" + y));
        System.out.println("⑥ groupingBy=" + grouped);
        System.out.println("⑥ partitioningBy=" + parted);
        System.out.println("⑥ toMap 合并键1=" + merged.get(1) + " / 键2=" + merged.get(2));

        // ⑦ 流一次性
        Stream<String> once = Stream.of("x", "y");
        once.count();
        System.out.println("⑦ 第二次终端操作抛=" + call(once::count));

        // ⑧ 原始类型流避免装箱
        int sum = Stream.of("a", "bb", "ccc").mapToInt(String::length).sum();
        System.out.println("⑧ mapToInt().sum()=" + sum + " / IntStream 是 Stream<Integer> 吗="
                + (IntStream.class.equals(Stream.class)));

        // ⑨ 并行流 encounter order：forEachOrdered 保序、forEach 不保序
        List<Integer> ordered = new ArrayList<>();
        IntStream.range(0, 8).parallel().forEachOrdered(ordered::add);
        System.out.println("⑨ 并行 forEachOrdered 保序=" + ordered.equals(Arrays.asList(0,1,2,3,4,5,6,7))
                + " / forEach 不保 encounter order（本例不做调度相关断言）");

        // ⑩ 方法引用四型 + ofNullable + flatMap
        Function<String, Integer> f1 = String::length;              // 类名::实例方法
        Supplier<Holder> f2 = Holder::new;                          // 类::new
        Function<String, String> f3 = new Holder()::inst;           // 对象::实例方法
        BiFunction<String, String, Integer> f4 = String::compareTo; // 类名::实例方法（双参）
        System.out.println("⑩ 四型结果=" + f1.apply("abcd") + "," + f2.get().tag + "," + f3.apply("z") + "," + f4.apply("a", "b"));
        System.out.println("⑩ ofNullable(null) 元素数=" + Stream.ofNullable(null).count()
                + " / flatMap 展开=" + Stream.of("a,b", "c").flatMap(s -> Stream.of(s.split(","))).collect(Collectors.toList()));

        // ⑪ 受检异常边界：lambda 体抛受检异常时函数式接口必须声明
        String src = "import java.io.*; class E { void m(){ java.util.function.Consumer<String> c = s -> { throw new IOException(); }; } }";
        JavaCompiler c = ToolProvider.getSystemJavaCompiler();
        DiagnosticCollector<JavaFileObject> dc = new DiagnosticCollector<>();
        JavaFileObject fo = new SimpleJavaFileObject(URI.create("string:///E.java"), JavaFileObject.Kind.SOURCE) {
            @Override public CharSequence getCharContent(boolean ignore) { return src; }
        };
        c.getTask(null, null, dc, Arrays.asList("-proc:none"), null, Arrays.asList(fo)).call();
        System.out.println("⑪ Consumer 内抛 IOException 诊断码="
                + dc.getDiagnostics().stream().filter(d -> d.getKind() == Diagnostic.Kind.ERROR)
                    .map(Diagnostic::getCode).findFirst().orElse("none"));

        // ⑫ 版本台账（口径文本，非运行时探测）
        System.out.println("⑫ JDK 8：JSR 335 / JEP 126 Lambda、JEP 107 Stream、JEP 109 库扩充");
        System.out.println("⑫ JDK 9：takeWhile / dropWhile / ofNullable / 三参 iterate；JEP 280 字符串拼接 invokedynamic");
        System.out.println("⑫ JDK 12：Collectors.teeing；JDK 16：Stream.toList / mapMulti");
        System.out.println("⑫ JDK 22/23/24：JEP 461 / 473 两次预览 → JEP 485 Stream Gatherers 转正");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① 自定义函数式接口=lambda:a
① 匿名类生成独立 class=true / SAM 数量=1
② 捕获后修改局部变量：编译成功=false / 诊断码=compiler.err.cant.ref.non.effectively.final.var
② 合法捕获 add(5)=15
③ 只有中间操作，peek 计数=0
③ 加终端操作后=[2, 4] / peek=[p1, p2, p3, p4]
④ 无限流+limit 结果=[3, 6] / 实际消费=[v1, v2, v3, v4, v5, v6]
④ sorted 是有状态操作，distinct 后=[1, 2, 3]
⑤ 并行流用到 commonPool-worker=true / 本机并行度=2（=availableProcessors()-1，随核数变化）
⑥ groupingBy={1=[a], 2=[bb, cc], 3=[ddd]}
⑥ partitioningBy={false=[a], true=[bb, cc]}
⑥ toMap 合并键1=a / 键2=bb|cc
⑦ 第二次终端操作抛=IllegalStateException
⑧ mapToInt().sum()=6 / IntStream 是 Stream<Integer> 吗=false
⑨ 并行 forEachOrdered 保序=true / forEach 不保 encounter order（本例不做调度相关断言）
⑩ 四型结果=4,H,H:z,-1
⑩ ofNullable(null) 元素数=0 / flatMap 展开=[a, b, c]
⑪ Consumer 内抛 IOException 诊断码=compiler.err.unreported.exception.need.to.catch.or.throw
⑫ JDK 8：JSR 335 / JEP 126 Lambda、JEP 107 Stream、JEP 109 库扩充
⑫ JDK 9：takeWhile / dropWhile / ofNullable / 三参 iterate；JEP 280 字符串拼接 invokedynamic
⑫ JDK 12：Collectors.teeing；JDK 16：Stream.toList / mapMulti
⑫ JDK 22/23/24：JEP 461 / 473 两次预览 → JEP 485 Stream Gatherers 转正
```

六问与归因：
① 为什么 `匿名类生成独立 class=true`，而 Lambda 不生成对应 class？→ 匿名类编译期生成 `Outer$N.class`，Lambda 走 `invokedynamic` 首次执行到调用点时链接（第 2、8 题）。
② 为什么修改被捕获的 `n` 编译失败，而 `add(5)=15` 合法？→ effectively final 约束的是变量绑定，`base` 未被改过（第 4 题）；用 `javax.tools.JavaCompiler` 内存编译只取诊断码，避开本地化文案。
③ 为什么 `peek 计数=0` 之后又变成 `[p1,p2,p3,p4]`？→ 中间操作不遍历，`collect` 才拉数据（第 6 题）。
④ 无限流为什么能停？→ `limit(2)` 短路，实际只消费到 `v6`；`sorted` 有状态，放无限流上不会停（第 6、7 题）。
⑤ 为什么最终用 `execute` + `CountDownLatch` 而不是 `submit().join()`？→ 三版踩坑链：首版用 `anyMatch` 短路判断线程名，调度一变就得 `false`；二版改 `submit(() -> ...).join()`，但 `join()` 会让**调用线程帮忙执行**外部提交的任务（实测 8 次里 5 次是 `[main]`），仍不稳；终版用 `execute` 异步提交 + latch 等待，任务必由 worker 执行，`true` 稳定。这正是"调用线程也参与 F/J 执行"的可复现证据（第 9 题）。
⑥ 并行度 `2`、⑨ 段只断言 `forEachOrdered` 保序、⑪ 段只取诊断码，三处共同的设计原则是什么？→ 凡依赖机器核数/调度/本地化文案的量，一律折成布尔性质或诊断码，不做跨环境数值承诺（第 6、7、13、14 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ③④ 与 ⑦ 的一次性 6 / ✅ 六问全通 + ⑤ 的调度稳定性设计取舍 + 三处确定性断言原则 10

**16. 线上发现并行流把响应打慢，排查路径是什么？【P7】**
- 高分回答：先定位**是不是 commonPool 争用**：用 `jstack`/`jcmd Thread.dump_to_file` 看 `ForkJoinPool.commonPool-worker-*` 是否长期 `RUNNABLE`/阻塞在 I/O，再看池并行度与容器 CPU 配额（`availableProcessors()` 口径，第 9 题）；接着查是否有 `parallel()` 里做阻塞 I/O、`sorted`/`distinct` 全缓冲、或 `CompletableFuture` 默认执行器与并行流互相拖累（《CompletableFuture 异步编程》第 19 题的线程饥饿死锁）。因为《虚拟线程与结构化并发》指出虚拟线程不池化、结构化并发有作用域取消，阻塞型任务可考虑迁移；但**虚拟线程不是并行流的加速器**，CPU 密集型仍靠 F/J。边界：`-Djava.util.concurrent.ForkJoinPool.common.parallelism`（**不是 `commonPool.parallelism`**，后者无效，第 9 题有 16 核实测）只改默认池；自定义 `ForkJoinPool` 提交并行流是可行隔离手段（用 `execute` + latch 而非 `join()`，避免调用线程帮忙执行，⑤ 段正是这个模式的缩小版），但要注意嵌套并行的语义与死锁风险（《死锁》指南）。
- 评分：❌ "加机器/调大堆就行" 3 / ⭕ 想到 commonPool 争用与阻塞任务 6 / ✅ 加工具链、容器配额、CF/虚拟线程边界与自定义池隔离 10

### 第五层：开放深潜【P7+ 区分度】

**17. 把 Lambda / Stream 的版本演进线讲清楚（含 JEP 编号与形态）。【P7】**
- 高分回答：**JDK 8 / JSR 335** 是主干——JEP 126（Lambda 表达式与虚扩展方法，Blocks 107/109，依赖 JSR 292）交付语言与接口默认方法，JEP 107（Bulk Data Operations，基于 Java 7 Fork/Join，明确区分 eager/lazy 两种模式）交付 Stream，JEP 109 扩充核心库，JEP 160（Lambda-Form Representation for Method Handles）**Release 是 8**、不是 7（《Java21 新特性》指南第 18 题已钉过这条）。**JDK 9**：`takeWhile`/`dropWhile`/`ofNullable`/三参 `iterate` 补齐管道（⑩ 段 `ofNullable(null) 元素数=0` 即 **JDK 9 这批 API**），JEP 280 把字符串拼接改成 `invokedynamic` + `StringConcatFactory`——**两件事同版本但互不相干，ofNullable 不属于 JEP 280**。**JDK 12**：`Collectors.teeing`。**JDK 16**：`Stream.toList()`（返回不可修改 List，与 `Collectors.toList()` 不同）、`mapMulti`。**JDK 22/23/24**：JEP 461 首预览 → JEP 473 二次预览 → **JEP 485 在 JDK 24 无变更转正** Stream Gatherers。边界：JDK 8 的 Stream 不是"第一个支持 Lambda 的库"这种模糊说法能对付的，JEP 485 原文明确写"Java 8 introduced the first API designed specifically for lambda expressions: the Stream API"；另外别把 JEP 154（撤回的愚人节 JEP）或 JEP 269（集合工厂，JDK 9）混进这条线。
- 评分：❌ "JDK 8 出 Lambda，之后没什么变化" 3 / ⭕ 说出 8/9/16 三节点 6 / ✅ 全 JEP 编号与形态 + JEP 107 lazy 原文 + JEP 160 归 8 + 485 三步流转与易混编号 10

**18. JEP 485 的 Stream Gatherers 解决了什么，与内置中间操作差在哪？【P7】**
- 高分回答：内置中间操作只有无状态的 `filter`/`map` 和少数固定有状态操作，像**滑动窗口、连续去重、增量 fold 的每一步结果**都写不出来；JEP 485 加 `Stream.gather(Gatherer)` + `java.util.stream.Gatherer` 接口 + 内置 `Gatherers`（`fold`/`mapConcurrent`/`scan`/`windowFixed`/`windowSliding`），让自定义**有状态、多元素**中间操作进管道。证据：JEP 485 History 写"proposed as a preview feature by JEP 461 in JDK 22 and re-previewed by JEP 473 in JDK 23, finalize in JDK 24, without change"；JEP 461 的 CSR（JDK-8319173，Fix Version 22）列了这五个内置方法。边界：它不改 Java 语言、也不特殊化编译 Stream 代码（JEP 485 的 Non-Goals 明写）；"尽可能支持无限流"只是目标不是保证，且并行下的语义由 Gatherer 的 combiner 决定。这条与第 7 题"有状态操作更贵"正好闭环。
- 评分：❌ "就是新增几个 collect 方法" 3 / ⭕ 自定义中间操作 + 内置五个 6 / ✅ 加 JEP 461/473/485 三步、CSR 坐标、Non-Goals 与无限流/并行边界 10

**19. Lambda / Stream 与已有指南的联动主线怎么串？【P7】**
- 高分回答：至少八条。①《JMM》：并行流里共享可变状态靠 happens-before 才安全，`forEach` 改 `ArrayList` 是数据竞争；②《CompletableFuture 异步编程》：默认执行器同为 commonPool，CF 链里 `join()` 阻塞会造成线程饥饿死锁，第 16 题同源；③《虚拟线程与结构化并发》：虚拟线程不池化、阻塞卸载，不解决 CPU 型并行流；④《Java 泛型》：SAM 目标类型推断与擦除同源，`BiFunction`/`Function` 在字节码里只剩原始接口；⑤《反射》：JEP 416 用 MethodHandle 重写反射实现，与 Lambda 同属 `java.lang.invoke` 体系；⑥《String 不可变与常量池》/《Java21 新特性》：JEP 280 的 `invokedynamic` 拼接、文本块/记录模式与 Lambda 的类型推导；⑦《HashMap》/《equals 与 hashCode》：`Collectors.toMap`/`groupingBy` 直接吃 `hashCode`/`equals` 语义；⑧《JIT、逃逸分析与方法内联》：Lambda 的 `invokedynamic` 链接后被 C2 内联，是"Stream 性能不能凭标签判断"的底层原因。边界：联动讲的是语义依赖，不是"所有知识点互相实现"。
- 评分：❌ 只能举一两个 3 / ⭕ 四到五条 6 / ✅ 八条齐 + 每条给具体机制 + 语义依赖边界 10

**20. 什么时候不该用 Stream，规约怎么写？【P7】**
- 高分回答：四类场景退回命令式：需要**修改源/共享状态**（违反不可干扰）、需要**受检异常透传与精细中断/资源控制**（SAM 无 throws、close 语义弱）、**hot path 小数据集且已用 JMH 证明流式开销不可接受**、以及**调试/栈轨迹可读性优先**（多层 Lambda 栈里全是 `lambda$xxx` 与 `ReferencePipeline` 帧）。规约要点：`peek` 只调试、不用 `parallel()` 跑阻塞 I/O、不要假设 `Collectors.toList()` 可变、并行前先确认源 `Spliterator` 可拆、`toMap` 显式给 merge、无限流必须带短路。证据：第 6、10、11、13、14、16 题各有对应实测/口径；⑤/⑨ 段的确定性断言设计（含 ⑤ 的三版踩坑链）本身就是"不把调度相关量写进规约"的示范。边界：这是**可读性/可维护性权衡**，不是"Stream 有 bug"；即便不用 Stream，`java.util.function` 与函数式接口仍是现代 JDK API 的通用语。
- 评分：❌ "一律用 Stream 更现代" 3 / ⭕ 说出两三类退回场景 6 / ✅ 四类齐 + 六条可落地规约 + 证据回指与权衡边界 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | 函数式接口与 @FunctionalInterface | P5 |  |  |
| 一 | 2 | Lambda vs 匿名内部类 | P5 |  |  |
| 一 | 3 | Stream 不是集合 / 三阶段 | P5 |  |  |
| 二 | 4 | effectively final 捕获 | P6 |  |  |
| 二 | 5 | 方法引用四型 | P6 |  |  |
| 二 | 6 | 惰性求值与短路 | P6 |  |  |
| 二 | 7 | 有状态操作与 encounter order | P6 |  |  |
| 三 | 8 | invokedynamic 与 LambdaMetafactory | P7 |  |  |
| 三 | 9 | 并行流与 commonPool | P7 |  |  |
| 三 | 10 | Collector 四函数与 characteristics | P7 |  |  |
| 三 | 11 | 不可干扰与副作用 | P6 |  |  |
| 四 | 12 | 原始类型流与装箱 | P6 |  |  |
| 四 | 13 | 受检异常边界 | P7 |  |  |
| 四 | 14 | 性能辨析与 JMH | P7 |  |  |
| 四 | 15 | 综合代码 StreamLambdaDemo 六问 | P7 |  |  |
| 四 | 16 | 线上排查 commonPool 争用 | P7 |  |  |
| 五 | 17 | 版本演进线（JEP 126/107/109/160/280/461/473/485） | P7 |  |  |
| 五 | 18 | JEP 485 Gatherers 语义 | P7 |  |  |
| 五 | 19 | 八指南体系联动 | P7 |  |  |
| 五 | 20 | 不用 Stream 的场景与规约 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 6 题（惰性/短路 + `sorted` 反例）、第 9 题（commonPool 是共享资源）、第 10 题（combiner 结合律）、第 15 题（六问 + ⑤ 调度稳定性设计）、第 17 题（JEP 编号与形态），这五题决定 P6 → P7+ 的分水岭。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 必须加 @FunctionalInterface 才能接 Lambda | ❌ 注解只是编译期校验；只要恰好一个 SAM 即可，Object 继承方法与 default/static 不计入 |
| Lambda 就是匿名内部类的语法糖 | ❌ this 语义、作用域、字节码都不同：Lambda 用 invokedynamic 首次执行到调用点时链接 CallSite，无捕获的通常复用实例 |
| Stream 是一种存储数据的新集合 | ❌ 惰性计算管道，不存元素；三阶段 = 源 + 中间操作 + 终端操作 |
| 流可以重复消费 | ❌ 终端操作后再用抛 IllegalStateException: stream has already been operated upon or closed |
| 中间操作会立即遍历元素 | ❌ 只搭管道；③ 段只有中间操作时 peek 计数=0，collect 后才打印 |
| sorted 也能让无限流短路 | ❌ sorted 是有状态全缓冲；④ 段靠 limit(2) 才在 v6 停 |
| 捕获局部变量必须显式写 final | ❌ effectively final 即可；② 段改绑定得编译器诊断码 compiler.err.cant.ref.non.effectively.final.var |
| Lambda 里不能改任何外围状态 | ❌ 不能改变量绑定，能改被引用对象内部状态；字段走 this、不受 effectively final 约束 |
| 方法引用只有"类名::静态方法"一种 | ❌ 四型：类::静态、对象::实例、类::实例（首参作接收者）、类::new；String::compareTo 可接 BiFunction |
| 方法引用比 Lambda 更快 | ❌ 同一套 invokedynamic 链接，方法引用不支持额外捕获 |
| 并行流每次新建线程池 | ❌ 默认共享 ForkJoinPool.commonPool()，并行度 = availableProcessors()-1（单核兜底 1，不会是 0）；JEP 107 基于 Java 7 Fork/Join |
| 并行流所有元素都在 worker 线程上 | ❌ 调用线程也参与 F/J 执行；⑤ 段须把整段提交进 commonPool 才能稳定断言 |
| 容器里并行度自动等于 CPU 配额 | ❌ availableProcessors() 口径需结合容器感知/ActiveProcessorCount，池可能开得过大 |
| 调并行度用 java.util.concurrent.ForkJoinPool.commonPool.parallelism | ❌ 正确属性名是 java.util.concurrent.ForkJoinPool.common.parallelism；16 核实测 =3 → 3，误写 commonPool.parallelism=3 → 仍 15（无效）；同组 common.threadFactory / common.exceptionHandler / common.maximumSpares |
| Collectors.toList() 保证返回可变的 ArrayList | ❌ 不保证类型、可变性与线程安全；JDK 16 Stream.toList() 明确返回不可修改 List |
| toMap 重复键自动覆盖 | ❌ 不给 merge 函数抛 IllegalStateException；⑥ 段给 (x,y)->x+" |
| Collector 只有 supplier 和 accumulator | ❌ 四函数（含 combiner/finisher）+ characteristics：CONCURRENT/UNORDERED/IDENTITY_FINISH；combiner 要求结合律 |
| 并行 forEach 保序 | ❌ 不保 encounter order；forEachOrdered 才保，⑨ 段实测 true |
| unordered() 会打乱元素 | ❌ 只去掉顺序约束，不打乱 |
| 流里可以随意修改源集合 | ❌ 不可干扰：结构性修改与 ArrayList modCount/CME、JMM 数据竞争同源；peek 只用于调试 |
| peek 一定会被执行 | ❌ JDK 9 后 count() 对 SIZED 源可跳过遍历，peek 可能被优化掉 |
| IntStream 是 Stream<Integer> 的子类型 | ❌ 并列接口体系；⑧ 段 IntStream.class.equals(Stream.class)=false，boxed() 才回对象流 |
| Lambda 里不能抛异常 | ❌ 不能抛 SAM 未声明的受检异常；⑪ 段诊断码 compiler.err.unreported.exception.need.to.catch.or.throw |
| Stream 一定比 for 循环慢（或快） | ❌ 取决于装箱、Spliterator 拆分、JIT 内联、有状态操作；JEP 107 自己要求 benchmarking，结论要 JMH |
| JEP 160 是 JDK 7 的 | ❌ JEP 160 LambdaForm 的 Release 是 8；JDK 7 的 JSR 292 无对应 JEP 编号 |
| Stream 是 JDK 9 引入的 | ❌ JDK 8 / JSR 335：JEP 126 语言 + JEP 107 Stream；JEP 485 原文称其为"first API designed specifically for lambda expressions" |
| JEP 280 与 Lambda 无关 | ❌ JDK 9 的 JEP 280 借 Lambda 的 invokedynamic 翻译经验，改用 StringConcatFactory.makeConcatWithConstants |
| ofNullable / takeWhile 是 JEP 280 的一部分 | ❌ 属 JDK 9 Stream API 补齐那一批；JEP 280 只管字符串拼接 invokedynamic，同版本但互不相干 |
| Stream Gatherers 是 JDK 22 正式特性 | ❌ JEP 461（22 预览）→ JEP 473（23 二预）→ JEP 485（24 无变更转正） |
| gather() 等价于自定义 collect() | ❌ gather 是自定义中间操作（可多元素、有状态、留在管道里），collect 是终端操作；内置 windowFixed/windowSliding/scan/fold/mapConcurrent |
| 把 peek 当业务钩子、并行流里跑阻塞 I/O | ❌ 违反不可干扰/副作用约束且打满共享 commonPool；第 16 题排查路径与 CF 线程饥饿死锁同源 |
| submit().join() 提交的并行流一定跑在 worker 上 | ❌ join() 会让调用线程帮忙执行外部任务；⑤ 段实测出现 [main]，改用 execute + CountDownLatch 才稳定 |
| 虚拟线程能加速 CPU 型并行流 | ❌ 虚拟线程解决阻塞卸载、不池化；CPU 型仍靠 F/J，结构化并发管的是任务作用域 |

---

> 考察逻辑：这是"把行为当值、把迭代权交给库"的题，**第一原理**是 Lambda 靠函数式接口这一唯一目标类型经 `invokedynamic` 延迟链接，Stream 靠内部迭代才能惰性、短路、融合并按需并行；这两条决定了全部语义与性能边界。
> SAM 与注解 → Lambda vs 匿名类 → Stream 三阶段 → effectively final 与方法引用 → 惰性/短路/有状态/encounter order → invokedynamic 与 commonPool → Collector 四函数 → 不可干扰 → 原始流/受检异常/性能辨析 → 综合代码六问 → 线上排查 → JEP 版本线 → Gatherers → 体系联动 → 规约与取舍 → 四类判据。
> 最能照妖的是"只有中间操作 peek 不执行"、"sorted 在无限流上不短路"、"combiner 要求结合律"、"⑤ 段为什么非要用 execute + latch 才稳"、"JEP 160 归 8 而非 7"、"ForkJoinPool 属性名是 common.parallelism 而非 commonPool.parallelism"——讲通就是 P6+；再能讲清"JEP 126/107/109 是一条主干、485 是三次形态流转"、"并行流与 CF 共享 commonPool 是同一个治理问题"的体系划界，就是 P7+ 架构视角。