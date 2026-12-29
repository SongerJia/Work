# Java 值传递面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（全表 #4 归型，主导档 P5，原有 44 个大问题之一）——不考 JDK 源码行号，而以 JLS 参数传递语义、栈帧局部变量表、"引用值副本"与不可变/可变对象的分野撑起 18 题；`javap -c` 字节码证据按 B 类节选给出。
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`ValuePassingDemo`，编译连跑 3 次输出逐字一致；不观察线程状态、不比较耗时、不打印对象地址）。字节码证据在本沙盒 `javap -p -c` 实测核过。
> 第一原理：**Java 只有值传递：传对象时复制的是引用值（栈帧局部变量表里的副本）**——因为形参永远是调用方实参的一份拷贝，"改了会不会影响外部"就只取决于这份拷贝指向的对象是否可变、以及改的是拷贝本身还是对象内容。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清 Java 只有值传递、基本类型复制值、对象复制引用值、改字段可见而形参重赋值不可见 |
| **P6（中级）** | 讲清 String vs StringBuilder、swap 失败、数组/容器、栈帧局部变量表与 `javap -c` 字节码、深浅拷贝划界 |
| **P7+（高级/架构）** | 打通 JLS 8.4.1/15.12.4.2/15.12.4.5 与 JVMS 调用帧、不可变与返回新值的设计取舍、框架 API 的痕迹、equals/hashCode 与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把"传对象"说成引用传递）
- 第二层 4 题平均 < 7 分 → 会背结论、解释不了现象
- 第三层 4 题偏低 → 不会按栈帧/字节码归因，上限 P6
- 第四层 5 题（尤其第 14 题综合代码、第 12 题误用排查）→ 有无真实工程经验的分水岭
- 第五层 2 题 → 区分是否具备规范与架构视野

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | 参数传递基础薄弱 |
| 56~90 | 名词背诵到位、机制不清，初级 |
| 91~126 | 值/引用副本、栈帧与字节码扎实，P6 水平 |
| 127+ | 规范归因 + 框架痕迹 + 体系联动，P7+ 潜力 |

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. "Java 只有值传递"的准确含义是什么，规范依据在哪？【P5】**
- 高分回答：JLS 8.4.1 的形式参数是方法体里的新局部变量；调用时把每个实参的**值**依次赋给形参——基本类型复制的是数值本身，引用类型复制的是**引用值**（指向对象/数组的指针副本）。因此方法永远拿不到调用方变量本身，只有一份可读写但独立于调用方的副本。所谓"引用传递"指形参成为实参变量的别名（C++ `&`、C# `ref`/`out`），Java 语法里没有这个选项。证据：① 段 `modifyPrimitive 后 n=1 / 外部未变=true`，③ 段 `reassign 后 p3=Point(1) / 外部仍指向原对象=true`；⑩ 段规范/字节码台账 + B 类节选 1 的 `iload_1 → invokestatic` 与 `istore_0`。边界：JLS 并没有单列一句"Java 是值传递"的口号，也**没有"按值传递"或"局部变量表"字样**（后者属 JVMS 帧结构）；结论来自 **JLS 8.4.1 形参变量初始化**（原文 *"the values of the actual argument expressions initialize newly created parameter variables"*）+ **§15.12.4.2 Evaluate Arguments**（只负责实参求值，**不负责复制/传值**）+ **§15.12.4.5 Create Frame, Synchronize, Transfer Control**（创建帧并把实参值交给形参）+ JVMS 调用帧局部变量表；⑩ 段已按这三个坐标拆开，"Java 只有值传递"标为概括转述；"引用也是值"里的"值"是 JVMS 的 `reference` 类型值，不是"对象的值"。
- 评分：❌ "传对象就是引用传递" 3 / ⭕ 基本类型复制值 + 对象复制引用 6 / ✅ 加 JLS 8.4.1 形参初始化 / 15.12.4.2 求值 / 15.12.4.5 建帧传值三坐标与 JVMS 帧、①③⑩ 段证据、概括转述标注、与 C++/C# 的语法划界 10

**2. 基本类型与引用类型传参，复制的东西差在哪？【P5】**
- 高分回答：两者**操作完全一样**——都是把实参的值写进新栈帧局部变量表的槽位；差别只在那个"值"是什么：`int`/`double` 等值类型的槽里是数值，引用类型的槽里是 `reference`（可理解为指向堆对象的地址副本）。于是 `modifyPrimitive(int x)` 里 `x=99` 只改本帧槽 0，`mutateField(Point p)` 里 `p.x=42` 通过副本引用找到同一对象并改其字段。证据：① 段 vs ② 段 `mutateField 后 p2=Point(42) / 外部可见=true`；⑩ 段台账；B 类节选 1 的 `istore_0` 与 `aload_0 → putfield` 正是两种写法的字节码对照。边界：不要说"基本类型传值、对象传引用"——那等于承认有两种传递方式；`long`/`double` 占局部变量表 2 个槽，不影响结论；`null` 也是合法的引用值。
- 评分：❌ "对象传引用所以能被改" 3 / ⭕ 两种值的内容差别 6 / ✅ 加同一套复制机制、①②⑩ 段与字节码对照、双槽/null 边界 10

