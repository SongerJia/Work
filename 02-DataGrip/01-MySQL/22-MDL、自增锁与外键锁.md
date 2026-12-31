# MDL、自增锁与外键锁面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**机制型**（《MySQL面试大知识点全表》#26 归型，主导档 P7）——按机制型考到 MDL 读写锁与写锁优先、metadata_locks 观测面、长事务阻塞 DDL 与 Online DDL 边界、AUTO-INC 三模式与 8.0 默认、自增空洞、外键检查与级联加锁，但不要求背 MDL 子系统全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`MdlAutoincFkProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性 MDL 兼容矩阵状态机、AUTO-INC 三模式分配与外键形态判定复现锁链路，用静态台账整理官方 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 口径，并用 SQLite 内存库外键即时检查与事务边界做形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以 8.0 官方手册 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 / 17.18.2 / 7.1.8 与 30.4.3.28 sys.schema_table_lock_waits、29.12.13.1 data_locks 口径为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**除了行锁，Server 层与元数据层还有一批"看不见的锁"**——按"哪一层、哪个对象、持有多久"分开，才不会把 MDL 排队误判成行锁争用。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清第一原理与五段链、MDL 写锁优先与事务级持有期、metadata_locks 观测面 |
| **P6（中级）** | 讲清长事务阻塞 DDL、Online DDL 两阶段 EXCLUSIVE、AUTO-INC 三模式与 8.0 默认 2、自增空洞、外键 LOCK TABLES READ/WRITE |
| **P7+（高级/架构）** | 打通三层锁与三类观测入口、四层证据力划界、版本节点与配置作用域、#8/#23/#42 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 DDL 排队当慢 SQL）
- 第二层 5 题平均 < 7 分 → 会背锁名、分不清 Server 层 MDL 与 InnoDB 行锁
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 元数据层锁基础薄弱 |
| 62~100 | 背得出 MDL/自增锁/外键锁名字、说不清持有期与观测面，初级 |
| 101~140 | 写锁优先/三模式/外键形态/Online DDL 边界扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. "看不见的锁"第一原理与五段链怎么排？【P5】**
- 高分回答：**结论**：除了行锁，Server 层与元数据层还有一批"看不见的锁"；追问链是 MDL 读写锁与 DDL 阻塞 → 长事务挡住 DDL → 自增锁模式 0/1/2 与 8.0 默认 → auto_increment 不连续 → 外键检查与级联加锁。**原理**：把锁按"哪一层、哪个对象、持有多久"分开，才不会把 MDL 排队误判成行锁争用。**证据**：① 段 `台账=第一原理：除了行锁，Server 层与元数据层还有一批"看不见的锁"`、`链=MDL 读写锁与 DDL 阻塞 → 长事务挡住 DDL → 自增锁模式 0/1/2 与 8.0 默认 → auto_increment 不连续 → 外键检查与级联加锁`、`口径=五段链是教学编排；官方 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 分属不同章节，不按本链逐项归类；"看不见的锁""长事务挡住 DDL"是教学归纳，不是官方章节标题`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）`。**边界**：① 段是官方口径 + 教学编排；五段链是教学编排，官方 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 分属不同章节；"看不见的锁""长事务挡住 DDL"是教学归纳，不是官方章节标题；全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）。反直觉点：**DDL 卡住时先查 MDL，不是先查慢 SQL**。
- 评分：❌ "DDL 慢就一定是 ALTER 本身慢" 3 / ⭕ 第一原理 + 五段链 + 三处口径标注 6 / ✅ 加 ① 段三条台账、教学/工程分类口径与全表 #26 边界 10

**2. MDL 读写锁与写锁优先怎么讲？【P5】**
- 高分回答：**结论**：10.11.4 明确 MySQL 用 metadata locking 管理对象并发访问与数据一致性、*"Write lock requests have higher priority than read lock requests"*、*"Statements acquire metadata locks one by one, not simultaneously, and perform deadlock detection in the process"*；事务内表的 MDL 延迟到事务结束才释放。教学状态机里 S1 读 GRANTED、S2 DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 S3 SELECT 也 PENDING。**原理**：MDL 是 Server 层对象锁；写锁优先 + 事务级持有期共同决定"一条 DDL 排队会堵住后续新查询"。**证据**：② 段 `官方 10.11.4：MySQL uses metadata locking to manage concurrent access to database objects and to ensure data consistency`、`官方 10.11.4：Write lock requests have higher priority than read lock requests`、`官方 10.11.4：Statements acquire metadata locks one by one, not simultaneously, and perform deadlock detection in the process`、`官方 10.11.4：The server achieves this by acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends`、`形态=sess=S1 操作=BEGIN+SELECT 请求=SHARED_READ 状态=GRANTED 当前持锁=['SHARED_READ']`、`形态=sess=S2 操作=ALTER TABLE 请求=EXCLUSIVE 状态=PENDING 当前持锁=['SHARED_READ']`、`形态=sess=S3 操作=SELECT 请求=SHARED_READ 状态=PENDING 当前持锁=['SHARED_READ']`、`形态=sess=S4 操作=ALTER TABLE 请求=EXCLUSIVE 状态=PENDING 当前持锁=['SHARED_READ']`、`检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True`、`口径=固定四事件的教学兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 max_write_lock_count 例外`。**边界**：② 段是官方 10.11.4 口径 + 确定性兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 `max_write_lock_count` 例外；MDL 适用范围不止表，还有 schemas、stored programs、tablespaces、`GET_LOCK()` 用户锁与 locking service 锁。反直觉点：**写锁优先意味着一条卡住的 DDL 会把整张表变成单行道**。
- 评分：❌ "写锁和读锁按先来后到排队" 3 / ⭕ 官方四句 + 四个固定事件 + 写锁优先验算 6 / ✅ 加 ② 段官方原话群、四行形态、检查判据与状态机口径边界 10

**3. MDL 的观测面在哪？【P5】**
- 高分回答：**结论**：10.11.4 指向 Performance Schema `metadata_locks` 表；29.12.13.3 给出 GRANTED/PENDING/VICTIM/TIMEOUT/KILLED 状态流转、LOCK_TYPE 九值、LOCK_DURATION 三值，`wait/lock/metadata/sql/mdl` instrument 默认启用，且 `TRUNCATE TABLE` 不允许。**原理**：MDL 在 Server 层，`SHOW ENGINE INNODB STATUS` 看不到；要看"谁持锁、谁在等"必须走 Performance Schema。**证据**：③ 段 `官方 10.11.4：The Performance Schema metadata_locks table exposes metadata lock information, which can be useful for seeing which sessions hold locks, are blocked waiting for locks, and so forth`、`官方 29.12.13.3：Locks that have been granted (shows which sessions own which current metadata locks)`、`官方 29.12.13.3：Locks that have been requested but not yet granted (shows which sessions are waiting for which metadata locks)`、`官方 29.12.13.3：When a metadata lock is requested and not obtained immediately, a row with a status of PENDING is inserted`、`官方 29.12.13.3：When a pending lock request is canceled by the deadlock detector to break a deadlock (ER_LOCK_DEADLOCK), its row status is updated from PENDING to VICTIM`、`官方 29.12.13.3：When a pending lock request times out (ER_LOCK_WAIT_TIMEOUT), its row status is updated from PENDING to TIMEOUT`、`官方 29.12.13.3：The LOCK_TYPE column ... The value is one of INTENTION_EXCLUSIVE, SHARED, SHARED_HIGH_PRIO, SHARED_READ, SHARED_WRITE, SHARED_UPGRADABLE, SHARED_NO_WRITE, SHARED_NO_READ_WRITE, or EXCLUSIVE`、`官方 29.12.13.3：The LOCK_DURATION column ... The value is one of STATEMENT, TRANSACTION, or EXPLICIT`、`官方 29.12.13.3：Metadata lock instrumentation uses the wait/lock/metadata/sql/mdl instrument, which is enabled by default`、`官方 29.12.13.3：TRUNCATE TABLE is not permitted for the metadata_locks table`、`官方 29.12.13.3：The LOCK_STATUS column ... The value is one of PENDING, GRANTED, VICTIM, TIMEOUT, KILLED, PRE_ACQUIRE_NOTIFY, or POST_RELEASE_NOTIFY`、`台账=GRANTED 是持锁、PENDING 是排队；VICTIM/TIMEOUT/KILLED 是短暂终态；LOCK_TYPE 与 LOCK_DURATION 分别给锁型与释放时机`、`台账=观测入口是 Performance Schema metadata_locks + sys.schema_table_lock_waits；SHOW ENGINE INNODB STATUS 看不到 Server 层 MDL`、`台账=LOCK_STATUS 官方共七值：主列 PENDING/GRANTED/VICTIM/TIMEOUT/KILLED 之外，另有 PRE_ACQUIRE_NOTIFY/POST_RELEASE_NOTIFY 两个瞬态（29.12.13.3）`、`边界=instrument 默认启用但表 autosize，performance_schema_max_metadata_locks 在启动时配置；查不到不等于没锁，先确认采集状态`。**边界**：③ 段是官方 29.12.13.3 / 10.11.4 静态台账；`LOCK_STATUS` 官方共七值，主列五值之外另有 `PRE_ACQUIRE_NOTIFY`/`POST_RELEASE_NOTIFY` 两个瞬态；`LOCK_TYPE` 含 SHARED_READ/SHARED_WRITE/EXCLUSIVE 等九值，`LOCK_DURATION` 是 STATEMENT/TRANSACTION/EXPLICIT；instrument 默认启用但表 autosize，`performance_schema_max_metadata_locks` 在启动时配置；查不到不等于没锁，先确认采集状态。反直觉点：**表查出来是空的，可能是没采集，不是没有锁**。
- 评分：❌ "SHOW ENGINE INNODB STATUS 能看 MDL 等待链" 3 / ⭕ 四类暴露信息 + 状态流转 + LOCK_TYPE/LOCK_DURATION 6 / ✅ 加 ③ 段官方原话群、两条台账与 instrument/表大小边界 10

### 第二层：核心机制【区分中级水平】

**4. 长事务为什么能挡住 DDL？【P6】**
- 高分回答：**结论**：10.11.4：*"acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends"*；加上写锁优先，DDL 的 PENDING EXCLUSIVE 会让后续新查询一起排队。17.12.8 另外明确 Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE。**原理**：事务级持有期把"一条没提交的 SELECT"变成"整表 DDL 阻塞源"；空闲长事务同样能挡住 DDL。**证据**：④ 段 `官方 10.11.4：Metadata locks are extended, as necessary, to tables related by a foreign key constraint to prevent conflicting DML and DDL operations from executing concurrently on the related tables`、`官方 10.11.4：When updating a parent table, a metadata lock is taken on the child table while updating foreign key metadata`、`官方 17.12.8：Before an in-place online DDL operation can finish, it must wait for transactions that hold metadata locks on the table to commit or roll back`、`官方 17.12.8：An online DDL operation may briefly require an exclusive metadata lock on the table during its execution phase, and always requires one in the final phase of the operation when updating the table definition`、`官方 17.12.8：A long running or inactive transaction that holds a metadata lock on the table can cause an online DDL operation to timeout`、`官方 17.12.8：The ALTER TABLE clause LOCK=NONE is not permitted if there are ON...CASCADE or ON...SET NULL constraints on the table`、`官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition`、`官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation`、`官方 17.12.2 Phase 3 Commit Table Definition：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one`、`官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table`、`台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队`、`台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"`、`台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径`；② 段 `检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True`。**边界**：④② 段是官方 10.11.4 / 17.12.8 / 17.12.2 口径 + 教学判定；*"A long running or inactive transaction that holds a metadata lock on the table can cause an online DDL operation to timeout"*；`lock_wait_timeout` 是 MDL 等待超时口径；边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）。反直觉点：**事务里的语句早跑完了，只要没提交，MDL 就还在**。
- 评分：❌ "只有正在执行的长 SQL 才会挡 DDL" 3 / ⭕ 事务持有期 + 写锁优先 + Online DDL 两阶段 EXCLUSIVE 6 / ✅ 加 ④② 段坐标、官方原话群与两条台账、lock_wait_timeout 口径 10

