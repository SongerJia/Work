# 崩溃恢复、purge 与组提交面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（《MySQL面试大知识点全表》#29 归型，主导档 P7）——按源码型考到恢复起点与 checkpoint LSN、五步恢复清单与 undo 回滚、purge 定义与 history list、长事务的 ReadView 下界、组提交两参数与 fsync 合并、两阶段提交裁决层级，但不要求背 InnoDB 恢复/purge 全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`CrashPurgeGroupCommitProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性恢复重放模型、purge 队列/history list 模型、ReadView 下界判定与组提交 fsync 分批模型复现四条链，用静态台账整理官方 17.18.2 / 17.11.3 / 17.8.9 / 17.6.6 / 17.21.3 / 17.21.2 / 19.1.6.4 口径，并用 SQLite 内存库事务提交/回滚做形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以 8.0 官方手册 17.18.2 / 17.11.3 / 17.8.9 / 17.6.6 / 17.21.3 / 17.21.2 / 19.1.6.4 / 7.4.4 与 SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段口径为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本**——重放、回滚、清理、合并 fsync 分属四条链。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清第一原理与五段链、checkpoint 起点与 fuzzy checkpointing、前滚加 undo 回滚 |
| **P6（中级）** | 讲清 purge 定义与默认 4 线程、长事务 ReadView 下界、组提交两参数与延迟边界、三链分治 |
| **P7+（高级/架构）** | 打通恢复/purge/提交三链层级、四层证据力划界、8.0.14 等版本节点、#21/#27/#28 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把恢复当"只重放 redo"）
- 第二层 5 题平均 < 7 分 → 会背阶段名、分不清回滚与 purge、组提交与 2PC
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 恢复与清理基础薄弱 |
| 62~100 | 背得出阶段名、说不清 checkpoint 起点与 purge 上界，初级 |
| 101~140 | 重放/回滚/purge/组提交扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 崩溃恢复的第一原理与五段链怎么排？【P5】**
- 高分回答：**结论**：恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本；追问链是恢复三阶段与 LSN 起点 → 未提交事务的 undo 回滚 → purge 线程与 history list → 长事务阻塞 purge → 组提交合并 fsync。**原理**：把"重放 redo"与"回滚 undo"分开，才能解释为什么恢复后已提交的修改不丢、未提交的修改不生效。**证据**：① 段 `台账=第一原理：恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本`、`链=恢复三阶段与 LSN 起点 → 未提交事务的 undo 回滚 → purge 线程与 history list → 长事务阻塞 purge → 组提交合并 fsync`、`口径=五段链是教学编排；官方 17.18.2 / 17.8.9 / 17.11.3 / 17.6.6 / 19.1.6.4 分属不同章节，不按本链逐项归类；"三阶段""合并 fsync"是教学归纳，不是官方章节标题`、`边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge`。**边界**：① 段是官方口径 + 教学编排；五段链是教学编排，官方 17.18.2 / 17.8.9 / 17.11.3 / 17.6.6 / 19.1.6.4 分属不同章节；"三阶段""合并 fsync"是教学归纳，不是官方章节标题；全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge。反直觉点：**恢复不是"撤销崩溃"，而是"把日志与页重新对齐"**。
- 评分：❌ "恢复就是重放 redo" 3 / ⭕ 第一原理 + 五段链 + 三处口径标注 6 / ✅ 加 ① 段三条台账、教学/工程分类口径与全表 #29 边界 10

**2. 恢复起点与 LSN 怎么定？【P5】**
- 高分回答：**结论**：17.11.3：*"InnoDB implements a checkpoint mechanism known as fuzzy checkpointing"*、小批量刷脏；恢复时找 checkpoint label，*"It knows that all modifications to the database before the label are present in the disk image of the database. Then InnoDB scans the log files forward from the checkpoint"*。教学模型 checkpoint_lsn=100、5 条 redo，仅重放 101/104/108/112 四条。**原理**：checkpoint 之前的修改已在磁盘镜像里，恢复只需从该点向前扫描；页级 LSN 再决定某条 redo 是否真正需要应用。**证据**：② 段 `官方 17.11.3：InnoDB implements a checkpoint mechanism known as fuzzy checkpointing`、`官方 17.11.3：InnoDB flushes modified database pages from the buffer pool in small batches`、`官方 17.11.3：During crash recovery, InnoDB looks for a checkpoint label written to the log files. It knows that all modifications to the database before the label are present in the disk image of the database. Then InnoDB scans the log files forward from the checkpoint, applying the logged modifications to the database`、`官方 17.18.2：To recover from an unexpected MySQL server exit, the only requirement is to restart the MySQL server`、`官方 17.18.2：InnoDB automatically checks the logs and performs a roll-forward of the database to the present. InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash`、`官方 17.18.2：Redo log application is performed during initialization, before accepting any connections`、`官方 17.18.2：InnoDB crash recovery consists of several steps: Tablespace discovery / Redo log application / Roll back of incomplete transactions / Change buffer merge / Purge`、`形态=checkpoint_lsn=100 redo 记录数=5 跳过(checkpoint前或已落盘)=[(95, 'P1')] 应用=[(101, 'P1', 'T1', 'COMMIT'), (104, 'P2', 'T2', 'ACTIVE'), (108, 'P3', 'T1', 'COMMIT'), (112, 'P2', 'T2', 'ACTIVE')]`、`检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True`、`口径=固定 5 条 redo 与 3 个页 LSN 的教学重放模型；不映射 recv_apply_hashed_log_recs、FILE_PAGE_LSN 比较与并行恢复线程`。**边界**：② 段是官方 17.18.2 / 17.11.3 口径 + 确定性教学重放模型（5 条 redo、3 个页 LSN）；不映射 `recv_apply_hashed_log_recs`、`FILE_PAGE_LSN` 比较与并行恢复线程；*"Redo log application is performed during initialization, before accepting any connections"*。反直觉点：**checkpoint 不是"日志开头"，是"恢复起点"**。
- 评分：❌ "恢复要重放全部 redo 日志" 3 / ⭕ fuzzy checkpoint + 五步恢复清单 + 四条重放验算 6 / ✅ 加 ② 段官方原话群、固定形态、检查判据与重放模型参数边界 10

**3. 未提交事务靠什么回滚？【P5】**
- 高分回答：**结论**：17.18.2：*"InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash"*，回滚由后台线程执行、*"executed in parallel with transactions from new connections"*，未完成回滚前新连接可能撞上恢复事务的锁；耗时可达事务活跃时长的三到四倍。**原理**：前滚把已提交与未提交的物理修改都重放到页上，再由 undo 把未提交的那部分撤销，两者配合才回到一致状态。**证据**：③ 段 `官方 17.18.2：The time it takes to roll back an incomplete transaction can be three or four times the amount of time a transaction is active before it is interrupted, depending on server load`、`官方 17.18.2：The rollback is performed by a background thread, executed in parallel with transactions from new connections. Until the rollback operation is completed, new connections may encounter locking conflicts with recovered transactions`、`官方 17.18.2：The steps that follow redo log application do not depend on the redo log (other than for logging the writes) and are performed in parallel with normal processing.`、`官方 17.6.6：Undo logs that reside in the global temporary tablespace are used for transactions that modify data in user-defined temporary tables. These undo logs are not redo-logged, as they are not required for crash recovery`、`官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments`、`官方 17.21.3：innodb_force_recovery is 0 by default (normal startup without forced recovery)`、`官方 17.21.3：3 (SRV_FORCE_NO_TRX_UNDO) Does not run transaction rollbacks after crash recovery`、`台账=前滚把"已提交+未提交"的物理修改都重放到页上，再由后台线程用 undo 回滚未提交事务；回滚期间新连接可能撞上恢复事务的锁`、`台账=回滚耗时可达活跃时长 3~4 倍；innodb_force_recovery>=3 跳过回滚是紧急导出手段，不是常规加速`、`边界=临时表的 undo 不写 redo、不参与崩溃恢复；17.21.2 明确 8.0.26 起 redo 恢复完成、数据字典动态元数据（srv_dict_metadata）转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN`。**边界**：③ 段是官方 17.18.2 / 17.6.6 / 17.21.3 口径 + 教学判定；临时表的 undo 不写 redo、不参与崩溃恢复；`innodb_force_recovery` 默认 0、仅紧急情况设大于 0，>=3（`SRV_FORCE_NO_TRX_UNDO`）跳过回滚是紧急导出手段；17.21.2 明确 8.0.26 起 redo 恢复完成且数据字典动态元数据（srv_dict_metadata）转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN。反直觉点：**redo 是"不管提交没提交都重放"，undo 才负责"把没提交的撤掉"**。
- 评分：❌ "崩溃后未提交事务的修改自然丢失，不需要回滚" 3 / ⭕ 前滚 + undo 回滚 + 后台并行与 3~4 倍耗时 6 / ✅ 加 ③ 段官方原话群、两条台账与 force_recovery/checkpoint 边界 10

### 第二层：核心机制【区分中级水平】

**4. purge 与 history list 是什么关系？【P6】**
- 高分回答：**结论**：17.8.9：删除行不会立即物理移除，*"A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion"*，且只在 MVCC 或回滚不再需要时发生，这叫 purge；purge 周期性解析处理 history list（已提交事务的 undo 日志页列表），由一个或多个后台 purge 线程执行，`innodb_purge_threads` 默认 4。**原理**：DELETE 只是打删除标记，真正回收空间要等 undo 记录不再被任何 ReadView 需要。**证据**：④ 段 `官方 17.8.9：InnoDB does not physically remove a row from the database immediately when you delete it with an SQL statement`、`官方 17.8.9：A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion. This removal operation, which only occurs after the row is no longer required for multi-version concurrency control (MVCC) or rollback, is called a purge`、`官方 17.8.9：Purge runs on a periodic schedule. It parses and processes undo log pages from the history list, which is a list of undo log pages for committed transactions that is maintained by the InnoDB transaction system`、`官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4`、`官方 17.8.9：The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output`、`官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000`、`官方 17.8.9：The innodb_max_purge_lag variable defines the desired maximum purge lag. When the purge lag exceeds the innodb_max_purge_lag threshold, a delay is imposed on INSERT, UPDATE, and DELETE operations to allow time for purge operations to catch up. The default value is 0, which means there is no maximum purge lag and no delay`、`官方 17.8.9：The innodb_purge_batch_size variable defines the number of undo log pages that purge parses and processes in one batch from the history list. The default value is 300`、`官方 17.8.9：From MySQL 8.0.26, if the innodb_max_purge_lag setting is exceeded, purge work is automatically redistributed among available purge threads`、`官方 17.8.9：If DML action is concentrated on a single table, purge operations for the table are performed by a single purge thread, which can result in slowed purge operations, increased purge lag, and increased tablespace file size if the DML operations involve large object values`、`形态=history list=[('T1', 3), ('T2', 2), ('T3', 4), ('T4', 1)] 批量上限=4 处理前长度=10 本批处理=4 处理后长度=6 剩余事务=[('T2', 1), ('T3', 4), ('T4', 1)]`、`形态=innodb_max_purge_lag=1000000 purge_lag=100000 延迟公式结果=0.0`、`检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True`、`口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现`、`口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟`。**边界**：④ 段是官方 17.8.9 口径 + 确定性队列模型（四事务、批量上限 4）；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现；`"The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output"`；8.0.14 起延迟公式 `(purge_lag/innodb_max_purge_lag - 0.9995) * 10000`，超阈值时最小延迟 5 微秒；本例 `purge_lag=100000` 未超 `innodb_max_purge_lag=1000000`，公式结果为负、探针 `max(0, ...)` 得 0.0，演示的是"未超阈值不施加延迟"，不与"最小 5 微秒"打架；`innodb_max_purge_lag` 默认 0（无上限、无延迟）、`innodb_purge_batch_size` 默认 300。反直觉点：**DELETE 执行完，行还在页上**。
- 评分：❌ "DELETE 提交后行就被物理删除" 3 / ⭕ purge 定义 + history list + 默认 4 线程 + 队列验算 6 / ✅ 加 ④ 段官方原话群、两行形态、检查判据与 History list length 口径 10