**3. 形参为什么一定"新"，栈帧在哪里？【P5】**
- 高分回答：每次方法调用 JVM 在 JVM 栈上压入新栈帧，帧里有局部变量表、操作数栈、帧数据；局部变量表前若干槽按声明顺序放实参（实例方法 0 号槽是 `this`），`max_locals` 在 `Code` 属性里预先声明。调用方先按 `invoke*` 要求把实参压进自己的操作数栈，被调方法的新帧把这些值收进自己的槽——两份数据分属两个帧，被调方 `astore`/`istore` 只动自己那张表。证据：⑩ 段台账；B 类节选 1 的 `main` 片段 `iload_1 → invokestatic` 与 `reassign` 片段 `new → astore_0`；《运行时内存区域与 OOM 调优》第 1 题、《class 文件结构与字节码指令集》第 3/6 题同源。边界：栈帧属**线程私有** JVM 栈，不是堆；`Code.max_locals` 是槽数不是字节数；JIT 可能把小方法内联掉帧，但语义模型不变。
- 评分：❌ "形参和实参是同一个变量" 3 / ⭕ 新栈帧 + 局部变量表 6 / ✅ 加 Code.max_locals、invoke* 压栈、⑩ 段与字节码证据、线程私有/JIT 内联边界 10

### 第二层：核心机制【区分中级水平】

**4. "改字段可见、形参重赋值不可见"为什么同时成立？【P6】**
- 高分回答：副本引用与调用方引用**指向同一对象**，所以 `p.x=42` 改的是共享对象的内容，双方都能看到；而 `p = new Point(100)` 只是把本帧槽 0 的引用值换成新地址，调用方槽里的旧引用值纹丝不动。⑧ 段 `reassignThenMutate`（先换新对象再改字段）把两者叠起来：新对象的 `x=55` 与外部原对象无关，外部仍是 `Point(1)`。证据：②③⑧ 段输出 + B 类节选 1 的 `mutateField`/`reassign` 字节码（`putfield` vs `astore_0`）。边界：这不是"对象被复制了一份"（那是深浅拷贝的话题）；若对象不可变，连 `putfield` 都没得做；并发下改共享对象还涉及可见性（JMM），值传递本身不提供同步保证。
- 评分：❌ "改字段可见说明是引用传递" 3 / ⭕ 同一对象 vs 换副本 6 / ✅ 加 ⑧ 段叠加样本、字节码 `putfield`/`astore` 对照、不可变与 JMM 可见性边界 10

**5. String 与 StringBuilder 的对照说明了什么？【P6】**
- 高分回答：`String` 不可变，`s = s + "!"` 要么走 `makeConcatWithConstants` 生成新 String、要么常量折叠，本质都是给本帧槽赋新引用，外部 `s` 不变；`StringBuilder` 可变，`b.append("!")` 改的是同一对象的 `char[]`（JDK 9 后是 `byte[]`），外部可见。所以"改不了"的根因是**对象不可变**，不是"String 是值传递、StringBuilder 是引用传递"——两者传的都是引用值副本。证据：④ 段 `tryString 后 s=a / appendBuilder 后 b=a! / String 不可变=true / 同一 StringBuilder 被改=true`；《String 不可变与常量池》第 1 题同源。边界：`String` 的 `concat`/`replace`/`trim` 全部返回新对象；`javac` 对 `s + "!"` 的生成策略随 JDK 版本变化（JDK 9 JEP 280 改 `invokedynamic`），别把某段字节码签名当跨版本常量；`final` 修饰形参只禁止本帧重赋值，不影响对象可变性。
- 评分：❌ "String 传值、StringBuilder 传引用" 3 / ⭕ 不可变 vs 可变 6 / ✅ 加新对象 vs 同对象、④ 段实测、JEP 280 与 final 形参边界 10

**6. `swap(a, b)` 为什么必然失败，怎么才能达到目的？【P6】**
- 高分回答：`swap` 拿到的是两个引用值副本，函数体里 `Point t=a; a=b; b=t;` 全在本帧局部槽之间倒腾（B 类节选 1 的 `aload_0/astore_2/aload_1/astore_0/aload_2/astore_1`），调用方两个变量完全没有对应槽可写，因此 ⑤ 段 `仍是原序=true`。想真正互换只有三条路：① 把要换的东西装进**可变容器**（数组、Holder、AtomicReference、对象字段），改容器内容；② **返回**新值让调用方自己赋值；③ 用对象内部状态表达顺序而不是互换外部变量。⑦ 段 `withNew` 返回新 Point（路 ②）、`replaceInHolder(h)` 经方法传参改共享 `Holder.p`（路 ①，`putfield` 落在同一 Holder 对象上，调用方随即读到 `Point(8)`）就是两条可复现样本；`Holder` 这一段特意走**方法调用**而非在 `main` 里直接改字段，否则证明不了"值传递下改容器内容可见"。证据：⑤⑦ 段 + B 类节选 1 的 `swap` 字节码 + `javap -p -c` 的 `replaceInHolder` 片段（`aload_0 → … → putfield #8 // Field Holder.p`）。边界：`Collections.swap(List, i, j)` 能成功是因为改的是**List 对象**的元素，不是互换调用方的两个变量；C/C++ 的指针或引用能做到，Java 没有 `&`/`ref`。
- 评分：❌ "加个 temp 就能换" 3 / ⭕ 局部槽副本 + 一条替代路 6 / ✅ 三条替代路 + ⑤⑦ 段与字节码证据、Collections.swap 与跨语言边界 10

