# 线程生命周期、创建方式与 wait / sleep 面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**——不考 JDK 源码逐行流程，改以**状态语义、JLS/Javadoc 规则、monitor 三区模型、版本演进与工程权衡**撑起 20 题；示例全部为自定义可编译代码，用 `Thread.getState()` 与 `CountDownLatch` 给出可复现证据。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：JDK 11**（`ThreadLifecycleDemo`，编译连跑 3 次输出逐字一致；并发段一律 `CountDownLatch` 对齐 + `join` 限时，`Thread.sleep(50)` 只作状态稳定辅助、不打印耗时）。文中规范口径以 JLS / Oracle JDK 11 Javadoc 为基线，JDK 19/20/21（JEP 425/436/444）、JDK 25（JEP 506）等演进逐处标版本限定。
> 第一原理：**线程状态只是"它在等什么"的对外投影**——`BLOCKED` 等 monitor、`WAITING`/`TIMED_WAITING` 等通知/时间/`park` 许可、`RUNNABLE` 含 OS 就绪与运行两态；而 `wait`/`sleep`/`join`/`park` 的差别全在**是否释放已持有的 monitor、由谁唤醒、是否响应中断**。抓住"等什么 + 谁唤醒 + 放不放锁"三问，六态、三队列、四种创建方式与协作式取消就是同一张图。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 会背 `Thread.State` 六态、`start()` 与 `run()` 的区别、四种创建方式；能说清 `wait` 释放锁、`sleep` 不释放、`wait` 必须在 synchronized 内 |
| **P6（中级）** | 讲清 monitor 的 Owner/EntryList/WaitSet 三区流转、`notify`/`notifyAll` 与 `while` 防虚假唤醒、中断标志与 `InterruptedException` 清除语义、`join`/`yield`/daemon/优先级、`Condition` 与 `Object.wait` 对照 |
| **P7+（高级/架构）** | 打通 `BLOCKED` vs `WAITING (parking)` 的 monitor/AQS 分野、`LockSupport` permit 与循环 park、JMM 的 happens-before 凭据、`stop`/`suspend` 弃用的规范归因、虚拟线程与 pin 语境、工具链排查与体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把状态名背成"线程正在干什么"）
- 第二层 4 题平均 < 7 分 → 会用 API、不懂三区与中断语义
- 第三层 5 题偏低 → 不会按规范归因，上限 P6
- 第四层 5 题（尤其第 13 题综合代码、第 15 题线上排查）→ 有无真实并发调试经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 线程基础薄弱 |
| 62~100 | 名词背诵到位、机制不清，初级 |
| 101~140 | 三区模型与中断语义扎实，P6 水平 |
| 141+ | 规范归因 + 工具排查 + 版本与体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. `Thread.State` 六态分别是什么意思？`RUNNABLE` 为什么只有一个？【P5】**
- 高分回答：因为**JVM 不区分 OS 的"就绪"与"正在 CPU 上运行"**，`Thread.State`（**JDK 5 引入枚举**，`Thread.getState()` 同期）把两者合并成 `RUNNABLE`：尚未 `start()` 为 `NEW`；等 monitor 锁为 `BLOCKED`；无限期等另一线程特定动作为 `WAITING`；带时限等待为 `TIMED_WAITING`；`run()` 结束（正常或异常）为 `TERMINATED`。状态转移：`NEW --start()--> RUNNABLE`；进 synchronized 失败 → `BLOCKED`，拿到锁回 `RUNNABLE`；`Object.wait()`/`join()`/`LockSupport.park()` → `WAITING`，`wait(long)`/`sleep(long)`/`join(long)`/`parkNanos` → `TIMED_WAITING`；被 notify/超时/中断/unpark 唤醒后先回到 `BLOCKED` 或 `RUNNABLE`（wait 醒来要**重新抢 monitor**）；终态 `TERMINATED` 不可再 `start()`（抛 `IllegalThreadStateException`）。实测（`ThreadLifecycleDemo` ① 段）：`start 前=NEW`、`start 后 latch.await 中=WAITING`、`join 后=TERMINATED`、`sleep(long) 中=TIMED_WAITING`；② 段 `竞争者状态=BLOCKED`、⑦ 段 `park 中状态=WAITING`，**五态在一例里可核，`RUNNABLE` 需另测**（如纯计算线程，本例 ① 段的线程立刻进 `CountDownLatch.await()`，故只见 `WAITING`），这也与第 13 题边界"本例没有验证 RUNNABLE 状态本身"一致。证据层：Oracle JDK 6 `Thread.State` Javadoc 对六态的定义（"A thread that is blocked waiting for a monitor lock is in this state" 等）；`getState()` 是**用于监控/诊断**的 JVM 视角状态，不保证与 OS 线程状态一一对应。边界：`RUNNABLE` 的线程可能正在等 I/O（OS 层面阻塞，JVM 仍报 RUNNABLE）；`WAITING` 不区分等的是 notify、join 还是 park，要看栈帧（第 8 题）；`TERMINATED` 后对象还在、但状态不可逆。反直觉点：**`BLOCKED` 只表示"等 monitor 锁"，不包含等 I/O、等锁之外的任何阻塞**——线上 `jstack` 里一片 BLOCKED 是锁竞争，而 `WAITING (parking)` 是 AQS/`LockSupport` 队列，两者成因与解法完全不同（第 8、15 题）；把六态当成"线程忙不忙"的指标，等于丢掉最有用的诊断信息。
- 评分：❌ 只背六个名字 3 / ⭕ 知六态、说清 RUNNABLE 合并 6 / ✅ 六态定义 + 转移图 + Javadoc 口径 + 实测 + RUNNABLE 含 I/O 边界 + BLOCKED 仅 monitor 10

**2. 创建线程有哪几种方式？`start()` 和直接调 `run()` 差在哪？【P5】**
- 高分回答：因为**`Thread` 是"一次性的执行载体"，`Runnable`/`Callable` 才是任务**，四种写法是同一件事的不同包装：① 继承 `Thread` 覆写 `run()`；② 实现 `Runnable` 传给 `new Thread(runnable)` 或 lambda（最常用，任务与载体解耦）；③ `Callable` + `FutureTask`（`FutureTask` 实现 `Runnable`，`get()` 拿返回值/异常）；④ 线程池 / `ExecutorService.submit`（复用 worker，生产默认）。JDK 21 起另有 `Thread.ofVirtual()`、`Thread.startVirtualThread()`、`Executors.newVirtualThreadPerTaskExecutor()`（JEP 444，第 18 题）。`start()` 走 native `start0()` 让 JVM 创建新线程并回调 `run()`，是**状态 NEW→RUNNABLE 的唯一入口**；直接调 `run()` 只是当前线程里的一次普通方法调用，不产生新线程、不违反 `IllegalThreadStateException`。实测（⑥ 段）：`继承 Thread: subclass`、`Runnable/lambda: runnable`、`Callable/FutureTask`、`线程池 submit=pool-result`，四种方式都在具名线程里跑出结果；`daemon=true / priority=5` 也一并验证。边界：`Callable` 不能单独交给 `Thread`（构造器只收 `Runnable`）；线程池返回的是 `Future` 而非线程对象；`start()` 只能调一次；优先级只是**调度提示**（`NORM_PRIORITY=5`），跨平台不保证生效，`yield()` 同理（第 7 题）。反直觉点：**"继承 Thread"与"实现 Runnable"的差别不是语法而是耦合**——前者把任务焊死在载体上，无法放进池、无法变成 Callable、无法给虚拟线程复用；JDK 21 的 `Thread.Builder.OfVirtual` 也只收 `Runnable`，所以"任务/载体分离"是贯穿 1.0 到 Loom 的同一条设计线。
- 评分：❌ 只答"两种" 3 / ⭕ 能列四种、说清 start/run 6 / ✅ 四方式 + start0 语义 + 实测 + Callable 需 FutureTask + 优先级是提示 + 任务/载体解耦 10

**3. `wait()` 与 `sleep()` 的五维差别是什么？【P5】**
- 高分回答：因为**一个是"线程间协作"、一个是"线程自己歇一会"**，差别可归纳五维：**① 归属** —— `wait()`/`notify()` 是 `Object` 的 final/native 方法（每个对象都有 monitor），`sleep(long)` 是 `Thread` 的静态方法；**② 锁** —— `wait()` **释放**已持有的对象 monitor（从 Owner 移入 WaitSet），`sleep()` **不释放任何锁**；**③ 前提** —— `wait()` 必须在 `synchronized` 内（否则 `IllegalMonitorStateException`），`sleep()` 任意位置可调；**④ 唤醒** —— `wait()` 靠 `notify`/`notifyAll`/超时/中断，`sleep()` 靠超时/中断；**⑤ 用途** —— 等待某个**条件**成立 vs 单纯让出 CPU 时间片。实测（②③ 段）：`sleep 等价持锁期间，竞争者状态=BLOCKED / 已进临界区=false`（持锁方用 latch 保持 Owner）、`持锁方释放后，竞争者已进临界区=true`；`wait 中线程状态=WAITING`、`notifier 已进入同一 synchronized(LOCK) 并 notify（wait 已释放 Owner）`；`wait 抛=IllegalMonitorStateException`（未持锁时）。边界：`wait()` 与 `wait(0)` 等价（`wait()` 底层走 `wait(0)`，0 表示不限时）；两者都声明 `InterruptedException`；`notify()` 本身也要求持有同一 monitor；`sleep(0)`/`yield()` 只是让出提示，不释放锁。反直觉点：**`sleep` 不释放锁正是它"不能用于协作"的原因**——持锁休眠会把所有竞争者堵在 `BLOCKED`（实测 ② 段），而 `wait` 释放锁才让条件有机会被别人改；反过来，把 `wait` 当成"带唤醒的 sleep"就会漏掉"必须在 synchronized 内 + 必须 while 重检条件"两道约束（第 4、5 题）。
- 评分：❌ 只答"一个释放锁一个不释放" 3 / ⭕ 能列五维、说清前提 6 / ✅ 五维对比 + 三区语义 + 实测 + wait(0)/notify 前提 + "协作 vs 歇一会" 10

