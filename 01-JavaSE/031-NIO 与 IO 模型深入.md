# NIO 与 IO 模型深入面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（全表 #43 归型）——除 IO 模型、ByteBuffer 状态机、Selector 就绪语义、零拷贝决策与 JEP 版本线外，另以 **OpenJDK 源码节选**（`DirectByteBuffer` 分配/回收、**8u/11 口径的** `FileChannelImpl.transferTo` 三条退化路径）撑起底层证据；示例全部为自定义可编译代码，用确定性代码给出可复现结论。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11 / Linux x64**（`NioIoModelDemo`，编译连跑 3 次输出逐字一致；Buffer 四指针、mmap、transferTo 循环与 Selector + Pipe 用确定性代码，Selector 结果一律折成性质布尔、不打印 select 具体返回次数；临时文件固定路径并每次覆盖；不跑网络端口、不跑微基准、不比较耗时）。文中 JEP 编号以 OpenJDK JEP 清单为基线，版本口径截至 JDK 24。
> 第一原理：**NIO 用 Channel/Buffer/Selector 把"等数据"与"读数据"解耦，单线程可管多连接；零拷贝靠 transferTo/mmap**——"等"交给 Selector 的就绪集合，"读"才占用线程与缓冲区；而堆外内存、Cleaner 与直接内存上限，是这套解耦在内存侧必须付的账。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 能说清 BIO/NIO/AIO、Channel/Buffer/Selector 三大组件、ByteBuffer 四指针与 flip/clear/compact、Heap vs Direct |
| **P6（中级）** | 讲清 select 三种与 wakeup、空轮询 bug、mmap/sendfile 两条零拷贝路线、transferTo 三条退化路径（8u/11 口径）、AIO 的 CompletionHandler 与平台差异 |
| **P7+（高级/架构）** | 打通 `DirectByteBuffer`/`Cleaner` 源码、Selector 就绪集合语义、直接内存 OOM 归因、JEP 353/373/380/352/321/444/491 版本线、虚拟线程与阻塞 I/O 的重新分工、十指南体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把"非阻塞"当成"异步"，或分不清 flip 与 clear）
- 第二层 4 题平均 < 7 分 → 会背组件名、不懂就绪语义与零拷贝边界
- 第三层 5 题偏低 → 不会按源码/ JEP 坐标归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 14 题线上排查）→ 有无真实 I/O 治理经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | I/O 模型基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 缓冲/就绪/零拷贝扎实，P6 水平 |
| 141+ | 源码归因 + 治理经验 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. BIO / NIO / AIO 与"三大组件"怎么分？【P5】**
- 高分回答：因为**"同步/异步"（消息通知方式）与"阻塞/非阻塞"（等数据时线程状态）是两组正交维度**：**BIO**（JDK 1.0 起 `java.io` 流 + `java.net.Socket`）一连接一线程、阻塞在 `read`/`accept`，代码简单但线程数随连接数线性涨；**NIO**（JDK 1.4，JSR 51）用 **Channel（双向、可非阻塞）/ Buffer（四指针）/ Selector（就绪集合多路复用）**，把"等数据"交给一个或少数Selector 线程、"读数据"才占用线程，单线程可管多连接；**AIO**（JDK 7，NIO.2 / JSR 203）用 `Asynchronous*Channel` + `Future` 或 `CompletionHandler` + `AsynchronousChannelGroup`，由 OS/线程池在完成时回调。实测（① 台账）：六行给出三模型、三组件、两组维度与平台落地；⑥ 段 `SelectorProvider=sun.nio.ch.EPollSelectorProvider` 是"Linux 走 epoll"的可观测证据。边界：**NIO 是同步非阻塞**（仍要应用自己调 `read`），AIO 才是异步；Linux 上 SelectorProvider 走 epoll，Windows 走 select/WSA 系，AIO 在 Windows 用 IOCP、Linux 常以线程池模拟（这也是 Netty 长期不选 AIO 的原因）；JDK 21 虚拟线程（JEP 444）让阻塞式 BIO 重新可扩展，模型选型结论要带版本（第 12、15 题）。反直觉点：**"NIO 比 BIO 快"不是对代码路径的评价**——单连接小数据量下 BIO 反而更简单直接；NIO 赢在**连接数与线程数的解耦**，能讲清 C10K 的约束是线程栈与上下文切换而非系统调用，就不会把模型选型做成信仰之争。
- 评分：❌ 只答"BIO 阻塞、NIO 非阻塞" 3 / ⭕ 能分三模型、说清三组件 6 / ✅ 两组正交维度 + 三模型 + 三组件 + 台账与 EPollSelectorProvider 实测 + 平台/版本边界 + "赢在连接数解耦" 10

**2. ByteBuffer 四指针与 flip/clear/compact 到底改了什么？【P5】**
- 高分回答：因为**同一块缓冲区要同时服务"写模式"与"读模式"，只能靠指针切换而非搬数据**：不变式 **`mark ≤ position ≤ limit ≤ capacity`**，其中 `capacity` 固定、`position` 是下一个读写位置、`limit` 是读写边界、`remaining = limit - position`，`mark` 由 `mark()` 记录、`reset()` 回到标记点（`flip`/`clear` 会丢弃 mark）。`flip()` 令 `limit=position; position=0` 切到读模式；`clear()` 令 `position=0; limit=capacity`（**不清数据**）；`compact()` 把未读部分复制到开头、`position=剩余长度; limit=capacity` 切回写模式；`rewind()` 只置 `position=0`；绝对读写 `get(i)/put(i,..)` **不改 position**。实测（② 段）：`初始：position=0 / limit=8 / capacity=8 / remaining=8`、`put 3 字节后：position=3 … remaining=5`、`flip 后：position=0 / limit=3 / remaining=3`、`相对读 2 字节=A,B / 读后：position=2 / limit=3 / remaining=1`、`compact 后：position=1 / limit=8 / remaining=7 / 内容为写模式=true`、`clear 后：position=0 / limit=8 / remaining=8（数据未清零，只重置指针）/ mark 已丢弃=InvalidMarkException`、`绝对读 get(0)=C / position 不变=position=0 / limit=8`。边界：`mark` 被丢弃后 `reset()` 抛 `InvalidMarkException`（示例中 `call(b::reset)` 不改变缓冲状态、只回异常名）；`clear` 后 `get(0)=C` 证明**数据仍在**；`ByteBuffer` 有 `allocate`/`allocateDirect`/`wrap`，`slice`/`duplicate` 共享内存但独立指针。反直觉点：**"flip 把数据翻转了"是最顽固的误读**——它只改两个 int 指针；`clear` 也不是清零，示例里 clear 之后 `get(0)` 仍读到 `C`，正好把这两条一次性证伪。
- 评分：❌ 只答"flip 切读写模式" 3 / ⭕ 能列四指针与三个方法、说清 mark 6 / ✅ 不变式 + 方法语义 + 九行状态实测 + InvalidMarkException/绝对读边界 + "flip 不翻数据" 10

**3. HeapByteBuffer 与 DirectByteBuffer 差在哪？怎么观测？【P5】**
- 高分回答：因为**"JVM 堆内数组"与"堆外本地内存"对内核 I/O 的意义完全不同**：`HeapByteBuffer` 有 `byte[] hb`（`hasArray=true`），做 `read/write` 系统调用时 JVM 必须先把数据拷到一块堆外临时缓冲，否则 GC 移动对象会让内核拿到的地址失效；`DirectByteBuffer` 用 `Unsafe.allocateMemory` 在堆外分配，`hasArray=false`，可被内核直接 DMA 访问，省掉那次拷贝，代价是**分配/回收更贵、不受堆大小限制但受 `-XX:MaxDirectMemorySize` 约束**（源码细节见第 8 题）。实测（③ 段）：`heap.isDirect=false / heap.hasArray=true / direct.isDirect=true / direct.hasArray=false`、`BufferPoolMXBean 池=[mapped, direct] / direct 池计数>0=true`——`BufferPoolMXBean`（`ManagementFactory.getPlatformMXBeans`）给出 `direct`/`mapped` 两个池的计数与容量，是**直接内存的可观测面**。边界：示例**只打印池名称 + 计数>0 的布尔**，不打印 `getCount()`/`getTotalCapacity()` 的具体数值，因为 JVM 内部也会分配 direct buffer、跨环境会浮动；`MappedByteBuffer` 是 `DirectByteBuffer` 的子类（`isDirect=true`，④ 段实测）；直接内存**不进堆 GC 常规扫描**，由 `Cleaner`（虚引用）异步回收（第 8、10 题）。反直觉点：**"Direct 一定比 Heap 快"是错的**——小数据、频繁分配/释放的场景里堆外分配与 Cleaner 记账常常更贵；Direct 的收益条件是"同一缓冲被内核 I/O 复用较久"，能给出 `BufferPoolMXBean` 这条观测线而不是凭感觉选型，才判 P5+。
- 评分：❌ 只答"Direct 在堆外" 3 / ⭕ 知二次拷贝与 Cleaner、说清 hasArray 6 / ✅ 两种布局 + 三条实测 + MXBean 可观测面 + 浮动值处理 + "Direct 不一定更快" 10

### 第二层：核心机制【区分中级水平】