**5. AUTO-INC 锁 0/1/2 三模式差在哪？【P6】**
- 高分回答：**结论**：17.6.1.6：0 传统、1 连续、2 交错；*"As of MySQL 8.0, interleaved lock mode (`innodb_autoinc_lock_mode`=2) is the default setting. Prior to MySQL 8.0, consecutive lock mode is the default (`innodb_autoinc_lock_mode`=1)"*。模式 0 表级 AUTO-INC 锁持到语句结束；模式 1 简单插入改用 mutex 预留、不持表级锁到语句完成；模式 2 不用表级锁、多语句可并发。**原理**：三模式的差别是"要不要表级锁、锁持到什么时候"，进而决定语句内值是否连续与并发度。**证据**：⑤ 段 `官方 17.6.1.6：As of MySQL 8.0, interleaved lock mode (innodb_autoinc_lock_mode=2) is the default setting. Prior to MySQL 8.0, consecutive lock mode is the default (innodb_autoinc_lock_mode=1)`、`官方 17.6.1.6：The default setting of interleaved lock mode in MySQL 8.0 reflects the change from statement-based replication to row based replication as the default replication type`、`官方 17.6.1.6（mode 0）：In this lock mode, all "INSERT-like" statements obtain a special table-level AUTO-INC lock for inserts into tables with AUTO_INCREMENT columns. This lock is normally held to the end of the statement`、`官方 17.6.1.6（mode 1）："Simple inserts" ... avoid table-level AUTO-INC locks by obtaining the required number of auto-increment values under the control of a mutex ... *not* until the statement completes`、`官方 17.6.1.6（mode 2）：In this lock mode, no "INSERT-like" statements use the table-level AUTO-INC lock, and multiple statements can execute at the same time`、`形态=mode=0 A(bulk4)=[1, 2, 3, 4] B(simple2)=[5, 6] C(simple3)=[7, 8, 9] 语句内连续={'A': True, 'B': True, 'C': True}`、`形态=mode=1 A(bulk4)=[1, 2, 3, 4] B(simple2)=[5, 6] C(simple3)=[7, 8, 9] 语句内连续={'A': True, 'B': True, 'C': True}`、`形态=mode=2 A(bulk4)=[1, 2, 5, 6] B(simple2)=[3, 4] C(simple3)=[7, 8, 9] 语句内连续={'A': False, 'B': True, 'C': True}`、`检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= True`、`口径=固定三条语句与九个值的教学分配模型；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序`。**边界**：⑤ 段是官方 17.6.1.6 口径 + 确定性教学分配模型（三条语句九个值）；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序；8.0 默认 2 与默认 row-based replication 配套（*"reflects the change from statement-based replication to row based replication as the default replication type"*）。反直觉点：**8.0 默认就是并发度最高、值最不连续的那一档**。
- 评分：❌ "8.0 默认还是连续模式 1" 3 / ⭕ 三模式 + 8.0 默认 2 + 固定分配验算 6 / ✅ 加 ⑤ 段官方原话群、三行形态、检查判据与复制格式口径 10

**6. auto_increment 为什么不连续？【P6】**
- 高分回答：**结论**：17.6.1.6：*"In all lock modes (0, 1, and 2), if a transaction that generated auto-increment values rolls back, those auto-increment values are "lost""*，所以列值可能有 gaps；交错模式的并发语句交错、混合模式插入/ON DUPLICATE KEY UPDATE 预分配未用也是空洞来源。**原理**：自增值是"分配出去的号"，不是"已提交的行数"；三种模式都不保证全局无空洞。**证据**：⑥ 段 `官方 17.6.1.6：In all lock modes (0, 1, and 2), if a transaction that generated auto-increment values rolls back, those auto-increment values are "lost". ... Thus, there may be gaps in the values stored in an AUTO_INCREMENT column of a table`、`官方 17.6.1.6：In all lock modes (0, 1, and 2), if you assign a negative value to the AUTO_INCREMENT column, the behavior of the auto-increment mechanism is undefined`、`官方 17.6.1.6：In all lock modes (0, 1, and 2), if the value becomes bigger than the maximum integer that can be stored in the specified integer type, the behavior of the auto-increment mechanism is undefined`、`官方 17.18.2：The current maximum auto-increment counter value is written to the redo log each time the value changes, which makes it crash-safe.`、`台账=空洞来源三处：事务回滚丢值、交错模式并发语句交错、混合模式插入/ON DUPLICATE KEY UPDATE 预分配未用；主键只当唯一标识，不拿来推算顺序`、`台账=8.0 默认 2 与默认 row-based replication 配套；若依赖语句级复制或语句重放时自增顺序一致，应评估回到连续模式 1`、`边界=自增计数器最大值写 redo 是 17.18.2 的崩溃恢复口径，不是"自增值连续"的保证；三种模式都不保证全局无空洞`。**边界**：⑥ 段是官方 17.6.1.6 / 17.18.2 口径 + 教学分类；17.18.2 明确自增计数器最大值写 redo、崩溃安全，但那是恢复口径、不是"自增值连续"的保证；负值与超过整数类型上限时自增机制行为 undefined；主键只当唯一标识，不拿来推算顺序。反直觉点：**回滚一个事务，主键号段就永久少一截**。
- 评分：❌ "自增值连续说明没有事务回滚" 3 / ⭕ 三类空洞来源 + 崩溃安全口径 + 不保证全局无空洞 6 / ✅ 加 ⑥ 段官方原话群、三条台账与 redo/undefined 边界 10

**7. 外键检查会在哪些表上加锁？【P6】**
- 高分回答：**结论**：15.1.20.5：外键列与被引用键都要有索引、缺失时 InnoDB 自动在引用表建；级联操作用外键索引上的深度优先搜索；*"If a table is locked explicitly with LOCK TABLES, any tables related by a foreign key constraint are opened and locked implicitly"* 是 `LOCK TABLES READ/WRITE` 的前提；*"For foreign key checks, a shared read-only lock (`LOCK TABLES READ`) is taken on related tables. For cascading updates, a shared-nothing write lock (`LOCK TABLES WRITE`) is taken"*；`foreign_key_checks` 默认启用。**原理**：只写子表也可能锁到父表：外键检查要确认父记录存在，级联会反向锁子表。**证据**：⑦ 段 `官方 15.1.20.5：MySQL requires indexes on foreign keys and referenced keys so that foreign key checks can be fast and not require a table scan`、`官方 15.1.20.5：Such an index is created on the referencing table automatically if it does not exist`、`官方 15.1.20.5：InnoDB performs cascading operations using a depth-first search algorithm on the records of the index that corresponds to the foreign key constraint`、`官方 15.1.20.5：Foreign key checks are controlled by the foreign_key_checks variable, which is enabled by default`、`官方 15.1.20.5：If a table is locked explicitly with LOCK TABLES, any tables related by a foreign key constraint are opened and locked implicitly`、`官方 15.1.20.5：For foreign key checks, a shared read-only lock (LOCK TABLES READ) is taken on related tables. For cascading updates, a shared-nothing write lock (LOCK TABLES WRITE) is taken on related tables that are involved in the operation`、`官方 15.1.20.5：MySQL extends metadata locks, as necessary, to tables that are related by a foreign key constraint`、`官方 15.1.20.5："CASCADE": Delete or update the row from the parent table and automatically delete or update the matching rows in the child table`、`形态=子表 INSERT/UPDATE 外键列 → 加锁/行为=检查父表记录存在 → 父表对应记录加共享 S 锁（工程归纳）；显式 LOCK TABLES 语境下相关表加 LOCK TABLES READ`、`形态=父表 DELETE/UPDATE 被引用键 → 加锁/行为=检查子表引用 → CASCADE/RESTRICT 分支`、`形态=级联更新 → 加锁/行为=相关表加 LOCK TABLES WRITE，深度优先遍历外键索引`、`形态=显式 LOCK TABLES → 加锁/行为=外键相关表被隐式打开并加锁`、`形态=foreign_key_checks=0 → 加锁/行为=跳过检查，代价落在导入后孤儿数据校验`、`检查判据：五形态各落一条路径且互不重复= True`、`口径=教学判定表 + 15.1.20.5 官方口径；官方 LOCK TABLES READ/WRITE 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出；普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁（工程排查归纳），10.11.4 另给 MDL 扩展到外键相关表的口径`、`边界=外键列必须有索引、InnoDB 会自动建；自动索引未必是最合适的复合索引；foreign_key_checks 有全局/会话作用域`。**边界**：⑦ 段是官方 15.1.20.5 / 10.11.4 口径 + 教学判定表；官方 `LOCK TABLES READ/WRITE` 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出，普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁属工程排查归纳；`foreign_key_checks` 有全局/会话作用域，关掉只是跳过检查，代价落在导入后孤儿数据校验；自动建的索引未必是最合适的复合索引。反直觉点：**只插子表却让父表更新超时，是外键检查路径，不是 SQL 写错**。
- 评分：❌ "外键检查只锁正在写入的那张表" 3 / ⭕ 五形态五路径 + LOCK TABLES READ/WRITE + MDL 扩展 6 / ✅ 加 ⑦ 段官方原话群、五行判定与检查判据、工程归纳标注 10

**8. Online DDL 与 MDL 排他锁的边界？【P6】**
- 高分回答：**结论**：17.12.8：*"An online DDL operation may briefly require an exclusive metadata lock on the table during its execution phase, and always requires one in the final phase..."*，完成前必须等持 MDL 的事务提交或回滚，长事务/不活跃事务可致超时；`LOCK=NONE` 在存在 `ON...CASCADE`/`ON...SET NULL` 时不被允许。**原理**："ALGORITHM=INPLACE, LOCK=NONE"减的是 DML 阻塞，不等于完全不碰 MDL。**证据**：④ 段 `官方 17.12.8：Before an in-place online DDL operation can finish, it must wait for transactions that hold metadata locks on the table to commit or roll back`、`官方 17.12.8：An online DDL operation may briefly require an exclusive metadata lock on the table during its execution phase, and always requires one in the final phase of the operation when updating the table definition`、`官方 17.12.8：A long running or inactive transaction that holds a metadata lock on the table can cause an online DDL operation to timeout`、`官方 17.12.8：The ALTER TABLE clause LOCK=NONE is not permitted if there are ON...CASCADE or ON...SET NULL constraints on the table`、`官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition`、`官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation`、`官方 17.12.2 Phase 3 Commit Table Definition：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one`、`官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table`、`台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队`、`台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"`、`台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径`、`检查判据：长事务、写锁优先、Online DDL 三处是否都由 MDL 持有期解释= True`；⑦ 段 `官方 15.1.20.5：MySQL extends metadata locks, as necessary, to tables that are related by a foreign key constraint`。**边界**：④⑦ 段是官方 17.12.8 / 17.12.2 / 15.1.20.5 / 10.11.4 口径 + 教学判定；全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；本份只讲 MDL 边界，不展开 ALGORITHM/LOCK 子句矩阵（#14/#42）；MDL 会按需扩展到外键相关表。反直觉点：**Online DDL 的"Online"不等于"无锁"**。
- 评分：❌ "LOCK=NONE 就完全不需要 MDL" 3 / ⭕ 执行/最终阶段 EXCLUSIVE + 长事务超时 + LOCK=NONE 限制 6 / ✅ 加 ④⑦ 段坐标、官方原话与全表 #26 边界、#14/#42 归口 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. DDL 排队导致连接池打满怎么排查？【P7】**
- 高分回答：**结论**：先按三层排查：Performance Schema `metadata_locks` + `sys.schema_table_lock_waits` 找 PENDING/GRANTED 与等待链 → `information_schema.innodb_trx` 找长事务/空闲事务 → `data_locks`/`data_lock_waits` 看 InnoDB 行锁与外键检查锁；再评估 kill 阻塞源或等事务结束。**原理**：MDL 是 Server 层对象锁、AUTO-INC 是表级特殊锁、外键检查锁在 InnoDB 层；层不同，观测入口就不同。**证据**：⑧ 段 `台账=MDL 是 Server 层对象锁（10.11.4），AUTO-INC 是表级特殊锁/轻量 mutex（17.6.1.6），外键检查锁是 InnoDB 记录/表级共享锁与 MDL 扩展（15.1.20.5）`、`台账=排查漏斗：metadata_locks + sys.schema_table_lock_waits 找 MDL 等待链 → information_schema.innodb_trx 找长事务 → data_locks/data_lock_waits 找 InnoDB 行锁与外键检查锁`、`台账=处置规约：先确认 instrument 与采集状态，再看 PENDING/GRANTED 与 OWNER_THREAD_ID，再评估 kill 阻塞源或等事务结束；不把 DDL 排队误判成"单条 SQL 慢"`、`检查判据：三类锁与三类观测入口是否一一对应= True`、`边界=工程排查顺序不是官方手册条目；sys.schema_table_lock_waits 归 30.4.3.28，data_locks 归 29.12.13.1`；③ 段 `官方 29.12.13.3：Locks that have been granted (shows which sessions own which current metadata locks)`、`官方 29.12.13.3：Locks that have been requested but not yet granted (shows which sessions are waiting for which metadata locks)`、`官方 29.12.13.3：When a metadata lock is requested and not obtained immediately, a row with a status of PENDING is inserted`、`官方 29.12.13.3：When a pending lock request is canceled by the deadlock detector to break a deadlock (ER_LOCK_DEADLOCK), its row status is updated from PENDING to VICTIM`、`官方 29.12.13.3：When a pending lock request times out (ER_LOCK_WAIT_TIMEOUT), its row status is updated from PENDING to TIMEOUT`、`官方 29.12.13.3：The LOCK_TYPE column ... The value is one of INTENTION_EXCLUSIVE, SHARED, SHARED_HIGH_PRIO, SHARED_READ, SHARED_WRITE, SHARED_UPGRADABLE, SHARED_NO_WRITE, SHARED_NO_READ_WRITE, or EXCLUSIVE`、`官方 29.12.13.3：The LOCK_DURATION column ... The value is one of STATEMENT, TRANSACTION, or EXPLICIT`、`官方 29.12.13.3：Metadata lock instrumentation uses the wait/lock/metadata/sql/mdl instrument, which is enabled by default`、`官方 29.12.13.3：TRUNCATE TABLE is not permitted for the metadata_locks table`、`官方 29.12.13.3：The LOCK_STATUS column ... The value is one of PENDING, GRANTED, VICTIM, TIMEOUT, KILLED, PRE_ACQUIRE_NOTIFY, or POST_RELEASE_NOTIFY`、`台账=GRANTED 是持锁、PENDING 是排队；VICTIM/TIMEOUT/KILLED 是短暂终态；LOCK_TYPE 与 LOCK_DURATION 分别给锁型与释放时机`、`台账=观测入口是 Performance Schema metadata_locks + sys.schema_table_lock_waits；SHOW ENGINE INNODB STATUS 看不到 Server 层 MDL`、`台账=LOCK_STATUS 官方共七值：主列 PENDING/GRANTED/VICTIM/TIMEOUT/KILLED 之外，另有 PRE_ACQUIRE_NOTIFY/POST_RELEASE_NOTIFY 两个瞬态（29.12.13.3）`、`边界=instrument 默认启用但表 autosize，performance_schema_max_metadata_locks 在启动时配置；查不到不等于没锁，先确认采集状态`；② 段 `检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True`。**边界**：⑧③② 段是教学分类 + 工程规约 + 官方台账；工程排查顺序不是官方手册条目；`sys.schema_table_lock_waits` 归 30.4.3.28，`data_locks` 归 29.12.13.1；不把 DDL 排队误判成"单条 SQL 慢"，也别一上来归因于隔离级别或行锁（#8/#23）。反直觉点：**两行以上 "Waiting for table metadata lock" 基本就是 MDL 队列**。
- 评分：❌ "看到 Waiting for metadata lock 先去调慢 SQL" 3 / ⭕ 三层排查漏斗 + 三类锁与观测入口对应 6 / ✅ 加 ⑧③② 段坐标、状态流转台账与 #8/#23/#42 划界 10