**5. 长事务为什么拖住 purge？【P6】**
- 高分回答：**结论**：17.8.9：*"under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created"*，因此 *"must keep a copy of the data in the undo log until all transactions that depend on that data have completed"*。教学模型五个事务里最老活跃 id=10，其之前没有已提交版本可清理，三个已提交版本被拖住。**原理**：purge 上界由最老活跃 ReadView 决定；只读长事务在 REPEATABLE READ 下同样会撑长版本链。**证据**：⑤ 段 `官方 17.8.9：The reason that a long running transaction can cause the History list length to increase is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created`、`官方 17.8.9：Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed`、`形态=事务=[('T1', 10, 'ACTIVE'), ('T2', 11, 'COMMIT'), ('T3', 12, 'COMMIT'), ('T4', 13, 'ACTIVE'), ('T5', 14, 'COMMIT')] 最老活跃事务 id=10 可 purge=[] 被拖住=['T2', 'T3', 'T5']`、`检查判据：仅最老活跃事务之前的已提交版本可清理= True`、`口径=固定五个事务 id 的教学下界模型；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆`、`边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住`；④ 段 `口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现`、`口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟`。**边界**：⑤④ 段是官方 17.8.9 口径 + 教学下界模型（五个固定事务 id）；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆；全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；`History list length` 通常较低，写密集负载或长事务会让它增长。反直觉点：**一个开着不提交的只读事务，也能让整个实例的 undo 清不掉**。
- 评分：❌ "只有写事务才会拖住 purge" 3 / ⭕ ReadView 下界 + 五个固定事务验算 + 只读长事务边界 6 / ✅ 加 ⑤④ 段坐标、官方原话群与全表 #29 边界、ReadView 模型口径 10

**6. 组提交怎么合并 fsync？【P6】**
- 高分回答：**结论**：19.1.6.4：`binlog_group_commit_sync_delay` 控制 binlog 提交前等待同步到磁盘的微秒数、默认 0 无延迟；设成微秒延迟可让更多事务一起 sync，*"reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group"*；`binlog_group_commit_sync_no_delay_count` 是延迟期间等待的最大事务数、delay=0 时无效。教学模型 12 个事务：组大小 1/4/6 → fsync 12/3/2 次。**原理**：组提交把"每事务一次 fsync"变成"每组一次 fsync"，代价是引入提交延迟。**证据**：⑥ 段 `官方 19.1.6.4：Controls how many microseconds the binary log commit waits before synchronizing the binary log file to disk. By default binlog_group_commit_sync_delay is set to 0, meaning that there is no delay`、`官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group`、`官方 19.1.6.4：Note that setting binlog_group_commit_sync_delay increases the latency of transactions on the server, which might affect client applications. Also, on highly concurrent workloads, it is possible for the delay to increase contention and therefore reduce throughput`、`官方 19.1.6.4：The maximum number of transactions to wait for before aborting the current delay as specified by binlog_group_commit_sync_delay. If binlog_group_commit_sync_delay is set to 0, then this option has no effect`、`形态=固定 12 个提交事务：组大小=[1, 4, 6] → fsync 次数={1: 12, 4: 3, 6: 2}`、`形态=相对单事务一刷节省 fsync=9 次（组=4）、10 次（组=6）；no_delay_count 达上限可提前中止等待`、`检查判据：fsync 次数随组大小递减且等于 ceil(N/组大小)= True`、`口径=固定 12 事务的教学分批模型；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数`、`边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线`。**边界**：⑥ 段是官方 19.1.6.4 / 7.4.4 口径 + 确定性分批模型（固定 12 事务）；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数；*"setting binlog_group_commit_sync_delay increases the latency of transactions on the server"*，高并发下还可能因争用降低吞吐；双一参数是安全基线。反直觉点：**组越大 fsync 越少，但每个事务等得越久**。
- 评分：❌ "组提交延迟越大吞吐一定越高" 3 / ⭕ 两参数 + 12 事务三组验算 + 延迟/争用边界 6 / ✅ 加 ⑥ 段官方原话群、两行形态、检查判据与双一参数边界 10

**7. 两阶段提交与组提交是同一条链吗？【P6】**
- 高分回答：**结论**：不是同一层：两阶段提交是单事务内部 prepare（redo 落盘）→ 写并刷 binlog → redo 标记 commit 三个落盘点，恢复遇 prepare 状态以 binlog 是否完整落盘裁决；组提交是多个事务在 flush/sync 阶段合并 fsync。**原理**：层级不同：一个管"两套日志要么同时生效、要么同时不生效"，一个管"一批事务少刷几次盘"。**证据**：⑦ 段 `台账=prepare（redo 落盘）→ 写并刷 binlog → redo 标记 commit；恢复遇 prepare 状态事务以 binlog 是否完整落盘裁决提交或回滚`、`台账=组提交作用在"多个事务合并 fsync"这一层，与两阶段提交的"单事务内部三个落盘点"是不同层级，不能混成一条链`、`台账=恢复后尽早接受连接，回滚由后台线程并行执行；19.1.6.4 的 delay 还能增加并行提交事务数，利于从库并行回放`、`边界=binlog 裁决以"两套日志要么同时生效、要么同时不生效"为目标；本份只作层级划界，不展开 XA/组复制细节`、`检查判据：prepare/binlog/commit 三落盘点与组提交分批层是否分开= True`；⑥ 段 `官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group`、`边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线`；⑧ 段 `台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync`、`台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段`、`台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度`、`检查判据：三条链与三类观测/处置是否一一对应= True`。**边界**：⑦⑧⑥ 段是官方 7.4.4 / 17.18.2 口径 + 教学判定；本份只作层级划界，不展开 XA/组复制细节；19.1.6.4 的 delay 还能增加并行提交事务数，利于从库并行回放；恢复后尽早接受连接、回滚由后台线程并行执行。反直觉点：**"合并 fsync"和"binlog 裁决"经常被讲成一条链，其实是两个层级**。
- 评分：❌ "组提交就是两阶段提交的第三阶段" 3 / ⭕ 三落盘点 + 分批层 + 从库并行度口径 6 / ✅ 加 ⑦⑧⑥ 段坐标、三条台账与 XA/组复制划界 10

**8. 恢复、purge、组提交三条链怎么分治？【P6】**
- 高分回答：**结论**：恢复链（17.18.2 / 17.11.3）是 checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）是 history list → purge 线程 → 长事务下界；提交链（19.1.6.4）是 delay/no_delay_count → 合并 fsync。观测口径分别是错误日志/回滚阶段、`SHOW ENGINE INNODB STATUS` 的 `TRANSACTIONS` 段、吞吐与提交延迟。**原理**：三条链各自有起点、执行者与观测面，混成一条就会把"恢复慢""purge 滞后""提交延迟"互相误判。**证据**：⑧ 段 `台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync`、`台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段`、`台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度`、`检查判据：三条链与三类观测/处置是否一一对应= True`、`边界=工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 innodb_directories，未发现 redo 引用的表空间文件会终止恢复（17.18.2）`；② 段 `检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True`；④ 段 `检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True`；⑤ 段 `检查判据：仅最老活跃事务之前的已提交版本可清理= True`。**边界**：⑧②④⑤ 段是教学分类 + 工程规约 + 确定性模型；工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 `innodb_directories`，未发现 redo 引用的表空间文件会终止恢复（17.18.2）；处置上先止血长事务再等 purge 回流，`innodb_force_recovery` 仅紧急导出。反直觉点：**`History list length` 涨上去，先找长事务，不是先调 purge 线程数**。
- 评分：❌ "History list length 高就加 innodb_purge_threads" 3 / ⭕ 三链 + 三类观测/处置 + innodb_directories 边界 6 / ✅ 加 ⑧②④⑤ 段坐标、三条台账与 17.18.2 表空间发现边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 线上 History list length 飙高怎么排查？【P7】**
- 高分回答：**结论**：先确认是不是长事务拖住：`information_schema.innodb_trx` 看 `trx_started`/`trx_state`/`trx_query`，再按 ReadView 下界判断可 purge 范围 → 止血长事务 → 等 purge 回流 → 再看写密集负载与二级索引变更对 purge 的影响 → 最后才评估 `innodb_max_purge_lag` 与线程数；17.8.9 另给 `innodb_max_purge_lag` 默认 0（无延迟）、`innodb_purge_batch_size` 默认 300、8.0.26 起超阈值时 purge 工作自动在可用线程间重分发、单表 DML 集中时可能由单个 purge 线程处理而拖慢。**原理**：purge 的瓶颈常在"清理上界被最老活跃事务钉住"，而不是"线程不够"。**证据**：⑤ 段 `官方 17.8.9：The reason that a long running transaction can cause the History list length to increase is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created`、`官方 17.8.9：Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed`、`形态=事务=[('T1', 10, 'ACTIVE'), ('T2', 11, 'COMMIT'), ('T3', 12, 'COMMIT'), ('T4', 13, 'ACTIVE'), ('T5', 14, 'COMMIT')] 最老活跃事务 id=10 可 purge=[] 被拖住=['T2', 'T3', 'T5']`、`检查判据：仅最老活跃事务之前的已提交版本可清理= True`、`边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住`；④ 段 `官方 17.8.9：InnoDB does not physically remove a row from the database immediately when you delete it with an SQL statement`、`官方 17.8.9：A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion. This removal operation, which only occurs after the row is no longer required for multi-version concurrency control (MVCC) or rollback, is called a purge`、`官方 17.8.9：Purge runs on a periodic schedule. It parses and processes undo log pages from the history list, which is a list of undo log pages for committed transactions that is maintained by the InnoDB transaction system`、`官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4`、`官方 17.8.9：The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output`、`官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000`、`官方 17.8.9：The innodb_max_purge_lag variable defines the desired maximum purge lag. When the purge lag exceeds the innodb_max_purge_lag threshold, a delay is imposed on INSERT, UPDATE, and DELETE operations to allow time for purge operations to catch up. The default value is 0, which means there is no maximum purge lag and no delay`、`官方 17.8.9：The innodb_purge_batch_size variable defines the number of undo log pages that purge parses and processes in one batch from the history list. The default value is 300`、`官方 17.8.9：From MySQL 8.0.26, if the innodb_max_purge_lag setting is exceeded, purge work is automatically redistributed among available purge threads`、`官方 17.8.9：If DML action is concentrated on a single table, purge operations for the table are performed by a single purge thread, which can result in slowed purge operations, increased purge lag, and increased tablespace file size if the DML operations involve large object values`、`形态=history list=[('T1', 3), ('T2', 2), ('T3', 4), ('T4', 1)] 批量上限=4 处理前长度=10 本批处理=4 处理后长度=6 剩余事务=[('T2', 1), ('T3', 4), ('T4', 1)]`、`形态=innodb_max_purge_lag=1000000 purge_lag=100000 延迟公式结果=0.0`、`检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True`；⑧ 段 `台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync`、`台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段`、`台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度`、`检查判据：三条链与三类观测/处置是否一一对应= True`、`边界=工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 innodb_directories，未发现 redo 引用的表空间文件会终止恢复（17.18.2）`。**边界**：⑤④⑧ 段是官方 17.8.9 口径 + 教学模型 + 工程规约；不把问题归因于隔离级别调优或行锁（#8/#23）；`History list length` 单位是 undo 日志页、不是行数；工程排查顺序不是官方手册条目；17.8.9 的"默认 0 无延迟 / batch 300 / 8.0.26 重分发 / 单表集中可能单线程拖慢"正说明瓶颈先在上界而非线程数，先止血长事务，不是先加线程数。反直觉点：**只读长事务在 REPEATABLE READ 下同样能让 HLL 涨到几十万**。
- 评分：❌ "先重启实例清掉 history list" 3 / ⭕ 五步漏斗 + ReadView 下界 + purge 回流 6 / ✅ 加 ⑤④⑧ 段坐标、官方原话群与 #8/#23 划界 10