**7. 数组、可变容器与"引用值副本"怎么统一？【P6】**
- 高分回答：数组是对象，传的同样是引用值副本：`a[0]=7`（**`iastore`**；引用数组 `Object[]` 的元素赋值才是 `aastore`）通过副本找到同一数组对象、改元素外部可见；`a = new int[]{9,9}` 只换本帧槽，外部数组引用不变。Holder/List/Map 同理——把需要被方法改变的东西**放进共享的可变对象**，改其内容即可被外部观察到，这正是 ⑦ 段 **`replaceInHolder(h)` 经方法传参**改 `Holder.p` 的用法（旧版示例在 `main` 里直接 `h.p = new Point(8)`，没有经过方法传参，证据不闭合）。证据：⑥ 段 `元素改可见且引用重赋值不可见=true`、⑦ 段 `经方法传参后容器字段=Point(8) / 方法内改容器可见=true`；本沙盒 `javap -p -c ValuePassingDemo` 实测 `mutateArray(int[])` 为 `0: aload_0 / 1: iconst_0 / 2: bipush 7 / 4: iastore / 5: return`，`replaceInHolder(Holder)` 为 `aload_0 → new/dup/bipush 8/invokespecial → putfield #8 // Field Holder.p`，⑫ 段规约台账。边界：`int[]` 的元素是基本类型，但数组整体是对象，别和"基本类型传值"混为一谈；不可变容器（`List.of`、`Collections.unmodifiableList`）会让"改内容"这条路也走不通。
- 评分：❌ "数组是特殊传引用" 3 / ⭕ 数组也是对象 + 元素/引用之分 6 / ✅ 加容器推广、⑥⑦⑫ 段证据、iastore 与 replaceInHolder 字节码坐标、不可变容器边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. 用 `javap -c` 怎么把值传递讲成可核证据？【P7】**
- 高分回答：看两处。**调用方** `main`：`iconst_1 → istore_1`（局部变量 1），`iload_1 → invokestatic modifyPrimitive:(I)V`——把槽里的值压栈交给新方法；**被调方** `modifyPrimitive`：`bipush 99 → istore_0 → return`，只改自己 0 号槽。对象版对照更直白：`mutateField` 是 `aload_0 → bipush 42 → putfield`（通过引用值改对象），`reassign` 是 `new → dup → invokespecial → astore_0`（只换本帧槽），`swap` 全程 `aload/astore` 在 0/1/2 槽之间倒腾。没有任何指令能写进**调用方帧**的局部变量表——JVMS 的帧是隔离的，这就是值传递的机器级依据。证据：B 类节选 1（本沙盒 `javap -p -c ValuePassingDemo` 实测摘录）+ ⑩ 段台账。边界：行号/槽位随 javac 版本与写法变化，只作性质断言；`invokedynamic` 的 `makeConcatWithConstants` 出现在打印语句里、与参数传递无关；JIT 内联后没有真实新帧，但语言语义仍按帧模型定义。
- 评分：❌ "javap 看不出传递方式" 3 / ⭕ 调用方与被调方两处 6 / ✅ 加四段指令对照、帧隔离结论、B 类节选 1 与 JEP 280/JIT 边界 10

**9. `==`、`equals` 与"引用值"是什么关系？【P7】**
- 高分回答：`==` 对引用比较的是**两个引用值是否指向同一对象**，与传参复制出来的副本直接相关：⑨ 段 `x==y=false`（两个内容相同的不同对象）、`x.equals(y)=true`（`Point` 重写了 `equals`/`hashCode` 按 `x` 字段比内容）、`z==x=true`（`z=x` 复制的正是引用值）。所以值传递复制的东西，恰好就是 `==` 比较的那个量。把 `equals` 契约与 `hashCode` 一起重写，才能让 `HashMap`/`HashSet` 按内容判重（《equals 与 hashCode》第 1 题）。证据：⑨ 段四项实测；示例 `Point` 显式重写了 `equals`/`hashCode`（否则 `x.equals(y)` 会退化成引用相等，输出变 false，这个坑本身就是考点）。边界：`equals` 默认实现就是 `==`；没重写 `equals` 时不要把 `false` 解读成"内容不等"；`BigDecimal` 的 `equals` 看 scale 是另一类口径分裂（《浮点数与 BigDecimal》第 4、11 题）。
- 评分：❌ "== 比的是内容" 3 / ⭕ 引用值 vs 内容相等 6 / ✅ 加 ⑨ 段四项、equals/hashCode 契约、未重写时的退化与 BigDecimal 边界 10

**10. 值传递与深浅拷贝是两层问题，怎么划清？【P7】**
- 高分回答：**值传递**讲"调用时复制什么进形参"（永远是引用值/基本值的一份副本，成本 O(1)）；**深/浅拷贝**讲"要不要把对象图整体复制一份"（浅拷贝只复制一层引用、深拷贝递归复制可达对象，成本随对象图大小）。方法调用**自动发生的只有前者**；想要后者必须显式 `clone`/拷贝构造/序列化/JSON 往返。两者叠起来才有"参数副本指向的对象是否被共享"这个话题——第 4 题改字段可见正是因为调用是值传递、而没有发生深拷贝。证据：②③④⑥ 段共享对象的观察 + ⑪ 段联动台账 + 《深拷贝 vs 浅拷贝》指南（排期第 7 轮）。边界：`Object.clone()` 默认浅拷贝且需 `Cloneable`；序列化深拷贝要求全图 `Serializable`；不可变对象无需深拷贝（共享安全）。
- 评分：❌ "传参时对象被整体复制" 3 / ⭕ 值传递 O(1) 副本 vs 拷贝对象图 6 / ✅ 加叠加关系、显式拷贝四条路、⑪ 段证据与不可变边界 10