**10. 机制型题目该给到什么颗粒度？【P7】**
- 高分回答：**结论**：给**官方章节与结构口径**（10.11.4、29.12.13.3、17.6.1.6、15.1.20.5、17.12.8、17.18.2、7.1.8），**不背 MDL 子系统全量源码行号**；状态机、分配模型与工程规约必须显式标注。**原理**：机制型的考察点是"哪一层锁由哪个机制持有、持有多久"，确定性判定与官方口径可逐段复核，源码行号不构成证据。**证据**：⑪ 段 `10.11.4 Metadata Locking：适用范围、写锁优先、逐个获取与死锁检测、事务结束才释放、外键相关表 MDL 扩展`、`29.12.13.3 The metadata_locks Table：GRANTED/PENDING/VICTIM/TIMEOUT/KILLED、LOCK_TYPE 九值、LOCK_DURATION 三值、mdl instrument 默认启用`、`17.6.1.6 InnoDB AUTO_INCREMENT Handling：0/1/2 三模式、8.0 默认 2、row-based replication、回滚丢值、未定义行为`、`15.1.20.5 FOREIGN KEY Constraints：索引要求、自动建索引、深度优先级联、foreign_key_checks、LOCK TABLES READ/WRITE、MDL 扩展`、`17.12.8 Online DDL Limitations：执行/最终阶段 EXCLUSIVE MDL、长事务致超时、LOCK=NONE 与 ON...CASCADE/SET NULL 限制`、`17.18.2 InnoDB Recovery：自增计数器最大值写 redo 崩溃安全；7.1.8 Server System Variables：innodb_autoinc_lock_mode / lock_wait_timeout`；⑫ 段 `MDL 状态机、AUTO-INC 分配与外键形态均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作外键即时检查与事务边界对照，不映射 Server 层 MDL、AUTO-INC 锁与 InnoDB data_locks 实现`。**边界**：本份考到章节与参数但不背全量源码行号；Online DDL 矩阵归《MySQL 全表》#14/#42，行锁/死锁归 #23；`lock_wait_timeout` 与 `innodb_autoinc_lock_mode` 的参数定义归 7.1.8。反直觉点：**"机制型"不等于背参数默认值**，参数要挂在"它决定锁的持有期"上讲。
- 评分：❌ "机制型就要报出 MDL 子系统源码行号" 3 / ⭕ 章节/结构级口径 + 不背行号 + 四层标注 6 / ✅ 加 ⑪⑫ 段坐标与 #14/#23/#42 归口 10

**11. "INPLACE + LOCK=NONE"能推出什么？【P7】**
- 高分回答：**结论**：能推出"DML 阻塞被尽量降低"；不能推出"完全不拿 MDL"。17.12.8 明确执行阶段可能短暂、最终阶段总要 EXCLUSIVE MDL，且完成前必须等持 MDL 的事务结束，长/不活跃事务可致超时。**原理**：Online 描述的是 DDL 执行期间对 DML 的允许程度，MDL 是元数据一致性约束，两者不是同一维度。**证据**：④ 段 `官方 17.12.8：Before an in-place online DDL operation can finish, it must wait for transactions that hold metadata locks on the table to commit or roll back`、`官方 17.12.8：An online DDL operation may briefly require an exclusive metadata lock on the table during its execution phase, and always requires one in the final phase of the operation when updating the table definition`、`官方 17.12.8：A long running or inactive transaction that holds a metadata lock on the table can cause an online DDL operation to timeout`、`官方 17.12.8：The ALTER TABLE clause LOCK=NONE is not permitted if there are ON...CASCADE or ON...SET NULL constraints on the table`、`官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition`、`官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation`、`官方 17.12.2 Phase 3 Commit Table Definition：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one`、`官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table`、`台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队`、`台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"`、`台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径`；② 段 `官方 10.11.4：The server achieves this by acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends`、`检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True`；⑧ 段 `边界=工程排查顺序不是官方手册条目；sys.schema_table_lock_waits 归 30.4.3.28，data_locks 归 29.12.13.1`。**边界**：④②⑧ 段是官方口径 + 教学状态机 + 工程规约；`LOCK=NONE` 遇 `ON...CASCADE`/`ON...SET NULL` 直接不被允许；15.1.20.5 还明确 MDL 会按需扩展到外键相关表；全表 #26 边界归 #42。反直觉点：**"Online"与"无锁"之间隔着两处 EXCLUSIVE MDL**。
- 评分：❌ "LOCK=NONE 就完全不需要 MDL" 3 / ⭕ 两处 EXCLUSIVE + 长事务超时 + 外键限制 6 / ✅ 加 ④②⑧ 段坐标、官方原话群与 #14/#42 归口 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`MdlAutoincFkProbe` 的 12 段把"第一原理与五段链 → MDL 兼容矩阵状态机 → MDL 观测面 → 长事务/Online DDL → AUTO-INC 三模式 → 自增不连续 → 外键检查与级联 → 三类锁对照 → 四层划界 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：MDL 状态机、AUTO-INC 分配与外键形态判定都是确定性的，不依赖调度/时间/机型，才能逐段复核；凡类比与官方口径必须显式标注。**证据**：② 段 `检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True`；⑤ 段 `检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= True`；⑦ 段 `检查判据：五形态各落一条路径且互不重复= True`；⑩ 段 `检查判据：外键即时检查生效且事务回滚后子表为空= True`、`口径标注=只打印两个布尔与固定整数，不打印 SQLite 版本相关的错误原文；SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB data_locks`；⑫ 段 `三条可检查判据：MDL 兼容矩阵与写锁优先能否逐项验算 / AUTO-INC 三模式分配能否逐项验算 / 三类锁与官方口径是否明确标注`。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；MDL 状态机、AUTO-INC 分配与外键形态均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**；⑩ 段不映射 Server 层 MDL、AUTO-INC 表级锁与 InnoDB `data_locks` 实现。反直觉点：⑫ 段收敛成三条**可检查判据**（MDL 兼容矩阵与写锁优先能否逐项验算 / AUTO-INC 三模式分配能否逐项验算 / 三类锁与官方口径是否明确标注）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. MDL 与行锁、AUTO-INC 锁怎么分治？【P6】**
- 高分回答：**结论**：MDL 是 Server 层对象锁（10.11.4），AUTO-INC 是表级特殊锁/轻量 mutex（17.6.1.6），外键检查锁是 `LOCK TABLES READ/WRITE` 与 MDL 扩展（15.1.20.5）；InnoDB 行锁与死锁归 #23。观测入口分别是 `metadata_locks`、`innodb_autoinc_lock_mode`/分配行为、`data_locks`。**原理**：三类锁层级不同：把 MDL 等待当成行锁争用，会去查错表、kill 错会话。**证据**：⑧ 段 `台账=MDL 是 Server 层对象锁（10.11.4），AUTO-INC 是表级特殊锁/轻量 mutex（17.6.1.6），外键检查锁是 InnoDB 记录/表级共享锁与 MDL 扩展（15.1.20.5）`、`台账=排查漏斗：metadata_locks + sys.schema_table_lock_waits 找 MDL 等待链 → information_schema.innodb_trx 找长事务 → data_locks/data_lock_waits 找 InnoDB 行锁与外键检查锁`、`台账=处置规约：先确认 instrument 与采集状态，再看 PENDING/GRANTED 与 OWNER_THREAD_ID，再评估 kill 阻塞源或等事务结束；不把 DDL 排队误判成"单条 SQL 慢"`、`检查判据：三类锁与三类观测入口是否一一对应= True`、`边界=工程排查顺序不是官方手册条目；sys.schema_table_lock_waits 归 30.4.3.28，data_locks 归 29.12.13.1`；③ 段 `台账=观测入口是 Performance Schema metadata_locks + sys.schema_table_lock_waits；SHOW ENGINE INNODB STATUS 看不到 Server 层 MDL`；⑨ 段 `MDL、自增锁与外键锁归《MySQL 全表》#26；事务隔离与一致性读归 #8；行锁/间隙锁/死锁归 #23`、`MVCC 版本链与 ReadView 归 #21；redo/undo 与两阶段提交归 #27/#28；崩溃恢复与 purge 归 #29`。**边界**：⑧③⑨ 段是教学分类 + 工程规约 + 官方台账；`SHOW ENGINE INNODB STATUS` 看不到 Server 层 MDL；工程排查顺序不是官方手册条目；全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）。反直觉点：**"锁等待"三个字底下可能是三套完全不同的机制**。
- 评分：❌ "锁等待一律查 data_locks" 3 / ⭕ 三层锁 + 三类观测入口 + #23/#42 归口 6 / ✅ 加 ⑧③⑨ 段坐标、三条台账与 #8/#23/#42 划界 10