### 第二层：核心机制【区分中级水平】

**4. `wait()` 为什么必须在 `synchronized` 里？monitor 三区怎么流转？【P6】**
- 高分回答：因为**`wait` 的动作是"释放已持有的 monitor 并把当前线程挂进该对象的 WaitSet"**，连锁都没有就无从释放；HotSpot `ObjectMonitor` 有三个区域：**`_owner`**（持锁线程）、**`_EntryList`/`_cxq`**（抢锁失败的线程，对应 `BLOCKED`）、**`_WaitSet`**（调用 `wait()` 后主动让出锁的线程，对应 `WAITING`/`TIMED_WAITING`）。流转：`synchronized(obj)` 抢到 → Owner；`obj.wait()` → 释放 `_owner`、进 `_WaitSet`；`obj.notify()` → 把 WaitSet 中一个/全部移到 EntryList/cxq 重新抢锁（notify 线程仍持锁时它们先 `BLOCKED`）；抢到后从 `wait()` 返回、条件可能已变，所以要重检。更关键的规范理由：若不要求"检查条件 + 进入等待"原子化，就会**丢失唤醒（lost wakeup）**——消费者判空后还没 `wait`，生产者已 `notify`，信号发给空气，消费者随后永久等待。实测（③ 段）：`wait 抛=IllegalMonitorStateException`；② 段 `wait 中线程状态=WAITING` 对应 WaitSet；notifier 能进入同一 `synchronized(LOCK)` 并 `notify()`，本身即证明 waiter 已释放 Owner（示例用 `permitEnter` latch 保证 notifier 已进 monitor 后才打印这一结论）。证据层：JLS 17.2 的 Wait Sets / Notification 语义；《synchronized》第 8 题 `ObjectMonitor` 三队列口径。边界：被唤醒后**不是直接回到 RUNNABLE**，要先和其他人抢 monitor；`notify()` 不释放锁，所以"notify 后立刻断言等待者已运行"是错的；`IllegalMonitorStateException` 对 `wait`/`notify`/`notifyAll` 一视同仁。反直觉点：**"Java 规定"只是表层，真正的答案是 lost wakeup**——synchronized 把"条件检查"与"进入 WaitSet"合成一个原子操作，才使 notify 不丢；这跟《Fail-Fast》里 best-effort 检测、条件队列的 `while` 范式是同一类"原子性边界"问题。
- 评分：❌ 只答"Java 规定" 3 / ⭕ 知三区、说清释放与重抢 6 / ✅ 三区流转 + lost wakeup 根因 + JLS 17.2 + 实测 + notify 不释放锁 + "醒来先抢锁" 10

**5. `notify` 与 `notifyAll` 怎么选？为什么 `wait` 必须放在 `while` 里？【P6】**
- 高分回答：因为**等待集里可能同时存在"等条件 A"和"等条件 B"的线程**，`notify()` 只（近似任意）唤醒一个，若唤醒的是同类等待者，条件仍不满足、它又回去 wait，真正该被唤醒的线程永远没机会，出现**信号丢失/假死**；`notifyAll()` 唤醒全部，各自重抢锁并**重检条件**，不满足的继续 wait。因此标准范式是 `synchronized(lock) { while (!condition) lock.wait(); /* 用条件 */ }`：`while` 同时兜住三件事——**虚假唤醒（spurious wakeup，无 notify 也可能返回）**、被唤醒到重新拿到锁之间条件被别的线程改回去、以及 `notifyAll` 惊群后并非人人都满足。`wait(long)` 的超时范式还要重算 `remaining`，不能每次重新等整个超时。实测（④ 段）：`等待者0 被唤醒，ready=true`、`等待者1 被唤醒，ready=true`、`notifyAll 后两个等待者都完成=true`；用 `if` 的写法在虚假唤醒或条件被改回时会直接往下跑。边界：`notifyAll` 有惊群成本（一堆线程抢同一把锁），性能敏感可用 `ReentrantLock` + 多个 `Condition` 把不同条件分到不同等待队列（《AQS》第 14 题）；`notify` 只有在"所有等待者条件相同、且唤醒任意一个都能满足"时才安全；`while` 里的条件变量必须是**在锁保护下读写**的共享状态（本例 `volatile boolean ready`，写也在 synchronized 内）。反直觉点：**`while` 不是"防 notifyAll 惊群"的可选优化，而是正确性前提**——Javadoc 明确允许 wait 无理由返回；把 `if` + `notify` 的组合讲成"更轻量"，等于同时踩中虚假唤醒与信号丢失两个坑。
- 评分：❌ 只答"notifyAll 唤醒全部" 3 / ⭕ 知 while、说清虚假唤醒 6 / ✅ 信号丢失根因 + 三类兜底 + Condition 替代 + 超时 remaining + 实测 + "while 是正确性前提" 10

**6. `interrupt()` 是"强制杀线程"吗？中断标志与 `InterruptedException` 怎么配合？【P6】**
- 高分回答：因为**Java 选的是协作式取消**：`interrupt()` 只设置目标线程的中断标志；若它正阻塞在 `Object.wait`/`Thread.sleep`/`join`/`InterruptibleChannel` 等**可中断点**，则**清除中断标志**并抛 `InterruptedException`（JDK 11 `Thread.interrupt` Javadoc 原话："its interrupt status will be cleared and it will receive an InterruptedException"）；若线程在正常跑，则只是 `isInterrupted()` 变 true，需要自己周期性检查并优雅退出。`Thread.interrupted()` 是静态方法、**读并清除当前线程标志**；`isInterrupted()` 是实例方法、不清标志。捕获 `InterruptedException` 的正确姿势要么向上传播，要么 `Thread.currentThread().interrupt()` **恢复标志**后再退出，切勿吞掉。实测（⑤ 段）：`sleep 被 interrupt 抛 InterruptedException / 标志=false（已清除）`；`普通运行线程 isInterrupted=true / Thread.interrupted()=true / 再查=false`。边界：`synchronized` 抢锁（BLOCKED）与 `LockSupport.park` 不抛 `InterruptedException`，但 park 会因中断返回且**保留**中断标志（《AQS》第 13 题）；`interrupt()` 对已 TERMINATED 线程基本无效果；`Future.cancel(true)` 最终也是走 `interrupt()`（《线程池》第 18 题）。反直觉点：**抛 `InterruptedException` 时标志是"被清掉"的**——很多人写 `catch (InterruptedException e) { /* 忽略 */ }` 以为中断还会被上层看见，实际上证据已被消费；协作式取消的契约是"谁消费了异常，谁负责恢复标志或向上抛"，这是线上"取消不了"故障的高发点。
- 评分：❌ 只答"设置标志" 3 / ⭕ 知 IE 与清标志、说清协作式 6 / ✅ Javadoc 口径 + 静态方法差别 + 恢复标志 + park 例外 + 实测 + "吞异常丢失证据" 10