**11. 不可变与"返回新值"为什么是值传递下的自然设计？【P7】**
- 高分回答：既然方法改不了调用方变量，又想让调用方拿到变化，就只有**把新值返回**（或写进共享可变容器）。不可变对象把"改内容"这条路也封死，于是 API 天然是纯函数式：`String.trim()`、`LocalDate.plusDays()`、`BigDecimal.add()` 都返回新实例，调用方 `s = s.trim()` 自己接。这既简化并发（无需同步），也让"会不会影响外部"的答案恒为否。证据：④ 段 `String 不可变=true`、⑦ 段 `withNew` 与 `原对象未被改=true`、⑪⑫ 段台账；《java.time 日期时间 API》第 3 题（值类型 final + 字段 final）、《String 不可变与常量池》同源。边界：不可变不等于"不用值传递"，两者无关；可变对象返回 `this`（链式调用）仍改的是原对象；Builder 模式是"可变容器 + 返回构建结果"的组合。
- 评分：❌ "不可变对象不是值传递" 3 / ⭕ 返回新值 + 不可变简化语义 6 / ✅ 加纯函数式 API 三例、④⑦⑪⑫ 段证据、Builder 与链式调用边界 10

### 第四层：实战应用【照妖镜区】

**12. 值传递相关的线上/代码误用怎么排查？【P6】**
- 高分回答：四类症状。① **"配置没生效"**：方法里 `cfg = new Config(...)` 或 `params = new HashMap<>()` 指望改调用方变量，实际只换了本地槽；改为返回新对象、或 `params.put(...)` 改内容。② **"swap/排序没换过来"**：自己写交换函数倒腾形参；改用 `Collections.swap(List,...)` 或直接操作数组元素。③ **"String 拼了半天没变"**：循环里 `s += x` 不接返回值（`s` 是形参或局部但用了不可变操作）；改 `StringBuilder` 并 `append`。④ **"以为改了副本结果改了共享对象"**：把传入的可变 List/Map 直接 `clear()` 或 `add()`，调用方也被改了（防御性拷贝能解决）。证据：③⑤④⑥ 段分别是四类症状的可复现样本 + ⑫ 段规约。边界：第 ④ 类恰恰证明"改内容可见"，不是值传递失效；防御性拷贝属深浅拷贝话题（第 10 题），与参数传递机制无关。
- 评分：❌ "一律加 synchronized 解决" 3 / ⭕ 两三类症状 6 / ✅ 四类齐 + ③④⑤⑥⑫ 段证据、第四类是机制正常表现与防御性拷贝边界 10

**13. 框架 API 里值传递留下的痕迹？【P7】**
- 高分回答：至少五处。① **Spring/`BeanPostProcessor`、MyBatis `Interceptor`**：想改调用方状态靠返回新对象或改传入的可变上下文对象（如 `Invocation`/`MetaObject`），而不是给形参赋值。② **`Collections.sort(List, Comparator)`**：排序改的是 List 对象内容，调用方看到有序结果，但传参依旧是引用值副本。③ **回调/Lambda**：捕获的局部变量被复制进合成字段（《内部类与闭包捕获》），effectively final 是同族约束。④ **序列化/JSON 往返**：常用来做"显式深拷贝"以避开共享对象被改。⑤ **JPA/Hibernate 实体**：方法内拿到的是同一实体的引用副本，改字段会进脏检查（改内容可见的直接后果）。证据：⑦⑫ 段 + 第 6、10、11 题的机制结论。边界：这些是**语义痕迹**不是"框架绕过了值传递"；AOP/代理改变的是方法分派，不改变参数复制机制。
- 评分：❌ "框架能做到引用传递" 3 / ⭕ 两三处痕迹 6 / ✅ 五处齐 + 每处给机制解释 + 语义痕迹/代理分派边界 10

**14.【综合代码题】读 `ValuePassingDemo`，回答六问并解释实测输出。【P7】**
- 高分回答：完整可编译代码如下（JDK 11，A 类自定义示例，编译连跑 3 次逐字一致）：