**4. Channel 家族、Selector 与三种 select 怎么配合？【P6】**
- 高分回答：因为**"谁可被多路复用"与"谁负责就绪检测"是配套接口**：`SelectableChannel` 才能 `configureBlocking(false)` 并 `register(selector, ops)`，家族含 `SocketChannel`/`ServerSocketChannel`/`DatagramChannel`/`Pipe.SourceChannel`；文件 Channel（`FileChannel`）**不能注册到 Selector**（不支持非阻塞）。`register` 返回 `SelectionKey`，其 `interestOps` 是四种事件位（OP_ACCEPT/OP_CONNECT/OP_READ/OP_WRITE），`selector.selectedKeys()` 是**已就绪 key 的集合**，处理完必须 `remove`/`clear`（否则下次重复处理）。三种等待：`select()` 阻塞到有就绪、`select(timeout)` 有超时、`selectNow()` 立即返回；`wakeup()` 让另一次 select 立即返回。实测（⑥ 段，用 `Pipe` 而非网络端口）：`注册 OP_READ / 可 select=true / selectNow 写前为 0=true`、`写入后 select 返回 >0=true / selectedKeys 非空=true`、`读走字节=2 / wakeup 后 select 立即返回=true / 处理后 selectedKeys 为空=true / SelectorProvider=sun.nio.ch.EPollSelectorProvider`。边界：示例把 `select` 的结果**折成性质布尔**，不打印具体返回次数（就绪集合数量随内核与数据状态浮动）；OP_WRITE**通常只在写不出去时临时注册**，常驻会疯狂触发；`wakeup` 后仍要正常走 selectedKeys 处理逻辑。反直觉点：**"Selector 返回 1 就代表有 1 个新数据"是错的**——返回的是"就绪 key 数量"，数据可能没读走而持续就绪；⑥ 段特意"读走 2 字节 + clear"后才让 `wakeup` 生效，正是这条语义的演示（第 11 题）。
- 评分：❌ 只答"Selector 管多连接" 3 / ⭕ 知三组件与四种事件、说清 selectedKeys 清理 6 / ✅ 接口配套 + 三种 select + 六段实测 + 布尔化设计 + OP_WRITE/FileChannel 边界 + "就绪不等于新数据" 10

**5. Selector 空轮询 bug 是什么？框架怎么治？【P6】**
- 高分回答：因为**Linux epoll 在特定序列下会让 `Selector.select()` 不断返回 0**（OpenJDK **`JDK-6670302`**：客户端关闭连接后服务端移除 OP_READ、再写数据，`select` 无限唤醒但返回 0；影响版本记录为 JDK 6 / Linux 2.4，Resolution 为 **Won't Fix**），CPU 直接 100% 空转。这是**OS/JDK 实现层的 bug**，不是应用逻辑错误，所以治理落在框架侧：**Netty 4 的 `NioEventLoop` 统计未耗满 timeout 的提前返回次数 `selectCnt`，达到 `io.netty.selectorAutoRebuildThreshold`（默认 512）时判定为空轮询，调用 `rebuildSelector()` 重建 Selector 并把已注册 Channel 迁移过去**；**Netty 3** 的 `AbstractNioSelector` 则是"连续 `select` 提前返回 0 累计到 `selectReturnsImmediately == 1024`"才重建；其他框架的兜底是 `select(timeout)` + 计数 + 重建。实测（⑥ 段）只验证"selectNow 写前为 0 / 写入后 select 返回 >0 / wakeup 后立即返回"的正常就绪语义，**没有**复现空轮询；① 台账给出 Linux 走 epoll 的平台前提。边界：JBS 上该单是 **Won't Fix、Fix Version/s: None**，别写成"JDK 已修复"；**512（Netty 4）/ 1024（Netty 3）都是框架侧实现阈值、不是 JDK 参数**，且两者判定条件不同（4 是"未耗满 timeout 的提前返回累计 ≥512"，3 是"连续返回 0 满 1024 次"），不是同一常量换了名字；空轮询在 Windows 复现不了（JBS 原文写明 "In windows, it worked as I expected"）；现代 JDK/内核上出现频率已低，但治理逻辑仍在。反直觉点：**"CPU 100% 一定是业务死循环"在 NIO 服务里不成立**——可能是 `select` 返回 0 的忙等，线程栈看起来停在 `EPollArrayWrapper.epollWait`；能给出"JBS 单号 + 计数阈值 + rebuildSelector"这条可核查证据链，比笼统说"epoll 有 bug"判 P6+。
- 评分：❌ 只答"epoll 有 bug" 3 / ⭕ 知返回 0 空转、说清 Netty 重建 6 / ✅ JDK-6670302 序列与 Won't Fix + Netty 4 512 / Netty 3 1024 分版本阈值 + 实测边界 + 平台差异 + "CPU 100% 未必是业务循环" 10

**6. 零拷贝两条路线与 transferTo 的三条退化路径（8u/11 口径）。【P6】**
- 高分回答：因为**传统 `read + write` 要在"磁盘 → Page Cache → 用户缓冲 → Socket 缓冲 → 网卡"里付多次 CPU 拷贝与上下文切换**，Java 给出两条减拷贝路线：**mmap** —— `FileChannel.map` 返回 `MappedByteBuffer`，把文件页缓存映射到用户虚拟地址，省掉"内核→用户"那次 CPU 拷贝，适合大文件随机访问；**sendfile 系** —— `FileChannel.transferTo(position, count, target)` 在 Linux 上目标是**已连接的 `SocketChannel` 且平台支持**时才可能走内核 `sendfile64`，全程不进用户空间。源码级三条退化路径（**8u/11 口径**）见第 9 题：`transferToDirectly → transferToTrustedChannel → transferToArbitraryChannel`。实测（④⑤⑦ 段）：`isDirect=true / capacity=8 / 写后 position=7`、`flip 后读回=MAPPED!`、`force() 已调用 / 文件存在=true / 大小=8`；`传输字节=16 / 循环轮次=1 / 内容一致=true`、`transferTo 返回值不保证一次传完，必须循环`；⑦ 台账八行给出传统路径、mmap、sendfile、三条退化、Direct、Cleaner、"零拷贝不是零次拷贝"、0x7ffff000 上限。边界：**⑤ 段是"文件→文件"，不承诺走 sendfile**（示例标注写明）；`transferTo` 不保证一次传完，返回 `0` 或小于 count 要按返回值循环，Linux `sendfile(2)` 单次上限 `0x7ffff000`（约 2GB）**属内核行为、不是 JDK 常量**（Java 层只把 `icount` 截到 `Integer.MAX_VALUE`）；**零拷贝不是"零次拷贝"**，SG-DMA 下 CPU payload 拷贝为 0 但 2 次 DMA 拷贝仍省不掉；开启 TLS/需要格式转换时内核必须读 payload，0 CPU 拷贝路径失效。反直觉点：**"transferTo 就是 sendfile"是最常错的等号**——它只承诺"把字节写到目标 Channel"，底层怎么传取决于 JDK/平台/目标类型；能把"API 语义"与"内核实现路径"分开，并指出返回值必须循环，才判 P6+。
- 评分：❌ 只答"零拷贝更快" 3 / ⭕ 知 mmap/sendfile、说清 transferTo 不保证传完 6 / ✅ 两条路线 + 8u/11 三条退化 + 三段实测 + 0x7ffff000/循环/SG-DMA 边界 + "transferTo≠sendfile" 10

**7. AIO / NIO.2 与 NIO 的边界在哪？【P6】**
- 高分回答：因为**"异步"的完成通知方式由 `AsynchronousChannel` 接口定死**：操作返回 `Future<V>`，或接收 `CompletionHandler<V,? super A>` 回调；`AsynchronousChannelGroup` 封装"处理 I/O 事件并派发 completion-handler"的线程池（`withFixedThreadPool`/`withCachedThreadPool`，线程池由 group 拥有、group 终止即关闭线程池），`AsynchronousFileChannel`/`AsynchronousSocketChannel`/`AsynchronousServerSocketChannel` 是三类实现。**NIO.2（JSR 203，JDK 7）** 还包括 `java.nio.file`（Path/Files/WatchService）与 `SeekableByteChannel`，与"NIO 三大组件"是不同抽象层。实测（① 台账 + ⑧ 版本台账）：`AIO：JDK 7（NIO.2 / JSR 203）Asynchronous*Channel + CompletionHandler/Future + AsynchronousChannelGroup`、`JDK 7：NIO.2（JSR 203）java.nio.file、AsynchronousChannelGroup、AIO、WatchService`。边界：平台差异是 AIO 的关键——**Windows 用 IOCP，Linux 常以线程池模拟**，所以 Netty 长期以 NIO + Reactor 为主；`AsynchronousChannel` Javadoc 明确"某些实现可能不允许同时有超过一个 read 和一个 write 未完成"；`java.nio.file` 属文件系统 API（《java.nio.file 文件系统 API》条），别与 Channel 层的 AIO 混为一谈。反直觉点：**"AIO 是 NIO 的升级版"是错的**——它们是 JDK 7 同一批（JSR 203）里"异步通道"与"文件 API"两块内容，且 Linux 上 AIO 未必比 epoll NIO 好；能说清 group 拥有线程池这一实现事实，就不会把 AIO 当成"不需要线程"。
- 评分：❌ 只答"AIO 是异步非阻塞" 3 / ⭕ 知 Future/CompletionHandler、说清平台差异 6 / ✅ 接口两形态 + group 线程池所有权 + 台账与版本坐标 + Javadoc 并发限制 + "不是 NIO 升级版" 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. `DirectByteBuffer` 的分配与回收在源码里怎么走？【P7】**
- 高分回答：因为**堆外内存不受 GC 常规管理，必须自己记账 + 自己注册清理动作**，OpenJDK 8u/11 的 `java.nio.DirectByteBuffer` 构造器（**源码节选 · 按 JDK 8u/11 控制流精简摘录**；jdk11u 由 `Direct-X-Buffer.java.template` 生成，非逐字照抄）给出四步：