**7. `join`/`yield`/`setDaemon`/`setPriority` 各自是什么语义？【P6】**
- 高分回答：因为**这四个都是"给调度器提要求"而非"下命令"**：`join()` 让当前线程等待目标线程终止（底层是 `synchronized` + `wait(0)` 的经典范式，`join(long)` 带超时），建立"目标线程结束 → 当前线程继续"的顺序；`yield()` 只是**提示**调度器"我可以让出 CPU"，不释放锁、不保证真让出、也不保证让给谁；`setDaemon(true)` 把线程标为**守护线程**（JDK 1.0 起），JVM 在**只剩守护线程**时退出，必须在 `start()` 前设置；`setPriority(int)` 设 1~10 的优先级（`NORM_PRIORITY=5`），同样只是平台调度提示。实测（⑥ 段）：`daemon=true / priority=5`；⑦ 段 `join 保证顺序，最终 seq=2 / yield 只是调度提示、不保证让出`。证据层：`join` 与 `Thread.start()` 一起构成 JMM 的 happens-before 规则（第 11 题）；`FutureTask.get()` 与 `join` 是"等结果"的两种层次。边界：守护线程的 `finally` 在 JVM 退出时**不保证执行**，别把资源释放/事务提交托付给它；`newVirtualThreadPerTaskExecutor` 造出的虚拟线程**恒为 daemon、优先级固定 NORMAL**（`setDaemon(true)` 无操作、`setDaemon(false)` 抛 `IllegalArgumentException`，《虚拟线程与结构化并发》第 1 题）；线程池 worker 默认非 daemon，所以忘 `shutdown()` 会吊住 JVM。反直觉点：**`yield` 与优先级在服务端代码里几乎没有可靠用途**——它们没有语义承诺、跨平台行为不同；真正可控的"让出"是 `wait`/`park`/`Condition.await`，真正可控的"顺序"是 `join`/`CountDownLatch`/`Future.get`。把 `yield()` 当流控或让锁手段，压测时表现会随机漂移。
- 评分：❌ 只答"join 等待、yield 让出" 3 / ⭕ 知四个、说清提示语义 6 / ✅ 四语义 + join 的 wait 范式 + daemon 退出条件 + 实测 + 虚拟线程例外 + "提示非承诺" 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. `BLOCKED` 与 `WAITING (parking)` 差在哪？monitor 与 AQS 两套队列怎么分？【P7】**
- 高分回答：因为**两套基础设施各有自己的等待结构**：`synchronized` 用 HotSpot `ObjectMonitor`，抢锁失败进 `_EntryList`/`_cxq`，线程状态是 **`BLOCKED`**，由 monitor 释放时唤醒；`ReentrantLock`/`Semaphore`/`CountDownLatch` 等用 **AQS 的 CLH 变体队列 + `LockSupport.park`**，线程状态是 **`WAITING (parking)`**（带超时则 `TIMED_WAITING (parking)`），由 `unparkSuccessor`/`doReleaseShared` 精准唤醒指定节点。所以 `ThreadMXBean.findDeadlockedThreads()` 只覆盖 monitor 环与 ownable synchronizers 环（《死锁》第 6 题），两类的栈帧特征也不同（"waiting to lock <0x...>" vs "parking to wait for <0x...>"）。实测（② 段）：`竞争者状态=BLOCKED`（monitor）；⑦ 段 `park 中状态=WAITING`（LockSupport/AQS 同族）；① 段 `latch.await 中=WAITING`（AQS 共享模式）。边界：`Object.wait()` 进的是 `_WaitSet`，状态也是 `WAITING`——**`WAITING` 不区分 monitor WaitSet 与 AQS 队列**，必须看栈帧；JDK 14 的 JDK-8229442 重写 AQS 后 `waitStatus` 五态换成 `status` 位模型，但 park/队列分野不变（《AQS》第 18 题）；虚拟线程 park 是**卸载**而非占着载体（JEP 444）。反直觉点：**"WAITING" 是一个信息量很低的状态名**——同样是 `WAITING`，可能是 `Object.wait`（要 notify）、`join`（等线程死）、`LockSupport.park`（等 permit/AQS 唤醒）、`CountDownLatch.await`（等计数归零），解法完全不同；排查时先看 `jstack` 的栈帧再谈"是不是死锁"，是 P6→P7 的分水岭（第 15 题）。
- 评分：❌ 只答"等锁 vs 等通知" 3 / ⭕ 知两套队列、说清 park 6 / ✅ 双队列 + 状态与栈帧特征 + findDeadlockedThreads 口径 + 实测 + WaitSet 例外 + "WAITING 信息量低" 10

**9. `LockSupport.park`/`unpark` 的 permit 是什么？为什么也要循环？【P7】**
- 高分回答：因为**permit 是"一次性的许可"而不是"锁"**：`unpark(t)` 给目标线程置 permit（最多 1 个，重复不累加），`park()` 若 permit 可用则**立即消费并返回**、否则挂起；先 `unpark` 再 `park` 不会丢信号，这是它优于 `wait`/`notify` 的关键（丢失唤醒在这里不成立）。`park()` 的返回**不保证有原因**——Javadoc 明确它可能无理由返回（spurious return），也可能因中断返回且**保留**中断标志，所以 AQS 与任何手写等待都要 `while (!condition) LockSupport.park();` 循环重查条件。实测（⑦ 段）：`park 中状态=WAITING`、`condition 循环 + unpark 后恢复=true`、`恢复完成=true`；单次 `park()` 无法抵御虚假返回或先 unpark 过的提前返回，这正是示例改成条件循环的原因（第 13 题 ⑤）。证据层：`LockSupport` 是**包括 AQS（`park`/`unparkSuccessor`）、线程池 `getTask`（经 `workQueue.take/poll` → `Condition` → AQS）、`CompletableFuture` 的 `waitingGet` 在内**几乎所有 JDK 阻塞设施的底座（《AQS》第 13 题）；JEP 444 让 park 虚拟线程时**释放载体**而非 pin。边界：permit 不累加、不绑条件，多条件等待要自己在共享状态里判；`park` 不抛 `InterruptedException`，但会响应中断返回；`parkNanos`/`parkUntil` 带时限。反直觉点：**`park` 的"虚假返回"和 `wait` 的"虚假唤醒"是同一种规范宽容**——JDK 不给"返回必有原因"的承诺，于是所有上层同步器都必须自带条件循环；把 `park()` 当成"一定等到 unpark 才返回"，会写出偶发提前往下跑的窗口，这类 bug 只在高压调度下复现。
- 评分：❌ 只答"park 阻塞 unpark 唤醒" 3 / ⭕ 知 permit、说清循环 6 / ✅ permit 一次性 + 先 unpark 不丢 + 虚假返回 + 中断保留 + 实测 + AQS/虚拟线程联动 10

**10. `Condition.await/signal` 与 `Object.wait/notify` 怎么对照？【P7】**
- 高分回答：因为**两者都是"释放锁 → 进条件队列 → 被移回同步队列 → 重抢锁"**，但 `Condition`（**JDK 5，JUC/AQS**）把等待队列从"每对象一个"变成"每锁多个"：`ReentrantLock.newCondition()` 返回 `AQS.ConditionObject`，内部 `firstWaiter/lastWaiter` 单向条件队列；`await()` 走 `fullyRelease` 释放**全部**重入数、`LockSupport.park` 挂起，被 `signal()` 经 `transferForSignal`（CAS `CONDITION→0`）移入 AQS 同步队列，醒来后在 `acquireQueued` 里重建 `savedState` 重入数。对照表：**锁** —— monitor（synchronized）vs ReentrantLock（AQS）；**队列数** —— 1 个 WaitSet vs 多个 Condition；**唤醒** —— notify（任意）/notifyAll vs signal/signalAll（指定队列）；**中断** —— 都抛 `InterruptedException`，Condition 还有 `awaitUninterruptibly`/`awaitNanos`；**底层** —— ObjectMonitor vs `LockSupport.park`。实测（④ 段）的 `notifyAll` 惊群正是"只有一个等待队列"的代价，而 `Condition` 可把生产者/消费者分到两条队列。边界：Condition 必须先持有对应 `ReentrantLock`，否则 `IllegalMonitorStateException`；`signal()` 同样不释放锁；`ConditionObject` 的 `CONDITION=-2` 是 JDK 8–13 AQS 五态之一，JDK 14 重写后换成 `status` 位模型（《AQS》第 18 题）。反直觉点：**Condition 不是"更好用的 wait"，而是"把 wait 的粒度从对象挪到锁实例"**——多个条件队列让 `signal` 能精准唤醒同类条件的线程，避开 `notifyAll` 惊群；这也解释了为什么 `ArrayBlockingQueue` 用 `notEmpty`/`notFull` 两个 Condition 而不是 `notifyAll`。
- 评分：❌ 只答"Condition 更灵活" 3 / ⭕ 能列对照、说清 fullyRelease 6 / ✅ 四步转移链 + 多条件队列 + 中断/超时变体 + 实测联动 + JDK 14 边界 + "粒度从对象到锁" 10

**11. 线程的 happens-before 依据有哪些？和 JMM 怎么对上？【P7】**
- 高分回答：因为**"线程间顺序"在 JMM 里必须靠 happens-before 规则而非直觉**，《JMM》第 3 题 8 条规则中与本指南直接相关的四条：**① 程序顺序规则**（单线程内按代码序）；**② volatile 变量规则**（volatile 写 hb 后续读）；**③ 传递性**；以及两条专属于线程的：**`Thread.start()` 规则**（`start()` 之前的写 hb 新线程的任何动作）与**`Thread.join()`/`Thread.isAlive()` 终止规则**（线程 `run()` 中所有动作 hb `join()` 返回/检测到终止）。另外 monitor 锁规则（解锁 hb 后续加锁）覆盖 `synchronized`，`Object.wait` 的"释放锁 → 重新抢锁"也由此获得可见性；中断没有独立 hb 规则，靠共享状态/volatile 配合（第 6 题）。实测（⑦ 段）：`join 保证顺序，最终 seq=2` 就是终止规则的直观形态——`first` 写 `seq=1` 对 `second` 可见，无需把 `seq` 声明为 volatile（示例用数组 + join 表达）。证据层：JLS 17.4.5 Happens-before Order；《JMM》第 3 题。边界：`start()` 规则只保证**启动前**的写，父线程在 `start()` 之后改的数据仍需同步；`getState()`/`isAlive()` 只是状态查询，不构成通用同步手段；`InheritableThreadLocal` 的构造期复制也由 `start()` 规则兜住（《ThreadLocal》第 11 题）。反直觉点：**`join()` 不只是"等它跑完"，更是一条内存屏障级契约**——很多人以为"等到了就自然看见"是时序常识，其实是 JMM 明文列出的规则；把 `join` 换成 `while (t.isAlive())` 自旋，顺序或许仍在，但可见性凭据就得另找。
- 评分：❌ 只答"start/join 保证顺序" 3 / ⭕ 知 hb 规则、说清 monitor 规则 6 / ✅ 四条相关规则 + JLS 17.4.5 + 实测 + start 前限定 + "join 是屏障契约" 10