```java
import java.util.*;

/** Java 值传递综合演示；JDK 11 编译运行。
 *  全部输出为确定性断言：不观察线程状态、不比较耗时、不打印对象地址。 */
public final class ValuePassingDemo {

    static final class Point {
        int x;
        Point(int x) { this.x = x; }
        @Override public String toString() { return "Point(" + x + ")"; }
        @Override public boolean equals(Object o) { return o instanceof Point && ((Point) o).x == x; }
        @Override public int hashCode() { return Integer.hashCode(x); }
    }
    static final class Holder { Point p; Holder(Point p) { this.p = p; } }

    // ① 基本类型参数：改的是副本
    static void modifyPrimitive(int x) { x = 99; }
    // ② 对象参数改字段：副本引用的同一对象
    static void mutateField(Point p) { p.x = 42; }
    // ③ 对象参数重新赋值：只换掉本地副本
    static void reassign(Point p) { p = new Point(100); }
    // ④ String 与 StringBuilder
    static void tryString(String s) { s = s + "!"; }
    static void appendBuilder(StringBuilder b) { b.append("!"); }
    // ⑤ swap
    static void swap(Point a, Point b) { Point t = a; a = b; b = t; }
    // ⑥ 数组
    static void mutateArray(int[] a) { a[0] = 7; }
    static void reassignArray(int[] a) { a = new int[]{9, 9}; }
    // ⑦ 返回新值才生效
    static Point withNew(Point p) { return new Point(p.x + 1); }
    // ⑦ 经方法传参改共享可变容器：形参是引用值副本，改的是同一 Holder 的字段
    static void replaceInHolder(Holder h) { h.p = new Point(8); }
    // ⑧ 形参重赋值后改字段
    static void reassignThenMutate(Point p) { p = new Point(0); p.x = 55; }

    public static void main(String[] args) {
        // ① 基本类型
        int n = 1; modifyPrimitive(n);
        System.out.println("① modifyPrimitive 后 n=" + n + " / 外部未变=" + (n == 1));

        // ② 改对象字段
        Point p2 = new Point(1); mutateField(p2);
        System.out.println("② mutateField 后 p2=" + p2 + " / 外部可见=" + (p2.x == 42));

        // ③ 形参重新赋值
        Point p3 = new Point(1); reassign(p3);
        System.out.println("③ reassign 后 p3=" + p3 + " / 外部仍指向原对象=" + (p3.x == 1));

        // ④ String 不可变 vs StringBuilder 可变
        String s = "a"; tryString(s);
        StringBuilder b = new StringBuilder("a"); appendBuilder(b);
        System.out.println("④ tryString 后 s=" + s + " / appendBuilder 后 b=" + b
                + " / String 不可变=" + (s.equals("a")) + " / 同一 StringBuilder 被改=" + b.toString().equals("a!"));

        // ⑤ swap 失败
        Point a = new Point(1), c = new Point(2); swap(a, c);
        System.out.println("⑤ swap 后 a=" + a + " c=" + c + " / 仍是原序=" + (a.x == 1 && c.x == 2));

        // ⑥ 数组也是对象引用值
        int[] arr = {1, 2}; mutateArray(arr);
        int[] arr2 = {1, 2}; reassignArray(arr2);
        System.out.println("⑥ mutateArray 后 arr[0]=" + arr[0] + " / reassignArray 后 arr2[0]=" + arr2[0]
                + " / 元素改可见且引用重赋值不可见=" + (arr[0] == 7 && arr2[0] == 1));

        // ⑦ 想换对象必须返回新值（或写进可变容器）
        Point p7 = new Point(1); Point q7 = withNew(p7);
        Holder h = new Holder(new Point(1)); replaceInHolder(h);
        System.out.println("⑦ 原对象=" + p7 + " / 返回的新对象=" + q7 + " / 经方法传参后容器字段=" + h.p
                + " / 方法内改容器可见=" + (h.p.x == 8) + " / 原对象未被改=" + (p7.x == 1));

        // ⑧ 重赋值后再改字段，改的是新对象
        Point p8 = new Point(1); reassignThenMutate(p8);
        System.out.println("⑧ reassignThenMutate 后 p8=" + p8 + " / 外部仍为 1=" + (p8.x == 1));

        // ⑨ 引用相等与内容相等：值传递下"=="比的是两份引用值
        Point x = new Point(3), y = new Point(3), z = x;
        System.out.println("⑨ x==y=" + (x == y) + " / x.equals(y)=" + x.equals(y) + " / z==x=" + (z == x)
                + " / 内容相等与引用相等是两回事=" + (x.equals(y) && !(x == y) && z == x));

        // ⑩ 规范/字节码台账（口径文本，非运行时反汇编）
        System.out.println("⑩ JLS 8.4.1 形参变量初始化：\"the values of the actual argument expressions initialize newly created parameter variables\"");
        System.out.println("⑩ §15.12.4.2 Evaluate Arguments（只管实参求值）+ §15.12.4.5 Create Frame, Synchronize, Transfer Control（建帧并把实参值交给形参）");
        System.out.println("⑩ \"Java 只有值传递\" 是概括转述：JLS 8.4.1 无\"按值传递/局部变量表\"字样，局部变量表属 JVMS 帧结构");
        System.out.println("⑩ javap -c 可见：调用前把实参压栈，invoke* 之后新栈帧的局部变量表持有副本，astore/aload 只动本帧槽位");
        System.out.println("⑩ 对象引用也是值：复制的是'引用值'（可理解为指向对象的地址副本），不是复制对象本身，也不是引用传递");

        // ⑪ 与深浅拷贝/不可变/栈帧的联动台账
        System.out.println("⑪ #13 深浅拷贝：浅拷贝复制引用值、深拷贝复制对象图；与值传递是两层问题");
        System.out.println("⑪ #3 String 不可变：不可变让'改了会不会影响外部'的答案恒为否；#28 栈帧：副本落在局部变量表");

        // ⑫ 规约台账
        System.out.println("⑫ 规约：想改内容用可变对象/容器或返回新值；别写 swap(obj1, obj2) 指望调用方变量互换");
        System.out.println("⑫ 规范里没有'引用传递'这个选项；C++ 的 & / C# 的 ref/out 在 Java 无对应语法");
    }
}
```

实测输出（下列为按段归纳的完整 stdout）：

```
① modifyPrimitive 后 n=1 / 外部未变=true
② mutateField 后 p2=Point(42) / 外部可见=true
③ reassign 后 p3=Point(1) / 外部仍指向原对象=true
④ tryString 后 s=a / appendBuilder 后 b=a! / String 不可变=true / 同一 StringBuilder 被改=true
⑤ swap 后 a=Point(1) c=Point(2) / 仍是原序=true
⑥ mutateArray 后 arr[0]=7 / reassignArray 后 arr2[0]=1 / 元素改可见且引用重赋值不可见=true
⑦ 原对象=Point(1) / 返回的新对象=Point(2) / 经方法传参后容器字段=Point(8) / 方法内改容器可见=true / 原对象未被改=true
⑧ reassignThenMutate 后 p8=Point(1) / 外部仍为 1=true
⑨ x==y=false / x.equals(y)=true / z==x=true / 内容相等与引用相等是两回事=true
⑩ JLS 8.4.1 形参变量初始化："the values of the actual argument expressions initialize newly created parameter variables"
⑩ §15.12.4.2 Evaluate Arguments（只管实参求值）+ §15.12.4.5 Create Frame, Synchronize, Transfer Control（建帧并把实参值交给形参）
⑩ "Java 只有值传递" 是概括转述：JLS 8.4.1 无"按值传递/局部变量表"字样，局部变量表属 JVMS 帧结构
⑩ javap -c 可见：调用前把实参压栈，invoke* 之后新栈帧的局部变量表持有副本，astore/aload 只动本帧槽位
⑩ 对象引用也是值：复制的是'引用值'（可理解为指向对象的地址副本），不是复制对象本身，也不是引用传递
⑪ #13 深浅拷贝：浅拷贝复制引用值、深拷贝复制对象图；与值传递是两层问题
⑪ #3 String 不可变：不可变让'改了会不会影响外部'的答案恒为否；#28 栈帧：副本落在局部变量表
⑫ 规约：想改内容用可变对象/容器或返回新值；别写 swap(obj1, obj2) 指望调用方变量互换
⑫ 规范里没有'引用传递'这个选项；C++ 的 & / C# 的 ref/out 在 Java 无对应语法
```

