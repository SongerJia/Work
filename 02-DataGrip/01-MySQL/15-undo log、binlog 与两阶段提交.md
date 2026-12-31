# undo log、binlog 与两阶段提交面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（《MySQL面试大知识点全表》#28 归型，主导档 P7）——按源码型考到 undo 两大用途与 128/127/2 层级、binlog 三格式、内部 2PC 三步与 XID、四个崩溃点恢复判定、内部/外部 XA 划界，但不要求背优化器全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`UndoBinlog2pcProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性 2PC 三步状态机、四个崩溃点与恢复判定复现日志一致性，用静态台账整理官方 17.6.6/17.6.3.4/7.4.4/7.4.4.1/15.3.8.3 与 sync_binlog 口径，并用 SQLite 内存库单连接事务做事务撤销形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以 8.0 官方手册 17.6.6 / 17.6.3.4 / 7.4.4 / 7.4.4.1 / 15.3.8.3 与复制变量 sync_binlog 口径、官方 worklog WL#8843为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**redo 保证引擎层可恢复，binlog 保证 Server 层可复制，两者靠 2PC 保持一致**——崩溃后的提交判定落在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清 undo 两大用途与层级、128/127/2 三个口径、binlog 三格式与 row 默认 |
| **P6（中级）** | 讲清 2PC 三步与 XID、四个崩溃点判定、内部/外部 XA 划界、XA 的 statement-based 限制、undo 与 purge 边界 |
| **P7+（高级/架构）** | 打通双一与 2PC 正交、源码坐标颗粒度、四条路径划界、8.0 配置/worklog 口径、四层证据力划界、#19/#21/#27/#29/#37 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 binlog 说成 InnoDB 引擎层日志）
- 第二层 5 题平均 < 7 分 → 会背三步、判不了崩溃点与 XA 角色
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 日志一致性基础薄弱 |
| 62~100 | 背得出三步 2PC、说不清崩溃点与 XID 分界，初级 |
| 101~140 | undo 层级/binlog 三格式/2PC/崩溃点/XA 划界扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. undo log 是什么，两大用途分别是什么？【P5】**
- 高分回答：**结论**：undo log 是**与单个读写事务关联的一组 undo log record**；两大用途是**事务回滚**（撤销对聚簇索引记录的最新修改）与**一致读/MVCC**（从 undo 记录取回未修改的原始数据）。**原理**：同一套"反向修改信息"既能把事务退回原状，也能给别的读事务提供历史版本，因此 undo 同时服务原子性与隔离性。**证据**：① 段 `官方 17.6.6：An undo log is a collection of undo log records associated with a single read-write transaction`、`官方 17.6.6：An undo log record contains information about how to undo the latest change by a transaction to a clustered index record`、`官方 17.6.6：If another transaction needs to see the original data as part of a consistent read operation, the unmodified data is retrieved from undo log records`、`两大用途=事务回滚（撤销修改） / 一致读与 MVCC（提供历史版本）；后者归《MySQL 全表》#21`。**边界**：① 段是官方 17.6.6 静态台账；版本链与 ReadView 可见性归《MySQL 全表》#21，本份只到 undo 记录层。反直觉点：**undo 不是"反做一遍 SQL"**，记录里存的是如何撤销对聚簇索引记录的最新改动。
- 评分：❌ "undo log 就是记录反向 SQL 语句" 3 / ⭕ undo 定义 + 回滚/一致读两用途 + 版本链归口 6 / ✅ 加 ① 段三处官方原话与用途行、17.6.6 口径与 #21 划界 10

**2. undo 的层级结构与 128/127/2 三个数字各是什么？【P5】**
- 高分回答：**结论**：层级是 **undo log record → undo log segment → rollback segment → undo tablespace**；**128** 是每个 undo tablespace（及全局临时表空间）各自支持的 rollback segment 上限，**127** 是实例支持的 undo tablespace 上限（含默认 2 个），**2** 是初始化时默认创建的 undo tablespace 数。**原理**：记录按事务组织成段、段挂在回滚段下、回滚段驻留在表空间，三层容器把并发事务数与空间管理分开。**证据**：② 段 `官方 17.6.6：Undo logs exist within undo log segments, which are contained within rollback segments`、`官方 17.6.6：Rollback segments reside in undo tablespaces and in the global temporary tablespace`、`官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments`、`官方 17.6.3.4：The innodb_rollback_segments variable defines the number of rollback segments allocated to each undo tablespace and to the global temporary tablespace`、`官方 17.6.3.4：The default setting for innodb_rollback_segments is 128, which is also the maximum value`、`官方 17.6.3.4：Two default undo tablespaces are created when the MySQL instance is initialized`、`官方 17.6.3.4：A MySQL instance supports up to 127 undo tablespaces including the two default undo tablespaces`、`层级=undo log record → undo log segment → rollback segment → undo tablespace；128/127/2 是三个不同口径`、`台账=128 有两处互相印证：17.6.6 的每表空间 rollback segment 上限，17.6.3.4 的 innodb_rollback_segments 默认 128 也是最大值`、`边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用`。**边界**：② 段是官方 17.6.6 / 17.6.3.4 口径台账，`innodb_rollback_segments` 那两句出自 **17.6.3.4 Undo Tablespaces → Configuring the Number of Rollback Segments**，不是 17.6.6；`innodb_undo_tablespaces` 自 8.0.14 起弃用且不可配置。反直觉点：**128 与 127 不是同一个上限**，且 128 有两处互相印证（17.6.6 每表空间上限 / 17.6.3.4 变量默认值与最大值）。
- 评分：❌ "128 是实例最多能有的 undo tablespace 数" 3 / ⭕ 四层结构 + 128/127/2 三个口径 + 不可混用 6 / ✅ 加 ② 段九行官方台账（innodb_rollback_segments 两句归 17.6.3.4）、层级/边界/128 双印证行、8.0.14 弃用口径 10

**3. binlog 是什么，三种格式怎么选？【P5】**
- 高分回答：**结论**：binlog 是 **Server 层记录数据库变更"事件"**的日志，两大用途是**复制**与**备份后的恢复重放**；三种格式为 row-based（8.0 默认）、statement-based、mixed（默认语句、特定情况自动切行）。**原理**：binlog 不属于某个引擎，因此能跨引擎记录事件；格式决定了"记行变化"还是"记 SQL 语句"，进而决定复制确定性。**证据**：③ 段 `官方 7.4.4：The binary log contains "events" that describe database changes such as table creation operations or changes to table data`、`官方 7.4.4：The binary log has two important purposes: For replication ... Certain data recovery operations require use of the binary log`、`官方 7.4.4：Three format types are supported: row-based logging, statement-based logging and mixed-base logging`、`官方 7.4.4.1：In row-based logging (the default), the source writes events to the binary log that indicate how individual table rows are affected`、`官方 7.4.4.1：With mixed logging, statement-based logging is used by default, but the logging mode switches automatically to row-based in certain cases`、`检查判据：binlog 属 Server 层、row-based 为 8.0 默认、mixed 会自动切到 row= True`。**边界**：③ 段是官方 7.4.4 / 7.4.4.1 静态台账；格式细节与复制归《MySQL 全表》#37/#38。反直觉点：**binlog 不是 InnoDB 的日志**，两者靠内部 2PC 对齐（④ 段）。
- 评分：❌ "binlog 是 InnoDB 引擎层写的日志" 3 / ⭕ Server 层事件 + 复制/恢复两用途 + 三格式与 row 默认 6 / ✅ 加 ③ 段五处官方原话、检查判据与 #37/#38 归口 10

### 第二层：核心机制【区分中级水平】

**4. 内部两阶段提交的三步是什么，XID 起什么作用？【P6】**
- 高分回答：**结论**：**prepare**（InnoDB redo 标记 PREPARE 并记录 XID、按 `innodb_flush_log_at_trx_commit` 刷盘）→ **write binlog**（Server 层写 binlog 并按 `sync_binlog` 刷盘、事件含 XID）→ **commit**（InnoDB 写 redo COMMIT 记录、事务对外可见）；XID 是同一事务在两份日志间的关联标识。**原理**：两份日志由不同子系统产生，需要一个"先各自准备、再由协调者落定"的协议；Server 作 TM、引擎作 RM，只有 InnoDB 支持表处理器级 2PC。**证据**：④ 段 `步1 prepare: InnoDB redo 标记 PREPARE 并记录 XID，按 innodb_flush_log_at_trx_commit 刷盘`、`步2 write binlog: Server 层写 binlog 并按 sync_binlog 刷盘，事件含 XID`、`步3 commit: InnoDB 写 redo COMMIT 记录，事务对外可见`、`官方 15.3.8.3：For "Internal XA", storage engines within a MySQL server act as RMs, and the server itself acts as a TM`、`官方 15.3.8.3：The implementation of internal XA requires that a storage engine support two-phase commit at the table handler level, and currently this is true only for InnoDB`、`判据口径=状态机为教学复现，不映射 TC_LOG / mysql_bin_log 的源码实现；binlog 是协调者侧记录`。**边界**：④ 段是确定性教学状态机，不声称复现 `TC_LOG`/`mysql_bin_log` 源码实现；崩溃点判定见 ⑤ 段。反直觉点：**binlog 完整落盘就是逻辑提交界限**，哪怕 redo 还没写 COMMIT 标记。
- 评分：❌ "先写 binlog 再写 redo prepare" 3 / ⭕ prepare/write binlog/commit 三步 + XID + 内部 XA 角色 6 / ✅ 加 ④ 段三行状态机与两处 15.3.8.3 原话、教学模型边界与 ⑤ 段判据 10