```java
DirectByteBuffer(int cap) {                       // package-private
    super(-1, 0, cap, cap);                     // mark=-1, pos=0, lim=cap, cap=cap
    boolean pa = VM.isDirectMemoryPageAligned();
    int ps = Bits.pageSize();
    long size = Math.max(1L, (long)cap + (pa ? ps : 0));
    Bits.reserveMemory(size, cap);              // 记账；超 -XX:MaxDirectMemorySize 会触发 GC 或 OOM
    long base = 0;
    try {
        base = UNSAFE.allocateMemory(size);     // 大写 UNSAFE；→ os::malloc → glibc malloc(brk/mmap)
    } catch (OutOfMemoryError x) {
        Bits.unreserveMemory(size, cap);
        throw x;
    }
    UNSAFE.setMemory(base, size, (byte) 0);
    if (pa && (base % ps) != 0) { address = base + ps - (base & (ps - 1)); }
    else { address = base; }                    // 页面对齐时向上取整，源码是 if/else 非三元
    cleaner = Cleaner.create(this, new Deallocator(base, size, cap));  // 虚引用异步回收
    att = null;
}
```

即 `Bits.reserveMemory` 做**全局额度记账**、`UNSAFE.allocateMemory` 做**实际本地分配**、`Cleaner.create(this, Deallocator)` 把"释放动作"挂在**虚引用**上：当 `DirectByteBuffer` 这个堆内小对象被 GC 判定不可达时，`Cleaner` 才回调 `Deallocator` 释放 `base` 并 `Bits.unreserveMemory`。实测（③ 段）：`direct.isDirect=true / direct.hasArray=false`、`BufferPoolMXBean 池=[mapped, direct] / direct 池计数>0=true`。边界：`Cleaner` 是 `PhantomCleanable`/虚引用系（《垃圾判定与引用类型》第 6、10 题），**释放时机不确定**，堆里对象还活着时堆外内存不会回收；`MaxDirectMemorySize` 是**堆外上限**，与 `-Xmx` 分账（《运行时内存区域与 OOM 调优》第 8 题）；JDK 9 模块强封装后不能再反射 `sun.nio.ch.DirectBuffer.cleaner()` 手动 clean（JEP 396/403，第 12 题）。反直觉点：**"堆内对象很小所以 Direct 不占内存"是最危险的误解**——小对象只是句柄，真正的大块在堆外；堆很空但直接内存打满时 OOM 不带堆异常栈，靠 `BufferPoolMXBean`/NMT 才能定位（第 10 题）。
- 评分：❌ 只答"用 Unsafe 分配" 3 / ⭕ 知 Bits/Cleaner、说清虚引用回收 6 / ✅ 源码四步节选 + 三处实测 + MaxDirectMemorySize 分账 + 模块边界 + "小对象大内存" 10

**9. `FileChannelImpl.transferTo` 的三条路径（8u/11 口径）在源码里怎么排？【P7】**
- 高分回答：因为**"能不能走内核零拷贝"是运行时判定而不是 API 承诺**，OpenJDK 8u/11 `sun.nio.ch.FileChannelImpl.transferTo`（**源码节选 · 按 JDK 8u/11 控制流精简摘录**，仅保留判定骨架，`transferToDirectly` 的前置条件与分支有合并）依次尝试：

```java
public long transferTo(long position, long count, WritableByteChannel target) throws IOException {
    // ... 通道开启与边界检查 ...
    long n;
    if ((n = transferToDirectly(position, icount, target)) >= 0) return n;      // ① Linux sendfile64
    if ((n = transferToTrustedChannel(position, icount, target)) >= 0) return n; // ② 可信 Channel → mmap
    return transferToArbitraryChannel(position, icount, target);                  // ③ 普通循环读写拷贝
}

private long transferToDirectly(long position, int icount, WritableByteChannel target) throws IOException {
    if (!transferSupported) return IOStatus.UNSUPPORTED;         // native 返回 UNSUPPORTED 后永久关闭
    FileDescriptor targetFD = null;
    if (target instanceof FileChannelImpl) {                     // file→file 分支
        if (!fileSupported) return IOStatus.UNSUPPORTED_CASE;
        targetFD = ((FileChannelImpl) target).fd;
    } else if (target instanceof SelChImpl) {                   // socket/pipe 分支
        SelectableChannel sc = (SelectableChannel) target;
        if (!nd.canTransferToDirectly(sc)) return IOStatus.UNSUPPORTED_CASE;
        targetFD = ((SelChImpl) target).getFD();
    }
    if (targetFD == null) return IOStatus.UNSUPPORTED;
    int thisFDVal = IOUtil.fdVal(fd), targetFDVal = IOUtil.fdVal(targetFD);
    if (thisFDVal == targetFDVal) return IOStatus.UNSUPPORTED;
    // ... transferToDirectlyInternal → native transferTo0(...) →  Linux sendfile64 ...
}
```

`transferTo0` 在 Linux 的 `FileChannelImpl.c` 里对应 `sendfile64(dstFD, srcFD, &offset, count)`；**`EINVAL` 返回 `IOS_UNSUPPORTED_CASE`** 让 Java 层退化到 ②/③，`EAGAIN` 返回 `IOS_UNAVAILABLE`（非阻塞语义），`EINTR` 返回 `IOS_INTERRUPTED`，其余 errno 落到 `JNU_ThrowIOExceptionWithLastError`——**Linux 分支没有 `ENOSYS→IOS_UNSUPPORTED_CASE` 映射**（`EOPNOTSUPP` 的映射在 Solaris/BSD 分支）。实测（⑤ 段，文件→文件）：`传输字节=16 / 循环轮次=1 / 内容一致=true`、`transferTo 返回值不保证一次传完，必须循环（口径见正文）`——证明的是**API 语义**，不是内核路径。边界：**三条路径是 OpenJDK 8u/11 的实现结构，不是跨版本稳定语义**——`transferToDirectly` 里 `target instanceof FileChannelImpl` 分支说明文件→文件也会先尝试直接路径（受 `fileSupported` 约束），不是"只有 SocketChannel 才走 ①"；后续版本有调整：**JDK 19（JDK-8274112）** 调优 `transferTo` 的短传输回退、**JDK 20（JDK-8292562）** 在 native `transferTo0` 引入 Linux `copy_file_range`（先试它再回落 `sendfile64`）、更晚主线才出现 `transferToFileChannel` 按目标类型分发，都不是 8u/11 的三分支结构；目标是**已连接 SocketChannel** 且网卡支持 SG-DMA 时 ① 才可能给出"CPU payload 拷贝为 0"；`sendfile(2)` 单次上限 `0x7ffff000`（约 2GB）**属内核行为、不是 JDK 常量**（Java 层只把 `icount` 截到 `Integer.MAX_VALUE`）；`MappedByteBuffer` 走 ②/映射路线，修改需 `force()`（④ 段实测）。反直觉点：**"零拷贝是 JVM 优化"是错的**——JVM 只是把目标 Channel 的文件描述符交给内核，是否零拷贝由 OS、网卡 SG-DMA、TLS/数据转换共同决定；能按"Java 层三分支 → native `sendfile64` → 内核 DMA"三层归因，才判 P7。
- 评分：❌ 只答"transferTo 用 sendfile" 3 / ⭕ 知 8u/11 三条退化、说清返回值要循环 6 / ✅ 源码节选 + errno 分支与前置条件 + 三段实测 + 平台/SG-DMA/2GB 边界 + "零拷贝由内核决定" 10

**10. 直接内存 OOM 怎么归因？工具怎么选？【P7】**
- 高分回答：因为**直接内存、Metaspace、CodeCache、堆是四本独立的账**（《运行时内存区域与 OOM 调优》第 8 题），`OutOfMemoryError: Direct buffer memory` 来自 `Bits.reserveMemory` 的额度记账失败，堆里往往还很空。排查次序：**① 定上限与版本** —— `-XX:MaxDirectMemorySize`（默认与 `-Xmx` 相关但不等同）、JDK 版本与容器 cgroup 上限；**② 看池账** —— `BufferPoolMXBean` 的 `direct`/`mapped` 计数与容量（③ 段实测可观测面），或 NMT `summary/detail`（官方只给定性开销、summary 较低 detail 更高，没有固定百分比口径）；**③ 看回收** —— `Cleaner` 依赖堆内 `DirectByteBuffer` 对象被 GC 判定不可达才异步释放，长寿对象持有句柄 / 框架缓存池不释放都会让额度只增不减；**④ 看映射文件** —— `MappedByteBuffer` 占虚拟地址空间，`force()` 与生命周期要管（④ 段）；**⑤ 兜底** —— 堆 dump 看 dominator、`jcmd`/`jmap`，区分 cgroup OOMKilled（无异常栈）。实测（③ 段 `BufferPoolMXBean 池=[mapped, direct] / direct 池计数>0=true`）给出工具读的正是同一套池。边界：`System.gc()` 只是建议，靠它"催 Cleaner"不可靠；JDK 9+ 不能靠反射 `sun.nio.ch.DirectBuffer.cleaner().clean()` 兜底（模块强封装，第 12 题）；NMT 开销只有定性口径，**不给固定百分比**；容器里先看 `UseContainerSupport` 与 cgroup 上限，别拿宿主机内存算。反直觉点：**"加大 -Xmx 能解决 Direct buffer memory"是反的**——堆给得越大，堆内句柄活得越久、Cleaner 越晚被触发，堆外额度反而更难释放；能把"堆内小对象生命周期 → 虚引用 Cleaner → 堆外额度"这条链讲通，才判 P7。
- 评分：❌ 只答"调大 MaxDirectMemorySize" 3 / ⭕ 能列四层账、说清 Cleaner 异步 6 / ✅ 五步归因 + MXBean/NMT 工具 + 实测 + 模块/cgroup/NMT 边界 + "加大 -Xmx 反而更糟" 10