六问与归因：
① ① 与 ② 段一个是"外部未变"一个是"外部可见"，会不会矛盾？→ 不矛盾：两处复制的都是一份值，差别在 `modifyPrimitive` 写自己的 `int` 槽、`mutateField` 通过引用值副本 `putfield` 改共享对象；B 类节选 1 的两段字节码是同一结论的机器级证据（第 2、4 题）。
② ③ 段与 ⑧ 段都在演示"重赋值"，为什么要两段？→ ③ 只换本地引用（外部不变）；⑧ 换成本地引用**之后继续改新对象的字段**，证明后续所有操作都落在新对象上，外部仍为 `Point(1)`。⑧ 是把"换副本"与"改内容"叠起来的判别样本（第 4 题）。
③ ⑤ 段 swap 为什么不能用"三个变量倒腾"救回来？→ 那三个变量全是本帧局部槽，`aload/astore` 只在 0/1/2 槽之间搬；要生效必须返回新值或写进共享容器，⑦ 段 `withNew`（返回新值）与 `replaceInHolder(h)`（经方法传参改共享 Holder，`putfield` 后调用方读到 `Point(8)`）给出两条可复现替代路——Holder 这一步必须走方法调用，在 `main` 里直接 `h.p = …` 证明不了任何传参性质（第 6、7 题）。
④ ⑨ 段为什么特意给 `Point` 重写 `equals`/`hashCode`？→ 不重写时 `x.equals(y)` 退化成 `==` 得 false，"内容相等 vs 引用相等"的对照就毁了；重写后 `x==y=false / x.equals(y)=true / z==x=true` 才能同时证明"复制的是引用值"与"`==` 比的就是那个值"（第 9 题）。
⑤ ⑩⑪⑫ 段与 ①~~⑨ 段的证据性质有何不同？→ ①~~⑨ 是运行时实测（含 `javap -c` 可核的字节码事实），⑩⑪⑫ 是**规范、联动与规约台账**（文本口径，非运行时探测）；示例逐行标注，不假装反汇编输出进过 stdout（第 8 题）。
⑥ ⑫ 段 "规范里没有引用传递这个选项" 的边界在哪？→ 指 Java 语言与 JVMS 帧模型本身；C++ `&`、C# `ref`/`out` 是别的语言机制，`javac` 没有对应语法，JIT 内联、Agent 改写字节码也不改变语言层的参数复制语义（第 1、3、8 题）。
- 评分：❌ 只会说"输出挺合理" 3 / ⭕ 能解释 ①②⑥ 6 / ✅ 六问全通 + ② 的叠加判别样本 + ④ 的 equals 重写设计 + ⑤ 的实测/台账分野 10

**15. 值传递与已有指南怎么分工？【P7】**
- 高分回答：至少六条。①《String 不可变与常量池》：不可变让"改了影响外部"恒为否；②《深拷贝 vs 浅拷贝》：显式复制对象图，与值传递是两层问题；③《运行时内存区域与 OOM 调优》与《class 文件结构与字节码指令集》：栈帧局部变量表、`Code.max_locals`、`invoke*` 压栈与 `astore`/`putfield`；④《equals 与 hashCode》与《浮点数与 BigDecimal》：`==`/引用值、`equals` 契约与 compareTo 口径；⑤《Java 泛型》《异常体系与 finally》：擦除后形参类型、finally 里给形参赋值的同类误用；⑥《java.time 日期时间 API》《String》：不可变值类型与返回新值的 API 风格。证据：⑪⑫ 段台账 + ⑨ 段实测 + B 类节选 1。边界：联动讲的是"同一份引用值"在不同主题里的投影，不是"值传递归某个指南所有"。
- 评分：❌ 只能举一两个 3 / ⭕ 三到四条 6 / ✅ 六条齐 + 每条给具体机制 + 语义依赖边界 10

**16. 团队参数传递规约怎么写？【P6】**
- 高分回答：六条。① 文档/注释里统一说"复制引用值"，禁用"传对象=引用传递"；② 想让调用方拿到新对象**返回它**，别给形参赋值；③ 需要方法改外部状态就传**可变容器/上下文对象**并改其内容，或明确文档化"会修改传入集合"；④ 不希望共享对象被改就做防御性拷贝/用不可变视图；⑤ 交换两个变量交给 `Collections.swap`/数组元素操作，不写 `swap(obj1, obj2)`；⑥ 排查按"改的是本帧槽还是共享对象内容"二分。证据：③④⑤⑥⑦⑫ 段分别给这些规则提供实测或台账；第 12 题是违规症状清单。边界：规约是**一致性约定**，不是"Java 值传递有缺陷"；`final` 形参只防本帧重赋值，不防对象内容被改。
- 评分：❌ "一律深拷贝入参" 3 / ⭕ 三四条规约 6 / ✅ 六条齐 + 实测回指 + 二分排查与 final 形参边界 10