**12. `Thread.stop`/`suspend`/`resume` 为什么被弃用？替代方案是什么？【P7】**
- 高分回答：因为**它们从外部强行改变另一线程的执行状态，会破坏不变量**：`stop()` 立即抛 `ThreadDeath` 并**解锁该线程持有的所有 monitor**，被保护对象可能停在"改了一半"的中间态，且 `ThreadDeath` 可在任意位置冒出、无法优雅清理；`suspend()` 挂起时**不释放锁**，极易造成"挂起者持锁、别人等锁"的死锁；`resume()` 与 suspend 配对也易错序。三者自 **JDK 1.2 起 `@Deprecated(since="1.2")`**（实测 ⑧ 段：`Thread.stop @Deprecated(since=1.2) / suspend(since=1.2)`），JDK 18 起 `stop()` 再标 forRemoval，JDK 20 起规定无参 `stop()` 无条件抛 `UnsupportedOperationException`，**JDK 26（JDK-8368226，Fix Version 26，Resolved In Build b17）最终移除**；`stop(Throwable)` 早在 JDK 11 移除。替代是**协作式取消**：`interrupt()` + 周期性检查标志 + `try/finally` 清理，或 `Future.cancel(true)`、线程池 `shutdownNow()`、结构化并发的作用域取消。实测（⑤ 段）：`sleep 被 interrupt 抛 InterruptedException / 标志=false（已清除）`、`普通运行线程 isInterrupted=true / Thread.interrupted()=true / 再查=false`，给出的是"可中断点 + 自查标志"这条正规路径。边界：`@Deprecated` 不等于"不能调用"——JDK 11 的 `stop()` 仍能调，但属规范性禁用；**`suspend`/`resume` 已于 JDK 23 移除**（Oracle Java SE 23 Removed APIs 清单明列 `java.lang.Thread.suspend`/`resume` 与 `ThreadGroup.suspend`/`resume`/`stop`，JDK-8320532 / JDK-8320708：JDK 14 标 forRemoval、19/20 改抛 UOE、23 移除）；`stop()` 于 **JDK 26（JDK-8368226，Fix Version 26，b17）** 移除，`stop(Throwable)` 早在 JDK 11 移除；JEP 444 后虚拟线程 `Thread.stop` 语义更不适配，别把旧代码迁移到虚拟线程时带上。反直觉点：**弃用理由不是"不安全"三字，而是"强行解锁破坏不变量"与"挂起不释放锁"这两条具体机制**——它们恰好对应 monitor 的锁规则（第 11 题）与死锁的"占有且等待"（《死锁》第 1 题）；能这样归因，才把"八股结论"接回体系。
- 评分：❌ 只答"不安全" 3 / ⭕ 知弃用版本、说清解锁/持锁风险 6 / ✅ 两机制 + 反射实测 + 26 移除单 + 协作式取消四方案 + 规范性禁用边界 + 体系归因 10

### 第四层：实战应用【照妖镜区】

**13.【综合代码题】读 `ThreadLifecycleDemo`，回答六问并解释实测输出。【P7】**
> 自定义示例（已沙盒 `javac` 实测通过，完整 import + 类定义 + main；**JDK 11 编译连跑 3 次输出逐字一致**；并发段一律 `CountDownLatch` 对齐 + `join` 限时）
> 六问：① ① 段为什么 `start` 后打印的是 `WAITING` 而不是 `RUNNABLE`？② ② 段如何同时证明"sleep 不释放锁"与"wait 释放锁"？③ ④ 段为什么必须是 `while` 且用 `notifyAll`？④ ⑤ 段 `标志=false` 与 `Thread.interrupted()=true / 再查=false` 分别说明什么？⑤ ⑦ 段 `park 中状态=WAITING` 为什么需要 condition 循环？⑥ ⑧ 段用反射读 `@Deprecated(since=...)` 而不是硬背版本号，意义在哪？