**11. epoll 就绪集合与 selectedKeys 的语义边界。【P7】**
- 高分回答：因为**Selector 给的是"就绪状态"而非"事件发生次数"**：Linux 下 `EPollSelectorProvider` 用 `epoll_wait` 拿就绪 fd，JDK 把已注册 Channel 对应的 `SelectionKey` 放入 `selectedKeys()` 集合；**集合只累计、不会自动清空**，应用必须 `iterator.remove()` 或 `selectedKeys().clear()`，否则同一 key 反复被处理。水平触发（默认）下数据没读走就持续就绪，所以"select 返回 >0"不等于"来了新数据"；`wakeup()` 让阻塞中的 select 立即返回但不产生业务 key。OP_WRITE 常驻注册会在 socket 可写时不断触发，通常只在写不出去时临时挂上。实测（⑥ 段）：`注册 OP_READ / 可 select=true / selectNow 写前为 0=true`、`写入后 select 返回 >0=true / selectedKeys 非空=true`、`读走字节=2 / wakeup 后 select 立即返回=true / 处理后 selectedKeys 为空=true`——"写入→就绪→读走+clear→wakeup"四步把这条语义走了一遍。边界：**示例把所有 select 结果折成性质布尔**，不打印具体返回次数（就绪 key 数随内核与数据状态浮动）；`Pipe` 是本地管道、不是网络端口，避免监听端口带来的环境依赖；`SelectorProvider` 名称是 JDK 11/Linux x64 取值，换平台不同。反直觉点：**"`selectedKeys().clear()` 是可选清理"是错的**——它是 Reactor 事件循环正确性的必要一步；能指出"就绪不等于新数据"，才能解释第 5 题空轮询与第 14 题 CPU 100% 的差别。
- 评分：❌ 只答"Selector 用 epoll" 3 / ⭕ 知就绪集合要清理、说清水平触发 6 / ✅ epoll_wait→selectedKeys 链 + 四步实测 + 布尔化设计 + OP_WRITE/平台边界 + "就绪≠新数据" 10

**12. 虚拟线程、JEP 444/491 与模块强封装怎么影响 I/O 结论？【P7】**
- 高分回答：因为**"阻塞式 BIO 不可扩展"这个二十年的前提被虚拟线程改写了**：JDK 21 **JEP 444** 的虚拟线程在阻塞 I/O 时卸载载体线程，于是 thread-per-request 的同步写法重新可扩展，Netty 式的 Reactor 不再是唯一答案；**JEP 353（13）** 用 `NioSocketImpl` 重实现 `Socket`/`ServerSocket`（共享 NIO 基础设施、不用线程栈当 I/O 缓冲、用 `java.util.concurrent` 锁而非 `synchronized` 方法以便配合 fibers），JEP 353 原文还写明"JDK 11 时 NIO `SocketChannel` 与其他 `SelectableChannel` 实现已按同一目标重写"；**JDK 24 JEP 491** 消除 synchronized pin，属 monitor 语义演进，与 I/O 阻塞卸载正交、不是 NIO API 改动。模块侧：**JEP 396（16）默认强封装、JEP 403（17）移除 `--illegal-access`**，使"反射 `sun.nio.ch.DirectBuffer.cleaner().clean()` 手动释放直接内存"这类老技巧在 17+ 直接失败（`InaccessibleObjectException`），只剩 `--add-opens` 临时手段。实测（⑧ 台账 + ⑥ 段 `SelectorProvider=sun.nio.ch.EPollSelectorProvider`）把版本节点与平台基线钉在 JDK 11。边界：**示例基线是 JDK 11，不含虚拟线程 API**（未验证的代码不进文档）；JEP 491 消除的是 `synchronized` 导致的 pin，不是"虚拟线程不再阻塞"；阻塞 I/O 的卸载在 JEP 444 后仍有残留 pin 场景（JFR `jdk.VirtualThreadPinned` 诊断，《虚拟线程与结构化并发》第 8 题），别写"完全无 pin"。反直觉点：**"JDK 21 后 NIO/Selector 就没用了"是错的**——虚拟线程改写的是"每连接一线程"的成本结构，Selector 在极高连接数、事件驱动与框架底层仍是核心；能按"应用写法 / JDK 底层实现 / 模块边界"三层讲版本影响，才判 P7。
- 评分：❌ 只答"虚拟线程让 BIO 可用" 3 / ⭕ 知 JEP 444/353、说清模块强封装影响 6 / ✅ JEP 444/353/491/396/403 五坐标 + 实测基线 + 正交边界 + 残留 pin + "三层影响" 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `NioIoModelDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 / Linux x64 编译连跑 3 次输出逐字一致**；Buffer 状态机、mmap、transferTo 循环与 Selector + Pipe 用确定性代码，Selector 结果一律折成性质布尔，不打印 select 具体返回次数；临时文件固定路径并每次覆盖；不跑网络端口、不跑微基准、不比较耗时）
> 六问：① ② 段 `clear 后` 为什么还能 `get(0)=C`，`mark 已丢弃=InvalidMarkException` 又证明什么？② ③ 段为什么只打印池名与"计数>0"而不打印 `getCount()/getTotalCapacity()`？③ ④ 段 `isDirect=true` 与 `force()` 分别对应哪条零拷贝路线的哪一环？④ ⑤ 段"文件→文件"为何仍要按返回值循环，它证明了 sendfile 吗？⑤ ⑥ 段为什么用 `Pipe` 且把所有 select 结果折成布尔？⑥ ⑦ 段台账与 ⑧ 段版本线是什么关系，示例又"没"验证什么？

```java
import java.io.File;
import java.io.InputStream;
import java.lang.management.BufferPoolMXBean;
import java.lang.management.ManagementFactory;
import java.nio.ByteBuffer;
import java.nio.MappedByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.channels.Pipe;
import java.nio.channels.SelectionKey;
import java.nio.channels.Selector;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * NIO 与 IO 模型演示（JDK 11 / Linux x64 可编译运行）。
 *
 * 源码型示例：全部为自定义代码。Buffer 四指针状态机、Heap/Direct、MappedByteBuffer、
 * FileChannel.transferTo 循环、Selector + Pipe 就绪事件用确定性代码给出可对照结论；
 * 零拷贝三条路径与版本演进用台账给出概念/ JEP 口径。
 *
 * 输出全确定性：不跑网络端口、不跑微基准、不比较耗时；Selector 结果一律折成性质
 * 布尔，不打印 select 返回的具体次数；临时文件固定路径并每次覆盖，输出不含路径与
 * 运行时浮动数值。
 * 边界：本例不验证 Linux sendfile 是否真的被 transferTo 选中，也不验证 Cleaner 触发时机。
 */
public class NioIoModelDemo {

    static final Path SRC = Paths.get("_verify", "nio_src.bin");
    static final Path DST = Paths.get("_verify", "nio_dst.bin");
    static final Path MAP = Paths.get("_verify", "nio_map.bin");