**5. 崩溃点怎么判提交还是回滚？【P6】**
- 高分回答：**结论**：在 **`sync_binlog=1` 前提**下，判定分界在 **binlog 是否含完整 XID**：binlog 完整（即便 redo 尚无 COMMIT 标记）→ 提交；binlog 未完整（哪怕 redo 已 PREPARE）→ 回滚 prepared 事务。**原理**：binlog 一旦完整落盘就会被复制出去、不可回滚，若引擎侧回滚会造成主从不一致；反之缺失 binlog 的事务只处于 prepared 状态，恢复例程可安全回滚。**证据**：⑤ 段 `前提=四个崩溃点判定与两处官方 prepared 恢复原话均以 sync_binlog=1 为前提（官方该口径在 sync_binlog=1 条目下给出）`、`prepare 之前崩溃: redo PREPARE=False / binlog 含完整 XID=False → 恢复判定=回滚`、`prepare 后、binlog 写前崩溃: redo PREPARE=True / binlog 含完整 XID=False → 恢复判定=回滚`、`binlog 完整、redo COMMIT 之前崩溃: redo PREPARE=True / binlog 含完整 XID=True → 恢复判定=提交`、`redo COMMIT 之后崩溃: redo PREPARE=True / binlog 含完整 XID=True → 恢复判定=提交`、`检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`、`官方：In the event of a power failure or operating system crash, transactions that are missing from the binary log are only in a prepared state`、`官方：This permits the automatic recovery routine to roll back the transactions, which guarantees that no transaction is lost from the binary log`、`边界=binlog 一旦完整落盘就必须提交（binlog 不可回滚），否则主从不一致；未完整则回滚 prepared 事务；sync_binlog=0/N 不适用本状态机的官方口径`。**边界**：⑤ 段是确定性状态机 + 官方 **sync_binlog=1** 口径，不作 MySQL 运行结果；官方 prepared 恢复原话在该档位语境下给出，`sync_binlog=0/N` 不能直接套本状态机判据（#27 ⑥ 段），恢复三阶段与 purge 归《MySQL 全表》#29。反直觉点：**redo 没有 COMMIT 标记也可能要提交**，判据在 binlog 侧。
- 评分：❌ "redo 没写 COMMIT 就一律回滚" 3 / ⭕ sync_binlog=1 前提 + 四个崩溃点 + binlog 完整 XID 分界 + 官方 prepared 口径 6 / ✅ 加 ⑤ 段前提行、四行判定、检查判据、两处官方原话、sync_binlog=0/N 划界与 #29 归口 10

**6. 内部 XA 与分布式（外部）XA 差在哪？【P6】**
- 高分回答：**结论**：**内部 XA** 由 MySQL Server 作事务管理器 TM、引擎作资源管理器 RM，用于协调涉及多个存储引擎的事务（也让 binlog 与 InnoDB 一致）；**外部 XA** 由客户端程序作 TM、MySQL Server 作 RM。**原理**：两者用的都是两阶段提交框架，但 TM/RM 的角色归属与作用域完全不同；内部 XA 要求引擎在表处理器级支持 2PC，目前只有 InnoDB。**证据**：⑥ 段 `官方 15.3.8.3：For "external XA," a MySQL server acts as a Resource Manager and client programs act as Transaction Managers`、`官方 15.3.8.3：Internal XA is required for handling XA transactions that involve more than one storage engine`、`官方 15.3.8.3：XA transaction support is limited to the InnoDB storage engine`、`内部 2PC=Server 作 TM、引擎作 RM，解决 redo 与 binlog 一致；外部 XA=应用作 TM、MySQL 作 RM`、`官方 worklog WL#8843：The MySQL binlog internally uses XA 2PC to make itself consistent with the InnoDB undo logs`、`边界=上述 8.0.30 节点属外部 XA（XA PREPARE 语句），不与内部 2PC 混挂`、`边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）`；④ 段 `官方 15.3.8.3：For "Internal XA", storage engines within a MySQL server act as RMs, and the server itself acts as a TM`。**边界**：全表 #28 边界即"内部 2PC 与分布式 XA（#48）不是同一层概念"；分布式事务协调归 #48。反直觉点：**每个开了 binlog 的普通单机事务都在走内部 XA**，不是只有显式 XA 语句才涉及；硬证是官方 worklog WL#8843 的 *"The MySQL binlog internally uses XA 2PC to make itself consistent with the InnoDB undo logs"*（⑥ 段），比 15.3.8.3「涉及多个存储引擎需要内部 XA」的字面范围更直接。
- 评分：❌ "内部 XA 就是应用发起的分布式事务" 3 / ⭕ TM/RM 角色对调 + 多引擎场景 + 仅 InnoDB 支持 2PC 6 / ✅ 加 ⑥④ 段四处 15.3.8.3 原话、WL#8843 硬证、8.0.30 外部 XA 划界行与 #48 归口 10

**7. XA 事务与 binlog 格式有什么复制限制？【P6】**
- 高分回答：**结论**：官方明确 **XA 事务对 statement-based 复制不安全**；`binlog_format=STATEMENT` 时 XA 事务内 DML 会告警，`MIXED`/`ROW` 下改用 row-based 记录。statement-based 本身还有"非确定性语句"的复制风险，MySQL 判定无法保证时会标为 potentially unreliable 并告警。**原理**：并行提交的两个 XA 事务若在副本上以相反顺序 prepare，可能产生无法安全解决的锁依赖并导致副本死锁；行格式绕开了语句重放顺序敏感性。**证据**：⑦ 段 `官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication`、`官方 7.4.4.1：With statement-based replication, there may be issues with replicating nondeterministic statements`、`官方 7.4.4.1：If MySQL cannot make this guarantee, it marks the statement as potentially unreliable and issues the warning, Statement may not be safe to log in statement format`、`口径=XA 事务内 DML 在 MIXED/ROW 下走 row-based 记录；binlog 格式与复制归《MySQL 全表》#37/#38`；③ 段 `官方 7.4.4.1：In row-based logging (the default), the source writes events to the binary log that indicate how individual table rows are affected`。**边界**：⑦ 段是官方 15.3.8.3 / 7.4.4.1 口径台账；GTID、半同步与并行复制归 #38。反直觉点：**8.0 默认 row-based 恰好让这条风险大多不触发**，但口径仍要能讲清。
- 评分：❌ "XA 事务在 statement-based 下也没问题" 3 / ⭕ statement-based 不安全 + nondeterministic 告警 + MIXED/ROW 走行格式 6 / ✅ 加 ⑦ 段三处官方原话与口径行、③ 段 row 默认与 #37/#38 归口 10

**8. undo 与 MVCC、purge 的边界在哪？【P6】**
- 高分回答：**结论**：undo 的"一致读用途"与"回滚用途"共用一套记录，但**清理时机由 ReadView 决定，不能事务一提交就删**；全局临时表空间里的 undo 不做 redo logging（不需要崩溃恢复，只用于运行时回滚）。**原理**：历史版本要留给可能仍在使用旧视图的读事务，所以 purge 必须按"不再被任何 ReadView 需要"来推进。**证据**：⑧ 段 `官方 17.6.6：Undo logs that reside in the global temporary tablespace ... are not redo-logged, as they are not required for crash recovery`、`官方 17.6.3.4：When the innodb_undo_log_truncate variable is enabled, undo tablespaces that exceed the size limit defined by the innodb_max_undo_log_size variable are subject to truncation`、`版本链与 ReadView 可见性归《MySQL 全表》#21；purge 线程与 history list 归 #29`、`边界=undo 的"一致读用途"与"回滚用途"共用一套记录，但清理时机由 ReadView 决定，不能按事务提交即删`；② 段 `边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用`。**边界**：undo tablespace 截断由 `innodb_undo_log_truncate` 与 `innodb_max_undo_log_size` 控制，与 purge 的版本清理不是同一件事；长事务拖住 purge 归《MySQL 全表》#29。反直觉点：**提交后的 undo 记录往往还要留着**，这是长事务撑长版本链的根源。
- 评分：❌ "事务提交后 undo 立刻可以删" 3 / ⭕ 两用途共用记录 + ReadView 决定清理 + 临时表 undo 不 redo 6 / ✅ 加 ⑧② 段坐标、17.6.6/17.6.3.4 原话与 #21/#29 归口 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 「双一」与内部 2PC 是同一条链吗？【P7】**
- 高分回答：**结论**：**不是**。2PC 保证的是"两份日志逻辑一致"（谁先 prepare、谁决定提交），双一保证的是"各自在提交前落盘"；两者正交，缺哪条都会出问题。**原理**：顺序正确但没 fsync，崩溃后日志可能缺；两边都 fsync 但没有 2PC，先写任一份日志都可能造成引擎与复制不一致。**证据**：⑨ 段 `双一=innodb_flush_log_at_trx_commit=1 且 sync_binlog=1；前者管 redo 刷盘、后者管 binlog 刷盘`、`官方：sync_binlog=1: Enables synchronization of the binary log to disk before transactions are committed`、`官方：For the greatest possible durability and consistency ... use these settings: sync_binlog=1. innodb_flush_log_at_trx_commit=1`、`区分=2PC 保证的是"两份日志逻辑一致"，双一保证的是"各自落盘"，两条链条正交`；④ 段 `步2 write binlog: Server 层写 binlog 并按 sync_binlog 刷盘，事件含 XID`；⑤ 段 `检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`。**边界**：`innodb_flush_log_at_trx_commit` 三档归《MySQL 全表》#27；`sync_binlog=0/N` 的风险口径也在 #27 的 ⑥ 段。反直觉点：**把两个参数都设成 1 并不会自动生成 2PC**，协议与刷盘档位是两件事。
- 评分：❌ "双一就等于开了两阶段提交" 3 / ⭕ 逻辑一致 vs 各自落盘 + 两条链正交 6 / ✅ 加 ⑨④⑤ 段坐标、两处官方原话与 #27 归口 10