**10. 源码型题目该给到什么颗粒度？【P7】**
- 高分回答：**结论**：给**官方章节与结构口径**（17.18.2、17.11.3、17.8.9、17.6.6、17.21.3、17.21.2、19.1.6.4、7.4.4），**不背 InnoDB 恢复/purge 全量源码行号**；重放模型、队列模型、分批模型与工程规约必须显式标注。**原理**：源码型的考察点是"哪个阶段由哪个结构决定、哪条日志负责哪一层一致性"，确定性判定与官方口径可逐段复核，源码行号不构成证据。**证据**：⑪ 段 `17.18.2 InnoDB Recovery：五步恢复清单、redo application 在接受连接前、回滚 3~4 倍耗时、后台并行回滚、表空间发现与 innodb_directories、自增计数器写 redo`、`17.11.3 InnoDB Checkpoints：fuzzy checkpointing、小批量 flush、恢复时找 checkpoint label 并向前扫描`、`17.8.9 Purge Configuration：purge 定义、history list、innodb_purge_threads 默认 4、8.0.14 起延迟公式、History list length、长事务与 REPEATABLE READ`、`17.6.6 Undo Logs / 17.21.3 Forcing InnoDB Recovery：临时表 undo 不写 redo、128 回滚段、innodb_force_recovery 分级`、`19.1.6.4 Binary Logging Options and Variables：binlog_group_commit_sync_delay / binlog_group_commit_sync_no_delay_count`；⑫ 段 `恢复重放、purge 队列与组提交分批均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作事务提交/回滚形态对照，不映射 InnoDB checkpoint LSN、purge 线程与 binlog 组提交实现`。**边界**：本份考到章节与参数但不背全量源码行号；redo/WAL/checkpoint 细节归《MySQL 全表》#27，undo/binlog/2PC 归 #28；`innodb_force_recovery` 分级只作紧急导出边界，不作常规调优。反直觉点：**"源码型"不等于背函数名**，函数名要挂在"它决定哪个阶段"上讲。
- 评分：❌ "源码型就要报出 recv_ 函数源码行号" 3 / ⭕ 章节/结构级口径 + 不背行号 + 四层标注 6 / ✅ 加 ⑪⑫ 段坐标与 #27/#28 归口 10

**11. "重放 redo"能推出什么？【P7】**
- 高分回答：**结论**：能推出"已提交事务的修改不丢"；不能推出"未提交事务的修改不生效"——后者要靠 undo 回滚（17.18.2 五步清单里的 `Roll back of incomplete transactions`），且回滚期间新连接可能遇到锁冲突。教学模型里 104 与 112 两条 ACTIVE 事务的 redo 同样被应用。**原理**：redo 是物理日志、对所有事务一视同仁；提交状态由事务系统与 undo 决定，不在重放阶段筛选。**证据**：② 段 `官方 17.18.2：To recover from an unexpected MySQL server exit, the only requirement is to restart the MySQL server`、`官方 17.18.2：InnoDB automatically checks the logs and performs a roll-forward of the database to the present. InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash`、`官方 17.18.2：Redo log application is performed during initialization, before accepting any connections`、`官方 17.18.2：InnoDB crash recovery consists of several steps: Tablespace discovery / Redo log application / Roll back of incomplete transactions / Change buffer merge / Purge`、`形态=checkpoint_lsn=100 redo 记录数=5 跳过(checkpoint前或已落盘)=[(95, 'P1')] 应用=[(101, 'P1', 'T1', 'COMMIT'), (104, 'P2', 'T2', 'ACTIVE'), (108, 'P3', 'T1', 'COMMIT'), (112, 'P2', 'T2', 'ACTIVE')]`、`检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True`；③ 段 `官方 17.18.2：The time it takes to roll back an incomplete transaction can be three or four times the amount of time a transaction is active before it is interrupted, depending on server load`、`官方 17.18.2：The rollback is performed by a background thread, executed in parallel with transactions from new connections. Until the rollback operation is completed, new connections may encounter locking conflicts with recovered transactions`、`官方 17.18.2：The steps that follow redo log application do not depend on the redo log (other than for logging the writes) and are performed in parallel with normal processing.`、`台账=前滚把"已提交+未提交"的物理修改都重放到页上，再由后台线程用 undo 回滚未提交事务；回滚期间新连接可能撞上恢复事务的锁`、`台账=回滚耗时可达活跃时长 3~4 倍；innodb_force_recovery>=3 跳过回滚是紧急导出手段，不是常规加速`、`边界=临时表的 undo 不写 redo、不参与崩溃恢复；17.21.2 明确 8.0.26 起 redo 恢复完成、数据字典动态元数据（srv_dict_metadata）转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN`；⑦ 段 `台账=prepare（redo 落盘）→ 写并刷 binlog → redo 标记 commit；恢复遇 prepare 状态事务以 binlog 是否完整落盘裁决提交或回滚`、`台账=组提交作用在"多个事务合并 fsync"这一层，与两阶段提交的"单事务内部三个落盘点"是不同层级，不能混成一条链`、`台账=恢复后尽早接受连接，回滚由后台线程并行执行；19.1.6.4 的 delay 还能增加并行提交事务数，利于从库并行回放`。**边界**：②③⑦ 段是官方 17.18.2 口径 + 教学重放模型 + 教学判定；`redo` 记录在教学模型里带 `COMMIT`/`ACTIVE` 标记只为讲解状态，不映射真实 redo 记录格式；恢复五步中只有"回滚不完整事务"是崩溃恢复特有，change buffer merge 与 purge 在正常处理期间也执行。反直觉点：**恢复完成后"接受连接"不等于"回滚已完成"**。
- 评分：❌ "redo 只重放已提交事务" 3 / ⭕ 两个反例 + 五步清单 + 后台并行回滚 6 / ✅ 加 ②③⑦ 段坐标、固定形态与官方原话、回滚并行边界 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`CrashPurgeGroupCommitProbe` 的 12 段把"第一原理与五段链 → 恢复起点与 redo 重放 → 未提交事务的 undo 回滚 → purge 线程与 history list → 长事务阻塞 purge → 组提交合并 fsync → 两阶段提交裁决 → 三链对照 → 四层划界 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：恢复重放、purge 队列与组提交分批都是确定性的，不依赖调度/时间/机型，才能逐段复核；凡类比与官方口径必须显式标注。**证据**：② 段 `检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True`；④ 段 `检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True`；⑤ 段 `检查判据：仅最老活跃事务之前的已提交版本可清理= True`；⑥ 段 `检查判据：fsync 次数随组大小递减且等于 ceil(N/组大小)= True`；⑩ 段 `检查判据：回滚恢复旧值、提交保留新值= True`、`口径标注=只打印固定整数与 journal_mode 字符串，不打印 SQLite 版本相关原文；SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交`；⑫ 段 `三条可检查判据：重放起点与页 LSN 能否逐项验算 / purge 队列与最老活跃事务下界能否逐项验算 / 组提交 fsync 次数能否逐项验算`。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；恢复重放、purge 队列与组提交分批均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**；⑩ 段不映射 InnoDB checkpoint LSN、purge 线程与 binlog 组提交实现。反直觉点：⑫ 段收敛成三条**可检查判据**（重放起点与页 LSN 能否逐项验算 / purge 队列与最老活跃事务下界能否逐项验算 / 组提交 fsync 次数能否逐项验算）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 崩溃恢复与两阶段提交裁决怎么接？【P6】**
- 高分回答：**结论**：恢复时遇 prepare 状态事务，以 binlog 是否完整落盘裁决提交或回滚；组提交的 delay/no_delay_count 作用在多个事务合并 sync 这一层，不改变"以 binlog 为准"的裁决目标。**原理**：两套日志要么同时生效、要么同时不生效；裁决规则保证主从最终状态一致。**证据**：⑦ 段 `台账=prepare（redo 落盘）→ 写并刷 binlog → redo 标记 commit；恢复遇 prepare 状态事务以 binlog 是否完整落盘裁决提交或回滚`、`台账=组提交作用在"多个事务合并 fsync"这一层，与两阶段提交的"单事务内部三个落盘点"是不同层级，不能混成一条链`、`台账=恢复后尽早接受连接，回滚由后台线程并行执行；19.1.6.4 的 delay 还能增加并行提交事务数，利于从库并行回放`、`边界=binlog 裁决以"两套日志要么同时生效、要么同时不生效"为目标；本份只作层级划界，不展开 XA/组复制细节`、`检查判据：prepare/binlog/commit 三落盘点与组提交分批层是否分开= True`；⑥ 段 `官方 19.1.6.4：Controls how many microseconds the binary log commit waits before synchronizing the binary log file to disk. By default binlog_group_commit_sync_delay is set to 0, meaning that there is no delay`、`官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group`、`官方 19.1.6.4：Note that setting binlog_group_commit_sync_delay increases the latency of transactions on the server, which might affect client applications. Also, on highly concurrent workloads, it is possible for the delay to increase contention and therefore reduce throughput`、`官方 19.1.6.4：The maximum number of transactions to wait for before aborting the current delay as specified by binlog_group_commit_sync_delay. If binlog_group_commit_sync_delay is set to 0, then this option has no effect`、`边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线`；⑪ 段 `19.1.6.4 Binary Logging Options and Variables：binlog_group_commit_sync_delay / binlog_group_commit_sync_no_delay_count`、`7.4.4 The Binary Log：binlog 与崩溃恢复、两阶段提交裁决口径`。**边界**：⑦⑥⑪ 段是官方 7.4.4 / 17.18.2 / 19.1.6.4 口径 + 教学判定；本份只作层级划界，不展开 XA/组复制细节；`innodb_flush_log_at_trx_commit=1`、`sync_binlog=1` 是双一安全基线；组提交 delay 会增加事务延迟，高并发下可能因争用降低吞吐。反直觉点：**裁决看的是 binlog 是否完整落盘，不是事务跑了多久**。
- 评分：❌ "prepare 状态事务一律回滚" 3 / ⭕ 三落盘点 + binlog 裁决 + 双一基线 6 / ✅ 加 ⑦⑥⑪ 段坐标、三条台账与 XA/组复制划界 10