    public static void main(String[] args) throws Exception {
        Files.createDirectories(SRC.getParent());   // 自包含：干净环境也无需手工建 _verify 目录
        System.out.println("① BIO / NIO / AIO 与三大组件台账：");
        for (String line : ioModels()) System.out.println("  " + line);

        System.out.println("② ByteBuffer 四指针状态机：");
        ByteBuffer b = ByteBuffer.allocate(8);
        System.out.println("  初始：" + state(b));
        b.put((byte) 'A'); b.put((byte) 'B'); b.put((byte) 'C');
        System.out.println("  put 3 字节后：" + state(b));
        b.mark();
        b.put((byte) 'D');
        System.out.println("  mark 后再 put 1 字节：" + state(b) + " / mark 已设在 position=3");
        b.reset();
        System.out.println("  reset 后：" + state(b) + " / 回到 mark 位置=" + (b.position() == 3));
        b.flip();
        System.out.println("  flip 后：" + state(b));
        System.out.println("  相对读 2 字节=" + (char) b.get() + "," + (char) b.get() + " / 读后：" + state(b));
        b.compact();
        System.out.println("  compact 后：" + state(b) + " / 内容为写模式=" + (b.position() == 1 && b.limit() == b.capacity()));
        b.clear();
        System.out.println("  clear 后：" + state(b) + "（数据未清零，只重置指针）/ mark 已丢弃="
                + call(b::reset));
        System.out.println("  绝对读 get(0)=" + (char) b.get(0) + " / position 不变=" + state(b));

        System.out.println("③ HeapByteBuffer 与 DirectByteBuffer：");
        ByteBuffer heap = ByteBuffer.allocate(1024), direct = ByteBuffer.allocateDirect(1024);
        System.out.println("  heap.isDirect=" + heap.isDirect() + " / heap.hasArray=" + heap.hasArray()
                + " / direct.isDirect=" + direct.isDirect() + " / direct.hasArray=" + direct.hasArray());
        List<String> pools = new ArrayList<>(); long dirCount = 0;
        for (BufferPoolMXBean p : ManagementFactory.getPlatformMXBeans(BufferPoolMXBean.class)) {
            pools.add(p.getName());
            if ("direct".equals(p.getName())) dirCount = p.getCount();
        }
        System.out.println("  BufferPoolMXBean 池=" + pools + " / direct 池计数>0=" + (dirCount > 0));

        System.out.println("④ MappedByteBuffer（mmap 路线）：");
        Files.deleteIfExists(MAP);
        try (FileChannel ch = FileChannel.open(MAP, StandardOpenOption.CREATE, StandardOpenOption.READ, StandardOpenOption.WRITE)) {
            MappedByteBuffer mm = ch.map(FileChannel.MapMode.READ_WRITE, 0, 8);
            mm.put("MAPPED!".getBytes(StandardCharsets.UTF_8));
            mm.force();
            System.out.println("  isDirect=" + mm.isDirect() + " / capacity=" + mm.capacity()
                    + " / 写后 position=" + mm.position());
            mm.flip();
            byte[] back = new byte[7]; mm.get(back);
            System.out.println("  flip 后读回=" + new String(back, StandardCharsets.UTF_8));
        }
        System.out.println("  force() 已调用 / 文件存在=" + Files.exists(MAP) + " / 大小=" + Files.size(MAP));

        System.out.println("⑤ FileChannel.transferTo 循环（文件→文件，不承诺 sendfile）：");
        byte[] payload = "0123456789ABCDEF".getBytes(StandardCharsets.UTF_8);
        Files.write(SRC, payload);
        Files.deleteIfExists(DST);
        long moved = 0; int rounds = 0;
        try (FileChannel in = FileChannel.open(SRC, StandardOpenOption.READ);
             FileChannel out = FileChannel.open(DST, StandardOpenOption.CREATE, StandardOpenOption.WRITE)) {
            long pos = 0, size = in.size();
            while (pos < size) {
                long n = in.transferTo(pos, size - pos, out);
                if (n <= 0) break;
                pos += n; moved += n; rounds++;
            }
        }
        System.out.println("  传输字节=" + moved + " / 循环轮次=" + rounds + " / 内容一致="
                + Arrays.equals(payload, Files.readAllBytes(DST)));
        System.out.println("  transferTo 返回值不保证一次传完，必须循环（口径见正文）");

        System.out.println("⑥ Selector + Pipe（就绪事件折成性质布尔）：");
        Pipe pipe = Pipe.open(); Selector sel = Selector.open();
        try {
            pipe.source().configureBlocking(false);
            SelectionKey key = pipe.source().register(sel, SelectionKey.OP_READ);
            System.out.println("  注册 OP_READ / 可 select=" + key.channel().isRegistered()
                    + " / selectNow 写前为 0=" + (sel.selectNow() == 0));
            pipe.sink().write(ByteBuffer.wrap("hi".getBytes(StandardCharsets.UTF_8)));
            int ready = sel.select(1000);
            System.out.println("  写入后 select 返回 >0=" + (ready > 0)
                    + " / selectedKeys 非空=" + !sel.selectedKeys().isEmpty());
            ByteBuffer sink = ByteBuffer.allocate(2);
            int read = pipe.source().read(sink);
            sel.selectedKeys().clear();
            sel.wakeup();
            int woken = sel.select(1000);
            System.out.println("  读走字节=" + read + " / wakeup 后 select 立即返回=" + (woken >= 0)
                    + " / 处理后 selectedKeys 为空=" + sel.selectedKeys().isEmpty()
                    + " / SelectorProvider=" + sel.provider().getClass().getName());
        } finally {
            sel.close(); pipe.sink().close(); pipe.source().close();
        }

        System.out.println("⑦ 零拷贝三条路径与直接内存台账（概念口径，非运行时探测）：");
        for (String line : zeroCopyLedger()) System.out.println("  " + line);

        System.out.println("⑧ 版本演进与环境基线：");
        System.out.println("  java.specification.version=" + System.getProperty("java.specification.version")
                + " / os=" + System.getProperty("os.name") + "/" + System.getProperty("os.arch"));
        System.out.println("  显式 VM 参数=" + ManagementFactory.getRuntimeMXBean().getInputArguments());
        for (String line : versionLedger()) System.out.println("  " + line);
    }

    static String state(ByteBuffer b) {
        return "position=" + b.position() + " / limit=" + b.limit() + " / capacity=" + b.capacity()
                + " / remaining=" + b.remaining() + " / mark≤position≤limit≤capacity="
                + (b.position() <= b.limit() && b.limit() <= b.capacity());
    }
    static String call(Runnable r) {
        try { r.run(); return "无异常"; } catch (RuntimeException e) { return e.getClass().getSimpleName(); }
    }

    static List<String> ioModels() {
        return Arrays.asList(
                "BIO：java.io 流 / java.net Socket，一连接一线程，阻塞在 read/accept，代码简单但线程数随连接数线性涨",
                "NIO：JDK 1.4（JSR 51）Channel + Buffer + Selector，单线程管多连接，等数据与读数据解耦",
                "AIO：JDK 7（NIO.2 / JSR 203）Asynchronous*Channel + CompletionHandler/Future + AsynchronousChannelGroup",
                "三大组件：Channel（双向、可非阻塞）/ Buffer（四指针）/ Selector（就绪集合多路复用）",
                "同步/异步说的是'消息通知方式'，阻塞/非阻塞说的是'等数据时的线程状态'，两组正交",
                "Linux 上 SelectorProvider 走 epoll；Windows 走 select/WSA 系；AIO 在 Windows 用 IOCP、Linux 用线程池模拟");
    }

    static List<String> zeroCopyLedger() {
        return Arrays.asList(
                "传统 read+write：磁盘→内核 Page Cache→用户缓冲→Socket 缓冲→网卡，多次 CPU 拷贝与上下文切换",
                "MappedByteBuffer ← FileChannel.map：mmap 把 Page Cache 映射到用户虚拟地址，省内核→用户那次 CPU 拷贝",
                "FileChannel.transferTo/transferFrom：Linux 上目标是已连接 SocketChannel 且平台支持时可能走 sendfile",
                "transferTo 三条退化路径（8u/11 口径）：transferToDirectly → transferToTrustedChannel → transferToArbitraryChannel",
                "DirectByteBuffer：堆外缓冲避免 JVM 堆→内核临时缓冲的二次拷贝，代价是分配/回收更贵",
                "Direct 内存由 Cleaner（虚引用）异步回收，受 -XX:MaxDirectMemorySize 约束，堆内对象只是小句柄",
                "零拷贝不是'零次拷贝'：sendfile 在 SG-DMA 下 CPU payload 拷贝为 0，但 2 次 DMA 拷贝仍省不掉",
                "transferTo 不保证一次传完；Linux sendfile 单次上限 0x7ffff000（约 2GB），调用方必须按返回值循环");
    }