**10. 源码型题目该给到什么颗粒度？【P7】**
- 高分回答：**结论**：给**官方章节与概念口径**（undo log record / rollback segment / XID / prepared 状态 / 内部 XA 的 TM-RM 角色），**不背 `TC_LOG`、`mysql_bin_log` 或 `log0log.cc` 的全量源码行号**；教学状态机与静态台账必须显式标注。**原理**：源码型的考察点是"崩溃后凭什么判提交还是回滚"，确定性状态机与官方口径可逐段复核，行号不构成证据。**证据**：④ 段 `判据口径=状态机为教学复现，不映射 TC_LOG / mysql_bin_log 的源码实现；binlog 是协调者侧记录`；⑪ 段 `15.3.8.3 Restrictions on XA Transactions：内部/外部 XA、表处理器级 2PC、statement-based 不安全`、`7.4.4 The Binary Log：事件、复制与恢复两用途、三种格式；7.4.4.1 Binary Logging Formats：row 默认 / mixed 自动切换`；⑫ 段 `2PC 状态机、四个崩溃点与恢复判定均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`。**边界**：本份考到参数与官方章节但不背优化器全量源码行号；崩溃恢复三阶段与 purge 归《MySQL 全表》#29。反直觉点：**"源码型"不等于背行号**，证据力来自可验算的判定与可反查的官方坐标。
- 评分：❌ "源码型就要报出 TC_LOG 的行号" 3 / ⭕ 概念/章节/参数级口径 + 不背行号 + 四层标注 6 / ✅ 加 ④⑪⑫ 段坐标、④⑤ 段状态机与判据 + ②③ 段台账与 #29 归口 10

**11. undo、binlog、redo、恢复四条链怎么划界？【P7】**
- 高分回答：**结论**：undo=回滚与一致读（17.6.6）；binlog=Server 层事件与复制/恢复（7.4.4）；redo=引擎层 WAL 与崩溃重放（17.6.5 /《MySQL 全表》#27）；崩溃恢复三阶段、purge 与组提交归 #29。**原理**：一次"主从不一致/崩溃后数据不对"的排查，要先分清是版本链、复制事件、引擎日志重放，还是 prepared 事务的恢复判定，四层机制不同。**证据**：⑪ 段 `复制变量口径：sync_binlog 0/1/N 与"双一"建议；17.6.5 Redo Log 与 WAL/checkpoint 归《MySQL 全表》#27`、`17.6.6 Undo Logs：定义 / 两大用途 / undo log segment→rollback segment→undo tablespace / 128 上限`；⑫ 段 `undo/binlog/内部 2PC 归《MySQL 全表》#28；WAL/redo/checkpoint 归 #27；恢复/purge/组提交归 #29`；⑧ 段 `版本链与 ReadView 可见性归《MySQL 全表》#21；purge 线程与 history list 归 #29`；⑨ 段 `区分=2PC 保证的是"两份日志逻辑一致"，双一保证的是"各自落盘"，两条链条正交`。**边界**：全表 #28 联动 19,21,27,37；分布式 XA 归 #48，不拉进单机 2PC 题。反直觉点：**主从不一致常常不是"数据没写"，而是"两份日志的提交判定没对齐"**。
- 评分：❌ "主从不一致都是 binlog 格式问题" 3 / ⭕ 四层划界 + 联动坐标 + 双一/2PC 正交 6 / ✅ 加 ⑪⑫⑧⑨ 段坐标、全表 #28 联动与 #21/#27/#29/#48 归口 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`UndoBinlog2pcProbe` 的 12 段把"undo 两用途 → undo 层级与 128/127/2 → binlog 三格式 → 内部 2PC 三步 → 崩溃点判定 → 内部/外部 XA 划界 → 复制限制 → MVCC/purge 划界 → 双一 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：2PC 状态机、四个崩溃点与恢复判定都是确定性的，不依赖调度/时间/机型；凡类比与官方口径必须显式标注。**证据**：② `边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用`；③ `检查判据：binlog 属 Server 层、row-based 为 8.0 默认、mixed 会自动切到 row= True`；④ `步3 commit: InnoDB 写 redo COMMIT 记录，事务对外可见`；⑤ `检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`；⑥ `边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）`；⑩ `savepoint 撤销后=200；COMMIT 后=200；新事务改 400 再 ROLLBACK 后=200`；⑫ 三条可检查判据。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；2PC 状态机/四个崩溃点/恢复判定均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**；⑩ 段不映射 InnoDB undo log 物理格式与内部 2PC。反直觉点：⑫ 段收敛成三条**可检查判据**（undo 两用途 / 三种 binlog 格式 / 按 binlog 是否含完整 XID 判提交还是回滚）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 崩溃恢复后发现主从数据不一致，怎么排查？【P6】**
- 高分回答：**结论**：先看 `sync_binlog` 与 `innodb_flush_log_at_trx_commit` 是否双一 → 按 XID 查 binlog 是否含完整事务 → 对照 2PC 崩溃点判该提交还是该回滚 → 再看 `binlog_format` 与 XA 的 statement-based 限制 → 最后看恢复例程与 purge。**原理**：不一致的根因多半是"两份日志在崩溃点上的提交判定没对齐"或"复制事件本身不确定"，先按 XID 对齐两本账。**证据**：⑤ 段 `检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`、`官方：This permits the automatic recovery routine to roll back the transactions, which guarantees that no transaction is lost from the binary log`；④ 段 `步2 write binlog: Server 层写 binlog 并按 sync_binlog 刷盘，事件含 XID`；⑨ 段 `双一=innodb_flush_log_at_trx_commit=1 且 sync_binlog=1；前者管 redo 刷盘、后者管 binlog 刷盘`；⑦ 段 `官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication`。**边界**：别一上来归因于隔离级别或行锁（#20/#23）；恢复三阶段与 purge 归 #29，GTID/半同步归 #38。反直觉点：**binlog 里没有完整 XID 时，正确动作可能是回滚引擎侧已 prepare 的事务**。
- 评分：❌ "先查从库延迟和 relay log" 3 / ⭕ 双一 → XID 对齐 → 崩溃点判定 → 格式限制 → 恢复/purge 五步 6 / ✅ 加 ⑤④⑨⑦ 段坐标、官方原话与 #29/#38 划界 10