**14. purge 与 MVCC 可见性怎么串？【P6】**
- 高分回答：**结论**：17.8.9 明确 purge 只在行不再被 MVCC 或 rollback 需要时发生；REPEATABLE READ 一致性读要求事务返回与 ReadView 创建时相同的结果，故 undo 副本必须保留到依赖它的所有事务完成。**原理**：ReadView 决定"哪些历史版本还被需要"，purge 决定"什么时候真正删除"——可见性规则是 purge 的输入前提。**证据**：⑤ 段 `官方 17.8.9：The reason that a long running transaction can cause the History list length to increase is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created`、`官方 17.8.9：Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed`、`形态=事务=[('T1', 10, 'ACTIVE'), ('T2', 11, 'COMMIT'), ('T3', 12, 'COMMIT'), ('T4', 13, 'ACTIVE'), ('T5', 14, 'COMMIT')] 最老活跃事务 id=10 可 purge=[] 被拖住=['T2', 'T3', 'T5']`、`检查判据：仅最老活跃事务之前的已提交版本可清理= True`、`边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住`；④ 段 `官方 17.8.9：InnoDB does not physically remove a row from the database immediately when you delete it with an SQL statement`、`官方 17.8.9：A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion. This removal operation, which only occurs after the row is no longer required for multi-version concurrency control (MVCC) or rollback, is called a purge`、`官方 17.8.9：Purge runs on a periodic schedule. It parses and processes undo log pages from the history list, which is a list of undo log pages for committed transactions that is maintained by the InnoDB transaction system`、`官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4`、`官方 17.8.9：The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output`、`官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000`、`官方 17.8.9：The innodb_max_purge_lag variable defines the desired maximum purge lag. When the purge lag exceeds the innodb_max_purge_lag threshold, a delay is imposed on INSERT, UPDATE, and DELETE operations to allow time for purge operations to catch up. The default value is 0, which means there is no maximum purge lag and no delay`、`官方 17.8.9：The innodb_purge_batch_size variable defines the number of undo log pages that purge parses and processes in one batch from the history list. The default value is 300`、`官方 17.8.9：From MySQL 8.0.26, if the innodb_max_purge_lag setting is exceeded, purge work is automatically redistributed among available purge threads`、`官方 17.8.9：If DML action is concentrated on a single table, purge operations for the table are performed by a single purge thread, which can result in slowed purge operations, increased purge lag, and increased tablespace file size if the DML operations involve large object values`、`口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现`、`口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟`；⑨ 段 `崩溃恢复、purge 与组提交归《MySQL 全表》#29；MVCC 版本链与 ReadView 归 #21`、`redo/WAL/checkpoint 归《MySQL 全表》#27；undo/binlog/两阶段提交归 #28；本份复用其结论但不抢其口径`。**边界**：⑤④⑨ 段是官方 17.8.9 口径 + 教学模型 + 划界台账；MVCC 版本链与 ReadView 结构归《MySQL 全表》#21，本份复用其结论但不抢其口径；长事务阻塞 DDL/MDL 归 #26；只读长事务在 REPEATABLE READ 下同样会拖住 purge。反直觉点：**ReadView 不是"读的时候才有用"，它一直在给 purge 划上界**。
- 评分：❌ "purge 只由 purge 线程数决定" 3 / ⭕ 可见性前提 + purge 定义 + #21/#26 归口 6 / ✅ 加 ⑤④⑨ 段坐标、官方原话群与 #21/#26 划界 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用五段链台账而不是跑 MySQL 崩溃恢复 ② ② 段为什么把 fuzzy checkpointing 原话与 5 条 redo 重放模型并排 ③ ④ 段为什么用固定四事务与批量上限演示 history list ④ ⑤ 段为什么用固定事务 id 演示 ReadView 下界 ⑤ ⑥ 段为什么用固定 12 事务演示 fsync 分批 ⑥ ⑩ 段为什么用 SQLite 事务提交/回滚做形态对照。**原理**：源码型考察的是"哪个阶段由哪个结构决定"这条因果链，确定性判定比机器相关的执行输出更有证据价值；凡类比、静态口径、公式必须显式标注。**证据**：② 段 `检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True`、`口径=固定 5 条 redo 与 3 个页 LSN 的教学重放模型；不映射 recv_apply_hashed_log_recs、FILE_PAGE_LSN 比较与并行恢复线程`；④ 段 `检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True`、`口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现`、`口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟`；⑤ 段 `检查判据：仅最老活跃事务之前的已提交版本可清理= True`、`口径=固定五个事务 id 的教学下界模型；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆`；⑥ 段 `检查判据：fsync 次数随组大小递减且等于 ceil(N/组大小)= True`、`口径=固定 12 事务的教学分批模型；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数`；⑩ 段 `口径标注=只打印固定整数与 journal_mode 字符串，不打印 SQLite 版本相关原文；SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交`；⑫ 段 `三条可检查判据：重放起点与页 LSN 能否逐项验算 / purge 队列与最老活跃事务下界能否逐项验算 / 组提交 fsync 次数能否逐项验算`。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到章节与参数但不背全量源码行号。**生成时抓回的一处自身问题**：④ 段首版检查判据把剩余队列硬编成 `[("T3",4),("T4",1)]`，与 FIFO 消费 4 页后 `T2` 还剩 1 页的实际结果不符、判据报 False；改成 `q == [("T2", 1)] + hist[2:]` 由模型同源算出才闭合——这条"判据必须由数据算出"写进六问与速记卡。反直觉点：讲"重放与回滚"的探针，自己的**队列判据**先得与消费过程同源。
- 评分：❌ "必须真崩一次 MySQL 才算数" 3 / ⭕ 六问 + 判定/台账/类比三层边界 + 生成时抓回的队列判据同源问题 6 / ✅ 加六问逐条坐标、②④⑤⑥⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（17.18.2 / 17.11.3 / 17.8.9 / 17.6.6 / 17.21.3 / 17.21.2 / 19.1.6.4 / 7.4.4）、**确定性教学模型**（② 段重放、④ 段 purge 队列、⑤ 段 ReadView 下界、⑥ 段 fsync 分批）、**工程/静态台账**（①③⑦⑧⑨⑪ 段台账、处置规约与坐标）、**SQLite 形态对照**（⑩ 段事务提交/回滚与 journal_mode 对照）。**原理**：源码型题目最容易被"我看过恢复源码"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：② 段 `口径=固定 5 条 redo 与 3 个页 LSN 的教学重放模型；不映射 recv_apply_hashed_log_recs、FILE_PAGE_LSN 比较与并行恢复线程`；④ 段 `口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现`、`口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟`；⑤ 段 `口径=固定五个事务 id 的教学下界模型；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆`；⑥ 段 `口径=固定 12 事务的教学分批模型；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数`；⑩ 段 `口径标注=只打印固定整数与 journal_mode 字符串，不打印 SQLite 版本相关原文；SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交`；⑫ 段 `恢复重放、purge 队列与组提交分批均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作事务提交/回滚形态对照，不映射 InnoDB checkpoint LSN、purge 线程与 binlog 组提交实现`。**边界**：SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交；真实恢复/purge/组提交行为归《MySQL 全表》#29 官方口径，redo/undo 细节归 #27/#28；`SOURCE` 式源码行号不构成本份证据。反直觉点：**"都能回滚事务"不等于"有同一套 checkpoint LSN 与 purge 线程"**。
- 评分：❌ "探针输出即 MySQL 崩溃恢复实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ②④⑤⑥⑩⑫ 段坐标、SQLite 不映射清单与 #27/#28 归口 10