    static List<String> versionLedger() {
        return Arrays.asList(
                "JDK 1.4：JSR 51 引入 NIO（Channel/Buffer/Selector），JDK 1.0 起只有 BIO 流",
                "JDK 7：NIO.2（JSR 203）java.nio.file、AsynchronousChannelGroup、AIO、WatchService",
                "JDK 9：JEP 261 模块系统；JEP 193 Variable Handles 给堆外/字段访问提供标准 VarHandle 口径",
                "JDK 11：JEP 321 标准化 HttpClient（同步 send / 异步 sendAsync），SocketChannel 实现为 Loom 重写",
                "JDK 13：JEP 353 用 NioSocketImpl 重实现 java.net.Socket/ServerSocket（共享 NIO 基础设施）",
                "JDK 14：JEP 352 Non-Volatile Mapped Byte Buffers",
                "JDK 15：JEP 373 重实现旧 DatagramSocket API；JEP 371 Hidden Classes 属类定义侧",
                "JDK 16：JEP 380 Unix-domain socket channels；JEP 396 默认强封装影响 sun.nio.ch 反射",
                "JDK 17：JEP 403 移除 --illegal-access；JDK 21：JEP 444 虚拟线程让阻塞式 BIO 重新可扩展",
                "JDK 24：JEP 491 消除 synchronized pin（与 I/O 阻塞卸载正交，不是 NIO API 改动）");
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致；下列为按段归纳的完整 stdout）：`①` 六行 IO 模型台账；`② 初始：position=0 / limit=8 / capacity=8 / remaining=8`、`put 3 字节后：position=3 …`、`mark 后再 put 1 字节：position=4 … / mark 已设在 position=3`、`reset 后：position=3 … / 回到 mark 位置=true`、`flip 后：position=0 / limit=3 / remaining=3`、`相对读 2 字节=A,B / 读后：position=2 / limit=3 / remaining=1`、`compact 后：position=1 / limit=8 / remaining=7 / 内容为写模式=true`、`clear 后：position=0 / limit=8 / remaining=8 … / mark 已丢弃=InvalidMarkException`、`绝对读 get(0)=C / position 不变=position=0 / limit=8`；`③ heap.isDirect=false / heap.hasArray=true / direct.isDirect=true / direct.hasArray=false`、`BufferPoolMXBean 池=[mapped, direct] / direct 池计数>0=true`；`④ isDirect=true / capacity=8 / 写后 position=7`、`flip 后读回=MAPPED!`、`force() 已调用 / 文件存在=true / 大小=8`；`⑤ 传输字节=16 / 循环轮次=1 / 内容一致=true`、`transferTo 返回值不保证一次传完，必须循环（口径见正文）`；`⑥ 注册 OP_READ / 可 select=true / selectNow 写前为 0=true`、`写入后 select 返回 >0=true / selectedKeys 非空=true`、`读走字节=2 / wakeup 后 select 立即返回=true / 处理后 selectedKeys 为空=true / SelectorProvider=sun.nio.ch.EPollSelectorProvider`；`⑦` 八行零拷贝台账；`⑧ java.specification.version=11 / os=Linux/amd64`、`显式 VM 参数=[]` + 十行版本台账。逐问归因：① `clear()` 只把 `position=0; limit=capacity`，**不清数据**，所以绝对读 `get(0)` 仍拿到 compact 后搬到开头的 `C`；`mark` 被 flip/clear 丢弃后 `reset()` 抛 `InvalidMarkException`，示例用 `call(b::reset)` 只取异常名、不改缓冲状态（第 2 题）。② `getCount()`/`getTotalCapacity()` 是**运行时浮动值**（JVM 内部也分配 direct buffer、映射与回收时机不定），打印具体数字会让"连跑 3 次逐字一致"变成脆弱承诺；折成池名 + `计数>0` 的布尔，既拿到可观测面又保住确定性（第 3 题）。③ `isDirect=true` 说明 `MappedByteBuffer` 是 `DirectByteBuffer` 子类、走的是**堆外映射区**（mmap 路线），`force()` 对应"修改要刷盘"这一环；`flip 后读回=MAPPED!` 验证映射区读写确实生效（第 6 题）。④ `transferTo` 的**API 语义**是"尽力传最多 count 字节并返回实际字节数"，不保证一次传完，Linux `sendfile` 单次还有 `0x7ffff000`（约 2GB）上限，所以必须按返回值循环；但目标是**普通 FileChannel**：8u/11 的 `transferToDirectly` 里虽有 `target instanceof FileChannelImpl` 分支，却受 `fileSupported` 与平台约束，且无法从 Java 层观测内核最终选了哪条路径，因此⑤ 段**不证明 sendfile**，只证明 API 语义与内容一致（第 6、9 题）。⑤ 用 `Pipe`（本地管道）避免监听网络端口带来的端口/调度依赖；把 select 结果折成布尔是因为就绪 key 数随内核与数据状态浮动，且示例要证明的是"写入→就绪→读走+clear→wakeup"这条**语义链**而非次数（第 4、11 题）。⑥ ⑦ 台账是**概念/源码口径**（传统路径、mmap、sendfile、**8u/11 三条退化**、Cleaner、"零拷贝不是零次拷贝"、2GB 上限），⑧ 台账是**版本/JEP 口径**（JSR 51、JSR 203、JEP 193/321/353/352/373/380/396/403/444/491），两者互补：一个回答"机制是什么"，一个回答"何时变成这样"；示例**没有**验证内核 sendfile 是否真被选中、没有验证 Cleaner 触发时机、没有跑端口与微基准、没有跑虚拟线程 API。边界：示例基线 **JDK 11 / Linux x64**，⑥ 段 `EPollSelectorProvider` 与 ⑧ 段 `os=Linux/amd64` 属作者实测环境（**Windows 上 SelectorProvider 不同、AIO 用 IOCP**）；③ 段 MXBean 数值、⑥ 段 select 次数均已布尔化；临时文件固定路径并每次覆盖，输出不含路径与浮动数值。反直觉点：**八段输出里没有一次网络监听、没有打印一行 select 具体次数、没有比较任何耗时，却把"IO 模型正交维度 → 四指针状态机 → Heap/Direct 可观测面 → mmap → transferTo 循环 → Selector 就绪语义 → 零拷贝台账 → JEP 版本线"整条主线证明完了**——面试官给一段全确定性示例，考的是能否把每个现象归到"API 语义 / 源码路径 / 内核实现 / 版本形态"中的一层，而不是找性能数字；能同时说清"为什么 clear 后还能读到 C"与"为什么文件→文件不证明 sendfile"，才与背三大组件的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清 Buffer 与零拷贝 6 / ✅ 六问全对 + 实测输出逐条归因 + 模拟器/布尔化设计取舍 + 平台与源码边界诚实 + "API 语义 vs 内核实现"分层 10

**14. 线上 I/O 类问题怎么排？【P7】**
- 高分回答：因为**症状分"堆外内存""就绪/CPU""传输正确性""模型选型"四类，工具按层取**：**① `OutOfMemoryError: Direct buffer memory`** → 查 `-XX:MaxDirectMemorySize`、`BufferPoolMXBean`（③ 段可观测面）、NMT 与 Cleaner/长寿句柄，别急着加大 `-Xmx`（第 10 题）；**② CPU 100% 但吞吐为零** → JFR/`jcmd Thread.print` 看是否停在 `EPollArrayWrapper.epollWait` 附近、结合 `select` 返回 0 计数怀疑 `JDK-6670302` 空轮询，Netty 用 `rebuildSelector` 兜底（第 5 题）；**③ 文件/网络传输内容不全** → 检查 `transferTo` 是否按返回值循环、2GB 上限与非阻塞 `EAGAIN`（第 6、9 题），以及 `ByteBuffer.flip/compact` 状态机是否漏步骤（② 段）；**④ 连接数上来延迟抖动** → 定版本与模型（BIO/NIO/AIO、虚拟线程 JEP 444）、看 `selectedKeys` 是否及时清理与 OP_WRITE 是否常驻（第 11 题）；**⑤ 升级 JDK 17 后报错** → `InaccessibleObjectException` 与 `sun.nio.ch` 反射 clean 失效（第 12 题）。实测（③⑥ 段）给出 MXBean 与 SelectorProvider 两类最小可观测证据。边界：`jcmd`/`jmap`/heap dump 部分命令会 STW 或需同用户/同容器 namespace；NMT 只有定性开销口径；cgroup OOMKilled **没有异常栈**；`--add-opens` 是迁移期手段不是方案。反直觉点：**"GC 日志正常就说明内存没问题"在 NIO 服务里不成立**——直接内存与映射区在堆外，堆 GC 漂亮但 `direct` 池计数只增不减才是真凶；能把"堆内账 / 堆外账 / 就绪账 / 版本账"四本分开，才判 P7。
- 评分：❌ 只答"看日志、dump" 3 / ⭕ 能列四层、说清空轮询与 transferTo 循环 6 / ✅ 五步归因 + 工具分层 + 实测证据 + 命令/容器边界 + "GC 日志正常≠内存正常" 10

**15. IO 模型与零拷贝方案怎么选型？【P6】**
- 高分回答：因为**判据是"连接数 / 单次数据量 / 是否需要解析 / 版本与平台"四个输入**：**连接少、逻辑简单** → BIO（或 JDK 21+ 虚拟线程承载的同步写法，JEP 444），代码最直观；**高连接数、事件驱动** → NIO + Selector/Reactor（Netty 路线，Linux epoll）；**Windows 上异步文件/网络且回调风格合适** → AIO/IOCP（Linux 常为线程池模拟，需评估）；**原样转发大文件** → `transferTo`/Netty `FileRegion`（可能走 sendfile）；**大文件随机读写/索引** → `MappedByteBuffer` + `force()`；**需要业务解析、TLS、格式转换** → 老实用 Buffer 读进用户空间，零拷贝路径不成立。实测（④⑤⑦ 段）：`flip 后读回=MAPPED!`、`传输字节=16 / 循环轮次=1 / 内容一致=true`、⑦ 台账"单纯转发选 sendfile、需要操作映射内存选 mmap"。边界：`transferTo` 的目标须是**已连接 SocketChannel 且平台支持**才可能零拷贝（⑤ 段文件→文件不作此承诺）；开启用户态 TLS/需要格式转换时内核必须读 payload，SG-DMA 的 0 CPU 拷贝路径失效；mmap 要小心文件被 truncate 后访问旧映射触发 SIGBUS，以及大映射挤占 Page Cache；选型结论要带 JDK 版本与 OS。反直觉点：**"零拷贝一定更快"是小文件场景的反模式**——小数据、需要业务解析时减少的那几次 CPU 拷贝抵不上映射/记账复杂度；能按"是否原样转发 + 是否要解析"切分，比列一张 API 对比表更经得住追问。
- 评分：❌ 只答"高并发用 NIO" 3 / ⭕ 能按场景分、说清 mmap/sendfile 适用面 6 / ✅ 四输入判据 + 五类结论 + 三段实测 + TLS/SIGBUS/平台边界 + "零拷贝非普适" 10

**16. 写"直接内存与零拷贝"规约，哪些是真收益？【P7】**
- 高分回答：因为**可改的是"缓冲生命周期、映射范围、传输循环、可观测"，改不了的是内核路径**：有效做法 —— ① Direct Buffer **池化复用**（分配/回收贵，Netty 的 `PooledByteBufAllocator` 思路）；② `MappedByteBuffer` 控制映射大小与生命周期、修改后 `force()`；③ `transferTo` 一律按返回值循环并设上限；④ Buffer 状态机封装 flip/compact/clear，杜绝漏 flip；⑤ `selectedKeys` 处理后 remove/clear、OP_WRITE 按需注册；⑥ 常开 `BufferPoolMXBean`/NMT 监控，规约里写原则不写具体 `-XX` 数值。玄学做法 —— 反射 `sun.nio.ch.DirectBuffer.cleaner().clean()` 兜底（17+ 模块强封装会抛 `InaccessibleObjectException`，第 12 题）、靠 `System.gc()` 催 Cleaner、`-XX:MaxDirectMemorySize` 无限调大当修复、把 `transferTo` 当"一次调用就传完"。实测（④⑥ 段）给出 `force() 已调用` 与"读走字节=2 / 处理后 selectedKeys 为空=true"两处正向证据。边界：`Cleaner` 是异步虚引用回收、时机不确定；NMT 开销只有定性口径、不给固定百分比；`MaxDirectMemorySize` 与 `-Xmx` 分账；容器先看 cgroup 与 `UseContainerSupport`。反直觉点：**"用完手动 clean 最稳"在 JDK 17 之后是最不稳的**——它依赖被强封装的内部 API；规约该写的是"池化 + 生命周期 + 可观测"，而不是"绕过模块系统"，这条与《ThreadLocal》第 18 题的 `--add-opens` 口径同源。
- 评分：❌ 只答"调大 MaxDirectMemorySize" 3 / ⭕ 能列四五条、说清池化与循环 6 / ✅ 六条有效 + 四条玄学 + 实测动机 + 模块/NMT/容器边界 + "手动 clean 最不稳" 10

**17. 写一个 Reactor 单线程服务器的骨架，口径怎么落？【P7】**
- 高分回答：因为**Reactor 的本质是把"就绪事件"分派给"非阻塞处理器"**，骨架六步：① `ServerSocketChannel.open()` + `configureBlocking(false)` + `bind`；② `Selector.open()`，注册 `OP_ACCEPT`；③ 事件循环 `while(true) { selector.select(); Iterator<SelectionKey> it = selectedKeys().iterator(); while(it.hasNext()) { ... it.remove(); } }`；④ `OP_ACCEPT` → `accept()` 得到 `SocketChannel`，`configureBlocking(false)`，注册 `OP_READ` 并附加会话状态（Buffer/attachment）；⑤ `OP_READ` → 循环 `channel.read(buf)` 直到返回 0（非阻塞），按协议解码（半包/粘包靠会话态累积），写不出去时才临时注册 `OP_WRITE`；⑥ `selectedKeys` 必须 remove/clear，异常与连接关闭要 cancel key + close channel，空轮询按计数阈值 `rebuildSelector()` 兜底（第 5 题）。实测（⑥ 段）已用 `Pipe` 走通"注册→写入→就绪→读走+clear→wakeup"的最小版，`SelectorProvider=sun.nio.ch.EPollSelectorProvider` 给出 Linux 落地坐标。边界：单线程 Reactor 的瓶颈在**业务处理不能阻塞事件循环**（耗活交给业务线程池/worker group，或用 JDK 21+ 虚拟线程）；`FileChannel` 不能注册到 Selector（第 4 题）；示例**没有**跑网络端口与真实协议，骨架是概念口径而非实现代码。反直觉点：**"Reactor 单线程能扛高并发"的前提是"事件循环里绝不阻塞"**——一次同步 DB 调用就能把整条 Selector 线程拖死；能给出"就绪分派 / 会话态 / 非阻塞读循环 / 不阻塞循环"四件套，比画一张 Reactor 图更判 P7。
- 评分：❌ 只答"Selector 循环" 3 / ⭕ 能列六步、说清 selectedKeys 清理 6 / ✅ 六步骨架 + 实测最小版 + 空轮询兜底 + 业务线程池/FileChannel 边界 + "循环里绝不阻塞" 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把 NIO / IO 模型的版本演进串成一条线，标出 JEP 与形态。【P7】**
- 高分回答：**因为"等数据与读数据解耦"的骨架从 JDK 1.4 起未变、后续改动全落在"缓冲/文件 API、异步通道、旧 API 重实现、平台与虚拟线程"上，所以**版本线要按"BIO → NIO 三组件 → NIO.2 → 旧 API 归位 → 平台扩展 → 虚拟线程改写前提"串：**JDK 1.0** `java.io`/`java.net` BIO；**JDK 1.4（JSR 51）** 引入 NIO（Channel/Buffer/Selector），JEP 流程尚未覆盖这批改动；**JDK 7（NIO.2 / JSR 203）** `java.nio.file`（Path/Files/WatchService）、`AsynchronousChannelGroup` 与 AIO、`SeekableByteChannel`；**JDK 9** **JEP 261** 模块系统、**JEP 193** Variable Handles；**JDK 11** **JEP 321** 标准化 HttpClient（同步 `send` / 异步 `sendAsync`），且 `SocketChannel` 等 `SelectableChannel` 实现按 Loom 目标重写（JEP 353 原文）；**JDK 13** **JEP 353** 用 `NioSocketImpl` 重实现 `Socket`/`ServerSocket`；**JDK 14** **JEP 352** Non-Volatile Mapped Byte Buffers；**JDK 15** **JEP 373** 重实现旧 `DatagramSocket` API（**JEP 371 Hidden Classes 属类定义侧，不要算进 I/O 线**）；**JDK 16** **JEP 380** Unix-domain socket channels、**JEP 396** 默认强封装；**JDK 17** **JEP 403** 移除 `--illegal-access`；**JDK 21** **JEP 444** 虚拟线程让阻塞式 I/O 重新可扩展；**JDK 24** **JEP 491** 消除 synchronized pin（与 I/O 卸载正交）。实测（⑧ 十行台账 + ⑥ 段 `SelectorProvider=sun.nio.ch.EPollSelectorProvider` + `java.specification.version=11 / os=Linux/amd64`）把这条线钉在 JDK 11 / Linux x64 的可复核基线上。边界：**"三条退化路径"只在 8u/11 口径下成立**——JDK 19（JDK-8274112）调优 `transferTo`、JDK 20（JDK-8292562）在 native `transferTo0` 加入 Linux `copy_file_range`、更晚主线才出现 `transferToFileChannel` 按目标类型分发，别把三分支写成跨版本稳定结构（第 9 题）；JSR 51/JSR 203 不是 JEP 编号；**JEP 353 的 Release 是 13、JEP 373 是 15、JEP 380 是 16**，别把三个"重实现/扩展"压到同一年；JEP 352 的 "Non-Volatile Mapped Byte Buffers" 是映射扩展、不是新 I/O 模型；JEP 444 改的是应用写法成本、不是 Selector 机制。反直觉点：**演进主线是"旧 API 逐步归位到 NIO 基础设施"**——13/15 两个 JEP 把 JDK 1.0 的 Socket/DatagramSocket 重实现到 NIO 之上，11 的 SocketChannel 重写与 21 的虚拟线程又是 Loom 的铺垫；能按"三组件奠基 → 文件/异步扩展 → 旧 API 归位 → 虚拟线程改写前提"串版本线，比按年份背新参数更能判 P7+。
- 评分：❌ 只答 JDK 1.4 引入 NIO 3 / ⭕ 知十来个节点、分清形态 6 / ✅ 完整演进线 + JEP/JSR 坐标 + 实测基线 + 三处错配澄清 + "旧 API 归位"主线 10

**19. 把本指南与垃圾判定、运行时内存与 OOM、虚拟线程、CompletableFuture、JMM、JIT、反射、JPMS、ThreadLocal、GC 串成体系。【P7】**
- 高分回答：因为**NIO 的每一笔账最终都落在别的组件上（堆外内存归 GC/引用层、线程归并发层、边界归模块层）**，所以主线是「**本指南管"等数据与读数据怎么解耦"，其余指南管"内存从哪来、引用怎么回收、线程由谁承载、边界由谁划"**」：① **《垃圾判定与引用类型》** —— `Cleaner` 是虚引用/PhantomCleanable 系，五级可达性与 ReferenceQueue 决定直接内存何时释放（第 8、10 题）。② **《运行时内存区域与 OOM 调优》** —— 直接内存、Metaspace、CodeCache、堆四本分账，`BufferPoolMXBean`/NMT/heap dump 的工具分层（第 10、14 题）。③ **《虚拟线程与结构化并发》** —— JEP 444 让阻塞式 I/O 重新可扩展、JEP 491 消除 pin、JFR `jdk.VirtualThreadPinned` 诊断（第 12 题）。④ **《CompletableFuture 异步编程》** —— 异步编排与 I/O 完成通知是两层，`sendAsync` 返回 `CompletableFuture` 只是接口形态（JEP 321）。⑤ **《JMM》** —— 堆外内存读写不自动获得 volatile/happens-before 语义，`VarHandle` 的内存排序模式才是标准口径（`JEP 193`，第 6 题）。⑥ **《JIT、逃逸分析与方法内联》** —— 压测采样要跨过预热，Buffer 状态机热点可能被内联/标量替换（第 13 题边界）。⑦ **《反射》** —— 模块强封装后不能反射 `sun.nio.ch.DirectBuffer.cleaner()`（JEP 396/403，第 12、16 题）。⑧ **《JPMS 模块系统》** —— `exports`/`opens` 与 `--add-opens` 是迁移期手段（第 12 题）。⑨ **《ThreadLocal》** —— 该指南第 18 题已核过"JDK 9–15 仅警告、16+ 必需 `--add-opens`"，与本指南同源。⑩ **《GC 算法、分代与收集器》** —— 堆外内存不进分代回收，GC 日志正常不等于直接内存健康（第 14 题）。统一取舍：**OS 就绪事件 → JDK Channel/Buffer/Selector → 堆外内存与 Cleaner → 线程承载模型 → 模块与版本边界**，五层按序归因。反直觉点：**NIO 是整套体系的交叉点，却最不适合单独调参**——一次"堆外 OOM"可能来自 Cleaner 未触发、框架池化策略、模块强封装后的旧兜底失效、容器 cgroup 上限或压测没预热，归因全在另外十份指南里；能指出"I/O 是症状、触发规则在别处"，才是 P7+ 的体系视角。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清堆外/GC 划界 6 / ✅ 十点联动 + 五层归因次序 + 硬联动坐标 + "I/O 是症状" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**JLS/JVMS 条款 + 版本 + 源码坐标 + 语义**"四元组做统一判据，四类最典型：① **机制错配** —— "NIO 是异步非阻塞"（同步非阻塞，等数据靠 Selector、读数据仍要自己调 `read`，第 1 题）、"flip 会翻转/清空数据"（只改 position/limit，② 段 `clear 后 get(0)=C` 已证伪）、"DirectByteBuffer 在堆里"（堆外，`hasArray=false`）、"零拷贝等于零次拷贝"（SG-DMA 下 CPU payload 拷贝为 0，2 次 DMA 仍在，第 6 题）；判据回 `ByteBuffer` Javadoc、`FileChannelImpl` 源码与内核路径。② **API 与实现错配** —— "`transferTo` 就是 sendfile"（三条退化路径，目标是已连接 SocketChannel 且平台支持才可能走 ①，第 9 题）、"`transferTo` 一次传完"（必须按返回值循环 + 0x7ffff000 上限，⑤ 段）、"`select` 返回 1 就是 1 个新数据"（就绪 key 数，第 11 题）、"FileChannel 能注册 Selector"（不能，第 4 题）；判据是"看的是 API 契约还是内核实现"。③ **版本/形态错配** —— "JDK 9 起必须 `--add-opens`"或"JEP 396 移除了 `--illegal-access`"（9~15 仅警告、16 JEP 396 默认 deny、17 JEP 403 移除，第 12 题）、"JEP 353/373/380 是同一年"（13/15/16）、"JEP 371 属于 I/O 线"（Hidden Classes 属类定义侧）、"JDK 21 后 Selector 没用了"（JEP 444 改的是阻塞写法成本，第 12 题）、"NIO 由 JEP 引入"（JSR 51，JEP 流程尚未覆盖）、"transferTo 三条退化路径跨版本不变"（8u/11 口径；JDK 19 JDK-8274112、JDK 20 JDK-8292562 均有调整，第 9、18 题）、"Netty 空轮询阈值是 1024"（Netty 4 是 512、Netty 3 才是 1024，第 5 题）；判据核 JEP History/Status 与 Release 字段、JSR 编号与框架源码常量。④ **同版误并** —— 把 JEP 193 VarHandle、JEP 411 SecurityManager 弃用、JEP 352 映射扩展都算进"IO 模型演进"（同期但不同组件）；判据是"改动是否落在 `java.nio`/`java.net`/socket 实现上"。设计口径：**状态台账（版本/坐标）+ 池化 Direct Buffer 与控制映射生命周期 + transferTo 按返回值循环 + selectedKeys 处理即清理 + 常开 BufferPoolMXBean/NMT + 结论带 JDK 版本与 OS**，六条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 24）；⑥ 段 `EPollSelectorProvider` 与 ⑧ 段 `os=Linux/amd64` 是**作者 Linux x64 实测环境**，Windows 上 SelectorProvider 与 AIO 落地不同；NMT 开销只有定性口径，不给固定百分比。反直觉点：**四类错误没有一类是"参数用错"，全是"正交维度、API 契约、版本形态、组件归属记混"**——面试官追问零拷贝时真正照妖的从来不是能不能背"sendfile"，而是能不能把现象钉到"8u/11 Java 层三分支 / native 调用 / 内核 DMA / 平台与版本"其中一层；能给出"核 JEP History + 回 `FileChannelImpl` 控制流 + 用最小可复现示例验证"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + JEP/JSR 出处 + 实测反例 + 设计六口径 + 数据截止 + "错在语义非参数" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | BIO/NIO/AIO 与三大组件 | P5 |  |  |
| 概念 | 2 | ByteBuffer 四指针状态机 | P5 |  |  |
| 概念 | 3 | Heap vs Direct 与可观测面 | P5 |  |  |
| 机制 | 4 | Channel/Selector 与三种 select | P6 |  |  |
| 机制 | 5 | 空轮询 bug 与治理 | P6 |  |  |
| 机制 | 6 | 零拷贝两路线与三退化（8u/11 口径） | P6 |  |  |
| 机制 | 7 | AIO / NIO.2 边界 | P6 |  |  |
| 底层 | 8 | DirectByteBuffer 源码 | P7 |  |  |
| 底层 | 9 | FileChannelImpl.transferTo 源码（8u/11 口径） | P7 |  |  |
| 底层 | 10 | 直接内存 OOM 归因 | P7 |  |  |
| 底层 | 11 | epoll 就绪集合语义 | P7 |  |  |
| 底层 | 12 | 虚拟线程与模块强封装影响 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 线上 I/O 类问题排查 | P7 |  |  |
| 实战 | 15 | 模型与零拷贝选型 | P6 |  |  |
| 实战 | 16 | 直接内存与零拷贝规约 | P7 |  |  |
| 实战 | 17 | Reactor 骨架口径 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 2、6、8、9、13、18、19 题——最能区分"会背三大组件"和"懂状态机、源码三分支与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| NIO 是异步非阻塞 | ❌ 同步非阻塞；等数据靠 Selector、读数据仍要应用自己调 read |
| 同步/异步与阻塞/非阻塞是一组 | ❌ 两组正交：前者是消息通知方式，后者是等数据时线程状态 |
| flip 会翻转/清空数据 | ❌ 只改 limit=position; position=0；`clear` 也只重置指针 |
| clear 后读不到旧数据 | ❌ 数据未清零；② 段 `clear 后 get(0)=C` 可复核 |
| mark 在 flip/clear 后仍在 | ❌ 被丢弃，reset 抛 `InvalidMarkException` |
| DirectByteBuffer 在堆里 | ❌ 堆外本地内存，`hasArray=false`；堆内对象只是小句柄 |
| Direct 一定比 Heap 快 | ❌ 小数据/频繁分配下堆外分配与 Cleaner 记账更贵 |
| transferTo 就是 sendfile | ❌ 8u/11 三分支（direct→trusted→arbitrary）；`transferToDirectly` 里文件→文件也有分支，仅"平台支持 + 目标类型合适 + SG-DMA"才可能 0 CPU 拷贝 |
| transferTo 三条退化路径是跨版本稳定结构 | ❌ 仅 8u/11 口径；JDK 19（JDK-8274112）调优、JDK 20（JDK-8292562）native 引入 copy_file_range、更晚主线出现 transferToFileChannel |
| transferTo 一次就传完 | ❌ 必须按返回值循环；Linux sendfile 单次上限 0x7ffff000（约 2GB） |
| 零拷贝 = 零次拷贝 | ❌ SG-DMA 下 CPU payload 拷贝为 0，2 次 DMA 拷贝仍省不掉 |
| 开启 TLS 也能零拷贝转发 | ❌ 内核必须读 payload，0 CPU 拷贝路径失效 |
| FileChannel 能注册 Selector | ❌ 只有 SelectableChannel 能 configureBlocking(false) + register |
| select 返回 1 = 来了 1 个新数据 | ❌ 返回就绪 key 数；水平触发下数据没读走会持续就绪 |
| selectedKeys 会自动清空 | ❌ 只累计不自动清理，必须 iterator.remove()/clear() |
| OP_WRITE 应该常驻注册 | ❌ 可写即不断触发；只在写不出去时临时挂上 |
| 空轮询是应用死循环 | ❌ JDK-6670302（Won't Fix）；Netty 4 `NioEventLoop` 用 selectCnt 达 512（`io.netty.selectorAutoRebuildThreshold`）重建，Netty 3 `AbstractNioSelector` 才是 1024 |
| AIO 是 NIO 的升级版 | ❌ JDK 7 NIO.2 的异步通道；Linux 常以线程池模拟，Windows 用 IOCP |
| AIO 不需要线程 | ❌ AsynchronousChannelGroup 拥有线程池并派发 completion-handler |
| 加大 -Xmx 能解决 Direct buffer memory | ❌ 堆越大句柄活得越久、Cleaner 越晚触发；直接内存与 -Xmx 分账 |
| System.gc() 能可靠催 Cleaner | ❌ 只建议；Cleaner 是虚引用异步回收，时机不确定 |
| 手动反射 cleaner().clean() 最稳 | ❌ JDK 16/17 强封装后抛 InaccessibleObjectException；应池化 + 生命周期管理 |
| GC 日志正常就说明内存健康 | ❌ 直接内存在堆外，要看 BufferPoolMXBean/NMT |
| JDK 21 后 Selector 没用了 | ❌ JEP 444 改的是阻塞写法的成本结构，事件驱动底层仍靠 Selector |
| JEP 491 让虚拟线程不再阻塞 | ❌ 消除 synchronized pin，与 I/O 卸载正交；仍有残留 pin 场景 |
| JEP 353/373/380 是同一年 | ❌ 分别 JDK 13/15/16；JEP 371 属类定义侧不算 I/O 线 |
| NIO 由 JEP 引入 | ❌ JSR 51（JDK 1.4）；NIO.2 是 JSR 203（JDK 7） |
| JDK 9 起必须 --add-opens | ❌ 9~15 仅警告；16（JEP 396）默认 deny、17（JEP 403）移除选项 |
| 具体 -XX / NMT 开销百分比是稳定口径 | ❌ NMT 开销只有定性说法；规约写原则不写数值 |
| SelectorProvider 名称跨平台一致 | ❌ ⑥ 段 EPollSelectorProvider 是作者 Linux x64 实测环境取值 |
| 具体 -XX 选项是跨版本稳定语义 | ❌ 随 JDK 与平台演化；不点稳定选项名 |

---

> 考察逻辑：这是"等数据与读数据怎么解耦"的题，**第一原理**是 NIO 用 Channel/Buffer/Selector 把"等"交给就绪集合、"读"才占用线程与缓冲区；零拷贝靠 `transferTo`/mmap，而堆外内存、Cleaner 与直接内存上限是这套解耦在内存侧必须付的账。
> BIO/NIO/AIO 与三组件 → 四指针状态机 → Heap/Direct 与可观测面 → Channel/Selector 与三种 select → 空轮询 → 零拷贝两路线与三退化 → AIO/NIO.2 → DirectByteBuffer 源码 → transferTo 源码 → 直接内存 OOM → epoll 就绪语义 → 虚拟线程与模块边界 → 综合代码六问 → 线上排查 → 选型 → 规约 → Reactor 骨架 → JEP 演进 → 十指南体系联动 → 四类判据。
> 最能照妖的是同步/异步与阻塞/非阻塞正交、flip 与 clear 都不搬数据、`transferTo` 不等于 sendfile 且必须循环、`selectedKeys` 不自动清空、直接内存与 -Xmx 分账、JEP 353/373/380 分属 13/15/16——讲通就是 P6+；再能讲清"演进主线是旧 API 逐步归位到 NIO 基础设施"、"零拷贝是否成立由内核与平台决定"、"I/O 是症状、触发规则在别处"的体系划界，就是 P7+ 架构视角。