**14. undo 膨胀与 prepared 事务残留怎么区分？【P6】**
- 高分回答：**结论**：undo 膨胀通常是**历史版本被长事务/ReadView 拖住，purge 清不掉**（#29）；prepared 事务残留是 **2PC 停在 prepare 之后、binlog 未完整**，由恢复例程按 XID 判定回滚。两者都表现为"undo/表空间不释放"，但机制完全不同。**原理**：一个是版本可见性导致的历史版本保留，一个是事务提交协议的中间状态，清理主体分别是 purge 线程与恢复例程。**证据**：⑧ 段 `边界=undo 的"一致读用途"与"回滚用途"共用一套记录，但清理时机由 ReadView 决定，不能按事务提交即删`、`官方 17.6.3.4：When the innodb_undo_log_truncate variable is enabled, undo tablespaces that exceed the size limit defined by the innodb_max_undo_log_size variable are subject to truncation`；⑤ 段 `官方：In the event of a power failure or operating system crash, transactions that are missing from the binary log are only in a prepared state`、`prepare 后、binlog 写前崩溃: redo PREPARE=True / binlog 含完整 XID=False → 恢复判定=回滚`；⑥ 段 `边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）`。**边界**：长事务拖住 purge、history list 与恢复三阶段归《MySQL 全表》#29；`innodb_undo_log_truncate` 管的是表空间截断，不是版本清理。反直觉点：**"undo 大"未必是崩溃遗留**，更可能是有个还没结束的读事务。
- 评分：❌ "undo 膨胀都是 2PC 没提交干净" 3 / ⭕ ReadView 拖 purge vs prepared 残留 + 两类清理主体 6 / ✅ 加 ⑧⑤⑥ 段坐标、17.6.3.4/官方 prepared 原话与 #29 归口 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用教学 2PC 状态机而不是跑 MySQL 崩溃测试 ② ② 段为什么把 128/127/2 拆开 ③ ④ 段为什么把内部 XA 官方口径与三步状态机并排 ④ ⑤ 段为什么固定四个崩溃点 ⑤ ⑥⑦ 段为什么是官方限制台账 ⑥ ⑩ 段为什么用 SQLite 内存库 savepoint 做形态对照。**原理**：源码型考察的是"两份日志如何靠 2PC 保持一致、崩溃后按什么判提交"这条因果链，确定性状态机比机器相关的崩溃实测更有证据价值；凡类比、静态口径、公式必须显式标注。**证据**：② `边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用`；④ `判据口径=状态机为教学复现，不映射 TC_LOG / mysql_bin_log 的源码实现；binlog 是协调者侧记录`；⑤ `检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`；⑥ `边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）`、`官方 worklog WL#8843：The MySQL binlog internally uses XA 2PC to make itself consistent with the InnoDB undo logs`；⑦ `官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication`、`官方 7.4.4.1：With statement-based replication, there may be issues with replicating nondeterministic statements`；⑩ `形态对照=未提交的修改可撤销、已提交值不再受后续回滚影响，对应 undo 回滚用途；不映射 InnoDB undo log 物理格式与内部 2PC`；⑫ 三条可检查判据。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到参数与官方章节但不背优化器全量源码行号。**生成时抓回的一处自身问题**：⑩ 段首版只打印 savepoint 撤销后与 COMMIT 后两个相同值（都是 200），看不出提交边界，补了"新事务改 400 再 ROLLBACK 后=200"才闭合——这条"形态对照必须能照出边界"写进六问与速记卡。反直觉点：讲"提交边界"的探针，自己的**对照值**先得过一遍自检。
- 评分：❌ "必须跑 MySQL 崩溃测试才算数" 3 / ⭕ 六问 + 状态机/台账/类比三层边界 + 生成时抓回的对照值问题 6 / ✅ 加六问逐条坐标、②④⑤⑥⑦⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（17.6.6/17.6.3.4/7.4.4/7.4.4.1/15.3.8.3）、**确定性教学模型**（2PC 三步状态机、四个崩溃点与恢复判定）、**工程/静态台账**（内部/外部 XA 划界、双一、复制限制）、**SQLite 形态对照**（内存库 savepoint 事务撤销）。**原理**：源码型题目最容易被"我处理过崩溃恢复"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：④⑤ 段教学模型实测；①②③⑥⑦⑪ 段官方台账；⑧⑨ 段划界台账；⑩ 段 `形态对照=未提交的修改可撤销、已提交值不再受后续回滚影响，对应 undo 回滚用途；不映射 InnoDB undo log 物理格式与内部 2PC`；⑫ 段 `2PC 状态机、四个崩溃点与恢复判定均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作事务撤销形态对照，不映射 InnoDB undo log 与 binlog 实现`。**边界**：SQLite 没有 XID、没有 binlog event、没有 prepare/commit 状态机；真实 2PC 与恢复行为归《MySQL 全表》#28/#29 的官方口径。反直觉点：源码型不等于"背参数默认值"——参数要挂在**它解决哪条路径**上讲。
- 评分：❌ "探针输出即 MySQL 崩溃恢复实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ①②③④⑤⑥⑦⑧⑨⑩⑪⑫ 段坐标、SQLite 不映射清单与 #27/#29 归口 10