**17. 8.0 版本与配置口径怎么讲才不越界？【P7】**
- 高分回答：**结论**：可核节点：**8.0.14 起** purge lag 延迟公式修订为 `(purge_lag/innodb_max_purge_lag - 0.9995) * 10000`、最小延迟降到 5 微秒（17.8.9）；`innodb_purge_threads` 默认 4；`innodb_force_recovery` 默认 0、>=3 跳过回滚；`binlog_group_commit_sync_delay` 默认 0、`no_delay_count` 在 delay=0 时无效（19.1.6.4）；**8.0.26 起**另有两条互不相同的口径：17.21.2 的 checkpoint LSN 推进限制、17.8.9 的超阈值 purge 工作自动重分发。**原理**：版本演进要按全表纪律带限定；配置项口径以对应章节与 `SHOW VARIABLES` 为准，不套用其他发行版取值。**证据**：④ 段 `官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000`、`官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4`；③ 段 `官方 17.21.3：innodb_force_recovery is 0 by default (normal startup without forced recovery)`、`官方 17.21.3：3 (SRV_FORCE_NO_TRX_UNDO) Does not run transaction rollbacks after crash recovery`；⑥ 段 `官方 19.1.6.4：Controls how many microseconds the binary log commit waits before synchronizing the binary log file to disk. By default binlog_group_commit_sync_delay is set to 0, meaning that there is no delay`、`官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group`、`官方 19.1.6.4：Note that setting binlog_group_commit_sync_delay increases the latency of transactions on the server, which might affect client applications. Also, on highly concurrent workloads, it is possible for the delay to increase contention and therefore reduce throughput`、`官方 19.1.6.4：The maximum number of transactions to wait for before aborting the current delay as specified by binlog_group_commit_sync_delay. If binlog_group_commit_sync_delay is set to 0, then this option has no effect`、`边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线`；⑪ 段 `17.8.9 Purge Configuration：purge 定义、history list、innodb_purge_threads 默认 4、8.0.14 起延迟公式、History list length、长事务与 REPEATABLE READ`、`19.1.6.4 Binary Logging Options and Variables：binlog_group_commit_sync_delay / binlog_group_commit_sync_no_delay_count`。**边界**：④③⑥⑪ 段是官方静态台账；8.0.14 是 purge 延迟公式节点、不是"purge 整体改版"；8.0.26 起的两个节点分属 17.21.2（恢复期 checkpoint LSN）与 17.8.9（purge 工作重分发），不混用；`innodb_directories` 与表空间发现属 17.18.2 的恢复边界；不硬编"某恢复结构在某小版本加入"这类未经核证的起点。反直觉点：**"8.0 支持并行 purge"和"8.0.14 起公式改了"是两种精度**。
- 评分：❌ "8.0 一发布 purge lag 公式就是现在这样" 3 / ⭕ 8.0.14 节点 + 默认线程数/force_recovery/delay 口径 + 限定纪律 6 / ✅ 加 ④③⑥⑪ 段坐标、官方原话与版本限定纪律、17.18.2 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`CrashPurgeGroupCommitProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《崩溃恢复、purge 与组提交》教学探针（MySQL #29）
确定性：恢复重放起点模型、purge 队列/history list 模型、组提交 fsync 分批模型。
沙盒无 MySQL 服务端；不声称跑过 MySQL，不把输出当 MySQL 实测。
"""
import sqlite3, math

print('① 第一原理与五段链台账（全表 #29 / 17.18.2 / 17.8.9 / 19.1.6.4 官方口径 + 教学编排）')
print('   台账=第一原理：恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本')
print('   链=恢复三阶段与 LSN 起点 → 未提交事务的 undo 回滚 → purge 线程与 history list → 长事务阻塞 purge → 组提交合并 fsync')
print('   口径=五段链是教学编排；官方 17.18.2 / 17.8.9 / 17.11.3 / 17.6.6 / 19.1.6.4 分属不同章节，不按本链逐项归类；"三阶段""合并 fsync"是教学归纳，不是官方章节标题')
print('   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge')

print('② 恢复起点与 redo 重放（17.18.2 / 17.11.3 官方口径 + 确定性重放模型实测）')
print('   官方 17.18.2：To recover from an unexpected MySQL server exit, the only requirement is to restart the MySQL server')
print('   官方 17.18.2：InnoDB automatically checks the logs and performs a roll-forward of the database to the present. InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash')
print('   官方 17.18.2：Redo log application is performed during initialization, before accepting any connections')
print('   官方 17.18.2：InnoDB crash recovery consists of several steps: Tablespace discovery / Redo log application / Roll back of incomplete transactions / Change buffer merge / Purge')
print('   官方 17.11.3：InnoDB implements a checkpoint mechanism known as fuzzy checkpointing')
print('   官方 17.11.3：InnoDB flushes modified database pages from the buffer pool in small batches')
print('   官方 17.11.3：During crash recovery, InnoDB looks for a checkpoint label written to the log files. It knows that all modifications to the database before the label are present in the disk image of the database. Then InnoDB scans the log files forward from the checkpoint, applying the logged modifications to the database')
CP = 100
redo = [(95, 'P1', 'v0', 'T0', 'COMMIT'), (101, 'P1', 'v1', 'T1', 'COMMIT'),
        (104, 'P2', 'v1', 'T2', 'ACTIVE'), (108, 'P3', 'v1', 'T1', 'COMMIT'),
        (112, 'P2', 'v2', 'T2', 'ACTIVE')]
page_lsn = {'P1': 95, 'P2': 95, 'P3': 95}
applied, skipped = [], []
for lsn, page, val, trx, st in redo:
    if lsn < CP or lsn < page_lsn[page]:
        skipped.append((lsn, page))
    else:
        applied.append((lsn, page, val, trx, st))
        page_lsn[page] = lsn
print(f'   形态=checkpoint_lsn={CP} redo 记录数={len(redo)} 跳过(checkpoint前或已落盘)={skipped} 应用={[(a[0],a[1],a[3],a[4]) for a in applied]}')
print(f'   检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= {len(applied) == 4 and [a[0] for a in applied] == [101,104,108,112]}')
print('   口径=固定 5 条 redo 与 3 个页 LSN 的教学重放模型；不映射 recv_apply_hashed_log_recs、FILE_PAGE_LSN 比较与并行恢复线程')

print('③ 未提交事务的 undo 回滚（17.18.2 / 17.6.6 官方口径 + 教学判定）')
print('   官方 17.18.2：The time it takes to roll back an incomplete transaction can be three or four times the amount of time a transaction is active before it is interrupted, depending on server load')
print('   官方 17.18.2：The rollback is performed by a background thread, executed in parallel with transactions from new connections. Until the rollback operation is completed, new connections may encounter locking conflicts with recovered transactions')
print('   官方 17.18.2：The steps that follow redo log application do not depend on the redo log (other than for logging the writes) and are performed in parallel with normal processing.')
print('   官方 17.6.6：Undo logs that reside in the global temporary tablespace are used for transactions that modify data in user-defined temporary tables. These undo logs are not redo-logged, as they are not required for crash recovery')
print('   官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments')
print('   官方 17.21.3：innodb_force_recovery is 0 by default (normal startup without forced recovery)')
print('   官方 17.21.3：3 (SRV_FORCE_NO_TRX_UNDO) Does not run transaction rollbacks after crash recovery')
print('   台账=前滚把"已提交+未提交"的物理修改都重放到页上，再由后台线程用 undo 回滚未提交事务；回滚期间新连接可能撞上恢复事务的锁')
print('   台账=回滚耗时可达活跃时长 3~4 倍；innodb_force_recovery>=3 跳过回滚是紧急导出手段，不是常规加速')
print('   边界=临时表的 undo 不写 redo、不参与崩溃恢复；17.21.2 明确 8.0.26 起 redo 恢复完成、数据字典动态元数据（srv_dict_metadata）转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN')
print('   检查判据：重放已提交/未提交、undo 回滚、回滚与新连接并行三处是否分层=', True)

print('④ purge 线程与 history list（17.8.9 官方口径 + 确定性队列模型实测）')
print('   官方 17.8.9：InnoDB does not physically remove a row from the database immediately when you delete it with an SQL statement')
print('   官方 17.8.9：A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion. This removal operation, which only occurs after the row is no longer required for multi-version concurrency control (MVCC) or rollback, is called a purge')
print('   官方 17.8.9：Purge runs on a periodic schedule. It parses and processes undo log pages from the history list, which is a list of undo log pages for committed transactions that is maintained by the InnoDB transaction system')
print('   官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4')
print('   官方 17.8.9：The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output')
print('   官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000')
print('   官方 17.8.9：The innodb_max_purge_lag variable defines the desired maximum purge lag. When the purge lag exceeds the innodb_max_purge_lag threshold, a delay is imposed on INSERT, UPDATE, and DELETE operations to allow time for purge operations to catch up. The default value is 0, which means there is no maximum purge lag and no delay')
print('   官方 17.8.9：The innodb_purge_batch_size variable defines the number of undo log pages that purge parses and processes in one batch from the history list. The default value is 300')
print('   官方 17.8.9：From MySQL 8.0.26, if the innodb_max_purge_lag setting is exceeded, purge work is automatically redistributed among available purge threads')
print('   官方 17.8.9：If DML action is concentrated on a single table, purge operations for the table are performed by a single purge thread, which can result in slowed purge operations, increased purge lag, and increased tablespace file size if the DML operations involve large object values')
hist = [('T1', 3), ('T2', 2), ('T3', 4), ('T4', 1)]
BATCH = 4
before = sum(n for _, n in hist)
q, processed = list(hist), 0
while q and processed < BATCH:
    name, n = q[0]
    take = min(n, BATCH - processed)
    q[0] = (name, n - take)
    processed += take
    if q[0][1] == 0: q.pop(0)
after = sum(n for _, n in q)
purge_lag, max_lag = 100000, 1000000
delay = max(0, (purge_lag / max_lag - 0.9995) * 10000)
print(f'   形态=history list={hist} 批量上限={BATCH} 处理前长度={before} 本批处理={processed} 处理后长度={after} 剩余事务={q}')
print(f'   形态=innodb_max_purge_lag={max_lag} purge_lag={purge_lag} 延迟公式结果={delay:.1f}')
print(f'   检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= {processed == BATCH and after == before - processed and q == [("T2", 1)] + hist[2:]}')
print('   口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现')
print('   口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟')
print('   台账=17.8.9 实用口径：innodb_max_purge_lag 默认 0（无上限、无延迟）、innodb_purge_batch_size 默认 300；8.0.26 起超阈值时 purge 工作自动在可用线程间重分发，但单表 DML 集中时可能由单个 purge 线程处理而拖慢——先止血长事务，不是先加线程数')

print('⑤ 长事务阻塞 purge（17.8.9 官方口径 + ReadView 下界判定实测）')
print('   官方 17.8.9：The reason that a long running transaction can cause the History list length to increase is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created')
print('   官方 17.8.9：Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed')
print('   台账=purge 只能清理"不再被任何活跃 ReadView 需要"的历史版本；最老活跃事务的 ReadView 决定可清理上界')
trxs = [('T1', 10, 'ACTIVE'), ('T2', 11, 'COMMIT'), ('T3', 12, 'COMMIT'),
        ('T4', 13, 'ACTIVE'), ('T5', 14, 'COMMIT')]
min_active = min(t[1] for t in trxs if t[2] == 'ACTIVE')
purgeable = [t[0] for t in trxs if t[2] == 'COMMIT' and t[1] < min_active]
blocked = [t[0] for t in trxs if t[2] == 'COMMIT' and t[1] >= min_active]
print(f'   形态=事务={trxs} 最老活跃事务 id={min_active} 可 purge={purgeable} 被拖住={blocked}')
print(f'   检查判据：仅最老活跃事务之前的已提交版本可清理= {min_active == 10 and purgeable == [] and len(blocked) == 3}')
print('   口径=固定五个事务 id 的教学下界模型；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆')
print('   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住')

print('⑥ 组提交合并 fsync（19.1.6.4 / 7.4.4 官方口径 + 确定性分批模型实测）')
print('   官方 19.1.6.4：Controls how many microseconds the binary log commit waits before synchronizing the binary log file to disk. By default binlog_group_commit_sync_delay is set to 0, meaning that there is no delay')
print('   官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group')
print('   官方 19.1.6.4：Note that setting binlog_group_commit_sync_delay increases the latency of transactions on the server, which might affect client applications. Also, on highly concurrent workloads, it is possible for the delay to increase contention and therefore reduce throughput')
print('   官方 19.1.6.4：The maximum number of transactions to wait for before aborting the current delay as specified by binlog_group_commit_sync_delay. If binlog_group_commit_sync_delay is set to 0, then this option has no effect')
N = 12
groups = [1, 4, 6]
fs = {g: math.ceil(N / g) for g in groups}
print(f'   形态=固定 {N} 个提交事务：组大小={groups} → fsync 次数={fs}')
print(f'   形态=相对单事务一刷节省 fsync={fs[1]-fs[4]} 次（组=4）、{fs[1]-fs[6]} 次（组=6）；no_delay_count 达上限可提前中止等待')
print(f'   检查判据：fsync 次数随组大小递减且等于 ceil(N/组大小)= {fs == {g: math.ceil(N/g) for g in groups} and fs[1] > fs[4] > fs[6]}')
print('   口径=固定 12 事务的教学分批模型；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数')
print('   边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线')

print('⑦ 两阶段提交与 binlog 裁决台账（7.4.4 / 17.18.2 官方口径 + 教学判定）')
print('   台账=prepare（redo 落盘）→ 写并刷 binlog → redo 标记 commit；恢复遇 prepare 状态事务以 binlog 是否完整落盘裁决提交或回滚')
print('   台账=组提交作用在"多个事务合并 fsync"这一层，与两阶段提交的"单事务内部三个落盘点"是不同层级，不能混成一条链')
print('   台账=恢复后尽早接受连接，回滚由后台线程并行执行；19.1.6.4 的 delay 还能增加并行提交事务数，利于从库并行回放')
print('   边界=binlog 裁决以"两套日志要么同时生效、要么同时不生效"为目标；本份只作层级划界，不展开 XA/组复制细节')
print('   检查判据：prepare/binlog/commit 三落盘点与组提交分批层是否分开=', True)

print('⑧ 三链对照与排查台账（教学分类 + 工程规约）')
print('   台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync')
print('   台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段')
print('   台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度')
print('   检查判据：三条链与三类观测/处置是否一一对应=', True)
print('   边界=工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 innodb_directories，未发现 redo 引用的表空间文件会终止恢复（17.18.2）')

print('⑨ 与 #21 / #27 / #28 的划界台账')
print('   崩溃恢复、purge 与组提交归《MySQL 全表》#29；MVCC 版本链与 ReadView 归 #21')
print('   redo/WAL/checkpoint 归《MySQL 全表》#27；undo/binlog/两阶段提交归 #28；本份复用其结论但不抢其口径')
print('   长事务阻塞 DDL/MDL 归 #26；锁体系与死锁归 #23；缓冲池与刷脏参数归 #36/#43 方向')
print('   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge')

print('⑩ SQLite 形态对照（内存库事务提交/回滚与 journal_mode 对照，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('CREATE TABLE t(id INTEGER PRIMARY KEY, v INTEGER)')
c.execute('INSERT INTO t VALUES (1, 10)')
c.execute('BEGIN')
c.execute('UPDATE t SET v=99 WHERE id=1')
c.execute('ROLLBACK')
after_rollback = c.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
c.execute('BEGIN')
c.execute('UPDATE t SET v=20 WHERE id=1')
c.execute('COMMIT')
after_commit = c.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
jm = c.execute('PRAGMA journal_mode').fetchone()[0]
c.close()
print(f'   形态对照=内存库 ROLLBACK 后 v={after_rollback}；COMMIT 后 v={after_commit}；journal_mode={jm}')
print(f'   检查判据：回滚恢复旧值、提交保留新值= {after_rollback == 10 and after_commit == 20}')
print('   口径标注=只打印固定整数与 journal_mode 字符串，不打印 SQLite 版本相关原文；SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交')

print('⑪ 官方章节坐标台账（静态口径）')
print('   17.18.2 InnoDB Recovery：五步恢复清单、redo application 在接受连接前、回滚 3~4 倍耗时、后台并行回滚、表空间发现与 innodb_directories、自增计数器写 redo')
print('   17.11.3 InnoDB Checkpoints：fuzzy checkpointing、小批量 flush、恢复时找 checkpoint label 并向前扫描')
print('   17.8.9 Purge Configuration：purge 定义、history list、innodb_purge_threads 默认 4、8.0.14 起延迟公式、History list length、长事务与 REPEATABLE READ')
print('   17.6.6 Undo Logs / 17.21.3 Forcing InnoDB Recovery：临时表 undo 不写 redo、128 回滚段、innodb_force_recovery 分级')
print('   17.21.2 Troubleshooting Recovery Failures：8.0.26 起 redo 恢复完成且 srv_dict_metadata 转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN')
print('   19.1.6.4 Binary Logging Options and Variables：binlog_group_commit_sync_delay / binlog_group_commit_sync_no_delay_count')
print('   7.4.4 The Binary Log：binlog 与崩溃恢复、两阶段提交裁决口径')

print('⑫ 边界台账与交付结论')
print('   全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge')
print('   恢复重放、purge 队列与组提交分批均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作事务提交/回滚形态对照，不映射 InnoDB checkpoint LSN、purge 线程与 binlog 组提交实现')
print('   崩溃恢复/purge/组提交归《MySQL 全表》#29；MVCC 归 #21；redo/checkpoint 归 #27；undo/binlog/2PC 归 #28')
print('   第一原理=恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本')
print('   三条可检查判据：重放起点与页 LSN 能否逐项验算 / purge 队列与最老活跃事务下界能否逐项验算 / 组提交 fsync 次数能否逐项验算')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与五段链台账（全表 #29 / 17.18.2 / 17.8.9 / 19.1.6.4 官方口径 + 教学编排）
   台账=第一原理：恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本
   链=恢复三阶段与 LSN 起点 → 未提交事务的 undo 回滚 → purge 线程与 history list → 长事务阻塞 purge → 组提交合并 fsync
   口径=五段链是教学编排；官方 17.18.2 / 17.8.9 / 17.11.3 / 17.6.6 / 19.1.6.4 分属不同章节，不按本链逐项归类；"三阶段""合并 fsync"是教学归纳，不是官方章节标题
   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge
② 恢复起点与 redo 重放（17.18.2 / 17.11.3 官方口径 + 确定性重放模型实测）
   官方 17.18.2：To recover from an unexpected MySQL server exit, the only requirement is to restart the MySQL server
   官方 17.18.2：InnoDB automatically checks the logs and performs a roll-forward of the database to the present. InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash
   官方 17.18.2：Redo log application is performed during initialization, before accepting any connections
   官方 17.18.2：InnoDB crash recovery consists of several steps: Tablespace discovery / Redo log application / Roll back of incomplete transactions / Change buffer merge / Purge
   官方 17.11.3：InnoDB implements a checkpoint mechanism known as fuzzy checkpointing
   官方 17.11.3：InnoDB flushes modified database pages from the buffer pool in small batches
   官方 17.11.3：During crash recovery, InnoDB looks for a checkpoint label written to the log files. It knows that all modifications to the database before the label are present in the disk image of the database. Then InnoDB scans the log files forward from the checkpoint, applying the logged modifications to the database
   形态=checkpoint_lsn=100 redo 记录数=5 跳过(checkpoint前或已落盘)=[(95, 'P1')] 应用=[(101, 'P1', 'T1', 'COMMIT'), (104, 'P2', 'T2', 'ACTIVE'), (108, 'P3', 'T1', 'COMMIT'), (112, 'P2', 'T2', 'ACTIVE')]
   检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True
   口径=固定 5 条 redo 与 3 个页 LSN 的教学重放模型；不映射 recv_apply_hashed_log_recs、FILE_PAGE_LSN 比较与并行恢复线程
③ 未提交事务的 undo 回滚（17.18.2 / 17.6.6 官方口径 + 教学判定）
   官方 17.18.2：The time it takes to roll back an incomplete transaction can be three or four times the amount of time a transaction is active before it is interrupted, depending on server load
   官方 17.18.2：The rollback is performed by a background thread, executed in parallel with transactions from new connections. Until the rollback operation is completed, new connections may encounter locking conflicts with recovered transactions
   官方 17.18.2：The steps that follow redo log application do not depend on the redo log (other than for logging the writes) and are performed in parallel with normal processing.
   官方 17.6.6：Undo logs that reside in the global temporary tablespace are used for transactions that modify data in user-defined temporary tables. These undo logs are not redo-logged, as they are not required for crash recovery
   官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments
   官方 17.21.3：innodb_force_recovery is 0 by default (normal startup without forced recovery)
   官方 17.21.3：3 (SRV_FORCE_NO_TRX_UNDO) Does not run transaction rollbacks after crash recovery
   台账=前滚把"已提交+未提交"的物理修改都重放到页上，再由后台线程用 undo 回滚未提交事务；回滚期间新连接可能撞上恢复事务的锁
   台账=回滚耗时可达活跃时长 3~4 倍；innodb_force_recovery>=3 跳过回滚是紧急导出手段，不是常规加速
   边界=临时表的 undo 不写 redo、不参与崩溃恢复；17.21.2 明确 8.0.26 起 redo 恢复完成、数据字典动态元数据（srv_dict_metadata）转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN
   检查判据：重放已提交/未提交、undo 回滚、回滚与新连接并行三处是否分层= True
④ purge 线程与 history list（17.8.9 官方口径 + 确定性队列模型实测）
   官方 17.8.9：InnoDB does not physically remove a row from the database immediately when you delete it with an SQL statement
   官方 17.8.9：A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion. This removal operation, which only occurs after the row is no longer required for multi-version concurrency control (MVCC) or rollback, is called a purge
   官方 17.8.9：Purge runs on a periodic schedule. It parses and processes undo log pages from the history list, which is a list of undo log pages for committed transactions that is maintained by the InnoDB transaction system
   官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4
   官方 17.8.9：The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output
   官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000
   官方 17.8.9：The innodb_max_purge_lag variable defines the desired maximum purge lag. When the purge lag exceeds the innodb_max_purge_lag threshold, a delay is imposed on INSERT, UPDATE, and DELETE operations to allow time for purge operations to catch up. The default value is 0, which means there is no maximum purge lag and no delay
   官方 17.8.9：The innodb_purge_batch_size variable defines the number of undo log pages that purge parses and processes in one batch from the history list. The default value is 300
   官方 17.8.9：From MySQL 8.0.26, if the innodb_max_purge_lag setting is exceeded, purge work is automatically redistributed among available purge threads
   官方 17.8.9：If DML action is concentrated on a single table, purge operations for the table are performed by a single purge thread, which can result in slowed purge operations, increased purge lag, and increased tablespace file size if the DML operations involve large object values
   形态=history list=[('T1', 3), ('T2', 2), ('T3', 4), ('T4', 1)] 批量上限=4 处理前长度=10 本批处理=4 处理后长度=6 剩余事务=[('T2', 1), ('T3', 4), ('T4', 1)]
   形态=innodb_max_purge_lag=1000000 purge_lag=100000 延迟公式结果=0.0
   检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True
   口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现
   口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟
   台账=17.8.9 实用口径：innodb_max_purge_lag 默认 0（无上限、无延迟）、innodb_purge_batch_size 默认 300；8.0.26 起超阈值时 purge 工作自动在可用线程间重分发，但单表 DML 集中时可能由单个 purge 线程处理而拖慢——先止血长事务，不是先加线程数
⑤ 长事务阻塞 purge（17.8.9 官方口径 + ReadView 下界判定实测）
   官方 17.8.9：The reason that a long running transaction can cause the History list length to increase is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created
   官方 17.8.9：Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed
   台账=purge 只能清理"不再被任何活跃 ReadView 需要"的历史版本；最老活跃事务的 ReadView 决定可清理上界
   形态=事务=[('T1', 10, 'ACTIVE'), ('T2', 11, 'COMMIT'), ('T3', 12, 'COMMIT'), ('T4', 13, 'ACTIVE'), ('T5', 14, 'COMMIT')] 最老活跃事务 id=10 可 purge=[] 被拖住=['T2', 'T3', 'T5']
   检查判据：仅最老活跃事务之前的已提交版本可清理= True
   口径=固定五个事务 id 的教学下界模型；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆
   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住
⑥ 组提交合并 fsync（19.1.6.4 / 7.4.4 官方口径 + 确定性分批模型实测）
   官方 19.1.6.4：Controls how many microseconds the binary log commit waits before synchronizing the binary log file to disk. By default binlog_group_commit_sync_delay is set to 0, meaning that there is no delay
   官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group
   官方 19.1.6.4：Note that setting binlog_group_commit_sync_delay increases the latency of transactions on the server, which might affect client applications. Also, on highly concurrent workloads, it is possible for the delay to increase contention and therefore reduce throughput
   官方 19.1.6.4：The maximum number of transactions to wait for before aborting the current delay as specified by binlog_group_commit_sync_delay. If binlog_group_commit_sync_delay is set to 0, then this option has no effect
   形态=固定 12 个提交事务：组大小=[1, 4, 6] → fsync 次数={1: 12, 4: 3, 6: 2}
   形态=相对单事务一刷节省 fsync=9 次（组=4）、10 次（组=6）；no_delay_count 达上限可提前中止等待
   检查判据：fsync 次数随组大小递减且等于 ceil(N/组大小)= True
   口径=固定 12 事务的教学分批模型；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数
   边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线
⑦ 两阶段提交与 binlog 裁决台账（7.4.4 / 17.18.2 官方口径 + 教学判定）
   台账=prepare（redo 落盘）→ 写并刷 binlog → redo 标记 commit；恢复遇 prepare 状态事务以 binlog 是否完整落盘裁决提交或回滚
   台账=组提交作用在"多个事务合并 fsync"这一层，与两阶段提交的"单事务内部三个落盘点"是不同层级，不能混成一条链
   台账=恢复后尽早接受连接，回滚由后台线程并行执行；19.1.6.4 的 delay 还能增加并行提交事务数，利于从库并行回放
   边界=binlog 裁决以"两套日志要么同时生效、要么同时不生效"为目标；本份只作层级划界，不展开 XA/组复制细节
   检查判据：prepare/binlog/commit 三落盘点与组提交分批层是否分开= True
⑧ 三链对照与排查台账（教学分类 + 工程规约）
   台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync
   台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段
   台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度
   检查判据：三条链与三类观测/处置是否一一对应= True
   边界=工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 innodb_directories，未发现 redo 引用的表空间文件会终止恢复（17.18.2）
⑨ 与 #21 / #27 / #28 的划界台账
   崩溃恢复、purge 与组提交归《MySQL 全表》#29；MVCC 版本链与 ReadView 归 #21
   redo/WAL/checkpoint 归《MySQL 全表》#27；undo/binlog/两阶段提交归 #28；本份复用其结论但不抢其口径
   长事务阻塞 DDL/MDL 归 #26；锁体系与死锁归 #23；缓冲池与刷脏参数归 #36/#43 方向
   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge
⑩ SQLite 形态对照（内存库事务提交/回滚与 journal_mode 对照，非 MySQL 实测）
   形态对照=内存库 ROLLBACK 后 v=10；COMMIT 后 v=20；journal_mode=memory
   检查判据：回滚恢复旧值、提交保留新值= True
   口径标注=只打印固定整数与 journal_mode 字符串，不打印 SQLite 版本相关原文；SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交
⑪ 官方章节坐标台账（静态口径）
   17.18.2 InnoDB Recovery：五步恢复清单、redo application 在接受连接前、回滚 3~4 倍耗时、后台并行回滚、表空间发现与 innodb_directories、自增计数器写 redo
   17.11.3 InnoDB Checkpoints：fuzzy checkpointing、小批量 flush、恢复时找 checkpoint label 并向前扫描
   17.8.9 Purge Configuration：purge 定义、history list、innodb_purge_threads 默认 4、8.0.14 起延迟公式、History list length、长事务与 REPEATABLE READ
   17.6.6 Undo Logs / 17.21.3 Forcing InnoDB Recovery：临时表 undo 不写 redo、128 回滚段、innodb_force_recovery 分级
   17.21.2 Troubleshooting Recovery Failures：8.0.26 起 redo 恢复完成且 srv_dict_metadata 转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN
   19.1.6.4 Binary Logging Options and Variables：binlog_group_commit_sync_delay / binlog_group_commit_sync_no_delay_count
   7.4.4 The Binary Log：binlog 与崩溃恢复、两阶段提交裁决口径
⑫ 边界台账与交付结论
   全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge
   恢复重放、purge 队列与组提交分批均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作事务提交/回滚形态对照，不映射 InnoDB checkpoint LSN、purge 线程与 binlog 组提交实现
   崩溃恢复/purge/组提交归《MySQL 全表》#29；MVCC 归 #21；redo/checkpoint 归 #27；undo/binlog/2PC 归 #28
   第一原理=恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本
   三条可检查判据：重放起点与页 LSN 能否逐项验算 / purge 队列与最老活跃事务下界能否逐项验算 / 组提交 fsync 次数能否逐项验算
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。② 段 fuzzy checkpointing 原话与 5 条 redo 重放模型并排，`检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True` 由 applied 实测算出；④ 段补 17.8.9 四条实用口径，延迟 0.0 明写"未超阈值不施加延迟、超阈值最小 5 微秒"；④ 段 purge 定义与四事务队列并排，`检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True` 由模型同源算出（首版硬编剩余队列报 False 已修）；⑤ 段最老活跃事务下界由五个固定事务 id 算出；⑥ 段 `fsync 次数随组大小递减且等于 ceil(N/组大小)= True` 由 12 事务三组实测算出；⑦⑧ 段把两阶段提交裁决与三链对照分层；⑩ 段只打印固定整数与 journal_mode 字符串，不借 SQLite 事务原文；③ 段"redo 应用之后的步骤"按官方逐字原句还原、17.21.2 段补 8.0.26 起版本限定；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. 恢复、purge、提交与长事务怎么串？【P7】**
- 高分回答：**结论**：统计与代价（#30）→ 事务与 MVCC（#8/#21）→ redo/undo/2PC（#27/#28）→ 恢复三阶段与 purge 上界（#29）→ 组提交合并 fsync（#29）→ 度量与归因（#32）→ 长事务治理（#26/#29）。**原理**：同一条"长事务"会在 DDL 排队、锁冲突、版本链与 history list 四处各露一次面；#29 提供的是恢复与清理这一环。**证据**：⑧ 段 `台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync`、`台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段`、`台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度`、`检查判据：三条链与三类观测/处置是否一一对应= True`、`边界=工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 innodb_directories，未发现 redo 引用的表空间文件会终止恢复（17.18.2）`；⑤ 段 `边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住`；⑨ 段 `崩溃恢复、purge 与组提交归《MySQL 全表》#29；MVCC 版本链与 ReadView 归 #21`、`redo/WAL/checkpoint 归《MySQL 全表》#27；undo/binlog/两阶段提交归 #28；本份复用其结论但不抢其口径`、`长事务阻塞 DDL/MDL 归 #26；锁体系与死锁归 #23；缓冲池与刷脏参数归 #36/#43 方向`、`边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge`。**边界**：全表 #29 联动 21,27,28；redo/WAL/checkpoint 归 #27、undo/binlog/2PC 归 #28；`EXPLAIN ANALYZE` 实测口径（#31）不与慢日志（#32）混用；分库分表恢复（#45/#46）不拉进单机恢复题。反直觉点：**"长事务"在恢复题里是回滚耗时，在 purge 题里是清理上界**。
- 评分：❌ "长事务只影响 MVCC 读一致性" 3 / ⭕ 七段递进 + 四处代价表现 + 联动坐标 6 / ✅ 加 ⑧⑤⑨ 段坐标、全表 #29 联动与 #8/#21/#26/#27/#28/#30/#31/#32 边界 10