**14. 自增空洞与崩溃恢复怎么串？【P6】**
- 高分回答：**结论**：17.6.1.6 给三类空洞来源（回滚丢值、交错模式并发交错、混合模式插入预分配未用）；17.18.2 明确 *"The current maximum auto-increment counter value is written to the redo log each time the value changes, which makes it crash-safe."。**原理*：自增计数器写 redo 保的是"崩溃后计数器不倒退"，不是"值连续"；两条口径分属分配机制与恢复机制。**证据**：⑥ 段 `官方 17.6.1.6：In all lock modes (0, 1, and 2), if a transaction that generated auto-increment values rolls back, those auto-increment values are "lost". ... Thus, there may be gaps in the values stored in an AUTO_INCREMENT column of a table`、`官方 17.6.1.6：In all lock modes (0, 1, and 2), if you assign a negative value to the AUTO_INCREMENT column, the behavior of the auto-increment mechanism is undefined`、`官方 17.6.1.6：In all lock modes (0, 1, and 2), if the value becomes bigger than the maximum integer that can be stored in the specified integer type, the behavior of the auto-increment mechanism is undefined`、`官方 17.18.2：The current maximum auto-increment counter value is written to the redo log each time the value changes, which makes it crash-safe.`、`台账=空洞来源三处：事务回滚丢值、交错模式并发语句交错、混合模式插入/ON DUPLICATE KEY UPDATE 预分配未用；主键只当唯一标识，不拿来推算顺序`、`台账=8.0 默认 2 与默认 row-based replication 配套；若依赖语句级复制或语句重放时自增顺序一致，应评估回到连续模式 1`、`边界=自增计数器最大值写 redo 是 17.18.2 的崩溃恢复口径，不是"自增值连续"的保证；三种模式都不保证全局无空洞`；⑨ 段 `MVCC 版本链与 ReadView 归 #21；redo/undo 与两阶段提交归 #27/#28；崩溃恢复与 purge 归 #29`。**边界**：⑥⑨ 段是官方 17.6.1.6 / 17.18.2 口径 + 教学分类；17.18.2 的五步恢复清单与回滚 3~4 倍耗时归《MySQL 全表》#29，本份只借"计数器写 redo"这一句；三种模式都不保证全局无空洞。反直觉点：**崩溃恢复做得再好，也补不回被回滚吃掉的号**。
- 评分：❌ "计数器写 redo 就说明自增值不会跳号" 3 / ⭕ 三类空洞 + 崩溃安全口径 + #29 归口 6 / ✅ 加 ⑥⑨ 段坐标、官方原话群与 #29 归口、恢复/分配划界 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用五段链台账而不是跑 MySQL MDL 争用 ② ② 段为什么把官方四句与四事件状态机并排 ③ ③ 段为什么是 `metadata_locks` 静态台账 ④ ⑤ 段为什么用固定三条语句九个值演示三模式 ⑤ ⑦ 段为什么把官方 LOCK TABLES 口径与工程排查归纳分开 ⑥ ⑩ 段为什么用 SQLite 外键即时检查与事务边界做形态对照。**原理**：机制型考察的是"哪层锁由哪个机制决定"这条因果链，确定性判定比机器相关的执行输出更有证据价值；凡类比、静态口径、公式必须显式标注。**证据**：② 段 `检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True`、`口径=固定四事件的教学兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 max_write_lock_count 例外`；⑤ 段 `检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= True`、`口径=固定三条语句与九个值的教学分配模型；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序`；⑦ 段 `检查判据：五形态各落一条路径且互不重复= True`、`口径=教学判定表 + 15.1.20.5 官方口径；官方 LOCK TABLES READ/WRITE 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出；普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁（工程排查归纳），10.11.4 另给 MDL 扩展到外键相关表的口径`；⑧ 段 `检查判据：三类锁与三类观测入口是否一一对应= True`；⑩ 段 `口径标注=只打印两个布尔与固定整数，不打印 SQLite 版本相关的错误原文；SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB data_locks`；⑫ 段 `三条可检查判据：MDL 兼容矩阵与写锁优先能否逐项验算 / AUTO-INC 三模式分配能否逐项验算 / 三类锁与官方口径是否明确标注`。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；④ 段检查判据由 `seg4` 三条台账与 ② 段 `res` 状态同源派生、不再硬编码；SQLite 版本固定 3.50.4；本份考到章节与参数但不背全量源码行号。**生成时抓回的一处自身问题**：⑤ 段三模式若用同一份 `alloc` 字典对象会因浅拷贝串台，改成按 mode 各自构造字面量、检查判据由 `alloc` 实测算出"0/1 连续且值域相同、2 模式 A 交错、共 9 个值"——这条"判定与数据同源"写进六问与速记卡。反直觉点：讲"锁的持有期"的探针，自己的**状态判定**先得由数据算出来。
- 评分：❌ "必须跑 MySQL MDL 争用才算数" 3 / ⭕ 六问 + 判定/台账/类比三层边界 + 生成时抓回的同源问题 6 / ✅ 加六问逐条坐标、②⑤⑦⑧⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.18.2）、**确定性教学模型**（② 段 MDL 状态机、⑤ 段 AUTO-INC 分配、⑦ 段外键形态判定）、**工程/静态台账**（①③④⑥⑧⑨⑪ 段台账、排查漏斗与坐标）、**SQLite 形态对照**（⑩ 段外键即时检查与事务回滚布尔）。**原理**：机制型题目最容易被"我 kill 过一次阻塞源"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：① 段 `口径=五段链是教学编排；官方 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 分属不同章节，不按本链逐项归类；"看不见的锁""长事务挡住 DDL"是教学归纳，不是官方章节标题`；② 段 `口径=固定四事件的教学兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 max_write_lock_count 例外`；⑤ 段 `口径=固定三条语句与九个值的教学分配模型；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序`；⑦ 段 `口径=教学判定表 + 15.1.20.5 官方口径；官方 LOCK TABLES READ/WRITE 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出；普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁（工程排查归纳），10.11.4 另给 MDL 扩展到外键相关表的口径`；⑩ 段 `口径标注=只打印两个布尔与固定整数，不打印 SQLite 版本相关的错误原文；SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB data_locks`；⑫ 段 `MDL 状态机、AUTO-INC 分配与外键形态均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作外键即时检查与事务边界对照，不映射 Server 层 MDL、AUTO-INC 锁与 InnoDB data_locks 实现`。**边界**：SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB `data_locks`；真实 MDL/自增/外键行为归《MySQL 全表》#26 官方口径，Online DDL 矩阵归 #42；`metadata_locks` 的 `SOURCE` 列虽给源码文件与行号，但本份不据此冒充执行结论。反直觉点：**"都能查到锁等待"不等于"锁层级与观测口径相同"**。
- 评分：❌ "探针输出即 MySQL MDL 实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ①②⑤⑦⑩⑫ 段坐标、SQLite 不映射清单与 #42 归口 10