```java
import java.lang.reflect.Method;
import java.util.concurrent.Callable;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.FutureTask;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.LockSupport;

/**
 * 线程生命周期、创建方式与 wait / sleep 机制演示（JDK 11 可编译运行）。
 *
 * 概念型示例：全部为自定义代码，演示 Thread.State 六态、monitor 的 Owner/EntrySet/WaitSet
 * 三区流转、wait 释放锁而 sleep 不释放、IllegalMonitorStateException、while 防虚假唤醒、
 * notify/notifyAll、interrupt 与中断标志、四种创建方式、join/yield、LockSupport.park
 * 与 permit、Thread.stop/suspend/resume 的弃用归因。
 *
 * 输出全确定性：并发段一律用 CountDownLatch 对齐 + join 限时，不依赖计时数值、GC 或
 * 调度结果做断言；Thread.sleep(50) 只作"让状态稳定下来"的辅助，不打印耗时。
 */
public class ThreadLifecycleDemo {

    static final Object LOCK = new Object();
    static volatile boolean ready = false;

    public static void main(String[] args) throws Exception {
        System.out.println("① Thread.State 六态：");
        CountDownLatch hold = new CountDownLatch(1), inWait = new CountDownLatch(1);
        Thread t = new Thread(() -> {
            inWait.countDown();
            try { hold.await(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        }, "state-demo");
        System.out.println("  start 前=" + t.getState());
        t.start(); inWait.await(); Thread.sleep(50);
        System.out.println("  start 后 latch.await 中=" + t.getState());
        hold.countDown(); t.join(3000);
        System.out.println("  join 后=" + t.getState());
        Thread sleeper = new Thread(() -> {
            try { Thread.sleep(3000); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        }, "timed-demo");
        sleeper.setDaemon(true); sleeper.start();
        Thread.sleep(50);
        System.out.println("  sleep(long) 中=" + sleeper.getState());
        sleeper.interrupt(); sleeper.join(3000);

        System.out.println("② sleep 持锁不释放，wait 持锁释放（Owner → WaitSet）：");
        CountDownLatch entered = new CountDownLatch(1), release = new CountDownLatch(1);
        Thread holder = new Thread(() -> {
            synchronized (LOCK) {
                entered.countDown();
                try { release.await(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            }
        }, "holder");
        holder.start(); entered.await();
        CountDownLatch tried = new CountDownLatch(1);
        final boolean[] got = {false};
        Thread contender = new Thread(() -> {
            tried.countDown();
            synchronized (LOCK) { got[0] = true; }
        }, "contender");
        contender.start(); tried.await(); Thread.sleep(50);
        System.out.println("  sleep 等价持锁期间，竞争者状态=" + contender.getState() + " / 已进临界区=" + got[0]);
        release.countDown(); holder.join(3000); contender.join(3000);
        System.out.println("  持锁方释放后，竞争者已进临界区=" + got[0]);

        CountDownLatch waited = new CountDownLatch(1), permitEnter = new CountDownLatch(1);
        Thread waiter = new Thread(() -> {
            synchronized (LOCK) {
                waited.countDown();
                try { LOCK.wait(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            }
        }, "waiter");
        waiter.start(); waited.await(); Thread.sleep(50);
        System.out.println("  wait 中线程状态=" + waiter.getState());
        Thread notifier = new Thread(() -> {
            synchronized (LOCK) { permitEnter.countDown(); LOCK.notify(); }
        }, "notifier");
        notifier.start(); permitEnter.await();
        System.out.println("  notifier 已进入同一 synchronized(LOCK) 并 notify（wait 已释放 Owner）");
        notifier.join(3000); waiter.join(3000);

        System.out.println("③ 未持 monitor 调 wait / notify：");
        try { LOCK.wait(1); } catch (IllegalMonitorStateException e) {
            System.out.println("  wait 抛=" + e.getClass().getSimpleName());
        } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        System.out.println("  wait() 与 wait(0) 等价（底层同一路径），notify 同样要求持有 monitor");

        System.out.println("④ while 防虚假唤醒 + notifyAll 唤醒全部等待者：");
        ready = false;
        CountDownLatch bothWaiting = new CountDownLatch(2), bothDone = new CountDownLatch(2);
        for (int i = 0; i < 2; i++) {
            final int id = i;
            new Thread(() -> {
                synchronized (LOCK) {
                    bothWaiting.countDown();
                    while (!ready) {                       // 必须是 while，不能是 if
                        try { LOCK.wait(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                    }
                    System.out.println("  等待者" + id + " 被唤醒，ready=" + ready);
                    bothDone.countDown();
                }
            }, "waiter-" + id).start();
        }
        bothWaiting.await();
        synchronized (LOCK) { ready = true; LOCK.notifyAll(); }
        System.out.println("  notifyAll 后两个等待者都完成=" + bothDone.await(3, TimeUnit.SECONDS));

        System.out.println("⑤ interrupt 与中断标志：");
        CountDownLatch sleeping = new CountDownLatch(1);
        final boolean[] flagAfterIE = {true};
        Thread interruptedSleeper = new Thread(() -> {
            sleeping.countDown();
            try { Thread.sleep(3000); } catch (InterruptedException e) {
                flagAfterIE[0] = Thread.currentThread().isInterrupted();   // 抛 IE 时标志已清除
            }
        }, "ie-demo");
        interruptedSleeper.start(); sleeping.await(); interruptedSleeper.interrupt(); interruptedSleeper.join(3000);
        System.out.println("  sleep 被 interrupt 抛 InterruptedException / 标志=" + flagAfterIE[0] + "（已清除）");
        CountDownLatch running = new CountDownLatch(1), check = new CountDownLatch(1);
        Thread plain = new Thread(() -> {
            running.countDown();
            while (check.getCount() > 0) { Thread.onSpinWait(); }
            System.out.println("  普通运行线程 isInterrupted=" + Thread.currentThread().isInterrupted()
                    + " / Thread.interrupted()=" + Thread.interrupted()
                    + " / 再查=" + Thread.currentThread().isInterrupted());
        }, "plain-demo");
        plain.start(); running.await(); plain.interrupt(); check.countDown(); plain.join(3000);

        System.out.println("⑥ 四种创建方式与 daemon / 优先级：");
        Thread subclass = new Thread() {
            @Override public void run() { System.out.println("  继承 Thread: " + Thread.currentThread().getName()); }
        };
        subclass.setName("subclass"); subclass.start(); subclass.join(3000);
        Thread runnable = new Thread(() -> System.out.println("  Runnable/lambda: " + Thread.currentThread().getName()), "runnable");
        runnable.setDaemon(true); runnable.setPriority(Thread.NORM_PRIORITY);
        System.out.println("  daemon=" + runnable.isDaemon() + " / priority=" + runnable.getPriority());
        runnable.start(); runnable.join(3000);
        Callable<String> callable = () -> "Callable/FutureTask";
        FutureTask<String> ft = new FutureTask<>(callable);
        new Thread(ft, "future").start();
        System.out.println("  " + ft.get(3, TimeUnit.SECONDS));
        ExecutorService pool = Executors.newSingleThreadExecutor(rx -> new Thread(rx, "pool-worker"));
        System.out.println("  线程池 submit=" + pool.submit(() -> "pool-result").get(3, TimeUnit.SECONDS));
        pool.shutdownNow();

        System.out.println("⑦ join 与 LockSupport.park / permit：");
        final int[] seq = {0};
        Thread first = new Thread(() -> { Thread.yield(); seq[0] = 1; }, "first");
        first.start(); first.join(3000);
        Thread second = new Thread(() -> { if (seq[0] == 1) seq[0] = 2; }, "second");
        second.start(); second.join(3000);
        System.out.println("  join 保证顺序，最终 seq=" + seq[0] + " / yield 只是调度提示、不保证让出");
        CountDownLatch parked = new CountDownLatch(1), resumed = new CountDownLatch(1);
        final Thread[] target = new Thread[1];
        final boolean[] permit = {false};
        Thread parker = new Thread(() -> {
            target[0] = Thread.currentThread();
            parked.countDown();
            while (!permit[0]) {                       // park 可能无理由返回，必须循环重查条件
                LockSupport.park();
            }
            System.out.println("  condition 循环 + unpark 后恢复=true");
            resumed.countDown();
        }, "parker");
        parker.start(); parked.await(); Thread.sleep(50);
        System.out.println("  park 中状态=" + parker.getState());
        permit[0] = true;
        LockSupport.unpark(target[0]);
        System.out.println("  恢复完成=" + resumed.await(3, TimeUnit.SECONDS));
        parker.join(3000);

        System.out.println("⑧ 弃用方法的规范归因：");
        Method stop = Thread.class.getMethod("stop");
        Method suspend = Thread.class.getMethod("suspend");
        Deprecated d1 = stop.getAnnotation(Deprecated.class), d2 = suspend.getAnnotation(Deprecated.class);
        System.out.println("  Thread.stop @Deprecated(since=" + d1.since() + ") / suspend(since=" + d2.since()
                + ")：强制解锁会破坏不变量，改用 interrupt 协作式取消");
    }
}
```

- 高分回答：实测输出（连跑 3 次逐字一致）：`① start 前=NEW / start 后 latch.await 中=WAITING / join 后=TERMINATED / sleep(long) 中=TIMED_WAITING`；`② sleep 等价持锁期间，竞争者状态=BLOCKED / 已进临界区=false`、`持锁方释放后，竞争者已进临界区=true`、`wait 中线程状态=WAITING`、`notifier 已进入同一 synchronized(LOCK) 并 notify（wait 已释放 Owner）`；`③ wait 抛=IllegalMonitorStateException`；`④ 等待者0 被唤醒，ready=true`、`等待者1 被唤醒，ready=true`、`notifyAll 后两个等待者都完成=true`；`⑤ sleep 被 interrupt 抛 InterruptedException / 标志=false`、`普通运行线程 isInterrupted=true / Thread.interrupted()=true / 再查=false`；`⑥ 继承 Thread: subclass / daemon=true / priority=5 / Runnable/lambda: runnable / Callable/FutureTask / 线程池 submit=pool-result`；`⑦ join 保证顺序，最终 seq=2`、`park 中状态=WAITING`、`condition 循环 + unpark 后恢复=true`、`恢复完成=true`；`⑧ Thread.stop @Deprecated(since=1.2) / suspend(since=1.2)`。逐问归因：① `start()` 后线程立即进 `CountDownLatch.await()`（底层 `LockSupport.park`），`inWait` latch 保证打印时它已挂起，故 `getState()` 是 `WAITING`；`RUNNABLE` 合并了 OS 就绪/运行两态，只在"没等任何东西"时出现（第 1 题）。② holder 用 `entered`/`release` 两个 latch **占住 monitor 不睡**（等价于"持锁期间不让出"），竞争者 `synchronized` 抢锁失败 → `BLOCKED` 且 `got=false`；`release.countDown()` 后才进入；waiter 调 `LOCK.wait()` 后进 `_WaitSet` → `WAITING`；**notifier 能进入同一 monitor 并 `notify()`，本身即证明 waiter 已释放 Owner**（`permitEnter` latch 保证打印时 notifier 已在 monitor 内；若未释放，notifier 会 `BLOCKED`、`waiter.join` 也返回不了），这句是代码结构给出的证据而非"第三个线程尝试进临界区"的实测断言（第 3、4 题）。③ `ready` 是共享条件，两个等待者用 `bothWaiting` 对齐后都在 `while (!ready) LOCK.wait()`；`notify()` 只唤醒一个，`notifyAll()` 才让两条线程都重抢锁、重检 `ready` 并计数 `bothDone`，且 `while` 兜住虚假唤醒与"醒来前条件被改回"（第 5 题）。④ 抛 `InterruptedException` 时 JDK 先**清除**中断标志，故 `isInterrupted()=false`；普通运行线程被 interrupt 只置标志（true），静态 `Thread.interrupted()` **读并清除**（返回 true、再查 false），对应"谁消费异常/谁恢复标志"的契约（第 6 题）。⑤ `LockSupport.park()` 允许**无理由返回**、中断也会让它返回且保留标志，所以必须 `while (!permit[0]) park()`——**单次 `park` 无法抵御虚假返回或"先 unpark 再 park"的提前返回，必须条件循环**；当前示例用条件循环后得到稳定的 `WAITING`（第 9 题）。⑥ `@Deprecated` 是 RUNTIME 保留注解，反射读 `since()` 得到 `1.2` 是**可核验的规范证据**，避免把"JDK 1.2 弃用 / JDK 18 forRemoval / JDK 20 抛 UOE / JDK 26 移除"四个时间点背混（第 12 题）。边界：本例**没有**验证 `RUNNABLE` 状态本身（① 段只给 NEW/WAITING/TIMED_WAITING/TERMINATED，② 段给 BLOCKED）、没有跑虚拟线程 API（需 JDK 21）、也没有测 `wait(long)` 的 `remaining` 重算；`Thread.sleep(50)` 只是让状态稳定下来的辅助，**不打印也不断言耗时**，故输出全确定。反直觉点：**八段输出里没有一次死锁、没有浮点耗时、没有随机线程名编号，却把"等什么 + 谁唤醒 + 放不放锁"整条主线证明完了**——面试官给一段全确定性示例，考的是能否把每个状态归到 `_owner`/`_EntryList`/`_WaitSet`、AQS park、中断标志与 JMM 规则，而不是找异常栈；能同时说清"抛 IE 时标志已被清除"与"park 必须循环"，才与背状态名的答法拉开一档。
- 评分：❌ 六问答不出 3 / ⭕ 答对 3~4 问、说清 wait/sleep 与中断 6 / ✅ 六问全对 + 实测输出逐条归因 + latch 对齐设计 + park 循环成因 + 反射证据 + 边界诚实 10