### 第五层：开放深潜【P7+ 区分度】

**17. 规范与版本线上有哪些"看似相关其实无关"的点？【P7】**
- 高分回答：**JDK 1.0 起** JLS 与 JVMS 就是"形参是新局部变量 + 调用帧隔离"的模型，值传递结论从未变过；**JDK 5** 泛型擦除、自动装箱只改变形参的**静态类型与转换**（`Integer` 传进去仍是引用值副本，《Integer 缓存池与装箱拆箱》）；**JDK 8** Lambda 的捕获变量 effectively final 是同族"复制"约束，但那是合成字段而非栈帧形参（《Lambda / Stream》）；**JDK 9（JEP 280）** 字符串拼接改 `invokedynamic`，只影响 `s = s + "!"` 生成新对象的方式，不改传递语义；**JDK 17（JEP 306）** 恢复 always-strict 浮点语义，与参数传递无关。证据：⑩⑫ 段台账 + B 类节选 1（`main` 里打印语句确实带 `invokedynamic makeConcatWithConstants`，但被调用方法的形参复制段没有它）。边界：别把"语言特性演进"讲成"传递机制变了"；`strictfp`/JEP 306 属浮点表达式求值，不是调用约定；Valhalla 的值类型若落地仍需按 JLS 的参数语义重新审视，不能提前下结论。
- 评分：❌ "JDK 8 之后对象变引用传递" 3 / ⭕ 两三个版本点 6 / ✅ 加四个版本点 + 各自"看似相关其实无关"的解释、⑩⑫ 段与字节码证据、Valhalla 边界 10

**18. 为什么 P5 主导档也能问出 P7 深度？【P7】**
- 高分回答：门槛（"只有值传递"）一句话，但**追问链**直通规范与架构：结论 → JLS 8.4.1 形参变量初始化 + §15.12.4.2 实参求值 + §15.12.4.5 建帧传值 → JVMS 调用帧局部变量表与 `Code.max_locals` → `javap -c` 的 `iload/invokestatic`、`putfield` vs `astore` → 不可变与返回新值的设计取舍 → 深浅拷贝与防御性拷贝 → equals/hashCode 与容器判重 → 框架 API 的语义痕迹 → 团队规约与线上误用二分。考察的是**能否给出处、给字节码坐标、给反例**，而不是背一句口号。证据：第 1、8、11、14、17 题的坐标与实测，B 类节选 1，⑫ 段规约。边界：P5 主导意味着**不考 JDK 源码行号与 JIT 寄存器分配**（那是《JIT、逃逸分析与方法内联》《class 文件结构与字节码指令集》的活），也别把 C++/C# 的机制当 Java 规范结论。
- 评分：❌ "值传递只有初级题" 3 / ⭕ 能说出两三级追问 6 / ✅ 加完整追问链、规范/字节码坐标、六问设计与概念型边界 10

## 三、面试打分记录表（满分 180）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 一 | 1 | 值传递结论与 JLS 依据 | P5 |  |  |
| 一 | 2 | 基本值 vs 引用值副本 | P5 |  |  |
| 一 | 3 | 形参与栈帧局部变量表 | P5 |  |  |
| 二 | 4 | 改字段 vs 形参重赋值 | P6 |  |  |
| 二 | 5 | String vs StringBuilder | P6 |  |  |
| 二 | 6 | swap 为何失败 | P6 |  |  |
| 二 | 7 | 数组与可变容器 | P6 |  |  |
| 三 | 8 | javap -c 字节码证据 | P7 |  |  |
| 三 | 9 | == / equals 与引用值 | P7 |  |  |
| 三 | 10 | 深浅拷贝划界 | P7 |  |  |
| 三 | 11 | 不可变与返回新值 | P7 |  |  |
| 四 | 12 | 四类误用排查 | P6 |  |  |
| 四 | 13 | 框架 API 痕迹 | P7 |  |  |
| 四 | 14 | 综合代码 ValuePassingDemo 六问 | P7 |  |  |
| 四 | 15 | 六指南分工联动 | P7 |  |  |
| 四 | 16 | 团队参数传递规约 | P6 |  |  |
| 五 | 17 | 规范与版本线 | P7 |  |  |
| 五 | 18 | P5 主导档的 P7 深度 | P7 |  |  |
|  |  | **合计** |  |  |  |

> 关键拉分项：第 4 题（改内容 vs 换副本的叠加）、第 6 题（swap 三条替代路）、第 8 题（字节码帧隔离）、第 10 题（值传递与拷贝是两层）、第 14 题（六问 + equals 重写设计）、第 17 题（版本点归因），这六组决定 P6 → P7+ 的分水岭。

### B 类节选（`javap -p -c ValuePassingDemo` 实测摘录，OpenJDK 11u 沙盒）