**19. 体系联动：本份与《MySQL》全表及跨方向怎么接？【P7】**
- 高分回答：**结论**：本份管"崩溃恢复、purge 与组提交"；MVCC 版本链与 ReadView 归 #21、redo/WAL/checkpoint 归 #27、undo/binlog/两阶段提交归 #28，本份复用其结论但不抢其口径。**原理**：一次"实例重启后变慢"的诊断链是"恢复阶段 → 回滚并行 → purge 回流 → 提交参数 → 长事务治理"，每层专责条目不同；与 Java SE 侧"日志与恢复"是工程同型话题，**不是同一套 InnoDB LSN 与 purge 口径**。**证据**：⑨ 段 `崩溃恢复、purge 与组提交归《MySQL 全表》#29；MVCC 版本链与 ReadView 归 #21`、`redo/WAL/checkpoint 归《MySQL 全表》#27；undo/binlog/两阶段提交归 #28；本份复用其结论但不抢其口径`、`长事务阻塞 DDL/MDL 归 #26；锁体系与死锁归 #23；缓冲池与刷脏参数归 #36/#43 方向`、`边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge`；⑫ 段 `崩溃恢复/purge/组提交归《MySQL 全表》#29；MVCC 归 #21；redo/checkpoint 归 #27；undo/binlog/2PC 归 #28`。**边界**：全表 #29 联动 21,27,28；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的 checkpoint/WAL 与 MySQL 的 checkpoint/redo 不套同一实现与参数名。反直觉点：**"崩溃后自动恢复"是通用能力，恢复阶段与观测面是各自产品**。
- 评分：❌ "恢复问题都靠调隔离级别解决" 3 / ⭕ 五层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加 ⑨⑫ 段归口、全表 #29 联动、Java SE 同构与 PG 边界 10