**14. 写一个正确的"等待通知"范式，并说出四条硬约束。【P6】**
- 高分回答：因为**条件等待的正确性不来自 API 而来自范式**，标准骨架：`synchronized(lock) { while (!condition) lock.wait(); /* 用条件 */ }` 与 `synchronized(lock) { condition = true; lock.notifyAll(); }`；四条硬约束：**① 同一把锁** —— 检查条件、wait、修改条件、notify 都在 `synchronized(同一对象)` 内（否则 `IllegalMonitorStateException` 或 lost wakeup）；**② `while` 不用 `if`** —— 虚假唤醒、条件被改回、惊群；**③ 条件变量在锁保护下读写**（本例 `volatile boolean ready` 的写也在 synchronized 内，volatile 只是额外保险，不能替代锁的原子性）；**④ `notifyAll` 优先** —— 多条件等待集里 `notify` 可能唤醒同类线程导致信号丢失；超时版 `wait(long)` 还要**重算 remaining**，不能每轮重等整个超时。实测（④ 段）：`等待者0 被唤醒，ready=true`、`等待者1 被唤醒，ready=true`、`notifyAll 后两个等待者都完成=true`；③ 段 `wait 抛=IllegalMonitorStateException` 是违反 ① 的直接后果。工程替代：`ReentrantLock` + 两个 `Condition`（`notEmpty`/`notFull`）把不同条件分队列、`signal` 精准唤醒（第 10 题）；或直接用 `BlockingQueue`/`CountDownLatch`/`Semaphore` 等已封装好的协作工具，不手写 wait。边界：`notify()` 后等待者不会立刻运行（notify 不释放锁），要重抢 monitor；`wait` 醒来后条件**不保证**仍成立；`Condition.await` 同样要求 `while`。反直觉点：**这四条约束没有一条是性能优化，全是正确性前提**——尤其 ③：以为"条件变量用了 volatile 就不用 synchronized"会同时丢掉"检查 + 进入等待"的原子性，正是 lost wakeup 的成因；面试里能说出这一条，比背五维对比表更判 P6。
- 评分：❌ 只写 wait/notify 两句 3 / ⭕ 知 while 与 synchronized、说清 notifyAll 6 / ✅ 四硬约束 + 范式骨架 + 超时 remaining + Condition/BlockingQueue 替代 + 实测 + "全是正确性前提" 10

**15. 线上"线程卡住/假死"怎么按状态排查？【P7】**
- 高分回答：因为**不同状态的成因与工具链不同**，先做状态分布再分治：**① `BLOCKED` 堆积** → `jstack`/`jcmd Thread.print` 看 "waiting to lock <0x...>" 与持锁者栈，定位锁竞争/持锁做 I/O/临界区过大；`ThreadMXBean.findDeadlockedThreads()` 直接找 monitor 环（《死锁》第 6 题）。**② `WAITING (parking)` 堆积** → 看 "parking to wait for <0x...>" 与 AQS 节点，判断是池任务不够、Condition 没 signal、`CountDownLatch` 没归零、还是线程饥饿死锁；`findDeadlockedThreads` 对 ownable synchronizers 环（如 ReentrantLock）也有效，但 **StampedLock 不在其体系**（《ReentrantReadWriteLock 与 StampedLock》第 17 题）。**③ `WAITING (on object monitor)`** → `_WaitSet` 里的 `Object.wait`，查是否漏 `notifyAll` 或条件永不为真（信号丢失）。**④ `TIMED_WAITING`** → 多是 `sleep`/`wait(timeout)`/池 `getTask` 的正常空闲，先看数量与时长再判异常；**⑤ `RUNNABLE` 但 CPU 高** → 死循环/自旋/序列化，配合 `top -H`、JFR、async-profiler。实测（② 段 `竞争者状态=BLOCKED`、⑦ 段 `park 中状态=WAITING`、④ 段 `notifyAll 后两个等待者都完成=true`）分别给出前三类状态的可复现样本。工具链：`jstack`/`jcmd`、`ThreadMXBean`、JFR 锁事件、堆 dump 看 `ThreadLocalMap` 残留（《ThreadLocal》第 14 题）；虚拟线程要用 `jcmd Thread.dump_to_file`，`jstack` 不显示虚拟线程（《虚拟线程与结构化并发》第 8 题）。边界：`WAITING` 状态名本身信息量低，必须看栈帧（第 8 题）；线程池空闲 worker 的 `WAITING` 是正常态，别当故障；pin 诊断在 JDK 24 后走 JFR `jdk.VirtualThreadPinned`（JEP 491）。反直觉点：**排查的第一步不是"找死锁"，而是"给状态分类"**——多数线上假死其实是 `WAITING` 里漏了一次 signal、或池容量被父任务占满的饥饿死锁，并非 Coffman 环；上来就 `findDeadlockedThreads()` 只会漏掉大半真实故障。
- 评分：❌ 只答"jstack 看栈" 3 / ⭕ 能分状态、说清工具链 6 / ✅ 五类状态 + 栈帧特征 + 检测范围 + 实测样本 + 虚拟线程工具差异 + "先分类再定级" 10

**16. 线程创建方式怎么选？平台线程、池、虚拟线程、结构化并发的边界。【P6】**
- 高分回答：因为**"要不要自己 new Thread"取决于任务数量、阻塞性质与生命周期约束**，按四问切：**① 数量少、生命周期明确、要精细控制** → 平台线程（`new Thread(runnable)` / `Thread.Builder.OfPlatform`），但生产里几乎总应交给池；**② 复用/限流/统一管理** → 显式 `ThreadPoolExecutor`（有界队列、具名 threadFactory、明确拒绝策略，《线程池》第 11 题）；**③ 海量阻塞 I/O、thread-per-request** → JDK 21 虚拟线程 `Executors.newVirtualThreadPerTaskExecutor()`，**不池化**、每任务一线程，配 `Semaphore`/连接池做下游限流（JEP 444）；**④ 一组子任务共生死、要统一取消/失败传播** → 结构化并发 `StructuredTaskScope`（JEP 453 首预览、JEP 505 在 25 仍预览）或 `CompletableFuture` 编排（《虚拟线程与结构化并发》第 16 题）。实测（⑥ 段）四种经典方式都在 JDK 11 跑通；虚拟线程/结构化并发因沙盒只有 JDK 11，按"未验证的代码不进文档"只以 JEP 编号与语义描述给出。边界：**CPU 密集不要指望虚拟线程提速**（《虚拟线程与结构化并发》第 4 题）；结构化并发截至 JDK 25 仍是预览、不进生产基线；`Executors.newFixedThreadPool` 的无界队列与 OOM 风险见《线程池》第 17 题；虚拟线程**恒为 daemon、优先级固定 NORMAL**（第 7 题）。反直觉点：**"用哪种创建方式"的答案通常不是 API 选择，而是"限流与生命周期由谁负责"**——池化自带队列与拒绝策略，虚拟线程把这些责任显式交还给 `Semaphore`/连接池，结构化并发则把取消收进词法作用域；能答到责任归属，才不算在背 `Executors` 工厂方法。
- 评分：❌ 只答"用线程池" 3 / ⭕ 能列四类、说清虚拟线程不池化 6 / ✅ 四问维度 + JEP 版本 + 限流责任 + 实测边界 + "责任归属非 API 选择" 10

**17. 虚拟线程/pin 语境下，`wait`/`sleep`/`synchronized` 的旧经验哪些要改？【P7】**
- 高分回答：因为**虚拟线程把"阻塞"从"占着 OS 线程"变成"卸载载体"**，四条旧经验要改口径：**① `Thread.sleep`/阻塞 I/O/`LockSupport.park`** 在虚拟线程上是 **unmount**（JEP 444：park 释放底层平台线程），不再消耗稀缺的 OS 线程；**② `synchronized` 内阻塞** 在 JDK 21–23 会 **pin** 虚拟线程到载体（JEP 491 原文："it tracks which platform thread holds the monitor, not which virtual thread"），**JEP 491（JDK 24）消除这一 pin**，所以"虚拟线程里必须换 ReentrantLock"是过期经验；**③ 线程状态语义** —— 虚拟线程仍报 `WAITING`/`TIMED_WAITING` 等，但 `jstack` 不显示，需 `jcmd Thread.dump_to_file` / JSON 线程 dump；JEP 491 后残留 pin 走 JFR `jdk.VirtualThreadPinned`（25 默认 20ms 阈值）；**④ 创建方式** —— `Thread.ofVirtual()` / `startVirtualThread()` / `newVirtualThreadPerTaskExecutor()`（JEP 444 正式 API），且不池化、恒 daemon、优先级固定（第 7 题）。实测（本例 JDK 11）只覆盖平台线程六态与 wait/sleep，虚拟线程专属行为按 JEP 编号给出、不贴未验证代码。边界：JEP 491 消除的是 **monitor 所有权导致的 pin**，`native`/FFM 帧、类初始化、Linux 文件 I/O 等残留 pin 另有边界（《虚拟线程与结构化并发》第 6 题）；虚拟线程不是让锁竞争消失，临界区仍需同步。反直觉点：**"虚拟线程 + synchronized" 在 JDK 21 曾是最容易踩的组合，到 JDK 24 却不再是问题**——同一段代码的性能结论跨三个版本就翻转；判 P7+ 的不是记住"要换锁"，而是能说出 JEP 491 消除了什么、残留什么、以及诊断从 `-Djdk.tracePinnedThreads` 迁到 JFR 事件的时间线。
- 评分：❌ 只答"虚拟线程不 pin" 3 / ⭕ 知 unmount/pin、说清 JEP 491 6 / ✅ 四条旧经验 + JEP 444/491 原文 + 工具链迁移 + 残留 pin 边界 + 沙盒诚实性 + "结论跨版本翻转" 10