**节选 1 · 调用方压栈、被调方四种写法**
```
public static void main(java.lang.String[]);
    Code:
       0: iconst_1
       1: istore_1
       2: iload_1
       3: invokestatic  #9    // Method modifyPrimitive:(I)V
      ...
      36: astore_2
      37: aload_2
      38: invokestatic  #13   // Method mutateField:(LValuePassingDemo$Point;)V

static void modifyPrimitive(int);
    Code:
       0: bipush        99
       2: istore_0            // 只写本帧槽 0
       3: return

static void mutateField(ValuePassingDemo$Point);
    Code:
       0: aload_0
       1: bipush        42
       3: putfield      #2    // Field ValuePassingDemo$Point.x:I
       6: return

static void reassign(ValuePassingDemo$Point);
    Code:
       0: new           #3    // class ValuePassingDemo$Point
       3: dup
       4: bipush        100
       6: invokespecial #4    // Method ValuePassingDemo$Point."<init>":(I)V
       9: astore_0            // 只换本帧槽 0
      10: return

static void swap(ValuePassingDemo$Point, ValuePassingDemo$Point);
    Code:
       0: aload_0
       1: astore_2
       2: aload_1
       3: astore_0
       4: aload_2
       5: astore_1            // 全程只在 0/1/2 槽之间倒腾
       6: return
```
> 行号与常量池索引随 javac 版本/写法变化，只作性质断言；本例用于说明"没有任何指令写进调用方帧的局部变量表"。补充坐标：`mutateArray(int[])` 实测 `0: aload_0 / 1: iconst_0 / 2: bipush 7 / 4: iastore / 5: return`（基本类型数组用 `iastore`），`replaceInHolder(Holder)` 实测 `aload_0 → new/dup/bipush 8/invokespecial → putfield #8 // Field ValuePassingDemo$Holder.p`（经方法传参改共享容器）。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 基本类型传值、对象传引用 | ❌ 只有值传递；对象的引用值也是值，复制的是同一份 O(1) 副本 |
| JLS 有"Java 是值传递"的明文口号 | ❌ 结论来自 JLS 8.4.1 形参变量初始化 + 15.12.4.2 Evaluate Arguments（只管求值）+ 15.12.4.5 Create Frame, Synchronize, Transfer Control（建帧传值）+ JVMS 帧隔离；"按值传递"是概括转述 |
| §15.12.4.2 负责把实参值交给形参 | ❌ 那节标题是 Evaluate Arguments；建帧并把实参值交给形参在 §15.12.4.5 |
| int[] 元素赋值用 aastore | ❌ 基本类型数组用 iastore（`mutateArray` 实测 `4: iastore`）；aastore 用于 Object[] 等引用数组 |
| 改了对象字段可见说明是引用传递 | ❌ 副本引用与调用方引用指向同一对象，`putfield` 改的是共享内容 |
| 形参重新赋值会改调用方变量 | ❌ `astore`/`istore` 只写本帧局部变量表槽位（③⑧ 段实测） |
| 传参时对象被整体复制了一份 | ❌ 那是深浅拷贝话题；方法调用自动发生的只有引用值副本 |
| String 传值、StringBuilder 传引用 | ❌ 两者都复制引用值；差别在对象不可变 vs 可变（④ 段） |
| `s += x` 在循环里能改到外部 String | ❌ 生成新对象赋给本帧槽；要改外部得返回/接住，或用 StringBuilder |
| 写个 `swap(a,b)` 就能互换调用方变量 | ❌ 全在本帧槽倒腾；返回新值、改可变容器或操作数组元素才行 |
| `Collections.swap` 证明 Java 能引用传递 | ❌ 它改的是 List 对象的元素，不是互换调用方两个变量 |
| 数组是特殊的"传引用" | ❌ 数组是对象；`a[0]=7` 可见、`a=new int[]{}` 不可见（⑥ 段） |
| `final` 形参能保证对象不被改 | ❌ 只禁止本帧重赋值；`p.x=42` 照样改共享对象 |
| 不可变对象不走值传递 | ❌ 传递机制无关；不可变只是封死"改内容"，API 改为返回新值 |
| == 比的是内容 | ❌ 引用比的是两个引用值是否同一对象；`equals` 才可能按内容（⑨ 段） |
| 值传递提供并发可见性保证 | ❌ 只定义复制语义；改共享对象的可见性由 JMM/同步保证 |
| JIT 内联后值传递语义就变了 | ❌ 内联消除真实帧，语言语义仍按帧模型定义 |
| JEP 280 字符串拼接改了传递机制 | ❌ 只改 `makeConcatWithConstants` 生成新 String 的方式，不改参数复制 |
| JDK 8 泛型/Lambda 之后对象变引用传递 | ❌ 擦除与捕获变量是别的约束；形参复制语义从 JDK 1.0 未变 |
| Java 有 `&`/`ref`/`out` 对应语法 | ❌ 那是 C++/C#；Java 里没有把形参变成实参别名的选项 |
| 值传递是 JDK 源码里的一个方法实现 | ❌ 它是 JLS/JVMS 的语言与调用帧模型，概念型不考源码行号 |

---

> 考察逻辑：这是"形参拿到什么"的题，**第一原理**是 Java 只有值传递、传对象时复制的是引用值（栈帧局部变量表里的副本）；这条决定了"改了影响不影响外部"的全部答案。
> 值传递结论 → 两种值的内容 → 新栈帧局部槽 → 改字段 vs 换副本 → String/StringBuilder → swap → 数组与容器 → javap 字节码 → ==/equals → 深浅拷贝划界 → 不可变与返回新值 → 四类误用排查 → 框架痕迹 → 综合代码六问 → 体系联动 → 团队规约 → 规范版本线 → P5 主导的 P7 深度 → 四类判据。
> 最能照妖的是"对象传的也是值"、"改字段可见与形参重赋值不可见同时成立"、"swap 只倒腾本帧槽"、"值传递与深浅拷贝是两层问题"、"⑨ 段不重写 equals 就毁掉对照"——讲通就是 P6+；再能讲清"帧隔离是机器级依据"、"不可变/返回新值是值传递下的自然设计"的体系划界，就是 P7+ 架构视角。