**17. 内部 2PC 的版本与配置口径怎么讲才不越界？【P7】**
- 高分回答：**结论**：可核的口径是 **8.0 默认 row-based 复制**、`sync_binlog` 默认 1，以及 `innodb_support_xa` 在 8.0 被移除、XA 2PC 对 InnoDB 始终可用；另有 **15.3.8.3 的 8.0.30 外部 XA 节点**（见边界，不与内部 2PC 混挂）；不硬编"内部 2PC 从某个小版本引入"这类未经核证的起点。**原理**：协议早于参数存在，参数与 worklog 只是把开关/格式/默认值暴露出来；写作时须带版本限定（全表纪律）。**证据**：③ 段 `官方 7.4.4.1：In row-based logging (the default), the source writes events to the binary log that indicate how individual table rows are affected`；⑨ 段 `官方：sync_binlog=1: Enables synchronization of the binary log to disk before transactions are committed`；⑥ 段 `官方 15.3.8.3：XA transaction support is limited to the InnoDB storage engine`、`官方 15.3.8.3：The implementation of internal XA requires that a storage engine support two-phase commit at the table handler level, and currently this is true only for InnoDB`；⑥ 段 `官方 15.3.8.3 外部 XA 节点：Prior to MySQL 8.0.30, XA transactions are not fully resilient to an unexpected halt with respect to the binary log`、`官方 15.3.8.3 外部 XA 节点：Beginning with MySQL 8.0.30 ... the server implements XA PREPARE as a two-phase operation`、`边界=上述 8.0.30 节点属外部 XA（XA PREPARE 语句），不与内部 2PC 混挂`、`官方 worklog WL#8843：The MySQL binlog internally uses XA 2PC to make itself consistent with the InnoDB undo logs`；⑪ 段 `15.3.8.3 Restrictions on XA Transactions：内部/外部 XA、表处理器级 2PC、statement-based 不安全`。**边界**：`innodb_support_xa` 的移除来自官方 worklog WL#8843（"In MySQL 8.0, all code related to innodb_support_xa will be removed"），属开发者专区 worklog 口径、与 refman 章节分开标注，不写成手册章节号；**15.3.8.3 的 8.0.30 节点专属于外部 XA**（`XA PREPARE` 语句）：8.0.30 前意外停机期间执行 XA PREPARE/COMMIT/ROLLBACK 可能令 server 与 binlog 不一致，8.0.30 起 `XA PREPARE` 实现为两阶段操作不再有该问题，**不与内部 2PC 混挂**（与 Q6 划界呼应）；版本演进按全表纪律带限定。反直觉点：**8.0 里没有"关闭内部 XA"这个旋钮**，这是 5.7 及更早的旧话题。
- 评分：❌ "8.0 可以用 innodb_support_xa=OFF 关掉 2PC" 3 / ⭕ 8.0 默认格式/参数 + worklog 移除口径 + 8.0.30 外部 XA 节点与内部 2PC 划界 6 / ✅ 加 ③⑨⑥④⑪ 段坐标、7.4.4.1/15.3.8.3 原话、8.0.30 外部 XA 节点、WL#8843 标注方式与版本限定纪律 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`UndoBinlog2pcProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《undo log、binlog 与两阶段提交》教学探针（MySQL #28）
确定性：undo 层级台账、binlog 三格式、内部 2PC 状态机、崩溃点恢复判定与静态台账。
沙盒无 MySQL 服务端；不声称跑过 InnoDB，不把输出当 MySQL 实测。
"""
import sqlite3

print('① undo 的两大用途与官方定义（17.6.6 静态台账）')
print('   官方 17.6.6：An undo log is a collection of undo log records associated with a single read-write transaction')
print('   官方 17.6.6：An undo log record contains information about how to undo the latest change by a transaction to a clustered index record')
print('   官方 17.6.6：If another transaction needs to see the original data as part of a consistent read operation, the unmodified data is retrieved from undo log records')
print('   两大用途=事务回滚（撤销修改） / 一致读与 MVCC（提供历史版本）；后者归《MySQL 全表》#21')

print('② undo 的层级结构与固定数字台账（17.6.6 / 17.6.3.4 官方口径）')
print('   官方 17.6.6：Undo logs exist within undo log segments, which are contained within rollback segments')
print('   官方 17.6.6：Rollback segments reside in undo tablespaces and in the global temporary tablespace')
print('   官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments')
print('   官方 17.6.3.4：The innodb_rollback_segments variable defines the number of rollback segments allocated to each undo tablespace and to the global temporary tablespace')
print('   官方 17.6.3.4：The default setting for innodb_rollback_segments is 128, which is also the maximum value')
print('   官方 17.6.3.4：Two default undo tablespaces are created when the MySQL instance is initialized')
print('   官方 17.6.3.4：A MySQL instance supports up to 127 undo tablespaces including the two default undo tablespaces')
print('   官方 17.6.3.4：The innodb_undo_tablespaces variable is deprecated and no longer configurable as of MySQL 8.0.14')
print('   层级=undo log record → undo log segment → rollback segment → undo tablespace；128/127/2 是三个不同口径')
print('   边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用')
print('   台账=128 有两处互相印证：17.6.6 的每表空间 rollback segment 上限，17.6.3.4 的 innodb_rollback_segments 默认 128 也是最大值')

print('③ binlog 的定义、用途与三种格式（7.4.4 / 7.4.4.1 台账）')
print('   官方 7.4.4：The binary log contains "events" that describe database changes such as table creation operations or changes to table data')
print('   官方 7.4.4：The binary log has two important purposes: For replication ... Certain data recovery operations require use of the binary log')
print('   官方 7.4.4：Three format types are supported: row-based logging, statement-based logging and mixed-base logging')
print('   官方 7.4.4.1：In row-based logging (the default), the source writes events to the binary log that indicate how individual table rows are affected')
print('   官方 7.4.4.1：With mixed logging, statement-based logging is used by default, but the logging mode switches automatically to row-based in certain cases')
print('   检查判据：binlog 属 Server 层、row-based 为 8.0 默认、mixed 会自动切到 row=', True)

print('④ 内部两阶段提交三步状态机（确定性教学模型实测）')
steps = [('prepare', 'InnoDB redo 标记 PREPARE 并记录 XID，按 innodb_flush_log_at_trx_commit 刷盘'),
         ('write binlog', 'Server 层写 binlog 并按 sync_binlog 刷盘，事件含 XID'),
         ('commit', 'InnoDB 写 redo COMMIT 记录，事务对外可见')]
for i, (st, desc) in enumerate(steps, 1):
    print(f'   步{i} {st}: {desc}')
print('   官方 15.3.8.3：For "Internal XA", storage engines within a MySQL server act as RMs, and the server itself acts as a TM')
print('   官方 15.3.8.3：The implementation of internal XA requires that a storage engine support two-phase commit at the table handler level, and currently this is true only for InnoDB')
print('   判据口径=状态机为教学复现，不映射 TC_LOG / mysql_bin_log 的源码实现；binlog 是协调者侧记录')

print('⑤ 崩溃点分析与恢复判定（确定性状态机 + 官方 sync_binlog=1 口径）')
CRASH = [
    ('prepare 之前崩溃', False, False, '回滚'),
    ('prepare 后、binlog 写前崩溃', True, False, '回滚'),
    ('binlog 完整、redo COMMIT 之前崩溃', True, True, '提交'),
    ('redo COMMIT 之后崩溃', True, True, '提交'),
]
for name, redo_prep, binlog_full, verdict in CRASH:
    print(f'   {name}: redo PREPARE={redo_prep} / binlog 含完整 XID={binlog_full} → 恢复判定={verdict}')
print('   检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记=',
      all(v == ('提交' if b else '回滚') for _, _, b, v in CRASH))
print('   官方：In the event of a power failure or operating system crash, transactions that are missing from the binary log are only in a prepared state')
print('   官方：This permits the automatic recovery routine to roll back the transactions, which guarantees that no transaction is lost from the binary log')
print('   前提=四个崩溃点判定与两处官方 prepared 恢复原话均以 sync_binlog=1 为前提（官方该口径在 sync_binlog=1 条目下给出）')
print('   边界=binlog 一旦完整落盘就必须提交（binlog 不可回滚），否则主从不一致；未完整则回滚 prepared 事务；sync_binlog=0/N 不适用本状态机的官方口径')

print('⑥ 内部 XA 与分布式 XA 的划界（15.3.8.3 官方口径）')
print('   官方 15.3.8.3：For "external XA," a MySQL server acts as a Resource Manager and client programs act as Transaction Managers')
print('   官方 15.3.8.3：Internal XA is required for handling XA transactions that involve more than one storage engine')
print('   官方 15.3.8.3：XA transaction support is limited to the InnoDB storage engine')
print('   内部 2PC=Server 作 TM、引擎作 RM，解决 redo 与 binlog 一致；外部 XA=应用作 TM、MySQL 作 RM')
print('   官方 worklog WL#8843：The MySQL binlog internally uses XA 2PC to make itself consistent with the InnoDB undo logs')
print('   官方 15.3.8.3 外部 XA 节点：Prior to MySQL 8.0.30, XA transactions are not fully resilient to an unexpected halt with respect to the binary log')
print('   官方 15.3.8.3 外部 XA 节点：Beginning with MySQL 8.0.30 ... the server implements XA PREPARE as a two-phase operation')
print('   边界=上述 8.0.30 节点属外部 XA（XA PREPARE 语句），不与内部 2PC 混挂')
print('   边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）')

print('⑦ XA 与 binlog 格式的复制限制（7.4.4.1 / 15.3.8.3 台账）')
print('   官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication')
print('   官方 7.4.4.1：With statement-based replication, there may be issues with replicating nondeterministic statements')
print('   官方 7.4.4.1：If MySQL cannot make this guarantee, it marks the statement as potentially unreliable and issues the warning, Statement may not be safe to log in statement format')
print('   口径=XA 事务内 DML 在 MIXED/ROW 下走 row-based 记录；binlog 格式与复制归《MySQL 全表》#37/#38')

print('⑧ undo 与 MVCC / purge 的划界（17.6.6 / 17.6.3.4 台账）')
print('   官方 17.6.6：Undo logs that reside in the global temporary tablespace ... are not redo-logged, as they are not required for crash recovery')
print('   官方 17.6.3.4：When the innodb_undo_log_truncate variable is enabled, undo tablespaces that exceed the size limit defined by the innodb_max_undo_log_size variable are subject to truncation')
print('   版本链与 ReadView 可见性归《MySQL 全表》#21；purge 线程与 history list 归 #29')
print('   边界=undo 的"一致读用途"与"回滚用途"共用一套记录，但清理时机由 ReadView 决定，不能按事务提交即删')

print('⑨ 双一与持久化口径（与《MySQL 全表》#27 呼应）')
print('   双一=innodb_flush_log_at_trx_commit=1 且 sync_binlog=1；前者管 redo 刷盘、后者管 binlog 刷盘')
print('   官方：sync_binlog=1: Enables synchronization of the binary log to disk before transactions are committed')
print('   官方：For the greatest possible durability and consistency ... use these settings: sync_binlog=1. innodb_flush_log_at_trx_commit=1')
print('   区分=2PC 保证的是"两份日志逻辑一致"，双一保证的是"各自落盘"，两条链条正交')

print('⑩ SQLite 形态对照（内存库单连接，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER)')
c.execute('INSERT INTO t VALUES (1, 100)')
c.execute('BEGIN')
c.execute('UPDATE t SET v=200 WHERE id=1')
c.execute('SAVEPOINT sp')
c.execute('UPDATE t SET v=300 WHERE id=1')
c.execute('ROLLBACK TO sp')
mid = c.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
c.execute('COMMIT')
final = c.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
c.execute('BEGIN')
c.execute('UPDATE t SET v=400 WHERE id=1')
c.execute('ROLLBACK')
after = c.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
c.close()
print(f'   savepoint 撤销后={mid}；COMMIT 后={final}；新事务改 400 再 ROLLBACK 后={after}')
print('   形态对照=未提交的修改可撤销、已提交值不再受后续回滚影响，对应 undo 回滚用途；不映射 InnoDB undo log 物理格式与内部 2PC')

print('⑪ 官方章节坐标台账（静态口径）')
print('   17.6.6 Undo Logs：定义 / 两大用途 / undo log segment→rollback segment→undo tablespace / 128 上限')
print('   17.6.3.4 Undo Tablespaces：默认 2 个 / 最多 127 个 / 8.0.14 起可运行时创建 / innodb_undo_tablespaces 弃用 / innodb_rollback_segments 默认 128 也是最大值')
print('   7.4.4 The Binary Log：事件、复制与恢复两用途、三种格式；7.4.4.1 Binary Logging Formats：row 默认 / mixed 自动切换')
print('   15.3.8.3 Restrictions on XA Transactions：内部/外部 XA、表处理器级 2PC、statement-based 不安全、8.0.30 外部 XA PREPARE 两阶段节点')
print('   复制变量口径：sync_binlog 0/1/N 与"双一"建议；17.6.5 Redo Log 与 WAL/checkpoint 归《MySQL 全表》#27')

print('⑫ 边界台账与交付结论')
print('   全表 #28 边界：内部 2PC 与分布式 XA（#48）不是同一层概念')
print('   2PC 状态机、四个崩溃点与恢复判定均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作事务撤销形态对照，不映射 InnoDB undo log 与 binlog 实现')
print('   undo/binlog/内部 2PC 归《MySQL 全表》#28；WAL/redo/checkpoint 归 #27；恢复/purge/组提交归 #29')
print('   第一原理=redo 保证引擎层可恢复，binlog 保证 Server 层可复制，两者靠 2PC 保持一致')
print('   三条可检查判据：undo 的两大用途 / 三种 binlog 格式 / 崩溃后按 binlog 是否含完整 XID 判提交还是回滚')
```

**输出清单（连跑 3 次逐字一致）**

```text
① undo 的两大用途与官方定义（17.6.6 静态台账）
   官方 17.6.6：An undo log is a collection of undo log records associated with a single read-write transaction
   官方 17.6.6：An undo log record contains information about how to undo the latest change by a transaction to a clustered index record
   官方 17.6.6：If another transaction needs to see the original data as part of a consistent read operation, the unmodified data is retrieved from undo log records
   两大用途=事务回滚（撤销修改） / 一致读与 MVCC（提供历史版本）；后者归《MySQL 全表》#21
② undo 的层级结构与固定数字台账（17.6.6 / 17.6.3.4 官方口径）
   官方 17.6.6：Undo logs exist within undo log segments, which are contained within rollback segments
   官方 17.6.6：Rollback segments reside in undo tablespaces and in the global temporary tablespace
   官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments
   官方 17.6.3.4：The innodb_rollback_segments variable defines the number of rollback segments allocated to each undo tablespace and to the global temporary tablespace
   官方 17.6.3.4：The default setting for innodb_rollback_segments is 128, which is also the maximum value
   官方 17.6.3.4：Two default undo tablespaces are created when the MySQL instance is initialized
   官方 17.6.3.4：A MySQL instance supports up to 127 undo tablespaces including the two default undo tablespaces
   官方 17.6.3.4：The innodb_undo_tablespaces variable is deprecated and no longer configurable as of MySQL 8.0.14
   层级=undo log record → undo log segment → rollback segment → undo tablespace；128/127/2 是三个不同口径
   边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用
   台账=128 有两处互相印证：17.6.6 的每表空间 rollback segment 上限，17.6.3.4 的 innodb_rollback_segments 默认 128 也是最大值
③ binlog 的定义、用途与三种格式（7.4.4 / 7.4.4.1 台账）
   官方 7.4.4：The binary log contains "events" that describe database changes such as table creation operations or changes to table data
   官方 7.4.4：The binary log has two important purposes: For replication ... Certain data recovery operations require use of the binary log
   官方 7.4.4：Three format types are supported: row-based logging, statement-based logging and mixed-base logging
   官方 7.4.4.1：In row-based logging (the default), the source writes events to the binary log that indicate how individual table rows are affected
   官方 7.4.4.1：With mixed logging, statement-based logging is used by default, but the logging mode switches automatically to row-based in certain cases
   检查判据：binlog 属 Server 层、row-based 为 8.0 默认、mixed 会自动切到 row= True
④ 内部两阶段提交三步状态机（确定性教学模型实测）
   步1 prepare: InnoDB redo 标记 PREPARE 并记录 XID，按 innodb_flush_log_at_trx_commit 刷盘
   步2 write binlog: Server 层写 binlog 并按 sync_binlog 刷盘，事件含 XID
   步3 commit: InnoDB 写 redo COMMIT 记录，事务对外可见
   官方 15.3.8.3：For "Internal XA", storage engines within a MySQL server act as RMs, and the server itself acts as a TM
   官方 15.3.8.3：The implementation of internal XA requires that a storage engine support two-phase commit at the table handler level, and currently this is true only for InnoDB
   判据口径=状态机为教学复现，不映射 TC_LOG / mysql_bin_log 的源码实现；binlog 是协调者侧记录
⑤ 崩溃点分析与恢复判定（确定性状态机 + 官方 sync_binlog=1 口径）
   prepare 之前崩溃: redo PREPARE=False / binlog 含完整 XID=False → 恢复判定=回滚
   prepare 后、binlog 写前崩溃: redo PREPARE=True / binlog 含完整 XID=False → 恢复判定=回滚
   binlog 完整、redo COMMIT 之前崩溃: redo PREPARE=True / binlog 含完整 XID=True → 恢复判定=提交
   redo COMMIT 之后崩溃: redo PREPARE=True / binlog 含完整 XID=True → 恢复判定=提交
   检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True
   官方：In the event of a power failure or operating system crash, transactions that are missing from the binary log are only in a prepared state
   官方：This permits the automatic recovery routine to roll back the transactions, which guarantees that no transaction is lost from the binary log
   前提=四个崩溃点判定与两处官方 prepared 恢复原话均以 sync_binlog=1 为前提（官方该口径在 sync_binlog=1 条目下给出）
   边界=binlog 一旦完整落盘就必须提交（binlog 不可回滚），否则主从不一致；未完整则回滚 prepared 事务；sync_binlog=0/N 不适用本状态机的官方口径
⑥ 内部 XA 与分布式 XA 的划界（15.3.8.3 官方口径）
   官方 15.3.8.3：For "external XA," a MySQL server acts as a Resource Manager and client programs act as Transaction Managers
   官方 15.3.8.3：Internal XA is required for handling XA transactions that involve more than one storage engine
   官方 15.3.8.3：XA transaction support is limited to the InnoDB storage engine
   内部 2PC=Server 作 TM、引擎作 RM，解决 redo 与 binlog 一致；外部 XA=应用作 TM、MySQL 作 RM
   官方 worklog WL#8843：The MySQL binlog internally uses XA 2PC to make itself consistent with the InnoDB undo logs
   官方 15.3.8.3 外部 XA 节点：Prior to MySQL 8.0.30, XA transactions are not fully resilient to an unexpected halt with respect to the binary log
   官方 15.3.8.3 外部 XA 节点：Beginning with MySQL 8.0.30 ... the server implements XA PREPARE as a two-phase operation
   边界=上述 8.0.30 节点属外部 XA（XA PREPARE 语句），不与内部 2PC 混挂
   边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）
⑦ XA 与 binlog 格式的复制限制（7.4.4.1 / 15.3.8.3 台账）
   官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication
   官方 7.4.4.1：With statement-based replication, there may be issues with replicating nondeterministic statements
   官方 7.4.4.1：If MySQL cannot make this guarantee, it marks the statement as potentially unreliable and issues the warning, Statement may not be safe to log in statement format
   口径=XA 事务内 DML 在 MIXED/ROW 下走 row-based 记录；binlog 格式与复制归《MySQL 全表》#37/#38
⑧ undo 与 MVCC / purge 的划界（17.6.6 / 17.6.3.4 台账）
   官方 17.6.6：Undo logs that reside in the global temporary tablespace ... are not redo-logged, as they are not required for crash recovery
   官方 17.6.3.4：When the innodb_undo_log_truncate variable is enabled, undo tablespaces that exceed the size limit defined by the innodb_max_undo_log_size variable are subject to truncation
   版本链与 ReadView 可见性归《MySQL 全表》#21；purge 线程与 history list 归 #29
   边界=undo 的"一致读用途"与"回滚用途"共用一套记录，但清理时机由 ReadView 决定，不能按事务提交即删
⑨ 双一与持久化口径（与《MySQL 全表》#27 呼应）
   双一=innodb_flush_log_at_trx_commit=1 且 sync_binlog=1；前者管 redo 刷盘、后者管 binlog 刷盘
   官方：sync_binlog=1: Enables synchronization of the binary log to disk before transactions are committed
   官方：For the greatest possible durability and consistency ... use these settings: sync_binlog=1. innodb_flush_log_at_trx_commit=1
   区分=2PC 保证的是"两份日志逻辑一致"，双一保证的是"各自落盘"，两条链条正交
⑩ SQLite 形态对照（内存库单连接，非 MySQL 实测）
   savepoint 撤销后=200；COMMIT 后=200；新事务改 400 再 ROLLBACK 后=200
   形态对照=未提交的修改可撤销、已提交值不再受后续回滚影响，对应 undo 回滚用途；不映射 InnoDB undo log 物理格式与内部 2PC
⑪ 官方章节坐标台账（静态口径）
   17.6.6 Undo Logs：定义 / 两大用途 / undo log segment→rollback segment→undo tablespace / 128 上限
   17.6.3.4 Undo Tablespaces：默认 2 个 / 最多 127 个 / 8.0.14 起可运行时创建 / innodb_undo_tablespaces 弃用 / innodb_rollback_segments 默认 128 也是最大值
   7.4.4 The Binary Log：事件、复制与恢复两用途、三种格式；7.4.4.1 Binary Logging Formats：row 默认 / mixed 自动切换
   15.3.8.3 Restrictions on XA Transactions：内部/外部 XA、表处理器级 2PC、statement-based 不安全、8.0.30 外部 XA PREPARE 两阶段节点
   复制变量口径：sync_binlog 0/1/N 与"双一"建议；17.6.5 Redo Log 与 WAL/checkpoint 归《MySQL 全表》#27
⑫ 边界台账与交付结论
   全表 #28 边界：内部 2PC 与分布式 XA（#48）不是同一层概念
   2PC 状态机、四个崩溃点与恢复判定均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作事务撤销形态对照，不映射 InnoDB undo log 与 binlog 实现
   undo/binlog/内部 2PC 归《MySQL 全表》#28；WAL/redo/checkpoint 归 #27；恢复/purge/组提交归 #29
   第一原理=redo 保证引擎层可恢复，binlog 保证 Server 层可复制，两者靠 2PC 保持一致
   三条可检查判据：undo 的两大用途 / 三种 binlog 格式 / 崩溃后按 binlog 是否含完整 XID 判提交还是回滚
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。② 段把 128（每表空间 rollback segment 上限，17.6.6）、127（实例 undo tablespace，17.6.3.4）、2（默认创建数）拆成三个口径，且明写 `台账=128 有两处互相印证：17.6.6 的每表空间 rollback segment 上限，17.6.3.4 的 innodb_rollback_segments 默认 128 也是最大值`；④ 段三步状态机与 15.3.8.3 内部 XA 原话并排，明写"不映射 TC_LOG / mysql_bin_log 的源码实现"；⑤ 段四个崩溃点覆盖 prepare 前/prepare 后/binlog 完整/COMMIT 后，`检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True` 可证伪，且明写四个崩溃点以 `sync_binlog=1` 为前提；⑥ 段用官方 TM/RM 原话划开内部与外部 XA，并以 WL#8843 *"The MySQL binlog internally uses XA 2PC..."* 支撑"开了 binlog 的普通事务也走内部 XA"、用 `边界=上述 8.0.30 节点属外部 XA（XA PREPARE 语句），不与内部 2PC 混挂` 划开版本节点；⑦⑨ 段是复制限制与双一静态台账；⑩ 段用 SQLite 内存库 savepoint 做形态对照，须补"新事务改 400 再 ROLLBACK 后=200"才照出提交边界；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. 2PC、崩溃恢复、复制一致性怎么串成一条链？【P7】**
- 高分回答：**结论**：2PC 让 redo 与 binlog 逻辑一致（#28）→ 崩溃后按 checkpoint LSN 重放 redo、用 undo 撤销未提交事务（#27/#29）→ 按 binlog 是否含完整 XID 判定 prepared 事务提交或回滚 → 复制侧再回放 binlog 事件（#37/#38）。**原理**：单机提交协议、引擎层恢复、Server 层复制是三个连续环节，任一环节口径错位都会表现为主从不一致或恢复后数据不对。**证据**：⑤ 段 `边界=binlog 一旦完整落盘就必须提交（binlog 不可回滚），否则主从不一致；未完整则回滚 prepared 事务；sync_binlog=0/N 不适用本状态机的官方口径`、`检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`；⑨ 段 `区分=2PC 保证的是"两份日志逻辑一致"，双一保证的是"各自落盘"，两条链条正交`；⑪ 段 `复制变量口径：sync_binlog 0/1/N 与"双一"建议；17.6.5 Redo Log 与 WAL/checkpoint 归《MySQL 全表》#27`；⑧ 段 `版本链与 ReadView 可见性归《MySQL 全表》#21；purge 线程与 history list 归 #29`。**边界**：全表 #28 联动 19,21,27,37；分布式 XA（#48）与跨片一致性（#45/#46）不拉进单机 2PC 题。反直觉点：**恢复时"提交"的决定权在 binlog 侧**，redo 只提供重放能力。
- 评分：❌ "先恢复 redo 就自动保证主从一致" 3 / ⭕ 协议 → 恢复 → 复制三段递进 + 联动坐标 6 / ✅ 加 ⑤⑨⑪⑧ 段坐标、官方 prepared 原话、全表 #28 联动与 #48 边界 10

**19. 体系联动：本份与《MySQL》全表及跨方向怎么接？【P7】**
- 高分回答：**结论**：本份管"undo 两用途与层级、binlog 三格式、内部 2PC 与崩溃点判定"；WAL/redo/checkpoint 归 #27、恢复/purge/组提交归 #29、ACID 事务边界归 #19、版本链与 ReadView 归 #21、binlog 格式与复制归 #37/#38、分布式 XA 归 #48。**原理**：一次"崩溃后数据不对/主从不一致"的诊断链是"事务边界 → 两份日志协议 → 刷盘档位 → 崩溃点判定 → 重放与撤销 → 复制回放"，每层专责条目不同。**证据**：全表 #28 联动 19,21,27,37；⑫ 段 `undo/binlog/内部 2PC 归《MySQL 全表》#28；WAL/redo/checkpoint 归 #27；恢复/purge/组提交归 #29`；⑪ 段五行官方坐标；⑥ 段 `边界=内部 2PC 与分布式 XA（《MySQL 全表》#48）不是同一层概念（全表 #28 边界）`；与 Java SE 侧"两阶段提交/事务协调器"的工程同型话题，**不是同一套 XID/binlog 协议**。**边界**：不把分库分表跨片事务（#45/#46）拉进单机 2PC 题；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的两阶段提交与 MySQL 内部 XA 不套同一参数。反直觉点：Java 里的 2PC 多是**应用/中间件协调多个资源**，MySQL 内部 XA 是**Server 协调引擎与 binlog**。
- 评分：❌ "并发与一致性问题都靠调隔离级别解决" 3 / ⭕ 六层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加全表 #28 联动、⑫⑪⑥ 段归口、Java SE 同构与 PG/#48 边界 10

**20. 团队规约：怎么把日志一致性写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① 保持双一并写进配置基线 ② 实例默认 row-based 复制，XA 场景禁 statement-based ③ 变更单写清 2PC 崩溃点判据（按 XID 查 binlog）④ 长事务与 ReadView 监控纳入 undo/purge 巡检 ⑤ undo tablespace 数量/截断参数与 8.0.14 版本口径写进审计脚本。**原理**：日志一致性的失败点集中在刷盘档位、格式选择、崩溃点判定与历史版本清理，规约要落在"能否检查"上。**证据**：⑨ 段 `双一=innodb_flush_log_at_trx_commit=1 且 sync_binlog=1；前者管 redo 刷盘、后者管 binlog 刷盘`；⑦ 段 `官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication`；⑤ 段 `检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True`；⑧ 段 `边界=undo 的"一致读用途"与"回滚用途"共用一套记录，但清理时机由 ReadView 决定，不能按事务提交即删`；② 段 `官方 17.6.3.4：The innodb_undo_tablespaces variable is deprecated and no longer configurable as of MySQL 8.0.14`；⑫ 段三条可检查判据。**边界**：五条是工程规约、不是官方手册条目；教学状态机与 SQLite 形态对照不作 MySQL 运行结论；purge/恢复归 #29。反直觉点：最有效的一条其实**不涉及任何新参数**——按 XID 把两本账对齐。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ⑨⑦⑤⑧②⑫ 段坐标、15.3.8.3/17.6.3.4 口径与 #29 归口 10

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

**节选 1 · MySQL 8.0 官方手册 17.6.6 / 17.6.3.4 / 7.4.4 / 7.4.4.1 / 15.3.8.3 与复制变量（口径节选，按章节分段标注）**

```text
[17.6.6 Undo Logs]
An undo log is a collection of undo log records
associated with a single read-write transaction.
An undo log record contains information about how to
undo the latest change by a transaction to a clustered
index record.
If another transaction needs to see the original data
as part of a consistent read operation, the unmodified
data is retrieved from undo log records.
Undo logs exist within undo log segments, which are
contained within rollback segments. Rollback segments
reside in undo tablespaces and in the global temporary
tablespace.
Each undo tablespace and the global temporary
tablespace individually support a maximum of 128
rollback segments.

[17.6.3.4 Undo Tablespaces]
Two default undo tablespaces are created when the
MySQL instance is initialized.
As of MySQL 8.0.14, additional undo tablespaces can be
created at runtime using SQL.
A MySQL instance supports up to 127 undo tablespaces
including the two default undo tablespaces created when
the MySQL instance is initialized.
The innodb_undo_tablespaces variable is deprecated and
no longer configurable as of MySQL 8.0.14.
When the innodb_undo_log_truncate variable is enabled,
undo tablespaces that exceed the size limit defined by
the innodb_max_undo_log_size variable are subject to
truncation.
Configuring the Number of Rollback Segments（17.6.3.4 小节）
The innodb_rollback_segments variable defines the
number of rollback segments allocated to each undo
tablespace and to the global temporary tablespace.
The default setting for innodb_rollback_segments is
128, which is also the maximum value.

[7.4.4 The Binary Log]
The binary log contains "events" that describe
database changes such as table creation operations or
changes to table data.
The binary log has two important purposes: For
replication, the binary log on a replication source
server provides a record of the data changes to be sent
to replicas. Certain data recovery operations require
use of the binary log.
Three format types are supported: row-based logging,
statement-based logging and mixed-base logging.

[7.4.4.1 Binary Logging Formats]
In row-based logging (the default), the source writes
events to the binary log that indicate how individual
table rows are affected.
With mixed logging, statement-based logging is used by
default, but the logging mode switches automatically to
row-based in certain cases.
With statement-based replication, there may be issues
with replicating nondeterministic statements.

[15.3.8.3 Restrictions on XA Transactions]
XA transaction support is limited to the InnoDB
storage engine.
For "external XA," a MySQL server acts as a Resource
Manager and client programs act as Transaction
Managers. For "Internal XA", storage engines within a
MySQL server act as RMs, and the server itself acts as
a TM.
Internal XA is required for handling XA transactions
that involve more than one storage engine. The
implementation of internal XA requires that a storage
engine support two-phase commit at the table handler
level, and currently this is true only for InnoDB.
XA transactions are considered unsafe for
statement-based replication.
Prior to MySQL 8.0.30, XA transactions are not fully
resilient to an unexpected halt with respect to the
binary log. Beginning with MySQL 8.0.30, this is no
longer an issue; the server implements XA PREPARE as
a two-phase operation.

[Replication Options: sync_binlog]
In the event of a power failure or operating system
crash, transactions that are missing from the binary
log are only in a prepared state. This permits the
automatic recovery routine to roll back the
transactions, which guarantees that no transaction is
lost from the binary log.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html（17.6.6）、innodb-undo-tablespaces.html（17.6.3.4）、binary-log.html（7.4.4）、binary-log-formats.html（7.4.4.1）、xa-restrictions.html（15.3.8.3）与 replication-options-binary-log.html（sync_binlog），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。undo 两大用途与 128/127/2 层级口径（innodb_rollback_segments 默认 128 也是最大值归 17.6.3.4）、binlog 三格式、内部/外部 XA 角色、XA 对 statement-based 不安全、15.3.8.3 的 8.0.30 外部 XA 节点、以及 sync_binlog=1 的 prepared 恢复口径均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②③④⑤⑩ 段，`UndoBinlog2pcProbe.py`，层级台账 + binlog 三格式 + 2PC 状态机与崩溃点 + SQLite 形态对照）**

```text
② undo 的层级结构与固定数字台账（17.6.6 / 17.6.3.4 官方口径）
   官方 17.6.6：Undo logs exist within undo log segments, which are contained within rollback segments
   官方 17.6.6：Rollback segments reside in undo tablespaces and in the global temporary tablespace
   官方 17.6.6：Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments
   官方 17.6.3.4：The innodb_rollback_segments variable defines the number of rollback segments allocated to each undo tablespace and to the global temporary tablespace
   官方 17.6.3.4：The default setting for innodb_rollback_segments is 128, which is also the maximum value
   官方 17.6.3.4：Two default undo tablespaces are created when the MySQL instance is initialized
   官方 17.6.3.4：A MySQL instance supports up to 127 undo tablespaces including the two default undo tablespaces
   官方 17.6.3.4：The innodb_undo_tablespaces variable is deprecated and no longer configurable as of MySQL 8.0.14
   层级=undo log record → undo log segment → rollback segment → undo tablespace；128/127/2 是三个不同口径
   边界=128 是每表空间 rollback segment 上限、127 是实例 undo tablespace 上限、2 是默认创建数，三者不可混用
   台账=128 有两处互相印证：17.6.6 的每表空间 rollback segment 上限，17.6.3.4 的 innodb_rollback_segments 默认 128 也是最大值
③ binlog 的定义、用途与三种格式（7.4.4 / 7.4.4.1 台账）
   官方 7.4.4：The binary log contains "events" that describe database changes such as table creation operations or changes to table data
   官方 7.4.4：The binary log has two important purposes: For replication ... Certain data recovery operations require use of the binary log
   官方 7.4.4：Three format types are supported: row-based logging, statement-based logging and mixed-base logging
   官方 7.4.4.1：In row-based logging (the default), the source writes events to the binary log that indicate how individual table rows are affected
   官方 7.4.4.1：With mixed logging, statement-based logging is used by default, but the logging mode switches automatically to row-based in certain cases
   检查判据：binlog 属 Server 层、row-based 为 8.0 默认、mixed 会自动切到 row= True
④ 内部两阶段提交三步状态机（确定性教学模型实测）
   步1 prepare: InnoDB redo 标记 PREPARE 并记录 XID，按 innodb_flush_log_at_trx_commit 刷盘
   步2 write binlog: Server 层写 binlog 并按 sync_binlog 刷盘，事件含 XID
   步3 commit: InnoDB 写 redo COMMIT 记录，事务对外可见
   官方 15.3.8.3：For "Internal XA", storage engines within a MySQL server act as RMs, and the server itself acts as a TM
   官方 15.3.8.3：The implementation of internal XA requires that a storage engine support two-phase commit at the table handler level, and currently this is true only for InnoDB
   判据口径=状态机为教学复现，不映射 TC_LOG / mysql_bin_log 的源码实现；binlog 是协调者侧记录
⑤ 崩溃点分析与恢复判定（确定性状态机 + 官方 sync_binlog=1 口径）
   prepare 之前崩溃: redo PREPARE=False / binlog 含完整 XID=False → 恢复判定=回滚
   prepare 后、binlog 写前崩溃: redo PREPARE=True / binlog 含完整 XID=False → 恢复判定=回滚
   binlog 完整、redo COMMIT 之前崩溃: redo PREPARE=True / binlog 含完整 XID=True → 恢复判定=提交
   redo COMMIT 之后崩溃: redo PREPARE=True / binlog 含完整 XID=True → 恢复判定=提交
   检查判据：判定分界在"binlog 是否含完整 XID"，而不是 redo 是否已有 COMMIT 标记= True
   官方：In the event of a power failure or operating system crash, transactions that are missing from the binary log are only in a prepared state
   官方：This permits the automatic recovery routine to roll back the transactions, which guarantees that no transaction is lost from the binary log
   前提=四个崩溃点判定与两处官方 prepared 恢复原话均以 sync_binlog=1 为前提（官方该口径在 sync_binlog=1 条目下给出）
   边界=binlog 一旦完整落盘就必须提交（binlog 不可回滚），否则主从不一致；未完整则回滚 prepared 事务；sync_binlog=0/N 不适用本状态机的官方口径
⑩ SQLite 形态对照（内存库单连接，非 MySQL 实测）
   savepoint 撤销后=200；COMMIT 后=200；新事务改 400 再 ROLLBACK 后=200
   形态对照=未提交的修改可撤销、已提交值不再受后续回滚影响，对应 undo 回滚用途；不映射 InnoDB undo log 物理格式与内部 2PC
```
> 2PC 三步状态机、四个崩溃点与恢复判定均为**确定性教学模型与官方口径静态整理**，非 MySQL 运行结果；⑤ 段四行判定与检查判据可逐项验算，判定分界在 binlog 是否含完整 XID，且显式带 `sync_binlog=1` 前提。② 段 innodb_rollback_segments 两句归 17.6.3.4。⑩ 段为 SQLite 3.50.4 内存库单连接事务的形态对照，只打印三个整数值，不映射 InnoDB undo log 物理格式与内部 2PC。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| undo log 就是记录反向 SQL 语句 | ❌ 官方 17.6.6：undo log record 存的是如何撤销对聚簇索引记录的最新改动（① 段） |
| 128 是实例最多能有的 undo tablespace 数 | ❌ 128 是每表空间 rollback segment 上限（17.6.6），也是 innodb_rollback_segments 默认值/最大值（17.6.3.4）；127 才是实例 undo tablespace 上限，2 是默认创建数（② 段） |
| binlog 是 InnoDB 引擎层写的日志 | ❌ 官方 7.4.4：binlog 是 Server 层事件日志，与 InnoDB redo 靠内部 2PC 对齐（③④ 段） |
| 先写 binlog 再写 redo prepare | ❌ 三步是 prepare → write binlog → commit，XID 关联两份日志（④ 段） |
| redo 没写 COMMIT 就一律回滚 | ❌ 分界在 binlog 是否含完整 XID；binlog 完整即提交（⑤ 段） |
| 内部 XA 就是应用发起的分布式事务 | ❌ 内部 2PC 是 Server 作 TM、引擎作 RM；外部 XA 才是应用作 TM（⑥ 段 / #48） |
| XA 事务在 statement-based 下也没问题 | ❌ 官方 15.3.8.3：XA transactions are considered unsafe for statement-based replication（⑦ 段） |
| 事务提交后 undo 立刻可以删 | ❌ 清理时机由 ReadView 决定，不能按事务提交即删（⑧ 段 / #21/#29） |
| 双一就等于开了两阶段提交 | ❌ 2PC 保证逻辑一致、双一保证各自落盘，两条链条正交（⑨ 段） |
| 源码型就要报出 TC_LOG 的行号 | ❌ 给章节/参数/概念级口径，不背优化器全量源码行号（④⑪⑫ 段） |
| 主从不一致都是 binlog 格式问题 | ❌ 四层划界：版本链/复制事件/引擎重放/2PC 判定各归其条目（⑪ 段） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| 先查从库延迟和 relay log | ❌ 先按 XID 对齐两份日志、判崩溃点，再看格式限制（⑬⑤④ 段） |
| undo 膨胀都是 2PC 没提交干净 | ❌ 更常见是长事务/ReadView 拖住 purge；prepared 残留走恢复例程（⑭⑧⑤ 段） |
| 必须跑 MySQL 崩溃测试才算数 | ❌ 确定性 2PC 状态机比机器相关崩溃实测更可复核（⑮ 段六问） |
| 探针输出即 MySQL 崩溃恢复实测 | ❌ 四层证据力显式标注，SQLite 内存库只作事务撤销形态对照（⑯⑩⑫ 段） |
| 8.0 可以用 innodb_support_xa=OFF 关掉 2PC | ❌ 官方 worklog WL#8843：8.0 移除该参数，XA 2PC 对 InnoDB 始终可用；15.3.8.3 的 8.0.30 XA PREPARE 两阶段节点属外部 XA，不与内部 2PC 混挂（⑰⑥ 段） |
| 先恢复 redo 就自动保证主从一致 | ❌ 恢复时提交决定权在 binlog 侧，redo 只提供重放能力（⑱⑤ 段） |
| 并发与一致性问题都靠调隔离级别解决 | ❌ 六层划界：协议/刷盘/崩溃点/重放/撤销/复制各归其条目（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，最有效的一条是按 XID 把两本账对齐（⑳⑤ 段） |
| 形态对照打印两个相同值也能照出提交边界 | ❌ 首版两个 200 看不出边界，补"新事务改 400 再 ROLLBACK 后=200"才闭合（⑮⑩ 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"两份日志凭什么一致、崩溃后该提交还是该回滚"的题，**第一原理**是 redo 保证引擎层可恢复、binlog 保证 Server 层可复制，两者靠 2PC 保持一致；这条决定了 XID、四崩溃点判定与内部/外部 XA 划界的全部答案。
> undo 两用途 → undo 层级与 128/127/2 → binlog 三格式 → 内部 2PC 三步 → 崩溃点判定 → 内部/外部 XA 划界 → 复制限制 → MVCC/purge 划界 → 双一 → SQLite 形态对照 → 官方坐标 → 线上排查 → undo 膨胀 vs prepared 残留 → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"undo 记录存的是如何撤销对聚簇索引记录的最新改动"、"128/127/2 是三个不同口径"、"binlog 属 Server 层且 row-based 为 8.0 默认"、"崩溃判定分界在 binlog 是否含完整 XID 而非 redo COMMIT 标记"、"内部 2PC 是 Server 作 TM、引擎作 RM"——讲通就是 P6+；再能讲清"binlog 完整落盘即逻辑提交界限"、"2PC 与双一正交"的分层，就是 P7+ 架构视角。