### 第五层：开放深潜【P7+ 区分度】

**18. 把线程体系的版本演进串成一条线，标出 JEP 与形态。【P7】**
- 高分回答：**因为六态与 monitor 三区模型从 JDK 5 到 21 未变、演进只发生在承载方式与协作层，所以**版本线要按"内核 → 弃用 → JUC → 虚拟线程 → pin/作用域收口"串：主线是「**JDK 1.0 立 Thread/monitor → 1.2 弃用强制控制 → 5 立 JUC 与状态枚举 → 19–21 虚拟线程 → 24/25 收口 pin 与作用域**」：**JDK 1.0** `Thread`、`synchronized`/monitor、`wait`/`notify`/`sleep`/`join`/daemon；**JDK 1.2** `ThreadLocal`/`InheritableThreadLocal`、TCCL、`stop`/`suspend`/`resume` 标 `@Deprecated(since="1.2")`（实测 ⑧ 段）；**JDK 5（JSR-166）** `Thread.State` 枚举与 `getState()`、JUC（AQS/ReentrantLock/Condition/原子类/线程池/并发集合）、`Future`/`Callable`；**JDK 8** `CompletableFuture`/`LongAdder`/`StampedLock`、lambda 让 `Runnable` 更轻；**JDK 9** 模块化、`Thread.onSpinWait()`、`StackWalker`（JEP 259，与本线无关）；**JDK 18** `stop()` 标 forRemoval；**JDK 19 / 20（JEP 425 / 436）** 虚拟线程**预览**，`Thread.Builder` API 出现；**JDK 21（JEP 444）** 虚拟线程**正式**，`Thread.ofVirtual()`/`startVirtualThread()`/`isVirtual()`、`newVirtualThreadPerTaskExecutor()`、`jcmd Thread.dump_to_file` 转正，结构化并发 JEP 453 首预览、ScopedValue JEP 446 首预览；**JDK 23** 移除 `Thread.suspend`/`resume` 与 `ThreadGroup.suspend`/`resume`/`stop`（Oracle Removed APIs 清单、JDK-8320532）；**JDK 24（JEP 491）** 消除 synchronized pin；**JDK 25（JEP 506）** ScopedValue 正式（`orElse` 不再收 null），结构化并发 JEP 505 仍预览；**JDK 26（JDK-8368226，b17）** 移除 `Thread.stop()`。边界：`Thread.State` 六态从 JDK 5 到 21 **未变**（虚拟线程复用同一枚举）；`Object.wait`/`notify` 语义自 JLS 17.2 起未结构性重写，新增的是 `Condition`/`LockSupport` 等替代层；JEP 155 是 JDK 8 并发增强 umbrella，别把 `CompletableFuture` 一对一挂它。反直觉点：**演进了二十多年，`wait`/`sleep`/六态这套"状态 + monitor 三区"模型几乎原封不动**——变的全在**承载方式**（平台线程 → 池化 → 虚拟线程）与**协作层**（Condition、AQS、结构化并发、ScopedValue）；能按"哪次改动落在哪个类/规范条款"串版本线，比按发布年份背新 API 更能判 P7+。
- 评分：❌ 只答 JDK 5/21 3 / ⭕ 知六七个节点、分清形态 6 / ✅ 完整演进线 + JEP/issue 编号 + 六态未变 + JEP 155 umbrella 口径 + 承载方式主线 + "内核未重写" 10

**19. 把本指南与 synchronized、AQS、死锁、线程池、JMM、ThreadLocal、CAS、虚拟线程串成体系。【P7】**
- 高分回答：主线是「**一个线程的状态，由它等的那种资源决定**」：① **《synchronized》** —— `BLOCKED`/`_WaitSet` 的全部语义来自 `ObjectMonitor` 的 `_owner`/`_EntryList`/`_cxq`/`_WaitSet` 三区，Mark Word 锁升级决定 "Owner 怎么记"，monitor 锁规则给 hb 凭据（第 4、11 题）；偏向锁 15 禁用/18 obsolete 移除与本线独立。② **《AQS》** —— `WAITING (parking)` 来自 CLH 变体队列 + `LockSupport.park`，`ConditionObject` 的条件队列是 WaitSet 的多队列版；JDK 14 的 JDK-8229442 重写 `Node`/`status` 但不改 park 分野（第 8、10 题）。③ **《死锁》** —— Coffman 四条件里"占有且等待"在状态上就是 `BLOCKED`/`WAITING` 的环；monitor 环与 ownable synchronizers 环由 `ThreadMXBean` 分别检测，`StampedLock` 不在其内；《死锁》第 9 题的线程饥饿死锁表现为池内 `WAITING`。④ **《线程池》** —— worker 复用与 `getTask` 的 `WAITING` 是正常空闲态，`ctl` 高低 29/3 位决定状态机，`shutdownNow` 最终落到 `interrupt()`（第 6、15 题）。⑤ **《JMM》** —— `Thread.start()`/`join()`、monitor 锁、volatile、传递性四条规则给线程间顺序（第 11 题）。⑥ **《ThreadLocal》** —— 上下文挂在 `Thread.threadLocals` 上，池化复用导致串号；虚拟线程不池化但放大每线程 Map 成本；`HoldCounter` 用 ThreadLocal 拆散热点避伪共享。⑦ **《CAS 与原子类》** —— `LockSupport` 与 `AtomicInteger`/VarHandle 同属 JDK 5/9 的并发底座，`Thread.onSpinWait()` 与自旋退避同源；`@Contended` 用于共享热点字段而非 ThreadLocal 持有的计数。⑧ **《虚拟线程与结构化并发》** —— JEP 444 让 park 卸载、JEP 491 消 pin、JEP 505 把取消收进作用域（第 17 题）。统一取舍：**本指南管"线程在等什么、谁唤醒它、放不放锁"，其余指南管"锁怎么实现、队列怎么排、内存可见性怎么建立、上下文与载体从哪来"**。反直觉点：**`getState()` 是整套体系的交叉点，却是最不适合直接下结论的指标**——同一个 `WAITING` 可以来自 ObjectMonitor、AQS、CountDownLatch、LockSupport 或线程池空闲，分野全在另外八份指南里；能指出"状态只是投影、归因要看栈帧与队列归属"，才是 P7+ 的体系视角。
- 评分：❌ 只列知识点名字 3 / ⭕ 能串四五条、说清状态归因 6 / ✅ 八点联动 + 统一取舍 + 三队列/CLH/hb/ctl 硬联动 + 检测范围边界 + "状态只是投影" 10

**20. 举出 4 个常见"张冠李戴"，并给出判据与设计口径。【P7】**
- 高分回答：按"**规范条款 + 版本 + 实现坐标 + 语义**"四元组做统一判据，四类最典型：① **状态错配** —— "BLOCKED 是所有阻塞"（只等 monitor）、"WAITING 一定是 Object.wait"（还可能是 park/join/latch）、"RUNNABLE 一定在 CPU 上"（可能等 I/O）、"WAITING 醒来直接运行"（要先抢 monitor）；判据是核 `Thread.State` Javadoc 与栈帧（第 1、8 题）。② **锁语义错配** —— "sleep 释放锁"（实测 ② 段 `BLOCKED / 已进临界区=false`）、"notify 会释放锁"（不释放，等待者先 BLOCKED）、"wait 不用 synchronized"（`IllegalMonitorStateException`）、"if 够用"（虚假唤醒）；判据是回 JLS 17.2 与 monitor 三区模型。③ **版本/形态错配** —— "虚拟线程 JDK 21 是预览"（JEP 444 正式，425/436 才是预览）、"虚拟线程必须换 ReentrantLock 免 pin"（JEP 491 在 24 消除）、"结构化并发已转正"（JEP 505 在 25 仍预览）、"stop 是 JDK 5 弃用"（实测 `@Deprecated(since=1.2)`）；判据是核 JEP History/Status 与 `@Deprecated.since()`。④ **同版误并** —— 把 JEP 259 StackWalker、JEP 155 的 `CompletableFuture`、JDK 14 AQS 重写都算进"线程生命周期的演进"（同期/同 umbrella 但不同组件）；判据是"改动是否落在 `Thread`/`ObjectMonitor`/`Thread.State` 或 JLS 17.2 上"。设计口径：**状态台账（版本/坐标）+ 等待通知四约束 + 协作式取消（interrupt + finally）+ 显式限流与作用域 + 工具链按状态分类**，五条写进规约再谈性能。边界：判据带数据截止口径（截至 JDK 26 的 stop 移除）；`Thread.State` 六态 JDK 5→21 未变。反直觉点：**这四类错误没有一类是"API 用错"，全是"状态语义、锁语义、版本形态、组件归属记混"**——面试官追问 wait/sleep 时真正照妖的从来不是能不能背五维表，而是能不能把 `BLOCKED`/`WAITING` 钉到具体队列、把异常钉到具体 JLS 条款；能给出"核 Javadoc/JEP History + 回实现坐标 + 看栈帧"这套可复用判据，比纠正四个具体结论更值钱。
- 评分：❌ 只纠一两例 3 / ⭕ 列三四类、说清判据 6 / ✅ 四类 + 四元组判据 + JLS/JEP 出处 + 实测反例 + 设计五口径 + 数据截止 + "错在语义非 API" 10