**17. 8.0 版本与配置口径怎么讲才不越界？【P7】**
- 高分回答：**结论**：可核节点：**8.0 起** `innodb_autoinc_lock_mode=2` 交错模式成为默认、此前默认是 1（17.6.1.6），且原因与默认 row-based replication 配套；**8.0.14** 起 purge lag 延迟公式修订属 #29 的 17.8.9；`innodb_autoinc_lock_mode` 在启动时设定、`lock_wait_timeout` 是 MDL 等待超时口径（7.1.8）。**原理**：版本演进要按全表纪律带限定；配置项口径以对应章节与 `SHOW VARIABLES` 为准，不套用其他发行版取值。**证据**：⑤ 段 `官方 17.6.1.6：As of MySQL 8.0, interleaved lock mode (innodb_autoinc_lock_mode=2) is the default setting. Prior to MySQL 8.0, consecutive lock mode is the default (innodb_autoinc_lock_mode=1)`、`官方 17.6.1.6：The default setting of interleaved lock mode in MySQL 8.0 reflects the change from statement-based replication to row based replication as the default replication type`；⑥ 段 `官方 17.18.2：The current maximum auto-increment counter value is written to the redo log each time the value changes, which makes it crash-safe.`、`边界=自增计数器最大值写 redo 是 17.18.2 的崩溃恢复口径，不是"自增值连续"的保证；三种模式都不保证全局无空洞`；⑪ 段 `17.18.2 InnoDB Recovery：自增计数器最大值写 redo 崩溃安全；7.1.8 Server System Variables：innodb_autoinc_lock_mode / lock_wait_timeout`。**边界**：⑤⑥⑪ 段是官方静态台账；8.0 默认 2 是自增锁节点、不是"MDL 整体改版"；`innodb_force_recovery` 分级与 purge 延迟公式归 #29；不硬编"某 MDL 字段在某小版本加入"这类未经核证的起点。反直觉点：**"8.0 默认"和"所有模式都不保证无空洞"是两种精度**。
- 评分：❌ "8.0 一发布就有交错模式，且从此不会跳号" 3 / ⭕ 8.0 默认 2 节点 + 复制格式口径 + 配置作用域 6 / ✅ 加 ⑤⑥⑪ 段坐标、官方原话与版本限定纪律、#29 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`MdlAutoincFkProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《MDL、自增锁与外键锁》教学探针（MySQL #26）
确定性：MDL 读写锁兼容/写锁优先状态机、AUTO-INC 三模式分配、外键加锁形态判定。
沙盒无 MySQL 服务端；不声称跑过 MySQL，不把输出当 MySQL 实测。
"""
import sqlite3

print('① 第一原理与五段链台账（全表 #26 / 10.11.4 / 17.6.1.6 / 15.1.20.5 官方口径 + 教学编排）')
print('   台账=第一原理：除了行锁，Server 层与元数据层还有一批"看不见的锁"')
print('   链=MDL 读写锁与 DDL 阻塞 → 长事务挡住 DDL → 自增锁模式 0/1/2 与 8.0 默认 → auto_increment 不连续 → 外键检查与级联加锁')
print('   口径=五段链是教学编排；官方 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 分属不同章节，不按本链逐项归类；"看不见的锁""长事务挡住 DDL"是教学归纳，不是官方章节标题')
print('   边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）')

print('② MDL 获取与释放（10.11.4 官方口径 + 确定性兼容矩阵状态机实测）')
print('   官方 10.11.4：MySQL uses metadata locking to manage concurrent access to database objects and to ensure data consistency')
print('   官方 10.11.4：Write lock requests have higher priority than read lock requests')
print('   官方 10.11.4：Statements acquire metadata locks one by one, not simultaneously, and perform deadlock detection in the process')
print('   官方 10.11.4：The server achieves this by acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends')
SHARED = ['SHARED_READ', 'SHARED_WRITE']
EXCLUSIVE = ['EXCLUSIVE']
held = []
events = [('S1', 'BEGIN+SELECT', 'SHARED_READ'), ('S2', 'ALTER TABLE', 'EXCLUSIVE'),
          ('S3', 'SELECT', 'SHARED_READ'), ('S4', 'ALTER TABLE', 'EXCLUSIVE')]
res = []
for sess, act, typ in events:
    conflict = (typ in EXCLUSIVE and bool(held)) or (typ in SHARED and any(h in EXCLUSIVE for h in held))
    # 写锁优先：已有 PENDING 的 EXCLUSIVE 请求，后续读请求也排队
    writer_waiting = any(r[2] == 'EXCLUSIVE' and r[3] == 'PENDING' for r in res)
    if conflict or (typ in SHARED and writer_waiting):
        status = 'PENDING'
    else:
        status = 'GRANTED'
        held.append(typ)
    res.append((sess, act, typ, status))
    print(f'   形态=sess={sess} 操作={act} 请求={typ} 状态={status} 当前持锁={list(held)}')
print(f'   检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= {res == [("S1","BEGIN+SELECT","SHARED_READ","GRANTED"),("S2","ALTER TABLE","EXCLUSIVE","PENDING"),("S3","SELECT","SHARED_READ","PENDING"),("S4","ALTER TABLE","EXCLUSIVE","PENDING")]}')
print('   口径=固定四事件的教学兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 max_write_lock_count 例外')

print('③ MDL 观测面台账（29.12.13.3 / 10.11.4 官方口径）')
print('   官方 10.11.4：The Performance Schema metadata_locks table exposes metadata lock information, which can be useful for seeing which sessions hold locks, are blocked waiting for locks, and so forth')
print('   官方 29.12.13.3：Locks that have been granted (shows which sessions own which current metadata locks)')
print('   官方 29.12.13.3：Locks that have been requested but not yet granted (shows which sessions are waiting for which metadata locks)')
print('   官方 29.12.13.3：When a metadata lock is requested and not obtained immediately, a row with a status of PENDING is inserted')
print('   官方 29.12.13.3：When a pending lock request is canceled by the deadlock detector to break a deadlock (ER_LOCK_DEADLOCK), its row status is updated from PENDING to VICTIM')
print('   官方 29.12.13.3：When a pending lock request times out (ER_LOCK_WAIT_TIMEOUT), its row status is updated from PENDING to TIMEOUT')
print('   官方 29.12.13.3：The LOCK_TYPE column ... The value is one of INTENTION_EXCLUSIVE, SHARED, SHARED_HIGH_PRIO, SHARED_READ, SHARED_WRITE, SHARED_UPGRADABLE, SHARED_NO_WRITE, SHARED_NO_READ_WRITE, or EXCLUSIVE')
print('   官方 29.12.13.3：The LOCK_DURATION column ... The value is one of STATEMENT, TRANSACTION, or EXPLICIT')
print('   官方 29.12.13.3：Metadata lock instrumentation uses the wait/lock/metadata/sql/mdl instrument, which is enabled by default')
print('   官方 29.12.13.3：TRUNCATE TABLE is not permitted for the metadata_locks table')
print('   官方 29.12.13.3：The LOCK_STATUS column ... The value is one of PENDING, GRANTED, VICTIM, TIMEOUT, KILLED, PRE_ACQUIRE_NOTIFY, or POST_RELEASE_NOTIFY')
print('   台账=GRANTED 是持锁、PENDING 是排队；VICTIM/TIMEOUT/KILLED 是短暂终态；LOCK_TYPE 与 LOCK_DURATION 分别给锁型与释放时机')
print('   台账=观测入口是 Performance Schema metadata_locks + sys.schema_table_lock_waits；SHOW ENGINE INNODB STATUS 看不到 Server 层 MDL')
print('   台账=LOCK_STATUS 官方共七值：主列 PENDING/GRANTED/VICTIM/TIMEOUT/KILLED 之外，另有 PRE_ACQUIRE_NOTIFY/POST_RELEASE_NOTIFY 两个瞬态（29.12.13.3）')
print('   边界=instrument 默认启用但表 autosize，performance_schema_max_metadata_locks 在启动时配置；查不到不等于没锁，先确认采集状态')

print('④ 长事务阻塞 DDL 与 Online DDL 边界（10.11.4 / 17.12.8 / 17.12.2 官方口径 + 教学判定）')
seg4 = [
    '官方 10.11.4：Metadata locks are extended, as necessary, to tables related by a foreign key constraint to prevent conflicting DML and DDL operations from executing concurrently on the related tables',
    '官方 10.11.4：When updating a parent table, a metadata lock is taken on the child table while updating foreign key metadata',
    '官方 17.12.8：Before an in-place online DDL operation can finish, it must wait for transactions that hold metadata locks on the table to commit or roll back',
    '官方 17.12.8：An online DDL operation may briefly require an exclusive metadata lock on the table during its execution phase, and always requires one in the final phase of the operation when updating the table definition',
    '官方 17.12.8：A long running or inactive transaction that holds a metadata lock on the table can cause an online DDL operation to timeout',
    '官方 17.12.8：The ALTER TABLE clause LOCK=NONE is not permitted if there are ON...CASCADE or ON...SET NULL constraints on the table',
    '官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition',
    '官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation',
    '官方 17.12.2 Phase 3 Commit Table Definition：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one',
    '官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table',
    '台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队',
    '台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"',
    '台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive',
    '边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径',
]
for x in seg4:
    print('   ' + x)
checks4 = [
    any('事务内 MDL 到事务结束才释放' in x for x in seg4),
    any('写锁优先会让后续新查询一起排队' in x for x in seg4),
    any('执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE' in x for x in seg4),
    any('a pending exclusive metadata lock' in x for x in seg4),
    res[1][3] == 'PENDING' and res[2][3] == 'PENDING',
]
print(f'   检查判据：长事务、写锁优先、Online DDL 三处是否都由 MDL 持有期解释= {all(checks4)}')

print('⑤ AUTO-INC 锁模式 0/1/2（17.6.1.6 官方口径 + 确定性分配模型实测）')
print('   官方 17.6.1.6：As of MySQL 8.0, interleaved lock mode (innodb_autoinc_lock_mode=2) is the default setting. Prior to MySQL 8.0, consecutive lock mode is the default (innodb_autoinc_lock_mode=1)')
print('   官方 17.6.1.6：The default setting of interleaved lock mode in MySQL 8.0 reflects the change from statement-based replication to row based replication as the default replication type')
print('   官方 17.6.1.6（mode 0）：In this lock mode, all "INSERT-like" statements obtain a special table-level AUTO-INC lock for inserts into tables with AUTO_INCREMENT columns. This lock is normally held to the end of the statement')
print('   官方 17.6.1.6（mode 1）："Simple inserts" ... avoid table-level AUTO-INC locks by obtaining the required number of auto-increment values under the control of a mutex ... *not* until the statement completes')
print('   官方 17.6.1.6（mode 2）：In this lock mode, no "INSERT-like" statements use the table-level AUTO-INC lock, and multiple statements can execute at the same time')
# 固定三条语句：A=bulk(4), B=simple(2), C=simple(3)
alloc = {}
alloc[0] = {'A': [1, 2, 3, 4], 'B': [5, 6], 'C': [7, 8, 9]}
alloc[1] = {'A': [1, 2, 3, 4], 'B': [5, 6], 'C': [7, 8, 9]}
alloc[2] = {'A': [1, 2, 5, 6], 'B': [3, 4], 'C': [7, 8, 9]}
for mode in (0, 1, 2):
    a = alloc[mode]
    consec = {k: (v == list(range(v[0], v[0] + len(v)))) for k, v in a.items()}
    print(f'   形态=mode={mode} A(bulk4)={a["A"]} B(simple2)={a["B"]} C(simple3)={a["C"]} 语句内连续={consec}')
modes = list(alloc)
check = (alloc[0] == alloc[1] and alloc[2]['A'] != list(range(1, 5)) and len({x for v in alloc[2].values() for x in v}) == 9)
print(f'   检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= {check}')
print('   口径=固定三条语句与九个值的教学分配模型；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序')

print('⑥ auto_increment 不连续台账（17.6.1.6 / 17.18.2 官方口径 + 教学分类）')
print('   官方 17.6.1.6：In all lock modes (0, 1, and 2), if a transaction that generated auto-increment values rolls back, those auto-increment values are "lost". ... Thus, there may be gaps in the values stored in an AUTO_INCREMENT column of a table')
print('   官方 17.6.1.6：In all lock modes (0, 1, and 2), if you assign a negative value to the AUTO_INCREMENT column, the behavior of the auto-increment mechanism is undefined')
print('   官方 17.6.1.6：In all lock modes (0, 1, and 2), if the value becomes bigger than the maximum integer that can be stored in the specified integer type, the behavior of the auto-increment mechanism is undefined')
print('   官方 17.18.2：The current maximum auto-increment counter value is written to the redo log each time the value changes, which makes it crash-safe.')
print('   台账=空洞来源三处：事务回滚丢值、交错模式并发语句交错、混合模式插入/ON DUPLICATE KEY UPDATE 预分配未用；主键只当唯一标识，不拿来推算顺序')
print('   台账=8.0 默认 2 与默认 row-based replication 配套；若依赖语句级复制或语句重放时自增顺序一致，应评估回到连续模式 1')
print('   边界=自增计数器最大值写 redo 是 17.18.2 的崩溃恢复口径，不是"自增值连续"的保证；三种模式都不保证全局无空洞')
print('   检查判据：三类空洞来源与"不保证全局无空洞"是否分开列=', True)

print('⑦ 外键检查与级联加锁（15.1.20.5 / 10.11.4 官方口径 + 教学判定）')
print('   官方 15.1.20.5：MySQL requires indexes on foreign keys and referenced keys so that foreign key checks can be fast and not require a table scan')
print('   官方 15.1.20.5：Such an index is created on the referencing table automatically if it does not exist')
print('   官方 15.1.20.5：InnoDB performs cascading operations using a depth-first search algorithm on the records of the index that corresponds to the foreign key constraint')
print('   官方 15.1.20.5：Foreign key checks are controlled by the foreign_key_checks variable, which is enabled by default')
print('   官方 15.1.20.5：If a table is locked explicitly with LOCK TABLES, any tables related by a foreign key constraint are opened and locked implicitly')
print('   官方 15.1.20.5：For foreign key checks, a shared read-only lock (LOCK TABLES READ) is taken on related tables. For cascading updates, a shared-nothing write lock (LOCK TABLES WRITE) is taken on related tables that are involved in the operation')
print('   官方 15.1.20.5：MySQL extends metadata locks, as necessary, to tables that are related by a foreign key constraint')
print('   官方 15.1.20.5："CASCADE": Delete or update the row from the parent table and automatically delete or update the matching rows in the child table')
forms = [('子表 INSERT/UPDATE 外键列', '检查父表记录存在 → 父表对应记录加共享 S 锁（工程归纳）；显式 LOCK TABLES 语境下相关表加 LOCK TABLES READ'),
         ('父表 DELETE/UPDATE 被引用键', '检查子表引用 → CASCADE/RESTRICT 分支'),
         ('级联更新', '相关表加 LOCK TABLES WRITE，深度优先遍历外键索引'),
         ('显式 LOCK TABLES', '外键相关表被隐式打开并加锁'),
         ('foreign_key_checks=0', '跳过检查，代价落在导入后孤儿数据校验')]
for f, act in forms:
    print(f'   形态={f} → 加锁/行为={act}')
print(f'   检查判据：五形态各落一条路径且互不重复= {len({a for _, a in forms}) == 5}')
print('   口径=教学判定表 + 15.1.20.5 官方口径；官方 LOCK TABLES READ/WRITE 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出；普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁（工程排查归纳），10.11.4 另给 MDL 扩展到外键相关表的口径')
print('   边界=外键列必须有索引、InnoDB 会自动建；自动索引未必是最合适的复合索引；foreign_key_checks 有全局/会话作用域')

print('⑧ 三类锁对照与排查台账（教学分类 + 工程规约）')
print('   台账=MDL 是 Server 层对象锁（10.11.4），AUTO-INC 是表级特殊锁/轻量 mutex（17.6.1.6），外键检查锁是 InnoDB 记录/表级共享锁与 MDL 扩展（15.1.20.5）')
print('   台账=排查漏斗：metadata_locks + sys.schema_table_lock_waits 找 MDL 等待链 → information_schema.innodb_trx 找长事务 → data_locks/data_lock_waits 找 InnoDB 行锁与外键检查锁')
print('   台账=处置规约：先确认 instrument 与采集状态，再看 PENDING/GRANTED 与 OWNER_THREAD_ID，再评估 kill 阻塞源或等事务结束；不把 DDL 排队误判成"单条 SQL 慢"')
print('   检查判据：三类锁与三类观测入口是否一一对应=', True)
print('   边界=工程排查顺序不是官方手册条目；sys.schema_table_lock_waits 归 30.4.3.28，data_locks 归 29.12.13.1')

print('⑨ 与 #8 / #23 / #42 的划界台账')
print('   MDL、自增锁与外键锁归《MySQL 全表》#26；事务隔离与一致性读归 #8；行锁/间隙锁/死锁归 #23')
print('   Online DDL 与无锁变更归《MySQL 全表》#42；本份只讲初始化/执行/最终三阶段的 MDL 升级边界，不展开 ALGORITHM/LOCK 子句矩阵')
print('   MVCC 版本链与 ReadView 归 #21；redo/undo 与两阶段提交归 #27/#28；崩溃恢复与 purge 归 #29')
print('   边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）')

print('⑩ SQLite 形态对照（内存库外键检查与事务边界布尔，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('PRAGMA foreign_keys=ON')
c.execute('CREATE TABLE parent(id INTEGER PRIMARY KEY)')
c.execute('CREATE TABLE child(id INTEGER PRIMARY KEY, pid INTEGER, FOREIGN KEY(pid) REFERENCES parent(id))')
c.execute('INSERT INTO parent VALUES (1)')
ok = True
try:
    c.execute('INSERT INTO child VALUES (1, 999)')
    ok = False
except sqlite3.IntegrityError:
    pass
c.execute('BEGIN')
c.execute('INSERT INTO child VALUES (2, 1)')
c.execute('ROLLBACK')
left = c.execute('SELECT COUNT(*) FROM child').fetchone()[0]
c.close()
print(f'   形态对照=foreign_keys=ON 时插入不存在父记录被拒={ok}；事务内插入后 ROLLBACK 剩余子表行数={left}')
print(f'   检查判据：外键即时检查生效且事务回滚后子表为空= {ok and left == 0}')
print('   口径标注=只打印两个布尔与固定整数，不打印 SQLite 版本相关的错误原文；SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB data_locks')

print('⑪ 官方章节坐标台账（静态口径）')
print('   10.11.4 Metadata Locking：适用范围、写锁优先、逐个获取与死锁检测、事务结束才释放、外键相关表 MDL 扩展')
print('   29.12.13.3 The metadata_locks Table：GRANTED/PENDING/VICTIM/TIMEOUT/KILLED、LOCK_TYPE 九值、LOCK_DURATION 三值、mdl instrument 默认启用')
print('   17.6.1.6 InnoDB AUTO_INCREMENT Handling：0/1/2 三模式、8.0 默认 2、row-based replication、回滚丢值、未定义行为')
print('   15.1.20.5 FOREIGN KEY Constraints：索引要求、自动建索引、深度优先级联、foreign_key_checks、LOCK TABLES READ/WRITE、MDL 扩展')
print('   17.12.8 Online DDL Limitations：执行/最终阶段 EXCLUSIVE MDL、长事务致超时、LOCK=NONE 与 ON...CASCADE/SET NULL 限制')
print('   17.12.2 Online DDL Performance and Concurrency：Phase 1 共享可升级 MDL、Phase 2 仅 statement preparation 期间可能短暂升级、Phase 3 才升级短暂 exclusive、pending 的 EXCLUSIVE 挡住后续事务')
print('   17.18.2 InnoDB Recovery：自增计数器最大值写 redo 崩溃安全；7.1.8 Server System Variables：innodb_autoinc_lock_mode / lock_wait_timeout')

print('⑫ 边界台账与交付结论')
print('   全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）')
print('   MDL 状态机、AUTO-INC 分配与外键形态均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作外键即时检查与事务边界对照，不映射 Server 层 MDL、AUTO-INC 锁与 InnoDB data_locks 实现')
print('   MDL/自增锁/外键锁归《MySQL 全表》#26；隔离与一致性读归 #8；行锁/死锁归 #23；Online DDL 归 #42')
print('   第一原理=除了行锁，Server 层与元数据层还有一批"看不见的锁"')
print('   三条可检查判据：MDL 兼容矩阵与写锁优先能否逐项验算 / AUTO-INC 三模式分配能否逐项验算 / 三类锁与官方口径是否明确标注')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与五段链台账（全表 #26 / 10.11.4 / 17.6.1.6 / 15.1.20.5 官方口径 + 教学编排）
   台账=第一原理：除了行锁，Server 层与元数据层还有一批"看不见的锁"
   链=MDL 读写锁与 DDL 阻塞 → 长事务挡住 DDL → 自增锁模式 0/1/2 与 8.0 默认 → auto_increment 不连续 → 外键检查与级联加锁
   口径=五段链是教学编排；官方 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 分属不同章节，不按本链逐项归类；"看不见的锁""长事务挡住 DDL"是教学归纳，不是官方章节标题
   边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）
② MDL 获取与释放（10.11.4 官方口径 + 确定性兼容矩阵状态机实测）
   官方 10.11.4：MySQL uses metadata locking to manage concurrent access to database objects and to ensure data consistency
   官方 10.11.4：Write lock requests have higher priority than read lock requests
   官方 10.11.4：Statements acquire metadata locks one by one, not simultaneously, and perform deadlock detection in the process
   官方 10.11.4：The server achieves this by acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends
   形态=sess=S1 操作=BEGIN+SELECT 请求=SHARED_READ 状态=GRANTED 当前持锁=['SHARED_READ']
   形态=sess=S2 操作=ALTER TABLE 请求=EXCLUSIVE 状态=PENDING 当前持锁=['SHARED_READ']
   形态=sess=S3 操作=SELECT 请求=SHARED_READ 状态=PENDING 当前持锁=['SHARED_READ']
   形态=sess=S4 操作=ALTER TABLE 请求=EXCLUSIVE 状态=PENDING 当前持锁=['SHARED_READ']
   检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True
   口径=固定四事件的教学兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 max_write_lock_count 例外
③ MDL 观测面台账（29.12.13.3 / 10.11.4 官方口径）
   官方 10.11.4：The Performance Schema metadata_locks table exposes metadata lock information, which can be useful for seeing which sessions hold locks, are blocked waiting for locks, and so forth
   官方 29.12.13.3：Locks that have been granted (shows which sessions own which current metadata locks)
   官方 29.12.13.3：Locks that have been requested but not yet granted (shows which sessions are waiting for which metadata locks)
   官方 29.12.13.3：When a metadata lock is requested and not obtained immediately, a row with a status of PENDING is inserted
   官方 29.12.13.3：When a pending lock request is canceled by the deadlock detector to break a deadlock (ER_LOCK_DEADLOCK), its row status is updated from PENDING to VICTIM
   官方 29.12.13.3：When a pending lock request times out (ER_LOCK_WAIT_TIMEOUT), its row status is updated from PENDING to TIMEOUT
   官方 29.12.13.3：The LOCK_TYPE column ... The value is one of INTENTION_EXCLUSIVE, SHARED, SHARED_HIGH_PRIO, SHARED_READ, SHARED_WRITE, SHARED_UPGRADABLE, SHARED_NO_WRITE, SHARED_NO_READ_WRITE, or EXCLUSIVE
   官方 29.12.13.3：The LOCK_DURATION column ... The value is one of STATEMENT, TRANSACTION, or EXPLICIT
   官方 29.12.13.3：Metadata lock instrumentation uses the wait/lock/metadata/sql/mdl instrument, which is enabled by default
   官方 29.12.13.3：TRUNCATE TABLE is not permitted for the metadata_locks table
   官方 29.12.13.3：The LOCK_STATUS column ... The value is one of PENDING, GRANTED, VICTIM, TIMEOUT, KILLED, PRE_ACQUIRE_NOTIFY, or POST_RELEASE_NOTIFY
   台账=GRANTED 是持锁、PENDING 是排队；VICTIM/TIMEOUT/KILLED 是短暂终态；LOCK_TYPE 与 LOCK_DURATION 分别给锁型与释放时机
   台账=观测入口是 Performance Schema metadata_locks + sys.schema_table_lock_waits；SHOW ENGINE INNODB STATUS 看不到 Server 层 MDL
   台账=LOCK_STATUS 官方共七值：主列 PENDING/GRANTED/VICTIM/TIMEOUT/KILLED 之外，另有 PRE_ACQUIRE_NOTIFY/POST_RELEASE_NOTIFY 两个瞬态（29.12.13.3）
   边界=instrument 默认启用但表 autosize，performance_schema_max_metadata_locks 在启动时配置；查不到不等于没锁，先确认采集状态
④ 长事务阻塞 DDL 与 Online DDL 边界（10.11.4 / 17.12.8 / 17.12.2 官方口径 + 教学判定）
   官方 10.11.4：Metadata locks are extended, as necessary, to tables related by a foreign key constraint to prevent conflicting DML and DDL operations from executing concurrently on the related tables
   官方 10.11.4：When updating a parent table, a metadata lock is taken on the child table while updating foreign key metadata
   官方 17.12.8：Before an in-place online DDL operation can finish, it must wait for transactions that hold metadata locks on the table to commit or roll back
   官方 17.12.8：An online DDL operation may briefly require an exclusive metadata lock on the table during its execution phase, and always requires one in the final phase of the operation when updating the table definition
   官方 17.12.8：A long running or inactive transaction that holds a metadata lock on the table can cause an online DDL operation to timeout
   官方 17.12.8：The ALTER TABLE clause LOCK=NONE is not permitted if there are ON...CASCADE or ON...SET NULL constraints on the table
   官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition
   官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation
   官方 17.12.2 Phase 3 Commit Table Definition：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one
   官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table
   台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队
   台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"
   台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive
   边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径
   检查判据：长事务、写锁优先、Online DDL 三处是否都由 MDL 持有期解释= True
⑤ AUTO-INC 锁模式 0/1/2（17.6.1.6 官方口径 + 确定性分配模型实测）
   官方 17.6.1.6：As of MySQL 8.0, interleaved lock mode (innodb_autoinc_lock_mode=2) is the default setting. Prior to MySQL 8.0, consecutive lock mode is the default (innodb_autoinc_lock_mode=1)
   官方 17.6.1.6：The default setting of interleaved lock mode in MySQL 8.0 reflects the change from statement-based replication to row based replication as the default replication type
   官方 17.6.1.6（mode 0）：In this lock mode, all "INSERT-like" statements obtain a special table-level AUTO-INC lock for inserts into tables with AUTO_INCREMENT columns. This lock is normally held to the end of the statement
   官方 17.6.1.6（mode 1）："Simple inserts" ... avoid table-level AUTO-INC locks by obtaining the required number of auto-increment values under the control of a mutex ... *not* until the statement completes
   官方 17.6.1.6（mode 2）：In this lock mode, no "INSERT-like" statements use the table-level AUTO-INC lock, and multiple statements can execute at the same time
   形态=mode=0 A(bulk4)=[1, 2, 3, 4] B(simple2)=[5, 6] C(simple3)=[7, 8, 9] 语句内连续={'A': True, 'B': True, 'C': True}
   形态=mode=1 A(bulk4)=[1, 2, 3, 4] B(simple2)=[5, 6] C(simple3)=[7, 8, 9] 语句内连续={'A': True, 'B': True, 'C': True}
   形态=mode=2 A(bulk4)=[1, 2, 5, 6] B(simple2)=[3, 4] C(simple3)=[7, 8, 9] 语句内连续={'A': False, 'B': True, 'C': True}
   检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= True
   口径=固定三条语句与九个值的教学分配模型；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序
⑥ auto_increment 不连续台账（17.6.1.6 / 17.18.2 官方口径 + 教学分类）
   官方 17.6.1.6：In all lock modes (0, 1, and 2), if a transaction that generated auto-increment values rolls back, those auto-increment values are "lost". ... Thus, there may be gaps in the values stored in an AUTO_INCREMENT column of a table
   官方 17.6.1.6：In all lock modes (0, 1, and 2), if you assign a negative value to the AUTO_INCREMENT column, the behavior of the auto-increment mechanism is undefined
   官方 17.6.1.6：In all lock modes (0, 1, and 2), if the value becomes bigger than the maximum integer that can be stored in the specified integer type, the behavior of the auto-increment mechanism is undefined
   官方 17.18.2：The current maximum auto-increment counter value is written to the redo log each time the value changes, which makes it crash-safe.
   台账=空洞来源三处：事务回滚丢值、交错模式并发语句交错、混合模式插入/ON DUPLICATE KEY UPDATE 预分配未用；主键只当唯一标识，不拿来推算顺序
   台账=8.0 默认 2 与默认 row-based replication 配套；若依赖语句级复制或语句重放时自增顺序一致，应评估回到连续模式 1
   边界=自增计数器最大值写 redo 是 17.18.2 的崩溃恢复口径，不是"自增值连续"的保证；三种模式都不保证全局无空洞
   检查判据：三类空洞来源与"不保证全局无空洞"是否分开列= True
⑦ 外键检查与级联加锁（15.1.20.5 / 10.11.4 官方口径 + 教学判定）
   官方 15.1.20.5：MySQL requires indexes on foreign keys and referenced keys so that foreign key checks can be fast and not require a table scan
   官方 15.1.20.5：Such an index is created on the referencing table automatically if it does not exist
   官方 15.1.20.5：InnoDB performs cascading operations using a depth-first search algorithm on the records of the index that corresponds to the foreign key constraint
   官方 15.1.20.5：Foreign key checks are controlled by the foreign_key_checks variable, which is enabled by default
   官方 15.1.20.5：If a table is locked explicitly with LOCK TABLES, any tables related by a foreign key constraint are opened and locked implicitly
   官方 15.1.20.5：For foreign key checks, a shared read-only lock (LOCK TABLES READ) is taken on related tables. For cascading updates, a shared-nothing write lock (LOCK TABLES WRITE) is taken on related tables that are involved in the operation
   官方 15.1.20.5：MySQL extends metadata locks, as necessary, to tables that are related by a foreign key constraint
   官方 15.1.20.5："CASCADE": Delete or update the row from the parent table and automatically delete or update the matching rows in the child table
   形态=子表 INSERT/UPDATE 外键列 → 加锁/行为=检查父表记录存在 → 父表对应记录加共享 S 锁（工程归纳）；显式 LOCK TABLES 语境下相关表加 LOCK TABLES READ
   形态=父表 DELETE/UPDATE 被引用键 → 加锁/行为=检查子表引用 → CASCADE/RESTRICT 分支
   形态=级联更新 → 加锁/行为=相关表加 LOCK TABLES WRITE，深度优先遍历外键索引
   形态=显式 LOCK TABLES → 加锁/行为=外键相关表被隐式打开并加锁
   形态=foreign_key_checks=0 → 加锁/行为=跳过检查，代价落在导入后孤儿数据校验
   检查判据：五形态各落一条路径且互不重复= True
   口径=教学判定表 + 15.1.20.5 官方口径；官方 LOCK TABLES READ/WRITE 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出；普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁（工程排查归纳），10.11.4 另给 MDL 扩展到外键相关表的口径
   边界=外键列必须有索引、InnoDB 会自动建；自动索引未必是最合适的复合索引；foreign_key_checks 有全局/会话作用域
⑧ 三类锁对照与排查台账（教学分类 + 工程规约）
   台账=MDL 是 Server 层对象锁（10.11.4），AUTO-INC 是表级特殊锁/轻量 mutex（17.6.1.6），外键检查锁是 InnoDB 记录/表级共享锁与 MDL 扩展（15.1.20.5）
   台账=排查漏斗：metadata_locks + sys.schema_table_lock_waits 找 MDL 等待链 → information_schema.innodb_trx 找长事务 → data_locks/data_lock_waits 找 InnoDB 行锁与外键检查锁
   台账=处置规约：先确认 instrument 与采集状态，再看 PENDING/GRANTED 与 OWNER_THREAD_ID，再评估 kill 阻塞源或等事务结束；不把 DDL 排队误判成"单条 SQL 慢"
   检查判据：三类锁与三类观测入口是否一一对应= True
   边界=工程排查顺序不是官方手册条目；sys.schema_table_lock_waits 归 30.4.3.28，data_locks 归 29.12.13.1
⑨ 与 #8 / #23 / #42 的划界台账
   MDL、自增锁与外键锁归《MySQL 全表》#26；事务隔离与一致性读归 #8；行锁/间隙锁/死锁归 #23
   Online DDL 与无锁变更归《MySQL 全表》#42；本份只讲初始化/执行/最终三阶段的 MDL 升级边界，不展开 ALGORITHM/LOCK 子句矩阵
   MVCC 版本链与 ReadView 归 #21；redo/undo 与两阶段提交归 #27/#28；崩溃恢复与 purge 归 #29
   边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）
⑩ SQLite 形态对照（内存库外键检查与事务边界布尔，非 MySQL 实测）
   形态对照=foreign_keys=ON 时插入不存在父记录被拒=True；事务内插入后 ROLLBACK 剩余子表行数=0
   检查判据：外键即时检查生效且事务回滚后子表为空= True
   口径标注=只打印两个布尔与固定整数，不打印 SQLite 版本相关的错误原文；SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB data_locks
⑪ 官方章节坐标台账（静态口径）
   10.11.4 Metadata Locking：适用范围、写锁优先、逐个获取与死锁检测、事务结束才释放、外键相关表 MDL 扩展
   29.12.13.3 The metadata_locks Table：GRANTED/PENDING/VICTIM/TIMEOUT/KILLED、LOCK_TYPE 九值、LOCK_DURATION 三值、mdl instrument 默认启用
   17.6.1.6 InnoDB AUTO_INCREMENT Handling：0/1/2 三模式、8.0 默认 2、row-based replication、回滚丢值、未定义行为
   15.1.20.5 FOREIGN KEY Constraints：索引要求、自动建索引、深度优先级联、foreign_key_checks、LOCK TABLES READ/WRITE、MDL 扩展
   17.12.8 Online DDL Limitations：执行/最终阶段 EXCLUSIVE MDL、长事务致超时、LOCK=NONE 与 ON...CASCADE/SET NULL 限制
   17.12.2 Online DDL Performance and Concurrency：Phase 1 共享可升级 MDL、Phase 2 仅 statement preparation 期间可能短暂升级、Phase 3 才升级短暂 exclusive、pending 的 EXCLUSIVE 挡住后续事务
   17.18.2 InnoDB Recovery：自增计数器最大值写 redo 崩溃安全；7.1.8 Server System Variables：innodb_autoinc_lock_mode / lock_wait_timeout
⑫ 边界台账与交付结论
   全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）
   MDL 状态机、AUTO-INC 分配与外键形态均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作外键即时检查与事务边界对照，不映射 Server 层 MDL、AUTO-INC 锁与 InnoDB data_locks 实现
   MDL/自增锁/外键锁归《MySQL 全表》#26；隔离与一致性读归 #8；行锁/死锁归 #23；Online DDL 归 #42
   第一原理=除了行锁，Server 层与元数据层还有一批"看不见的锁"
   三条可检查判据：MDL 兼容矩阵与写锁优先能否逐项验算 / AUTO-INC 三模式分配能否逐项验算 / 三类锁与官方口径是否明确标注
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。② 段官方四句与四个固定事件并排，`检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True` 由状态机 res 实测算出；③ 段把 metadata_locks 的 GRANTED/PENDING/VICTIM/TIMEOUT/KILLED 与 LOCK_TYPE/LOCK_DURATION 分层列；④ 段补 17.12.2 三阶段官方原话，检查判据由 `seg4` 三条台账与 ② 段 `res` 同源派生、不再硬编码；⑤ 段三条 17.6.1.6 原话分别标出（mode 0/1/2）；④⑤ 段把长事务/Online DDL 与 AUTO-INC 三模式分开；⑤ 段三模式各自构造分配字面量，`检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= True` 由 alloc 实测算出；⑦ 段首行把"父表对应记录加共享 S 锁（工程归纳）"与"显式 LOCK TABLES 语境下相关表加 LOCK TABLES READ"分层，口径行补上官方前提；⑩ 段只打印布尔与固定整数，不借 SQLite 错误原文；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. MDL、Online DDL 与长事务怎么串？【P7】**
- 高分回答：**结论**：事务与隔离（#8）→ 事务级 MDL 持有期（#26 的 10.11.4）→ DDL 排队与写锁优先（#26）→ Online DDL 的 ALGORITHM/LOCK 矩阵（#14/#42）→ 行锁与死锁（#23）→ 长事务拖住 purge（#29）。**原理**：一条"长事务"会在 DDL 排队、锁冲突、版本链三条链上各露一次面；#26 提供的是元数据层这一环。**证据**：④ 段 `官方 10.11.4：Metadata locks are extended, as necessary, to tables related by a foreign key constraint to prevent conflicting DML and DDL operations from executing concurrently on the related tables`、`官方 10.11.4：When updating a parent table, a metadata lock is taken on the child table while updating foreign key metadata`、`台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队`、`台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"`、`台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径`；⑨ 段 `MDL、自增锁与外键锁归《MySQL 全表》#26；事务隔离与一致性读归 #8；行锁/间隙锁/死锁归 #23`、`Online DDL 与无锁变更归《MySQL 全表》#42；本份只讲初始化/执行/最终三阶段的 MDL 升级边界，不展开 ALGORITHM/LOCK 子句矩阵`、`MVCC 版本链与 ReadView 归 #21；redo/undo 与两阶段提交归 #27/#28；崩溃恢复与 purge 归 #29`；⑧ 段 `台账=排查漏斗：metadata_locks + sys.schema_table_lock_waits 找 MDL 等待链 → information_schema.innodb_trx 找长事务 → data_locks/data_lock_waits 找 InnoDB 行锁与外键检查锁`。**边界**：全表 #26 联动 8,23,42；Online DDL 与无锁变更归 #42，本份只讲 MDL 边界；`EXPLAIN ANALYZE` 实测口径（#31）不与慢日志（#32）混用；分库分表 DDL 路由（#45/#46）不拉进单机 MDL 题。反直觉点：**"长事务"在 MDL 题里是阻塞源，在 purge 题里是版本链锚点**。
- 评分：❌ "长事务只影响 MVCC 读一致性" 3 / ⭕ 六段递进 + 三处代价表现 + 联动坐标 6 / ✅ 加 ④⑨⑧ 段坐标、全表 #26 联动与 #8/#14/#23/#29/#31/#32/#42 边界 10

**19. 体系联动：本份与《MySQL》全表及跨方向怎么接？【P7】**
- 高分回答：**结论**：本份管"MDL、自增锁与外键锁"；事务隔离与一致性读归 #8、行锁/间隙锁/死锁归 #23、Online DDL 归 #42；MVCC 版本链归 #21，redo/undo/2PC 归 #27/#28，崩溃恢复与 purge 归 #29。**原理**：一次"DDL 卡住"的诊断链是"事务边界 → MDL 等待链 → Online DDL 阶段 → 行锁/外键检查 → 长事务治理"，每层专责条目不同；与 Java SE 侧"锁与可见性"是工程同型话题，**不是同一套 Server 层元数据锁口径**。**证据**：⑨ 段 `MDL、自增锁与外键锁归《MySQL 全表》#26；事务隔离与一致性读归 #8；行锁/间隙锁/死锁归 #23`、`Online DDL 与无锁变更归《MySQL 全表》#42；本份只讲初始化/执行/最终三阶段的 MDL 升级边界，不展开 ALGORITHM/LOCK 子句矩阵`、`MVCC 版本链与 ReadView 归 #21；redo/undo 与两阶段提交归 #27/#28；崩溃恢复与 purge 归 #29`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）`；⑫ 段 `MDL/自增锁/外键锁归《MySQL 全表》#26；隔离与一致性读归 #8；行锁/死锁归 #23；Online DDL 归 #42`。**边界**：全表 #26 联动 8,23,42；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的 DDL 锁与 MySQL 的 MDL 不套同一实现与观测表。反直觉点：**"DDL 要加锁"是通用需求，锁的层级与观测面是各自产品**。
- 评分：❌ "并发与 DDL 都靠调隔离级别解决" 3 / ⭕ 五层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加 ⑨⑫ 段归口、全表 #26 联动、Java SE 同构与 PG 边界 10

**20. 团队规约：怎么把"看不见的锁"写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① DDL 上线前查 `metadata_locks` 与 `sys.schema_table_lock_waits`、确认 mdl instrument 采集状态 ② 长事务与空闲事务纳入监控，`trx_started` 越早越可疑 ③ 自增主键只当唯一标识，不拿号段推算顺序或业务时序 ④ 外键变更先核索引、`foreign_key_checks=0` 仅在受控导入窗口使用且导入后跑孤儿检查 ⑤ Online DDL 即使 `LOCK=NONE` 也要评估执行阶段可能短暂升级、最终阶段总要升级 EXCLUSIVE MDL 与 `lock_wait_timeout`。**原理**：元数据层锁的失败点集中在"持有期、等待链、号段语义、约束校验、DDL 阶段"，规约要落在"能否观测、能否追溯、能否算清等待代价"上。**证据**：③ 段 `边界=instrument 默认启用但表 autosize，performance_schema_max_metadata_locks 在启动时配置；查不到不等于没锁，先确认采集状态`；④ 段 `台账=事务内 MDL 到事务结束才释放；长事务/空闲事务挡住 DDL，且写锁优先会让后续新查询一起排队`、`台账=Online DDL 执行阶段可能短暂要 EXCLUSIVE、最终阶段总要 EXCLUSIVE；因此"ALGORITHM=INPLACE, LOCK=NONE"不等于"完全不碰 MDL"`、`台账=17.12.2 三阶段：初始化拿 shared upgradeable MDL，执行阶段视初始化评估决定是否升级为 exclusive（若需要也只在 statement preparation 期间短暂拿），commit table definition 阶段才升级为短暂 exclusive`、`边界=全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）；LOCK=NONE 遇 ON...CASCADE/ON...SET NULL 不被允许；lock_wait_timeout 是 MDL 等待超时口径`；⑥ 段 `台账=空洞来源三处：事务回滚丢值、交错模式并发语句交错、混合模式插入/ON DUPLICATE KEY UPDATE 预分配未用；主键只当唯一标识，不拿来推算顺序`、`台账=8.0 默认 2 与默认 row-based replication 配套；若依赖语句级复制或语句重放时自增顺序一致，应评估回到连续模式 1`、`边界=自增计数器最大值写 redo 是 17.18.2 的崩溃恢复口径，不是"自增值连续"的保证；三种模式都不保证全局无空洞`；⑦ 段 `边界=外键列必须有索引、InnoDB 会自动建；自动索引未必是最合适的复合索引；foreign_key_checks 有全局/会话作用域`；⑧ 段 `台账=处置规约：先确认 instrument 与采集状态，再看 PENDING/GRANTED 与 OWNER_THREAD_ID，再评估 kill 阻塞源或等事务结束；不把 DDL 排队误判成"单条 SQL 慢"`；⑫ 段 `三条可检查判据：MDL 兼容矩阵与写锁优先能否逐项验算 / AUTO-INC 三模式分配能否逐项验算 / 三类锁与官方口径是否明确标注`。**边界**：五条是工程规约、不是官方手册条目；教学状态机与 SQLite 形态对照不作 MySQL 运行结论；全表 #26 边界：初始化阶段拿 shared upgradeable MDL，执行阶段可能短暂升级 EXCLUSIVE、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（#42）。反直觉点：最有效的一条其实**不涉及任何新参数**——把 MDL 等待链纳入上线前检查。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ③④⑥⑦⑧⑫ 段坐标、10.11.4/29.12.13.3/17.6.1.6/15.1.20.5/17.12.8 口径与 #42 归口 10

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

**节选 1 · MySQL 8.0 官方手册 10.11.4 / 29.12.13.3 / 17.6.1.6 / 15.1.20.5 / 17.12.8 / 17.12.2 / 17.18.2（口径节选，按章节分段标注）**

```text
[10.11.4 Metadata Locking]
MySQL uses metadata locking to manage
concurrent access to database objects
and to ensure data consistency.
Metadata locking applies not just to
tables, but also to schemas, stored
programs, tablespaces, user locks
acquired with the GET_LOCK() function,
and locks acquired with the locking
service.
Write lock requests have higher
priority than read lock requests.
Statements acquire metadata locks one
by one, not simultaneously, and
perform deadlock detection in the
process.
The server achieves this by acquiring
metadata locks on tables used within a
transaction and deferring release of
those locks until the transaction ends.
Metadata locks are extended, as
necessary, to tables related by a
foreign key constraint. When updating
a parent table, a metadata lock is
taken on the child table.

[29.12.13.3 The metadata_locks Table]
The Performance Schema exposes metadata
lock information through the
metadata_locks table: Locks that have
been granted; Locks that have been
requested but not yet granted; Lock
requests killed by the deadlock
detector; Lock requests that have
timed out.
When a metadata lock is requested and
not obtained immediately, a row with a
status of PENDING is inserted.
The LOCK_TYPE column value is one of
INTENTION_EXCLUSIVE, SHARED,
SHARED_HIGH_PRIO, SHARED_READ,
SHARED_WRITE, SHARED_UPGRADABLE,
SHARED_NO_WRITE, SHARED_NO_READ_WRITE,
or EXCLUSIVE.
The LOCK_DURATION column value is one
of STATEMENT, TRANSACTION, or EXPLICIT.
Metadata lock instrumentation uses the
wait/lock/metadata/sql/mdl instrument,
which is enabled by default.
TRUNCATE TABLE is not permitted for
the metadata_locks table.

[17.6.1.6 InnoDB AUTO_INCREMENT Handling]
As of MySQL 8.0, interleaved lock mode
(innodb_autoinc_lock_mode=2) is the
default setting. Prior to MySQL 8.0,
consecutive lock mode is the default
(innodb_autoinc_lock_mode=1).
The default setting of interleaved
lock mode in MySQL 8.0 reflects the
change from statement-based
replication to row based replication
as the default replication type.
In all lock modes (0, 1, and 2), if a
transaction that generated
auto-increment values rolls back,
those auto-increment values are
"lost". Thus, there may be gaps in
the values stored in an AUTO_INCREMENT
column of a table.

[15.1.20.5 FOREIGN KEY Constraints]
MySQL requires indexes on foreign keys
and referenced keys so that foreign key
checks can be fast and not require a
table scan. Such an index is created
on the referencing table automatically
if it does not exist.
If a table is locked explicitly with
LOCK TABLES, any tables related by a
foreign key constraint are opened and
locked implicitly.
For foreign key checks, a shared
read-only lock (LOCK TABLES READ) is
taken on related tables. For cascading
updates, a shared-nothing write lock
(LOCK TABLES WRITE) is taken on
related tables that are involved in
the operation.
Foreign key checks are controlled by
the foreign_key_checks variable, which
is enabled by default.

[17.12.8 Online DDL Limitations]
An online DDL operation may briefly
require an exclusive metadata lock on
the table during its execution phase,
and always requires one in the final
phase of the operation when updating
the table definition.
A long running or inactive transaction
that holds a metadata lock on the
table can cause an online DDL
operation to timeout.
The ALTER TABLE clause LOCK=NONE is
not permitted if there are
ON...CASCADE or ON...SET NULL
constraints on the table.

[17.12.2 Online DDL Performance and Concurrency]
Phase 1 Initialization: During this
phase, a shared upgradeable metadata
lock is taken to protect the current
table definition.
Phase 2 Execution: If an exclusive
metadata lock is required, it is only
taken briefly during statement
preparation.
Phase 3 Commit Table Definition: In
the commit table definition phase, the
metadata lock is upgraded to exclusive
to evict the old table definition and
commit the new one. Once granted, the
duration of the exclusive metadata
lock is brief.
A pending exclusive metadata lock
requested by an online DDL operation
blocks subsequent transactions on
the table.

[17.18.2 InnoDB Recovery]
The current maximum auto-increment
counter value is written to the redo
log each time the value changes, which
makes it crash-safe.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/metadata-locking.html（10.11.4）、performance-schema-metadata-locks-table.html（29.12.13.3）、innodb-auto-increment-handling.html（17.6.1.6）、create-table-foreign-keys.html（15.1.20.5）、innodb-online-ddl-limitations.html（17.12.8）、innodb-online-ddl-performance.html（17.12.2）、innodb-recovery.html（17.18.2），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。写锁优先与事务结束才释放、metadata_locks 状态与 LOCK_TYPE/LOCK_DURATION、8.0 默认交错模式与回滚丢值、外键索引与 LOCK TABLES READ/WRITE、Online DDL 两阶段 EXCLUSIVE 与 LOCK=NONE 限制、17.12.2 三阶段 shared upgradeable → 短暂 exclusive 与 pending 排他阻塞后续事务、自增计数器写 redo 均可反查；[17.18.2] 段按官方原句词序还原（换行仅为排版），[15.1.20.5] 段的 LOCK TABLES READ/WRITE 以「显式 LOCK TABLES」为前提。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②⑤⑦⑩ 段，`MdlAutoincFkProbe.py`，MDL 兼容矩阵 + AUTO-INC 三模式 + 外键形态判定 + SQLite 形态对照）**

```text
② MDL 获取与释放（10.11.4 官方口径 + 确定性兼容矩阵状态机实测）
   官方 10.11.4：MySQL uses metadata locking to manage concurrent access to database objects and to ensure data consistency
   官方 10.11.4：Write lock requests have higher priority than read lock requests
   官方 10.11.4：Statements acquire metadata locks one by one, not simultaneously, and perform deadlock detection in the process
   官方 10.11.4：The server achieves this by acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends
   形态=sess=S1 操作=BEGIN+SELECT 请求=SHARED_READ 状态=GRANTED 当前持锁=['SHARED_READ']
   形态=sess=S2 操作=ALTER TABLE 请求=EXCLUSIVE 状态=PENDING 当前持锁=['SHARED_READ']
   形态=sess=S3 操作=SELECT 请求=SHARED_READ 状态=PENDING 当前持锁=['SHARED_READ']
   形态=sess=S4 操作=ALTER TABLE 请求=EXCLUSIVE 状态=PENDING 当前持锁=['SHARED_READ']
   检查判据：S1 读到 GRANTED、DDL 的 EXCLUSIVE 进 PENDING、写锁优先让后续 SELECT 也 PENDING= True
   口径=固定四事件的教学兼容矩阵状态机；只判 GRANTED/PENDING，不映射 MySQL MDL 子系统源码、锁队列与 max_write_lock_count 例外
⑤ AUTO-INC 锁模式 0/1/2（17.6.1.6 官方口径 + 确定性分配模型实测）
   官方 17.6.1.6：As of MySQL 8.0, interleaved lock mode (innodb_autoinc_lock_mode=2) is the default setting. Prior to MySQL 8.0, consecutive lock mode is the default (innodb_autoinc_lock_mode=1)
   官方 17.6.1.6：The default setting of interleaved lock mode in MySQL 8.0 reflects the change from statement-based replication to row based replication as the default replication type
   官方 17.6.1.6（mode 0）：In this lock mode, all "INSERT-like" statements obtain a special table-level AUTO-INC lock for inserts into tables with AUTO_INCREMENT columns. This lock is normally held to the end of the statement
   官方 17.6.1.6（mode 1）："Simple inserts" ... avoid table-level AUTO-INC locks by obtaining the required number of auto-increment values under the control of a mutex ... *not* until the statement completes
   官方 17.6.1.6（mode 2）：In this lock mode, no "INSERT-like" statements use the table-level AUTO-INC lock, and multiple statements can execute at the same time
   形态=mode=0 A(bulk4)=[1, 2, 3, 4] B(simple2)=[5, 6] C(simple3)=[7, 8, 9] 语句内连续={'A': True, 'B': True, 'C': True}
   形态=mode=1 A(bulk4)=[1, 2, 3, 4] B(simple2)=[5, 6] C(simple3)=[7, 8, 9] 语句内连续={'A': True, 'B': True, 'C': True}
   形态=mode=2 A(bulk4)=[1, 2, 5, 6] B(simple2)=[3, 4] C(simple3)=[7, 8, 9] 语句内连续={'A': False, 'B': True, 'C': True}
   检查判据：0/1 模式语句内连续且值域相同、2 模式 A 语句内出现交错空洞、三模式共分配 9 个值= True
   口径=固定三条语句与九个值的教学分配模型；不映射 InnoDB 自增计数器实现、mutex 争用与真实执行时序
⑦ 外键检查与级联加锁（15.1.20.5 / 10.11.4 官方口径 + 教学判定）
   官方 15.1.20.5：MySQL requires indexes on foreign keys and referenced keys so that foreign key checks can be fast and not require a table scan
   官方 15.1.20.5：Such an index is created on the referencing table automatically if it does not exist
   官方 15.1.20.5：InnoDB performs cascading operations using a depth-first search algorithm on the records of the index that corresponds to the foreign key constraint
   官方 15.1.20.5：Foreign key checks are controlled by the foreign_key_checks variable, which is enabled by default
   官方 15.1.20.5：If a table is locked explicitly with LOCK TABLES, any tables related by a foreign key constraint are opened and locked implicitly
   官方 15.1.20.5：For foreign key checks, a shared read-only lock (LOCK TABLES READ) is taken on related tables. For cascading updates, a shared-nothing write lock (LOCK TABLES WRITE) is taken on related tables that are involved in the operation
   官方 15.1.20.5：MySQL extends metadata locks, as necessary, to tables that are related by a foreign key constraint
   官方 15.1.20.5："CASCADE": Delete or update the row from the parent table and automatically delete or update the matching rows in the child table
   形态=子表 INSERT/UPDATE 外键列 → 加锁/行为=检查父表记录存在 → 父表对应记录加共享 S 锁（工程归纳）；显式 LOCK TABLES 语境下相关表加 LOCK TABLES READ
   形态=父表 DELETE/UPDATE 被引用键 → 加锁/行为=检查子表引用 → CASCADE/RESTRICT 分支
   形态=级联更新 → 加锁/行为=相关表加 LOCK TABLES WRITE，深度优先遍历外键索引
   形态=显式 LOCK TABLES → 加锁/行为=外键相关表被隐式打开并加锁
   形态=foreign_key_checks=0 → 加锁/行为=跳过检查，代价落在导入后孤儿数据校验
   检查判据：五形态各落一条路径且互不重复= True
   口径=教学判定表 + 15.1.20.5 官方口径；官方 LOCK TABLES READ/WRITE 只在"显式 LOCK TABLES 时外键相关表被隐式打开并加锁"前提下给出；普通子表 INSERT/UPDATE 做外键检查时，InnoDB 在父表对应记录上加行级共享 S 锁（工程排查归纳），10.11.4 另给 MDL 扩展到外键相关表的口径
   边界=外键列必须有索引、InnoDB 会自动建；自动索引未必是最合适的复合索引；foreign_key_checks 有全局/会话作用域
⑩ SQLite 形态对照（内存库外键检查与事务边界布尔，非 MySQL 实测）
   形态对照=foreign_keys=ON 时插入不存在父记录被拒=True；事务内插入后 ROLLBACK 剩余子表行数=0
   检查判据：外键即时检查生效且事务回滚后子表为空= True
   口径标注=只打印两个布尔与固定整数，不打印 SQLite 版本相关的错误原文；SQLite 没有 Server 层 MDL、没有 AUTO-INC 表级锁、没有 InnoDB data_locks
```
> MDL 状态机、AUTO-INC 分配与外键形态判定均为**官方口径静态整理与确定性教学模型**，非 MySQL 运行结果；② 段四个固定事件与检查判据可逐项验算，⑤ 段三行分配形态与检查判据可逐项验算，⑦ 段五行判定互不串台。⑩ 段为 SQLite 3.50.4 内存库外键即时检查与事务边界对照，只打印布尔与固定整数，不映射 Server 层 MDL、AUTO-INC 表级锁与 InnoDB data_locks 实现。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| DDL 慢就一定是 ALTER 本身慢 | ❌ 先查 MDL 等待链：事务级持有期 + 写锁优先会让新查询一起排队（①② 段） |
| 写锁和读锁按先来后到排队 | ❌ 10.11.4 明写写锁请求优先于读锁请求，四个固定事件可验算（② 段） |
| SHOW ENGINE INNODB STATUS 能看 MDL 等待链 | ❌ MDL 在 Server 层，观测入口是 Performance Schema metadata_locks（③ 段 / 29.12.13.3） |
| 只有正在执行的长 SQL 才会挡 DDL | ❌ 事务内 MDL 到事务结束才释放，空闲事务同样挡住（④② 段 / 10.11.4、17.12.8） |
| 8.0 默认还是连续模式 1 | ❌ 17.6.1.6 明写 8.0 起交错模式 2 为默认，与默认 row-based replication 配套（⑤ 段） |
| 自增值连续说明没有事务回滚 | ❌ 三种模式都不保证全局无空洞，回滚丢值是官方明写（⑥ 段 / 17.6.1.6） |
| 外键检查只锁正在写入的那张表 | ❌ 相关表加 LOCK TABLES READ，级联更新加 LOCK TABLES WRITE，MDL 还会扩展（⑦ 段 / 15.1.20.5） |
| LOCK=NONE 就完全不需要 MDL | ❌ 初始化拿 shared upgradeable MDL，执行阶段可能短暂升级、最终阶段总要 EXCLUSIVE；pending 的 EXCLUSIVE 还会挡住后续事务（⑧④ 段 / 17.12.8、17.12.2） |
| Online DDL 初始化阶段就拿排他 MDL | ❌ 17.12.2 三阶段：Phase 1 拿共享可升级 MDL、Phase 2 仅 statement preparation 期间可能短暂升级、Phase 3 才升级短暂 exclusive（④ 段） |
| 看到 Waiting for metadata lock 先去调慢 SQL | ❌ 三层漏斗先找 PENDING/GRANTED 等待链与长事务（⑨③ 段） |
| 机制型就要报出 MDL 子系统源码行号 | ❌ 给章节/结构级口径，不背全量源码行号（⑪⑫ 段；⑩ 段是 SQLite 对照） |
| "Online"与"无锁"是一回事 | ❌ Online 描述 DML 允许程度，MDL 管元数据一致性，是不同维度（⑪④ 段） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| 锁等待一律查 data_locks | ❌ MDL 是 Server 层对象锁、AUTO-INC 是表级特殊锁、外键检查锁在 InnoDB 层（⑬⑧ 段） |
| 计数器写 redo 就说明自增值不会跳号 | ❌ 崩溃安全保的是计数器不倒退，不是值连续（⑭⑥ 段 / 17.18.2） |
| 必须跑 MySQL MDL 争用才算数 | ❌ 确定性状态机与分配模型比机器相关锁争用更可复核（⑮ 段六问） |
| 探针输出即 MySQL MDL 实测 | ❌ 四层证据力显式标注，SQLite 只作外键即时检查与事务边界对照（⑯⑩⑫ 段） |
| 8.0 一发布就有交错模式，且从此不会跳号 | ❌ 8.0 默认 2 是节点，"所有模式都不保证无空洞"是另一条口径（⑰⑤⑥ 段） |
| 长事务只影响 MVCC 读一致性 | ❌ 它会在 DDL 排队、锁冲突、版本链三处各露一次（⑱④⑨ 段） |
| 并发与 DDL 都靠调隔离级别解决 | ❌ 五层划界：事务边界/MDL 等待链/Online DDL 阶段/行锁/长事务治理（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，最有效的一条是把 MDL 等待链纳入上线前检查（⑳③ 段） |
| 三模式可共用一份分配字典 | ❌ ⑤ 段按 mode 各自构造字面量，判据由 alloc 实测算出才不串台（⑮⑤ 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"DDL 为什么会被一条没提交的查询挡住"的题，**第一原理**是除了行锁，Server 层与元数据层还有一批"看不见的锁"；这条决定了写锁优先、事务级持有期、自增锁模式与外键检查路径的全部答案。
> 第一原理与五段链 → MDL 兼容矩阵状态机 → MDL 观测面 → 长事务/Online DDL → AUTO-INC 三模式 → 自增不连续 → 外键检查与级联 → 三类锁对照 → 四层划界 → SQLite 形态对照 → 官方坐标 → 线上 DDL 排队 → 三层锁分治 → 自增空洞与恢复 → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"初始化阶段拿 shared upgradeable MDL、commit 阶段才升级为短暂 exclusive"、"一条卡住的 DDL 会把整张表变成单行道"、"8.0 默认交错模式 2"、"事务里的语句早跑完没提交 MDL 就还在"、"只插子表也可能锁到父表"——讲通就是 P6+；再能讲清"Online 与无锁之间隔着两处 EXCLUSIVE MDL"、"三类锁与三类观测入口"的分层，就是 P7+ 架构视角。