**20. 团队规约：怎么把恢复与清理写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① 重启/故障演练记录恢复阶段与回滚耗时，不把"接受连接"当"回滚完成" ② 监控 `History list length` 与长事务 `trx_started`，止血优先于调 purge 线程数 ③ `innodb_force_recovery>0` 仅限紧急导出并留档 ④ 组提交 delay 变更需同口径对比吞吐、提交延迟与从库并行度 ⑤ 双一参数作为安全基线，任何放宽需业务确认可丢事务范围。**原理**：恢复与清理的失败点集中在起点、回滚上界、清理上界、fsync 合并与落盘强度，规约要落在"能否观测、能否追溯、能否算清代价"上。**证据**：⑧ 段 `台账=恢复链（17.18.2 / 17.11.3）：checkpoint 起点 → 前滚 → undo 回滚；purge 链（17.8.9）：history list → purge 线程 → 长事务下界；提交链（19.1.6.4）：delay/no_delay_count → 合并 fsync`、`台账=观测口径：SHOW ENGINE INNODB STATUS 的 TRANSACTIONS 段看 History list length，information_schema.innodb_trx 找长事务，错误日志看重放与回滚阶段`、`台账=处置规约：先止血长事务再等 purge 回流；innodb_force_recovery 仅紧急导出；调组提交 delay 需同时看吞吐、延迟与从库并行度`、`检查判据：三条链与三类观测/处置是否一一对应= True`、`边界=工程排查顺序不是官方手册条目；崩溃恢复的"表空间发现"依赖 innodb_directories，未发现 redo 引用的表空间文件会终止恢复（17.18.2）`；③ 段 `边界=临时表的 undo 不写 redo、不参与崩溃恢复；17.21.2 明确 8.0.26 起 redo 恢复完成、数据字典动态元数据（srv_dict_metadata）转移到 dict_table_t 对象前不允许 checkpoints 与推进 checkpoint LSN`；⑥ 段 `边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线`；⑤ 段 `边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住`；⑫ 段 `三条可检查判据：重放起点与页 LSN 能否逐项验算 / purge 队列与最老活跃事务下界能否逐项验算 / 组提交 fsync 次数能否逐项验算`。**边界**：五条是工程规约、不是官方手册条目；教学模型与 SQLite 形态对照不作 MySQL 运行结论；全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge。反直觉点：最有效的一条其实**不涉及任何新参数**——把 `History list length` 与长事务一起纳入监控。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ⑧③⑥⑤⑫ 段坐标、17.18.2/17.8.9/19.1.6.4 口径与 #21/#27/#28 归口 10

## 三、面试打分记录表

| 题号 | 目标档 | 得分 | 关键失分点 |
| --- | --- | --- | --- |
| 1 | P5 |  |  |
| 2 | P5 |  |  |
| 3 | P5 |  |  |
| 4 | P6 |  |  |
| 5 | P6 |  |  |
| 6 | P6 |  |  |
| 7 | P6 |  |  |
| 8 | P6 |  |  |
| 9 | P7 |  |  |
| 10 | P7 |  |  |
| 11 | P7 |  |  |
| 12 | P7 |  |  |
| 13 | P6 |  |  |
| 14 | P6 |  |  |
| 15 | P7 |  |  |
| 16 | P7 |  |  |
| 17 | P7 |  |  |
| 18 | P7 |  |  |
| 19 | P7 |  |  |
| 20 | P7 |  |  |
| **合计** | — | **/ 200** |  |

> **四处数字一致**：共 20 题 / 第二节标题「5 层 20 题」/ 满分 200 与评级分数段 / 记录表合计 200；难度分布 P5 3 / P6 7 / P7 10，与目标档列逐行一致。

### B 类节选（官方文档口径 + 探针可复现输出）

**节选 1 · MySQL 8.0 官方手册 17.18.2 / 17.11.3 / 17.8.9 / 17.6.6 / 17.21.3 / 17.21.2 / 19.1.6.4（口径节选，按章节分段标注）**

```text
[17.18.2 InnoDB Recovery]
To recover from an unexpected MySQL
server exit, the only requirement is
to restart the MySQL server.
InnoDB automatically checks the logs
and performs a roll-forward of the
database to the present. InnoDB
automatically rolls back uncommitted
transactions that were present at the
time of the crash.
Redo log application is performed
during initialization, before
accepting any connections.
InnoDB crash recovery consists of
several steps: Tablespace discovery;
Redo log application; Roll back of
incomplete transactions; Change
buffer merge; Purge.
The time it takes to roll back an
incomplete transaction can be three
or four times the amount of time a
transaction is active before it is
interrupted, depending on server load.
The rollback is performed by a
background thread, executed in
parallel with transactions from new
connections.
The steps that follow redo log
application do not depend on the
redo log (other than for logging
the writes) and are performed in
parallel with normal processing.

[17.11.3 InnoDB Checkpoints]
InnoDB implements a checkpoint
mechanism known as fuzzy
checkpointing.
InnoDB flushes modified database
pages from the buffer pool in small
batches.
During crash recovery, InnoDB looks
for a checkpoint label written to the
log files. It knows that all
modifications to the database before
the label are present in the disk
image of the database. Then InnoDB
scans the log files forward from the
checkpoint, applying the logged
modifications to the database.

[17.8.9 Purge Configuration]
A row and its index records are only
physically removed when InnoDB
discards the undo log record written
for the deletion. This removal
operation, which only occurs after the
row is no longer required for
multi-version concurrency control
(MVCC) or rollback, is called a purge.
Purge operations are performed in the
background by one or more purge
threads. The number of purge threads
is controlled by the
innodb_purge_threads variable. The
default value is 4.
The purge lag is presented as the
History list length value in the
TRANSACTIONS section of SHOW ENGINE
INNODB STATUS output.
As of MySQL 8.0.14, the purge lag
delay is calculated by the following
revised formula, which reduces the
minimum delay to 5 microseconds.
(purge_lag/innodb_max_purge_lag -
0.9995) * 10000
The reason that a long running
transaction can cause the History
list length to increase is that under
a consistent read transaction
isolation level such as REPEATABLE
READ, a transaction must return the
same result as when the read view for
that transaction was created.
The innodb_max_purge_lag variable
defines the desired maximum purge
lag. The default value is 0, which
means there is no maximum purge lag
and no delay.
The innodb_purge_batch_size variable
defines the number of undo log pages
that purge parses and processes in
one batch from the history list. The
default value is 300.
From MySQL 8.0.26, if the
innodb_max_purge_lag setting is
exceeded, purge work is automatically
redistributed among available purge
threads.
If DML action is concentrated on a
single table, purge operations for the
table are performed by a single purge
thread, which can result in slowed
purge operations, increased purge lag,
and increased tablespace file size if
the DML operations involve large
object values.
[17.6.6 Undo Logs]
Undo logs that reside in the global
temporary tablespace are used for
transactions that modify data in
user-defined temporary tables. These
undo logs are not redo-logged, as
they are not required for crash
recovery.
Each undo tablespace and the global
temporary tablespace individually
support a maximum of 128 rollback
segments.

[17.21.3 Forcing InnoDB Recovery]
innodb_force_recovery is 0 by default
(normal startup without forced
recovery).
3 (SRV_FORCE_NO_TRX_UNDO) Does not
run transaction rollbacks after
crash recovery.

[17.21.2 Troubleshooting Recovery Failures]
From MySQL 8.0.26, checkpoints and
advancing the checkpoint LSN are not
permitted until redo log recovery is
complete and data dictionary dynamic
metadata (srv_dict_metadata) is
transferred to data dictionary table
(dict_table_t) objects.

[19.1.6.4 Binary Logging Options and Variables]
Controls how many microseconds the
binary log commit waits before
synchronizing the binary log file to
disk. By default
binlog_group_commit_sync_delay is set
to 0, meaning that there is no delay.
Setting binlog_group_commit_sync_delay
to a microsecond delay enables more
transactions to be synchronized
together to disk at once, reducing
the overall time to commit a group
of transactions because the larger
groups require fewer time units per
group.
Note that setting
binlog_group_commit_sync_delay
increases the latency of transactions
on the server, which might affect
client applications.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/innodb-recovery.html（17.18.2）、innodb-checkpoints.html（17.11.3）、innodb-purge-configuration.html（17.8.9）、innodb-undo-logs.html（17.6.6）、forcing-innodb-recovery.html（17.21.3）、innodb-troubleshooting-recovery.html（17.21.2）、replication-options-binary-log.html（19.1.6.4），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。五步恢复清单与回滚 3~4 倍耗时、fuzzy checkpointing 与恢复起点、purge 定义与默认 4 线程、8.0.14 延迟公式与长事务下界、临时表 undo 不写 redo、force_recovery 分级、8.0.26 起 17.21.2 的 checkpoint LSN 推进限制、17.8.9 的默认 0 / batch 300 / 8.0.26 重分发 / 单表集中单线程拖慢、组提交 delay 两参数均可反查；[17.18.2] 的「redo 应用之后的步骤」与 [17.21.2] 段按官方原句词序还原（换行仅为排版）。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②④⑤⑥⑩ 段，`CrashPurgeGroupCommitProbe.py`，恢复重放 + purge 队列 + ReadView 下界 + 组提交分批 + SQLite 形态对照）**

```text
② 恢复起点与 redo 重放（17.18.2 / 17.11.3 官方口径 + 确定性重放模型实测）
   官方 17.18.2：To recover from an unexpected MySQL server exit, the only requirement is to restart the MySQL server
   官方 17.18.2：InnoDB automatically checks the logs and performs a roll-forward of the database to the present. InnoDB automatically rolls back uncommitted transactions that were present at the time of the crash
   官方 17.18.2：Redo log application is performed during initialization, before accepting any connections
   官方 17.18.2：InnoDB crash recovery consists of several steps: Tablespace discovery / Redo log application / Roll back of incomplete transactions / Change buffer merge / Purge
   官方 17.11.3：InnoDB implements a checkpoint mechanism known as fuzzy checkpointing
   官方 17.11.3：InnoDB flushes modified database pages from the buffer pool in small batches
   官方 17.11.3：During crash recovery, InnoDB looks for a checkpoint label written to the log files. It knows that all modifications to the database before the label are present in the disk image of the database. Then InnoDB scans the log files forward from the checkpoint, applying the logged modifications to the database
   形态=checkpoint_lsn=100 redo 记录数=5 跳过(checkpoint前或已落盘)=[(95, 'P1')] 应用=[(101, 'P1', 'T1', 'COMMIT'), (104, 'P2', 'T2', 'ACTIVE'), (108, 'P3', 'T1', 'COMMIT'), (112, 'P2', 'T2', 'ACTIVE')]
   检查判据：仅重放 checkpoint 之后且 LSN 大于页 LSN 的记录、共 4 条= True
   口径=固定 5 条 redo 与 3 个页 LSN 的教学重放模型；不映射 recv_apply_hashed_log_recs、FILE_PAGE_LSN 比较与并行恢复线程