## 三、面试打分记录表（满分 200）

| 层 | # | 题目 | 目标档 | 得分(0-10) | 备注 |
| --- | --- | --- | --- | --- | --- |
| 概念 | 1 | Thread.State 六态 | P5 |  |  |
| 概念 | 2 | 四种创建方式与 start/run | P5 |  |  |
| 概念 | 3 | wait / sleep 五维对比 | P5 |  |  |
| 机制 | 4 | monitor 三区与 wait 前提 | P6 |  |  |
| 机制 | 5 | notify/notifyAll 与 while | P6 |  |  |
| 机制 | 6 | interrupt 与中断标志 | P6 |  |  |
| 机制 | 7 | join/yield/daemon/优先级 | P6 |  |  |
| 底层 | 8 | BLOCKED vs WAITING 分野 | P7 |  |  |
| 底层 | 9 | LockSupport permit 与循环 | P7 |  |  |
| 底层 | 10 | Condition vs Object.wait | P7 |  |  |
| 底层 | 11 | JMM happens-before 凭据 | P7 |  |  |
| 底层 | 12 | stop/suspend 弃用归因 | P7 |  |  |
| 实战 | 13 | 综合代码六问 | P7 |  |  |
| 实战 | 14 | 等待通知范式四约束 | P6 |  |  |
| 实战 | 15 | 按状态排查假死 | P7 |  |  |
| 实战 | 16 | 线程创建方式选型 | P6 |  |  |
| 实战 | 17 | 虚拟线程/pin 旧经验 | P7 |  |  |
| 开放 | 18 | 版本演进与 JEP | P7 |  |  |
| 开放 | 19 | 体系联动 | P7 |  |  |
| 开放 | 20 | 四类张冠李戴与判据 | P7 |  |  |
| **合计** |  |  |  | **/200** |  |

**关键拉分项**：第 4、5、8、9、13、19 题——最能区分"会背状态名"和"懂三区模型、permit 循环、状态归因与体系划界"。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| RUNNABLE 表示正在 CPU 上运行 | ❌ 合并 OS 就绪与运行两态；等 I/O 时 JVM 仍可能报 RUNNABLE |
| BLOCKED 是所有阻塞 | ❌ 只表示等 monitor 锁（_EntryList/_cxq）；等 I/O、park 都不算 |
| WAITING 一定是 Object.wait | ❌ 还可能是 join、LockSupport.park、CountDownLatch.await；必须看栈帧 |
| wait 醒来后直接继续运行 | ❌ 先回 EntryList 重抢 monitor；醒来到拿锁之间条件可能被改 |
| Thread.State 是 JDK 1.0 的 | ❌ JDK 5 才引入枚举与 getState()；六态到 JDK 21 未变 |
| start() 可以调多次 | ❌ 唯一 NEW→RUNNABLE 入口，二次调用抛 IllegalThreadStateException |
| 直接调 run() 也算开了线程 | ❌ 只是当前线程里一次普通方法调用 |
| Callable 能直接传给 new Thread | ❌ Thread 构造器只收 Runnable；Callable 需 FutureTask/Callable+ExecutorService |
| sleep 释放锁 | ❌ 不释放任何锁；实测持锁期间竞争者 BLOCKED |
| wait 不必在 synchronized 内 | ❌ 未持 monitor 抛 IllegalMonitorStateException；notify/notifyAll 同样要求 |
| notify 会释放锁 | ❌ 只把 WaitSet 节点移到 EntryList；notify 线程仍持锁 |
| if 检查条件就够 | ❌ 必须 while：虚假唤醒、条件被改回、notifyAll 惊群；wait(long) 还要重算 remaining |
| notify 总比 notifyAll 好 | ❌ 多条件等待集里 notify 可能唤醒同类导致信号丢失；Condition 可精准 signal |
| interrupt() 强制杀线程 | ❌ 协作式取消：置标志 + 可中断点抛 InterruptedException |
| 抛 InterruptedException 时标志还在 | ❌ 抛 IE 前 JDK 已清除标志；catch 里要么上抛要么 Thread.currentThread().interrupt() 恢复 |
| Thread.interrupted() 不清标志 | ❌ 静态方法读并清除当前线程标志；isInterrupted() 才不清 |
| yield() 保证让出 CPU / 释放锁 | ❌ 只是调度提示，不释放锁、不保证真让出；优先级同理只是提示 |
| setDaemon 可在 start 后设 | ❌ 必须 start 前；只剩守护线程时 JVM 退出，其 finally 不保证执行 |
| park 一定等到 unpark 才返回 | ❌ permit 一次性（先 unpark 不丢信号），但允许无理由返回/中断返回，必须条件循环 |
| WAITING (parking) 与 monitor 有关 | ❌ 属 AQS/LockSupport 队列；findDeadlockedThreads 覆盖 monitor 与 ownable synchronizers 环 |
| Condition 是"更好用的 wait" | ❌ 把等待队列粒度从对象挪到锁实例，可每锁多 Condition、signal 精准唤醒 |
| join 只是"等它跑完" | ❌ 还是 JMM 明文的 happens-before 规则；Thread.start() 规则只保证启动前的写 |
| stop/suspend 是 JDK 5 弃用 | ❌ @Deprecated(since=1.2)；suspend/resume 于 JDK 23 移除、stop() 于 JDK 20 改抛 UOE 并在 JDK 26(JDK-8368226) 移除、stop(Throwable) 于 JDK 11 移除 |
| suspend/resume 至今还在 JDK 里 | ❌ Oracle Java SE 23 Removed APIs 明列二者及 ThreadGroup 同名方法已移除 |
| stop 不安全只是"笼统危险" | ❌ 强行解锁破坏不变量 + suspend 挂起不释放锁；替代是协作式取消 |
| 虚拟线程 JDK 21 是预览 | ❌ JEP 425(19)/436(20) 预览、JEP 444(21) 正式 |
| 虚拟线程里必须换 ReentrantLock 免 pin | ❌ JEP 491(JDK 24) 消除 synchronized pin；native/FFM、类初始化等仍有残留 pin |
| jstack 能看虚拟线程 | ❌ 需 jcmd Thread.dump_to_file / JSON 线程 dump；pin 诊断走 JFR jdk.VirtualThreadPinned |
| JEP 259 StackWalker 属于线程演进 | ❌ JDK 9 的独立 API；JEP 155 是 JDK 8 并发 umbrella，不与 Thread.State 一对一 |

---

> 考察逻辑：这是"等什么 + 谁唤醒 + 放不放锁"的题，**第一原理**是线程状态只是"它在等什么"的对外投影——BLOCKED 等 monitor、WAITING/TIMED_WAITING 等通知/时间/park 许可、RUNNABLE 含 OS 就绪与运行两态；而 wait/sleep/join/park 的差别全在是否释放已持有的 monitor、由谁唤醒、是否响应中断。抓住三问，六态、三队列、四种创建方式与协作式取消就是同一张图。
> 六态与转移 → 四创建方式与 start/run → wait/sleep 五维 → monitor 三区与 lost wakeup → notifyAll 与 while → 中断标志 → join/yield/daemon/优先级 → BLOCKED vs WAITING 分野 → permit 与循环 park → Condition 对照 → JMM hb 凭据 → stop/suspend 弃用 → 综合代码六问 → 等待通知四约束 → 按状态排查 → 创建方式选型 → pin 旧经验 → 版本演进 → 八指南体系联动 → 四类张冠李戴判据。
> 最能照妖的是 RUNNABLE 含就绪与运行两态、BLOCKED 只等 monitor、WAITING 要看栈帧才知等什么、sleep 不释放锁而 wait 释放、抛 InterruptedException 时标志已被清除、notify 不释放锁、park 必须条件循环、join 是 happens-before 规则——讲通就是 P6+；再能讲清三队列与 AQS CLH 的分野、permit 的一次性语义、JEP 444/491/505 的版本收口、"getState 只是投影、归因要看队列归属"的体系划界，就是 P7+ 架构视角。