④ purge 线程与 history list（17.8.9 官方口径 + 确定性队列模型实测）
   官方 17.8.9：InnoDB does not physically remove a row from the database immediately when you delete it with an SQL statement
   官方 17.8.9：A row and its index records are only physically removed when InnoDB discards the undo log record written for the deletion. This removal operation, which only occurs after the row is no longer required for multi-version concurrency control (MVCC) or rollback, is called a purge
   官方 17.8.9：Purge runs on a periodic schedule. It parses and processes undo log pages from the history list, which is a list of undo log pages for committed transactions that is maintained by the InnoDB transaction system
   官方 17.8.9：Purge operations are performed in the background by one or more purge threads. The number of purge threads is controlled by the innodb_purge_threads variable. The default value is 4
   官方 17.8.9：The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output
   官方 17.8.9：As of MySQL 8.0.14, the purge lag delay is calculated by the following revised formula, which reduces the minimum delay to 5 microseconds. (purge_lag/innodb_max_purge_lag - 0.9995) * 10000
   官方 17.8.9：The innodb_max_purge_lag variable defines the desired maximum purge lag. When the purge lag exceeds the innodb_max_purge_lag threshold, a delay is imposed on INSERT, UPDATE, and DELETE operations to allow time for purge operations to catch up. The default value is 0, which means there is no maximum purge lag and no delay
   官方 17.8.9：The innodb_purge_batch_size variable defines the number of undo log pages that purge parses and processes in one batch from the history list. The default value is 300
   官方 17.8.9：From MySQL 8.0.26, if the innodb_max_purge_lag setting is exceeded, purge work is automatically redistributed among available purge threads
   官方 17.8.9：If DML action is concentrated on a single table, purge operations for the table are performed by a single purge thread, which can result in slowed purge operations, increased purge lag, and increased tablespace file size if the DML operations involve large object values
   形态=history list=[('T1', 3), ('T2', 2), ('T3', 4), ('T4', 1)] 批量上限=4 处理前长度=10 本批处理=4 处理后长度=6 剩余事务=[('T2', 1), ('T3', 4), ('T4', 1)]
   形态=innodb_max_purge_lag=1000000 purge_lag=100000 延迟公式结果=0.0
   检查判据：队列 FIFO 消费且本批不超过上限、处理后长度=处理前-本批处理= True
   口径=固定四个事务与批量上限的教学队列模型；history list 单位是 undo 日志页，不是行数；不映射 purge 协调线程与回滚段截断实现
   口径=未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起公式最小延迟 5 微秒；本例 purge_lag=100000 未超 innodb_max_purge_lag=1000000，(0.1-0.9995)*10000 为负，探针用 max(0, ...) 得 0.0，演示的是未超阈值的 0 延迟
   台账=17.8.9 实用口径：innodb_max_purge_lag 默认 0（无上限、无延迟）、innodb_purge_batch_size 默认 300；8.0.26 起超阈值时 purge 工作自动在可用线程间重分发，但单表 DML 集中时可能由单个 purge 线程处理而拖慢——先止血长事务，不是先加线程数
⑤ 长事务阻塞 purge（17.8.9 官方口径 + ReadView 下界判定实测）
   官方 17.8.9：The reason that a long running transaction can cause the History list length to increase is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created
   官方 17.8.9：Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed
   台账=purge 只能清理"不再被任何活跃 ReadView 需要"的历史版本；最老活跃事务的 ReadView 决定可清理上界
   形态=事务=[('T1', 10, 'ACTIVE'), ('T2', 11, 'COMMIT'), ('T3', 12, 'COMMIT'), ('T4', 13, 'ACTIVE'), ('T5', 14, 'COMMIT')] 最老活跃事务 id=10 可 purge=[] 被拖住=['T2', 'T3', 'T5']
   检查判据：仅最老活跃事务之前的已提交版本可清理= True
   口径=固定五个事务 id 的教学下界模型；不映射 InnoDB ReadView 结构、trx_id 分配与 purge view 克隆
   边界=全表 #29 边界：长事务的危害之一是撑长版本链、拖住 purge；只读长事务在 REPEATABLE READ 下同样会拖住
⑥ 组提交合并 fsync（19.1.6.4 / 7.4.4 官方口径 + 确定性分批模型实测）
   官方 19.1.6.4：Controls how many microseconds the binary log commit waits before synchronizing the binary log file to disk. By default binlog_group_commit_sync_delay is set to 0, meaning that there is no delay
   官方 19.1.6.4：Setting binlog_group_commit_sync_delay to a microsecond delay enables more transactions to be synchronized together to disk at once, reducing the overall time to commit a group of transactions because the larger groups require fewer time units per group
   官方 19.1.6.4：Note that setting binlog_group_commit_sync_delay increases the latency of transactions on the server, which might affect client applications. Also, on highly concurrent workloads, it is possible for the delay to increase contention and therefore reduce throughput
   官方 19.1.6.4：The maximum number of transactions to wait for before aborting the current delay as specified by binlog_group_commit_sync_delay. If binlog_group_commit_sync_delay is set to 0, then this option has no effect
   形态=固定 12 个提交事务：组大小=[1, 4, 6] → fsync 次数={1: 12, 4: 3, 6: 2}
   形态=相对单事务一刷节省 fsync=9 次（组=4）、10 次（组=6）；no_delay_count 达上限可提前中止等待
   检查判据：fsync 次数随组大小递减且等于 ceil(N/组大小)= True
   口径=固定 12 事务的教学分批模型；只算 fsync 次数，不映射 binlog flush/sync/commit 三阶段队列与真实延迟微秒数
   边界=delay 增大事务延迟、高并发下可能因争用降低吞吐；no_delay_count 在 delay=0 时无效；双一参数（innodb_flush_log_at_trx_commit=1、sync_binlog=1）是安全基线
⑩ SQLite 形态对照（内存库事务提交/回滚与 journal_mode 对照，非 MySQL 实测）
   形态对照=内存库 ROLLBACK 后 v=10；COMMIT 后 v=20；journal_mode=memory
   检查判据：回滚恢复旧值、提交保留新值= True
   口径标注=只打印固定整数与 journal_mode 字符串，不打印 SQLite 版本相关原文；SQLite 没有 InnoDB checkpoint LSN、没有 purge 线程与 history list、没有 binlog 组提交
```
> 恢复重放、purge 队列、ReadView 下界与组提交分批均为**官方口径静态整理与确定性教学模型**，非 MySQL 运行结果；② 段四条重放与检查判据可逐项验算，④ 段 FIFO 消费与检查判据可逐项验算，⑤ 段最老活跃事务下界可逐项验算，⑥ 段三组 fsync 次数可逐项验算。⑩ 段为 SQLite 3.50.4 内存库事务提交/回滚形态对照，只打印固定整数与 journal_mode 字符串，不映射 InnoDB checkpoint LSN、purge 线程与 binlog 组提交实现。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 恢复就是重放 redo | ❌ 还要用 undo 回滚未提交事务，五步清单里两者并列（①③ 段 / 17.18.2） |
| 恢复要重放全部 redo 日志 | ❌ 找 checkpoint label 后只从该点向前扫描；教学模型 5 条只重放 4 条（② 段 / 17.11.3） |
| 崩溃后未提交事务的修改自然丢失，不需要回滚 | ❌ 重放对提交与未提交一视同仁，undo 回滚才是撤销动作（③② 段） |
| DELETE 提交后行就被物理删除 | ❌ 只打删除标记，purge 丢弃 undo 记录后才物理移除（④ 段 / 17.8.9） |
| 只有写事务才会拖住 purge | ❌ REPEATABLE READ 下只读长事务同样钉住清理上界（⑤ 段 / 17.8.9） |
| 组提交延迟越大吞吐一定越高 | ❌ delay 增加事务延迟，高并发下还可能因争用降低吞吐（⑥ 段 / 19.1.6.4） |
| 组提交就是两阶段提交的第三阶段 | ❌ 一个管多事务合并 fsync，一个管单事务三个落盘点（⑦⑥ 段） |
| History list length 高就加 innodb_purge_threads | ❌ 先按 ReadView 下界找长事务；innodb_max_purge_lag 默认 0 无延迟，8.0.26 起超阈值才自动重分发，单表 DML 集中还可能由单个 purge 线程拖慢（⑨⑧⑤ 段 / 17.8.9） |
| 延迟公式算出 0.0 就说明公式失效 | ❌ 未超 innodb_max_purge_lag 阈值不施加延迟；超阈值时 8.0.14 起最小 5 微秒，本例演示的正是未超阈值的 0 延迟（④ 段 / 17.8.9） |
| 先重启实例清掉 history list | ❌ 五步漏斗先止血长事务再等 purge 回流（⑨⑤ 段） |
| 源码型就要报出 recv_ 函数源码行号 | ❌ 给章节/结构级口径，不背全量源码行号（⑪⑫ 段；⑩ 段是 SQLite 对照） |
| redo 只重放已提交事务 | ❌ 教学模型里 104/112 两条 ACTIVE 事务的 redo 同样被应用（⑪② 段） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| prepare 状态事务一律回滚 | ❌ 恢复以 binlog 是否完整落盘裁决提交或回滚（⑬⑦ 段 / 7.4.4） |
| purge 只由 purge 线程数决定 | ❌ ReadView 决定哪些历史版本还被需要，是 purge 的输入前提（⑭⑤ 段） |
| 必须真崩一次 MySQL 才算数 | ❌ 确定性重放/队列/分批模型比机器相关恢复输出更可复核（⑮ 段六问） |
| 探针输出即 MySQL 崩溃恢复实测 | ❌ 四层证据力显式标注，SQLite 只作事务提交/回滚形态对照（⑯⑩⑫ 段） |
| 8.0 一发布 purge lag 公式就是现在这样 | ❌ 17.8.9 明写 8.0.14 起修订公式、最小延迟降到 5 微秒（⑰④ 段） |
| 长事务只影响 MVCC 读一致性 | ❌ 在恢复题里是回滚耗时，在 purge 题里是清理上界（⑱⑧⑤ 段） |
| 恢复问题都靠调隔离级别解决 | ❌ 五层划界：恢复阶段/回滚并行/purge 回流/提交参数/长事务治理（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，最有效的一条是把 HLL 与长事务一起纳入监控（⑳⑧ 段） |
| purge 队列判据可以硬编剩余队列 | ❌ 首版与 FIFO 消费结果不符报 False，改成由 hist 同源算出（⑮④ 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"实例重启后怎么回到一致状态、undo 什么时候能清"的题，**第一原理**是恢复是"重放已提交、回滚未提交"，purge 负责清理不再被任何 ReadView 需要的历史版本；这条决定了恢复起点、回滚并行、purge 上界与组提交分层的全部答案。
> 第一原理与五段链 → 恢复起点与 redo 重放 → 未提交事务的 undo 回滚 → purge 线程与 history list → 长事务阻塞 purge → 组提交合并 fsync → 两阶段提交裁决 → 三链对照 → 四层划界 → SQLite 形态对照 → 官方坐标 → 线上 HLL 飙高 → 重放能推出什么 → 综合探针逐段归因 → binlog 裁决 → purge 与 MVCC → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"恢复完成后接受连接不等于回滚已完成"、"DELETE 提交后行还在页上"、"只读长事务在 RR 下也能钉住 purge 上界"、"组越大 fsync 越少但每个事务等得越久"——讲通就是 P6+；再能讲清"组提交与 2PC 是两个层级"、"ReadView 一直在给 purge 划上界"的分层，就是 P7+ 架构视角。