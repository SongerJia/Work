# ACID 与事务边界面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（《MySQL面试大知识点全表》#19 归型，主导档 P5）——按概念型考到 ACID 四字母的机制归属、事务状态机、autocommit 与隐式提交、刷盘参数、长事务代价，但不要求背优化器全量源码行号；B 类节选给出官方手册口径与探针可复现输出。
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`AcidTransactionProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性事务状态机与固定参数公式模拟原子性、autocommit 边界、刷盘档位与长事务代价，用静态台账整理官方 17.2 / 15.3.1 / 15.3.3 口径，并用 SQLite 事务边界做形态类比；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以8.0 官方手册 17.2 / 15.3.1 / 15.3.3 / 15.3.7 / 17.7.2.2 / 17.7.2.1 / 17.7.2.3 / 17.6.4 / 17.15.2 / 17.14 与 17.21.5为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**事务把多个操作绑成一个可提交/可回滚的状态转换，ACID 分别由不同机制兜底**——A 靠提交/回滚边界与 undo/redo、C 靠双写缓冲与崩溃恢复加业务约束、I 靠隔离级别与锁/MVCC、D 靠刷盘参数与硬件/备份策略；一致性不是隔离级别给的。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清 ACID 四字母各自机制、COMMIT/ROLLBACK 与 autocommit 默认行为 |
| **P6（中级）** | 讲清一致性不由隔离级别给、隐式提交六类清单、A 的 undo/redo 分工、D 的刷盘三档 |
| **P7+（高级/架构）** | 打通 SET TRANSACTION 作用域与权限、WITH CONSISTENT SNAPSHOT 的 RR 限定、长事务与 ReadView/purge 代价、官方章节坐标与 #20/#21/#27/#28/#43 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 ACID 说成一个开关）
- 第二层 4 题平均 < 7 分 → 会背四字母、分不清机制归属与隐式提交后果
- 第三层 4 题偏低 → 不会按官方口径与固定公式边界归因，上限 P6
- 第四层 4 题（尤其第 14/15 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | 事务边界基础薄弱 |
| 56~90 | 背得出 ACID、说不清隐式提交与刷盘档位，初级 |
| 91~126 | 状态机/归属/边界/参数/长事务扎实，P6 水平 |
| 127+ | 官方口径归因 + 探针证据 + 体系联动，P7+ 潜力 |

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. ACID 四个字母各由什么机制兜底？【P5】**
- 高分回答：**结论**：A 原子性靠 `autocommit`/`COMMIT`/`ROLLBACK` 的事务边界；C 一致性靠双写缓冲与崩溃恢复（再加业务约束）；I 隔离性靠隔离级别与 `SET TRANSACTION`、`autocommit`、InnoDB 锁；D 持久性靠双写缓冲、`innodb_flush_log_at_trx_commit`、`sync_binlog` 乃至硬件与备份策略。**原理**：因为 ACID 是四个正交的可靠性维度，InnoDB 用不同子系统分别兜底，不存在"某一个机制保证 ACID"。**证据**：① 段四行归属台账（官方 17.2 *"InnoDB and the ACID Model"*：`A`: atomicity / `C`: consistency / `I`: isolation / `D`: durability）；① 段 `A 原子性: 官方 17.2 关联功能=autocommit 设置、COMMIT、ROLLBACK`、`C 一致性: …=InnoDB 双写缓冲区、InnoDB 崩溃恢复`、`D 持久性: …=双写缓冲、innodb_flush_log_at_trx_commit、sync_binlog、innodb_file_per_table`；② 段 `原子性可检查判据：ops 全进 committed 或全清空，不存在半提交态= True`。**边界**：官方 17.2 明确 D 还依赖硬件写缓冲、电池后备缓存、`fsync()` 支持、UPS 与备份策略——D 是软硬件合账；一致性不是隔离级别给的（全表 #19 边界）；隔离级别细节归《MySQL 全表》#20，锁细节归 #23/#24。反直觉点：官方 17.2 把**双写缓冲**同时列进 C 与 D 两节——同一个组件同时服务"不损坏"与"不丢失"，按字母切机制本来就会重叠。
- 评分：❌ "ACID 是 InnoDB 一个开关保证的" 3 / ⭕ 四字母各自机制 + 17.2 归属 6 / ✅ 加 ①② 段、17.2 四节功能清单、双写缓冲跨 C/D 与软硬件合账边界 10

**2. 事务边界是什么，COMMIT 与 ROLLBACK 各做什么？【P5】**
- 高分回答：**结论**：事务把多个操作绑成一次**可提交/可回滚的状态转换**；`COMMIT` 使当前事务变更永久生效，`ROLLBACK` 取消其变更，不存在"提交一半"的中间态。**原理**：因为原子性要求状态转换是 indivisible 的——要么所有操作进入已提交集合，要么全部清空；状态机只有 active / committed / rolled back 三态。**证据**：② 段 `执行两条 UPDATE 后： T1: state=active …`、`COMMIT 后： T1: state=committed …`、`ROLLBACK 后： T2: state=rolled back ops=[] committed=[]`、`原子性可检查判据…= True`；官方 15.3.1 *"COMMIT commits the current transaction, making its changes permanent."* / *"ROLLBACK rolls back the current transaction, canceling its changes."* 与 *"each statement is atomic, as if it were surrounded by START TRANSACTION and COMMIT"*；⑩ 段 `事务内读到自己的未提交修改= 0`、`ROLLBACK 后= 100`、`COMMIT 后= 200`。**边界**：`ROLLBACK` 只撤销事务内的 DML，不能撤销已隐式提交的部分（第 5 题）；⑩ 段是 SQLite 事务边界形态类比，不映射 InnoDB redo/undo 实现；崩溃后的未提交事务由恢复流程回滚（⑤ 段台账），不是 `ROLLBACK` 语句。反直觉点：`ROLLBACK` 之后事务不是"回到起点继续用"，而是**结束**——`autocommit=0` 时 COMMIT/ROLLBACK 会结束当前并开始新事务（17.7.2.2）。
- 评分：❌ "ROLLBACK 是把数据改回原值的一条 UPDATE" 3 / ⭕ 一次状态转换 + 三态状态机 6 / ✅ 加 ②⑩ 段、15.3.1/17.7.2.2 原话、隐式提交与崩溃恢复边界 10

**3. autocommit 默认是什么，START TRANSACTION 改变了什么？【P5】**
- 高分回答：**结论**：MySQL 默认 `autocommit` 开启，不在事务内时每条语句自成一个事务、效果如同被 `START TRANSACTION` 与 `COMMIT` 包裹；`START TRANSACTION` 临时关闭自动提交直到 `COMMIT`/`ROLLBACK`，之后恢复原状态。**原理**：因为"语句级原子"与"多语句事务"共用同一套提交 machinery，区别只在边界放在哪儿；`autocommit=0` 时会话始终有一个打开的事务。**证据**：③ 段 `官方 15.3.1：By default, MySQL runs with autocommit mode enabled`、`官方 15.3.1：each statement is atomic, as if it were surrounded by START TRANSACTION and COMMIT`、`官方 17.7.2.2：In InnoDB, all user activity occurs inside a transaction`、三行 `事务内语句数=1/2/2` 的台账；官方 15.3.1 *"With START TRANSACTION, autocommit remains disabled until you end the transaction with COMMIT or ROLLBACK. The autocommit mode then reverts to its previous state"*；官方 17.7.2.2 *"If a session that has autocommit disabled ends without explicitly committing the final transaction, MySQL rolls back that transaction"。**边界*：`autocommit` 是**会话变量**，每个连接单独设置；`BEGIN`/`BEGIN WORK` 是 `START TRANSACTION` 别名，但后者支持 `WITH CONSISTENT SNAPSHOT`/`READ WRITE`/`READ ONLY` 修饰符（③ 段）；`WITH CONSISTENT SNAPSHOT` 只在 `REPEATABLE READ` 下生效（《MySQL 全表》#20 口径）。反直觉点：`autocommit=1` 时不代表"没有事务"——官方 17.7.2.2 说 InnoDB 的所有用户活动**都发生在事务内**，只是每条语句一个事务。
- 评分：❌ "autocommit=1 时 InnoDB 不开启事务" 3 / ⭕ 语句级原子 vs 多语句事务 + 会话变量 6 / ✅ 加 ③ 段全台账、15.3.1/17.7.2.2 原话、修饰符与 #20 边界 10

### 第二层：核心机制【区分中级水平】

**4. 一致性 C 由什么保证，为什么不是隔离级别给的？【P6】**
- 高分回答：**结论**：官方 17.2 把 C 归到"保护数据免受崩溃"的内部处理——**双写缓冲与崩溃恢复**；业务语义上的一致性还要靠约束（主键/唯一/外键）、原子性与持久性共同结果，隔离级别管的是 I。**原理**：因为崩溃可能写出"半页"，双写缓冲先写副本再写数据页，恢复时才有完整页可重放；而"余额不能为负""订单必须属于有效用户"是约束 + 原子提交的结果，不是锁或 MVCC 能给的。**证据**：⑥ 段 `官方 17.2 把"保护数据免受崩溃"列为 C 的关联功能：InnoDB 双写缓冲区与 InnoDB 崩溃恢复`、`双写缓冲先写副本再写数据页，避免页部分写（partial page write）导致恢复无从下手`、`业务一致性还依赖约束…共同结果——全表 #19 边界`、`官方 17.2 原文口径：依赖 ACID 合规特性时，不需要重新发明一致性检查与崩溃恢复机制`；① 段 C 行归属；官方 17.6.4 Doublewrite Buffer 坐标。**边界**：全表 #19 边界明示"一致性不是隔离级别给的，是约束+原子性+持久性共同结果"；官方 17.2 同时把双写缓冲列进 D（⑧ 段），C/D 有重叠；崩溃恢复还依赖 redo/undo 与 2PC（⑤ 段 /《MySQL 全表》#27/#28）。反直觉点：把隔离级别调到 `SERIALIZABLE` **不能**修好一个缺失的唯一约束——最高隔离只保证并发正确性，不保证业务不变量。
- 评分：❌ "一致性由隔离级别保证" 3 / ⭕ 双写/崩溃恢复 + 约束 + A/D 共同结果 6 / ✅ 加 ⑥① 段、17.2 与 17.6.4 口径、C/D 重叠与 SERIALIZABLE 边界 10

**5. 哪些语句会隐式提交，为什么 DDL 混进事务很危险？【P6】**
- 高分回答：**结论**：官方 15.3.3 列出的语句（及同义词）会隐式结束当前会话的活动事务，如同执行过 `COMMIT`——该节分**六类**：DDL、事务控制与锁、账户管理、复制控制、数据加载（`LOAD DATA` 仅 NDB）、管理语句；所以事务里混进 DDL 时，前面的 DML 已经落盘、后续 `ROLLBACK` 救不回来。**原理**：因为隐式提交是 Server 层在语句执行前后插入的提交动作，与 InnoDB 的事务边界无关；事务状态机在那一刻已被推到 committed（② 段）。**证据**：④ 段六行分类台账——`DDL（ALTER/CREATE/DROP TABLE 等）: 隐式提交=是`、`事务控制与锁（BEGIN、LOCK TABLES、SET autocommit=1、START TRANSACTION、UNLOCK TABLES）: 隐式提交=是`、`管理语句（ANALYZE/OPTIMIZE/REPAIR TABLE 等）: 隐式提交=是`、`隐式使用或修改 mysql 库的账户管理语句: 隐式提交=是`、`复制控制语句: 隐式提交=是`、`数据加载语句 LOAD DATA: 隐式提交=仅 NDB`；④ 段 `官方 15.3.3：所列语句会隐式结束当前会话中的活动事务，如同执行过 COMMIT`、`CREATE TABLE/DROP TABLE 带 TEMPORARY 时不提交；对临时表的 ALTER TABLE/CREATE INDEX 仍提交`、`官方 15.3.3：CREATE TEMPORARY TABLE 不触发隐式提交，但该语句本身也不能被 ROLLBACK 撤销`、`SET autocommit=1 仅当原值不为 1；START TRANSACTION 隐式提交并防止嵌套事务`；官方 15.3.1 *"The BEGIN statement differs from the use of the BEGIN keyword that starts a BEGIN ... END compound statement. The latter does not begin a transaction"。**边界*：官方 15.3.3 原话是 `CREATE TABLE` and `DROP TABLE` 带 `TEMPORARY` 时不提交；对临时表的 `ALTER TABLE`/`CREATE INDEX` **仍会提交**，且 `CREATE TEMPORARY TABLE` 本身也不能被 `ROLLBACK` 撤销（④ 段）；`SET autocommit=1` 仅当原值不为 1 才在清单内；`UNLOCK TABLES` 仅在已取得非事务表锁时提交；`BEGIN ... END` 复合语句的 `BEGIN` 不开始事务也不隐式提交（15.3.1）；语句报错时的提交/回滚行为取决于错误（17.21.5）。反直觉点：`START TRANSACTION` 自己也在隐式提交清单里——它**不能嵌套开事务**，而是先替你把上一个事务提交了。
- 评分：❌ "DDL 可以像 DML 一样回滚" 3 / ⭕ 三类清单 + 机制与不可回滚后果 6 / ✅ 加 ④ 段六类台账、15.3.3 与 15.3.1 原话、TEMPORARY 例外（ALTER TABLE 仍提交）与 UNLOCK/BEGIN...END 边界 10

**6. A 原子性落到引擎层靠什么，和 2PC 什么关系？【P6】**
- 高分回答：**结论**：`undo log` 记旧版本供回滚、`redo log` 记新版本供崩溃恢复重放，二者合起来兜住"要么全提交要么全回滚"；当一份提交同时涉及 InnoDB 与 binlog 时，用内部 XA/两阶段提交协调两边一致。**原理**：因为原子性的难点不在正常路径的 `ROLLBACK`，而在崩溃时"有的页刷了有的没刷"——undo 提供逆操作，redo 提供重做，恢复时按事务状态二选一。**证据**：⑤ 段 `原子性落到引擎：undo log 记旧版本供回滚，redo log 记新版本供崩溃恢复重放`、`官方 17.2 把 autocommit/COMMIT/ROLLBACK 列为 A 的关联功能；崩溃后未提交事务回滚、已提交事务重放`、`binlog 与 InnoDB 之间的一致性由内部 XA/两阶段提交协调（#28 口径），不属本份探针实测`；② 段状态机三态；官方 17.21.5 InnoDB Error Handling 的"语句报错时提交/回滚取决于错误"口径。**边界**：官方 17.2 在 A 节只列 `autocommit`/`COMMIT`/`ROLLBACK`，undo/redo 与 2PC 是引擎与 Server 层的实现口径（《MySQL 全表》#27/#28）；本份探针**未模拟** 2PC 与页级恢复，⑤ 段明写是静态台账；`START TRANSACTION WITH CONSISTENT SNAPSHOT` 属隔离读范畴（《MySQL 全表》#21）。反直觉点：面试里说"原子性靠 undo log"只对了一半——undo 管**正常回滚与 MVCC 旧版本**，崩溃时把已提交事务补回来的是 redo。
- 评分：❌ "原子性全靠 undo log" 3 / ⭕ undo 回滚 + redo 重放 + 内部 XA 协调 6 / ✅ 加 ⑤② 段、17.2 与 17.21.5 口径、#27/#28/#21 归口与"未模拟 2PC"边界 10

**7. D 持久性与刷盘参数怎么权衡？【P6】**
- 高分回答：**结论**：`innodb_flush_log_at_trx_commit` 三档（0 每秒写并刷、1 每次提交写并刷为默认、2 每次提交写但每秒刷）与 `sync_binlog` 决定提交时日志落盘的强度；"双一"（都是 1）最安全但最慢，且 D 还依赖硬件与备份策略。**原理**：因为 WAL 下提交只需保证 redo 落盘即可宣告持久，数据页可以后刷；代价是把"每次提交一次 `fsync()`"换成"每秒一次"，安全性与吞吐直接对换。**证据**：⑧ 段三行参数台账 `innodb_flush_log_at_trx_commit=0: 每秒写并刷盘，提交时不主动刷`、`=1（默认）: 每次提交写入并刷盘`、`=2: 每次提交写入但每秒刷盘`；⑧ 段 `最安全、ACID 合规常用；已提交事务不丢（未提交事务崩溃后回滚）` 与 `官方 17.14：The default setting of 1 is required for full ACID compliance`；⑧ 段 `sync_binlog=1 为最安全值（每 N 次 binlog 写入后同步）；二者常被合称"双一"配置`、`官方 17.2 还列：硬件写缓冲、电池后备缓存、fsync() 支持、UPS、备份策略——D 是软硬件合账`；官方 17.2 把 `innodb_file_per_table` 也列入 D 的关联功能（① 段）。**边界**：参数取值口径来自官方手册与云厂商参数说明，⑧ 段明写"本探针未运行 MySQL，不测 fsync 耗时"；官方 17.14 明写 =1 是 "required for full ACID compliance"（硬件兑现 `fsync()` 的前提下）；设为 0/2 才会丢未刷盘的已提交事务，不影响事务原子性；`sync_binlog` 还关系主从复制一致性（《MySQL 全表》#37/#38）。反直觉点：官方 17.2 的 D 节大半在讲**硬件**——磁盘写缓冲、电池后备缓存、UPS、备份策略；只调 MySQL 参数不等于买到持久性。
- 评分：❌ "双一配置就一定不丢数据" 3 / ⭕ 三档刷盘 + sync_binlog + 软硬件合账 6 / ✅ 加 ⑧① 段全台账、17.14 的 =1 ACID 原话、17.2 硬件清单、参数说明性质与复制边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. I 隔离性怎么落到锁与 MVCC，可查视图有哪些？【P7】**
- 高分回答：**结论**：官方 17.2 把 I 归到"适用于每个事务的隔离级别"，关联 `autocommit`、隔离级别与 `SET TRANSACTION`、InnoDB 锁的低层细节；运行时可在 `INFORMATION_SCHEMA` 事务表与 Performance Schema 的 `data_locks`/`data_lock_waits` 里查到锁信息。**原理**：因为隔离性不是单一组件，而是"级别配置 → 快照读走 MVCC、当前读走锁"这套组合；可查视图让"谁在等谁"从猜测变成证据。**证据**：⑦ 段 `官方 17.2：I 主要涉及 InnoDB 事务，尤其是适用于每个事务的隔离级别`、`官方 17.2：关联 autocommit、隔离级别与 SET TRANSACTION、InnoDB 锁的低层细节`、`可查视图=INFORMATION_SCHEMA 事务表（17.15.2）与 Performance Schema data_locks / data_lock_waits`；① 段 I 行归属；官方 17.7.2.1 四级与 17.7.3 *"The transaction isolation level can also affect which locks are set"* 口径；⑨ 段 `排查台账=information_schema.innodb_trx 的 trx_id / trx_state / trx_started / trx_mysql_thread_id / trx_query / trx_rows_modified（17.15.2）`。**边界**：`SET TRANSACTION` 的作用域分 GLOBAL / SESSION / 仅下一事务，全局更改需 `CONNECTION_ADMIN`（15.3.7）；隔离级别与四类读异常归《MySQL 全表》#20、ReadView 归 #21、锁体系归 #23/#24；`data_locks` 是 8.0 的 Performance Schema 表名（5.7 对应 `INFORMATION_SCHEMA.INNODB_LOCKS` 体系，别混挂）。反直觉点：官方 17.2 在 I 节把 **autocommit** 也列了进来——同一个开关同时服务 A（提交边界）与 I（事务何时开始），按字母切机制必然重叠。
- 评分：❌ "隔离性就是 MVCC" 3 / ⭕ 级别配置 + 快照读/当前读两路 + 可查视图 6 / ✅ 加 ⑦①⑨ 段、17.2/17.7.2.1/17.7.3/15.3.7 口径、作用域与 8.0 表名边界 10

**9. 长事务代价怎么定量说，排查看哪些字段？【P7】**
- 高分回答：**结论**：长事务长期持有锁与 ReadView，导致 purge 滞后、undo 膨胀、锁等待与回滚时间变长；排查看 `information_schema.innodb_trx` 的 `trx_id`/`trx_state`/`trx_started`/`trx_mysql_thread_id`/`trx_query`/`trx_rows_modified`。**原理**：因为 ReadView 不结束，历史版本就不能被 purge 清掉，版本链越拉越长、快照读要跳更多版本；同时事务持有的锁不释放，其他会话排队，回滚还要重放大量 undo。**证据**：⑨ 段 `固定参数：事务持续 300 个时间片，每片新产生 20 个 undo 版本 → 待清理版本=6000`、`待清理版本占表行数 10000 的 60.00%；固定参数下历史版本已达表行数六成，版本链读放大`、`长事务代价台账=长期持有锁与 ReadView → purge 滞后、undo 膨胀、锁等待与回滚时间变长`、`排查台账=information_schema.innodb_trx 的 …（17.15.2）`；⑦ 段可查视图口径；官方 17.7.2.3 *"You can get a fresher snapshot for your queries by committing the current transaction and after that issuing new queries"*（想换快照只能提交）。**边界**：⑨ 段明写"上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化"，不能把 60% 当告警线；`trx_state` 含 RUNNING / LOCK WAIT / ROLLING BACK 等；MVCC 版本链与 purge 细节归《MySQL 全表》#21/#28。反直觉点：长事务最贵的往往不是它自己执行的 SQL，而是**它一直不提交**——别人被迫读更长的版本链、等更久的锁，回滚时还要一次性还清。
- 评分：❌ "长事务只是占着连接" 3 / ⭕ ReadView/锁长期持有 → purge 与 undo 代价 + 排查字段 6 / ✅ 加 ⑨⑦ 段、17.7.2.3/17.15.2 口径、固定公式性质与 #21/#28 归口 10

**10. SET TRANSACTION 的作用域与权限边界是什么？【P7】**
- 高分回答：**结论**：`SET TRANSACTION` 可设 `ISOLATION LEVEL` 四个取值与访问模式，作用域分 **GLOBAL / SESSION / 仅下一事务**；不带 `SESSION`/`GLOBAL` 时只作用于会话内的**下一个**事务，改全局特性需要 `CONNECTION_ADMIN`（或已弃用的 `SUPER`）。**原理**：因为隔离级别是每事务的特性而非连接固有属性，"改一次影响谁"必须由作用域决定；启动时则可用 `--transaction-isolation` / `--transaction-read-only` 设全局默认。**证据**：⑪ 段 `15.3.7 SET TRANSACTION Statement：四个级别与 GLOBAL / SESSION / 下一事务作用域`；① 段 I 行"隔离级别与 `SET TRANSACTION`"归属；⑦ 段 I 的可查视图口径；官方 15.3.7 *"transaction_characteristic: { ISOLATION LEVEL level | access_mode }"*、*"level: { REPEATABLE READ | READ COMMITTED | READ UNCOMMITTED | SERIALIZABLE }"*、*"Without any SESSION or GLOBAL keyword: The statement applies only to the next single transaction performed within the session"*、*"A change to global transaction characteristics requires the CONNECTION_ADMIN privilege"。**边界*：`transaction_isolation`/`transaction_read_only` 系统变量也可用 `SET` 在不同作用域赋值（15.3.7）；`SET GLOBAL` 只影响新连接，已有会话不变；8.0 变量名是 `transaction_isolation`（5.7 的 `tx_isolation` 已移除），跨版本引用要带限定。反直觉点：`SET TRANSACTION ISOLATION LEVEL READ COMMITTED;` 不带作用域关键字时，只对**下一条事务**生效——很多人以为改了整个会话，结果第二条事务又回到默认 `REPEATABLE READ`。
- 评分：❌ "SET TRANSACTION 改的是整个会话" 3 / ⭕ 四级别 + 三作用域 + 权限/启动项 6 / ✅ 加 ⑪①⑦ 段、15.3.7 语法与作用域原话、变量名版本边界 10

**11. WITH CONSISTENT SNAPSHOT 什么时候真的生效？【P7】**
- 高分回答：**结论**：`START TRANSACTION WITH CONSISTENT SNAPSHOT` 只对支持一致性读的存储引擎（InnoDB）启动一致性读，且**只有当前隔离级别是 `REPEATABLE READ` 时**才提供快照；其他级别该子句被忽略并产生警告。**原理**：因为一致性快照由 RR 的"首次读建立快照、后续复用"语义支撑，RC 每条语句都换新快照，谈不上"启动一个全事务一致的快照"；该修饰符**不改变**当前隔离级别。**证据**：③ 段 `官方 15.3.1：START TRANSACTION 允许 WITH CONSISTENT SNAPSHOT / READ WRITE / READ ONLY 修饰符`；官方 15.3.1 *"The WITH CONSISTENT SNAPSHOT modifier starts a consistent read for storage engines that are capable of it. This applies only to InnoDB"*、*"The only isolation level that permits a consistent read is REPEATABLE READ"*、*"the WITH CONSISTENT SNAPSHOT clause is ignored and a warning is generated"*；⑪ 段 15.3.1 坐标；官方 17.7.2.3 的 RR/RC 快照时机口径（《隔离级别与四类读异常》（#20）探针 ⑥ 段）。**边界**：效果等价于"发出 `START TRANSACTION` 后紧接着从任一 InnoDB 表执行 `SELECT`"；`READ ONLY`/`READ WRITE` 是访问模式修饰符，与快照无关；`SERIALIZABLE` 下普通 `SELECT` 会被转成 `SELECT ... FOR SHARE`（《MySQL 全表》#20），与一致性非锁定读不是一条路。反直觉点：这个修饰符名字里有 "CONSISTENT"，但它在 RC 下**被忽略且只报个 warning**——不报错、不升级隔离级别，最容易在压测脚本里静默踩坑。
- 评分：❌ "WITH CONSISTENT SNAPSHOT 会提升隔离级别" 3 / ⭕ 仅 InnoDB + 仅 RR + 忽略告警 6 / ✅ 加 ③⑪ 段、15.3.1 三处原话、17.7.2.3 时机与 #20 SERIALIZABLE 边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**12. 线上排查：转账扣了钱没加回来，怎么按事务边界归因？【P6】**
- 高分回答：**结论**：四步——先确认是否有显式 `START TRANSACTION` 与 `COMMIT`/`ROLLBACK` 边界（③ 段）；再查中途是否混了隐式提交语句使前段 DML 已落盘（④ 段）；再看 `autocommit` 与会话结束时是否未提交被回滚（③ 段）；最后用 `innodb_trx`/`data_locks` 看是否有长事务或锁等待（⑨⑦ 段）。**原理**：因为这类现象几乎都是"边界被切开"而非"引擎算错"——事务边界一旦被隐式提交或会话断开截断，原子性就不再覆盖整段转账。**证据**：②⑩ 段状态机与 SQLite 形态类比（`ROLLBACK 后= 100`、`COMMIT 后= 200`）；④ 段六类隐式提交台账；③ 段 `官方 17.7.2.2：若 autocommit 禁用的会话未显式提交就结束，MySQL 回滚该事务`；⑨ 段 `information_schema.innodb_trx` 排查字段；官方 17.21.5 InnoDB Error Handling 的"语句报错时提交/回滚取决于错误"口径。**边界**：别一上来归因到 redo/undo 或 2PC（⑤ 段台账、#27/#28）；`ROLLBACK` 不能撤销已隐式提交的部分（第 5 题）；客户端框架的"自动重试"会叠加成另一层边界问题，属应用侧而非 InnoDB。反直觉点：转账少一半最常见的根因不是并发，而是**中间夹了一条 `ALTER TABLE` 或 `CREATE TABLE ... SELECT`**——DDL 把前半段事务悄悄提交了。
- 评分：❌ "先查 redo log 有没有丢" 3 / ⭕ 显式边界 → 隐式提交 → autocommit/断开 → 长事务锁 6 / ✅ 加 ②③④⑨⑩⑦ 段坐标、17.21.5 口径与应用侧重试边界 10

**13. 事务设计评审：ACID 四字母怎么变成检查项？【P6】**
- 高分回答：**结论**：五条可检查约定——转账等多语句操作必须显式 `START TRANSACTION`/`COMMIT`；事务内禁 DDL 与管理语句；`autocommit` 由连接池统一声明而不用会话隐式值；提交强度按业务定"双一"并写进配置；长事务设超时与巡检（`innodb_trx`）。**原理**：因为每条都对应官方 17.2 / 15.3.1 / 15.3.3 / 17.7.2.2 里已写明的边界，写成规约比靠 code review 记忆可靠。**证据**：③② 段显式边界与状态机；④ 段隐式提交三类台账；⑧ 段刷盘三档与 `sync_binlog=1`；⑨ 段排查字段与长事务代价；①⑥ 段 C 由双写/崩溃恢复 + 约束共同兜底（全表 #19 边界）；官方 17.2 *"When you rely on ACID-compliant features, you do not need to reinvent consistency checking and crash recovery mechanisms"* 的取舍口径。**边界**：规约是团队一致性约定，不是"内核缺陷"；"双一"是安全与吞吐的权衡（第 7 题），金融类与报表类可用不同档；连接池/框架的边界问题归《MySQL 全表》#43，跨片事务归 #45/#46。反直觉点：评审里最容易漏的是 A 与 C 的分工——**唯一约束**属于业务一致性（C），`COMMIT` 边界属于原子性（A）；把两者都写成"事务保证"会让规约失去可检查性。
- 评分：❌ "用事务包住就万事大吉" 3 / ⭕ 五条规约 + 各自官方坐标 6 / ✅ 加 ③②④⑧⑨①⑥ 段、17.2 取舍原话、双一权衡与 #43/#45/#46 归口 10

**14. 完整探针逐段归因：12 段输出各自证明了什么？【P7】**
- 高分回答：**结论**：`AcidTransactionProbe` 的 12 段把"ACID 机制归属 → 状态机 → autocommit → 隐式提交 → A/2PC → C/双写 → I/锁与 MVCC → D/刷盘 → 长事务 → SQLite 类比 → 官方坐标 → 边界"串成证据链，且**连跑 3 次逐字一致**。**原理**：因为状态机、固定参数公式、分类台账与 SQLite 事务边界都是确定性的，不依赖调度/时间/机型，才能逐段复核。**证据**：① 四行归属台账；② `原子性可检查判据：ops 全进 committed 或全清空，不存在半提交态= True`；③ 三行 `事务内语句数=1/2/2`；④ 六类隐式提交台账；⑤⑥⑦⑧ 四字母各自的机制台账；⑨ `待清理版本=6000`、`待清理版本占表行数 10000 的 60.00%`；⑩ `事务内读到自己的未提交修改= 0`、`ROLLBACK 后= 100`、`COMMIT 后= 200`；⑪ 段 8 行覆盖 10 个官方章节坐标；⑫ 边界台账与三条可检查判据。**边界**：**探针基线是 Python 3.12 + SQLite 3.50.4**（沙盒无 MySQL 服务端）；状态机/公式/分类台账均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**（⑫ 段）；⑩ 段不映射 InnoDB redo/undo/MVCC；⑨ 段 60% 是固定参数公式不是告警阈值；MySQL 侧口径以 8.0 官方手册 17.2 / 15.3.1 / 15.3.3 / 15.3.7 / 17.7.2.2 / 17.7.2.1 / 17.7.2.3 / 17.6.4 / 17.15.2 / 17.14 / 17.21.5 为准（⑪ 段）。反直觉点：⑫ 段把交付物收敛成三条**可检查判据**（状态转换是否原子 / 边界是否显式 / 每个字母各由哪套机制兜底），而不是背一遍 ACID 缩写。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/类比三层标注与官方章节清单 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用教学状态机而不是跑 MySQL ② ② 段为什么要同时打印 COMMIT 与 ROLLBACK 两条路径 ③ ③ 段为什么并列三种 autocommit 场景 ④ ④ 段为什么是静态分类台账 ⑤ ⑨ 段为什么用固定参数公式而不是真实耗时 ⑥ ⑩ 段为什么用 SQLite 的 `BEGIN`/`ROLLBACK`。**原理**：因为概念型考察的是"事务边界与 ACID 机制归属"这条因果链，确定性结构比一次机器相关的实测更有证据价值；凡类比、静态口径、伪证据必须显式标注。**证据**：① 基线声明（Python 3.12 + SQLite 3.50.4，沙盒无 MySQL 服务端）；② COMMIT 路径 `state=committed` 与 ROLLBACK 路径 `ops=[] committed=[]` 同段对照，才推出 `不存在半提交态= True`；③ 三种场景让"语句级原子"与"多语句事务"的差异可数（`事务内语句数=1` vs `=2`）；④ 六类分类台账逐条挂 15.3.3 与 `TEMPORARY`/`UNLOCK TABLES` 例外，不假装测过；⑤ ⑨ 段四个固定常数（`300` 时间片 / 每片 `20` 版本 / 表行数 `10000`）使 `6000`、`60.00%` 可交叉验算，且明写"不是 MySQL purge 实测"；⑥ `ROLLBACK 后= 100`、`COMMIT 后= 200` 且注明「不映射 InnoDB redo/undo/MVCC 实现」。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到状态机/函数名/官方章节但不背优化器全量源码行号。**生成时抓回的一处自身问题**：⑩ 段首版用 Python 默认 `isolation_level` 连接，`INSERT` 已隐式开启事务，再显式 `BEGIN` 报 *"cannot start a transaction within a transaction"*；改 `isolation_level=None` 关掉隐式事务才闭合——这条"探针自己必须先有干净的事务边界"写进了第 3 题与速记卡。反直觉点：讲事务边界的探针，自己第一行就踩了客户端库的隐式事务——恰好是最贴题的自证。
- 评分：❌ "必须跑 MySQL 才算数" 3 / ⭕ 六问 + 状态机/台账/类比三层边界 + 生成时抓回的隐式事务问题 6 / ✅ 加六问逐条坐标、② 段可证伪对照、⑤ 段常数验算链与 isolation_level 教训 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`AcidTransactionProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
# AcidTransactionProbe：ACID 四字母的机制归属、事务状态机与边界的「确定性状态机 + 台账」探针
# 基线：Python 3.12 + SQLite 3.50.4 内存库（沙盒无 MySQL 服务端）
# 诚实约定：状态机/公式/分类台账均为教学模型与官方口径静态整理，不是 MySQL 运行结果；
#           SQLite 的 BEGIN/COMMIT/ROLLBACK 只作事务边界形态类比，不映射 InnoDB 的 redo/undo/MVCC。
import sqlite3

# ---------- 教学状态机 ----------
class Tx:
    def __init__(self, name):
        self.name = name
        self.state = 'active'
        self.ops = []
        self.committed = []
    def do(self, op):
        assert self.state == 'active', '事务已结束'
        self.ops.append(op)
    def commit(self):
        assert self.state == 'active'
        self.state = 'committed'
        self.committed = list(self.ops)
    def rollback(self):
        assert self.state == 'active'
        self.state = 'rolled back'
        self.ops = []
    def __repr__(self):
        return f'{self.name}: state={self.state} ops={self.ops} committed={self.committed}'

print('① 第一原理与 ACID 机制归属台账（官方 17.2 口径，静态口径非运行证据）')
print('   全表 #19 第一原理：事务把多个操作绑成一个可提交/可回滚的状态转换，ACID 分别由不同机制兜底')
print('   官方 17.2 InnoDB and the ACID Model：A=atomicity / C=consistency / I=isolation / D=durability')
ACID = [
 ('A 原子性', 'autocommit 设置、COMMIT、ROLLBACK', '一次状态转换，要么全提交要么全回滚'),
 ('C 一致性', 'InnoDB 双写缓冲区、InnoDB 崩溃恢复', '保护数据不受崩溃损坏；不是隔离级别给的'),
 ('I 隔离性', 'autocommit、隔离级别与 SET TRANSACTION、InnoDB 锁低层细节', 'INFORMATION_SCHEMA / Performance Schema data_locks、data_lock_waits 可查'),
 ('D 持久性', '双写缓冲、innodb_flush_log_at_trx_commit、sync_binlog、innodb_file_per_table', '还依赖硬件写缓冲、电池后备缓存、fsync()、UPS 与备份策略'),
]
for k, feat, why in ACID:
    print(f'   {k}: 官方 17.2 关联功能={feat} → {why}')
print('   全表 #19 边界：一致性不是隔离级别给的，是约束+原子性+持久性共同结果')

print('② 事务状态机：一次状态转换（教学模型实测）')
t1 = Tx('T1'); t1.do('UPDATE accounts SET balance=balance-100 WHERE id=1'); t1.do('UPDATE accounts SET balance=balance+100 WHERE id=2')
print('   执行两条 UPDATE 后：', t1)
t1.commit(); print('   COMMIT 后：', t1)
t2 = Tx('T2'); t2.do('UPDATE accounts SET balance=balance-100 WHERE id=1')
print('   回滚前：', t2)
t2.rollback(); print('   ROLLBACK 后：', t2)
print('   原子性可检查判据：ops 全进 committed 或全清空，不存在半提交态=', t1.committed == list(t1.ops) and t2.ops == [])
print('   官方 15.3.1：COMMIT 使当前事务变更永久生效，ROLLBACK 取消其变更')

print('③ autocommit 边界（官方 15.3.1 / 17.7.2.2 口径台账）')
print('   官方 15.3.1：By default, MySQL runs with autocommit mode enabled')
print('   官方 15.3.1：each statement is atomic, as if it were surrounded by START TRANSACTION and COMMIT')
print('   官方 17.7.2.2：In InnoDB, all user activity occurs inside a transaction')
print('   官方 17.7.2.2：autocommit=0 时会话始终有一个打开的事务；COMMIT/ROLLBACK 结束当前并开始新事务')
print('   官方 17.7.2.2：若 autocommit 禁用的会话未显式提交就结束，MySQL 回滚该事务')
AUTO = [('autocommit=1 单条 UPDATE', 1, '每条语句自成一个事务'), ('START TRANSACTION 后两条 UPDATE', 2, '显式多语句事务'),
        ('autocommit=0 连续两条 UPDATE', 2, '会话始终有打开事务')]
for label, n, why in AUTO:
    print(f'   {label}: 事务内语句数={n} → {why}')
print('   官方 15.3.1：START TRANSACTION 允许 WITH CONSISTENT SNAPSHOT / READ WRITE / READ ONLY 修饰符')

print('④ 隐式提交语句分类台账（官方 15.3.3）')
print('   官方 15.3.3：所列语句会隐式结束当前会话中的活动事务，如同执行过 COMMIT')
IMPLICIT = [
 ('DDL（ALTER/CREATE/DROP TABLE 等）', '是', 'CREATE TABLE/DROP TABLE 带 TEMPORARY 时不提交；对临时表的 ALTER TABLE/CREATE INDEX 仍提交；CREATE TABLE ... SELECT 前后各提交一次（非临时表）'),
 ('事务控制与锁（BEGIN、LOCK TABLES、SET autocommit=1、START TRANSACTION、UNLOCK TABLES）', '是', 'SET autocommit=1 仅当原值不为 1；START TRANSACTION 隐式提交并防止嵌套事务；UNLOCK TABLES 仅在已取得非事务表锁时提交'),
 ('管理语句（ANALYZE/OPTIMIZE/REPAIR TABLE 等）', '是', '官方清单还含 CACHE INDEX / CHECK TABLE / FLUSH / LOAD INDEX INTO CACHE / RESET（不含 RESET PERSIST）'),
 ('隐式使用或修改 mysql 库的账户管理语句', '是', 'ALTER USER / CREATE USER / DROP USER / GRANT / RENAME USER / REVOKE / SET PASSWORD'),
 ('复制控制语句', '是', 'START REPLICA / STOP REPLICA / RESET REPLICA / CHANGE REPLICATION SOURCE TO / CHANGE MASTER TO'),
 ('数据加载语句 LOAD DATA', '仅 NDB', 'LOAD DATA 仅对使用 NDB 存储引擎的表隐式提交'),
]
for cat, yes, note in IMPLICIT:
    print(f'   {cat}: 隐式提交={yes} → {note}')
print('   官方 15.3.1：BEGIN 与 BEGIN ... END 复合语句的 BEGIN 不同，后者不开始事务')
print('   官方 15.3.3：CREATE TEMPORARY TABLE 不触发隐式提交，但该语句本身也不能被 ROLLBACK 撤销')

print('⑤ A 与 2PC / redo-undo 的口径（静态台账，联动《MySQL 全表》#28）')
print('   原子性落到引擎：undo log 记旧版本供回滚，redo log 记新版本供崩溃恢复重放')
print('   官方 17.2 把 autocommit/COMMIT/ROLLBACK 列为 A 的关联功能；崩溃后未提交事务回滚、已提交事务重放')
print('   binlog 与 InnoDB 之间的一致性由内部 XA/两阶段提交协调（#28 口径），不属本份探针实测')
print('   边界=本份只考"事务边界与状态转换"，redo/undo 的页级细节归 #27/#28')

print('⑥ C 与约束 / 双写 / 崩溃恢复（官方 17.2 与 17.6.4 台账）')
print('   官方 17.2 把"保护数据免受崩溃"列为 C 的关联功能：InnoDB 双写缓冲区与 InnoDB 崩溃恢复')
print('   双写缓冲先写副本再写数据页，避免页部分写（partial page write）导致恢复无从下手')
print('   业务一致性还依赖约束（主键/唯一/外键）、原子性与持久性共同结果——全表 #19 边界')
print('   官方 17.2 原文口径：依赖 ACID 合规特性时，不需要重新发明一致性检查与崩溃恢复机制')

print('⑦ I 与锁 / MVCC（官方 17.2 / 17.7.2.1 台账）')
print('   官方 17.2：I 主要涉及 InnoDB 事务，尤其是适用于每个事务的隔离级别')
print('   官方 17.2：关联 autocommit、隔离级别与 SET TRANSACTION、InnoDB 锁的低层细节')
print('   可查视图=INFORMATION_SCHEMA 事务表（17.15.2）与 Performance Schema data_locks / data_lock_waits')
print('   边界=隔离级别与四类读异常归《MySQL 全表》#20，MVCC ReadView 归 #21，锁体系归 #23/#24')

print('⑧ D 与 WAL / 刷盘参数（官方 17.2 + 固定参数台账）')
print('   官方 17.2 把 innodb_flush_log_at_trx_commit、sync_binlog 与双写缓冲列为 D 的关联功能')
FLUSH = [('0', '每秒写并刷盘，提交时不主动刷', 'mysqld 崩溃可丢上一秒事务'),
         ('1（默认）', '每次提交写入并刷盘', '最安全、ACID 合规常用；已提交事务不丢（未提交事务崩溃后回滚）'),
         ('2', '每次提交写入但每秒刷盘', '仅 OS 崩溃/断电才可能丢上一秒事务')]
for v, how, risk in FLUSH:
    print(f'   innodb_flush_log_at_trx_commit={v}: {how} → {risk}')
print('   官方 17.14：The default setting of 1 is required for full ACID compliance；0/2 未刷盘事务崩溃可丢')
print('   sync_binlog=1 为最安全值（每 N 次 binlog 写入后同步）；二者常被合称"双一"配置')
print('   官方 17.2 还列：硬件写缓冲、电池后备缓存、fsync() 支持、UPS、备份策略——D 是软硬件合账')
print('   边界=参数取值口径来自官方手册与云厂商参数说明，本探针未运行 MySQL，不测 fsync 耗时')

print('⑨ 长事务代价（固定参数公式 + 台账，非 MySQL 实测）')
N_ROWS = 10000
KEEP = 300
print(f'   固定参数：事务持续 {KEEP} 个时间片，每片新产生 20 个 undo 版本 → 待清理版本={KEEP*20}')
print(f'   待清理版本占表行数 {N_ROWS} 的 {KEEP*20/N_ROWS:.2%}；固定参数下历史版本已达表行数六成，版本链读放大')
print('   长事务代价台账=长期持有锁与 ReadView → purge 滞后、undo 膨胀、锁等待与回滚时间变长')
print('   排查台账=information_schema.innodb_trx 的 trx_id / trx_state / trx_started / trx_mysql_thread_id / trx_query / trx_rows_modified（17.15.2）')
print('   边界=上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化')

print('⑩ SQLite 事务边界形态类比（BEGIN/COMMIT/ROLLBACK，非 MySQL 实测）')
con = sqlite3.connect(':memory:', isolation_level=None)   # 关闭 Python 隐式事务，显式 BEGIN
con.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER)')
con.execute('INSERT INTO t VALUES (1, 100)')
def read(): return con.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
con.execute('BEGIN'); con.execute('UPDATE t SET v=0 WHERE id=1')
print('   事务内读到自己的未提交修改=', read())
con.execute('ROLLBACK'); print('   ROLLBACK 后=', read())
con.execute('BEGIN'); con.execute('UPDATE t SET v=200 WHERE id=1'); con.execute('COMMIT')
print('   COMMIT 后=', read())
print('   形态类比：ROLLBACK 撤销整段、COMMIT 使变更可见；不映射 InnoDB redo/undo/MVCC 实现')

print('⑪ 官方章节坐标台账（静态口径）')
print('   17.2 InnoDB and the ACID Model：A/C/I/D 各自的关联功能')
print('   15.3.1 START TRANSACTION, COMMIT, and ROLLBACK Statements：autocommit 默认、WITH CONSISTENT SNAPSHOT')
print('   15.3.3 Statements That Cause an Implicit Commit：DDL、事务控制与锁、账户管理、复制控制、LOAD DATA(NDB)、管理语句六类清单')
print('   15.3.7 SET TRANSACTION Statement：四个级别与 GLOBAL / SESSION / 下一事务作用域')
print('   17.7.2.2 autocommit, Commit, and Rollback：会话始终有事务、结束未提交则回滚')
print('   17.7.2.1 Transaction Isolation Levels / 17.7.2.3 Consistent Nonlocking Reads（归《MySQL》#20/#21）')
print('   17.6.4 Doublewrite Buffer / 17.15.2 InnoDB INFORMATION_SCHEMA Transaction and Locking Information')
print('   17.21.5 InnoDB Error Handling：语句报错时的提交/回滚行为取决于错误')

print('⑫ 边界台账与交付结论')
print('   全表 #19 边界：一致性不是隔离级别给的，是约束+原子性+持久性共同结果')
print('   状态机/公式/分类台账均为教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 事务边界仅作形态类比，不映射 InnoDB 实现')
print('   第一原理=事务把多个操作绑成一个可提交/可回滚的状态转换，ACID 分别由不同机制兜底')
print('   三条可检查判据：状态转换是否原子 / 边界是否显式 / 每个字母各由哪套机制兜底')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与 ACID 机制归属台账（官方 17.2 口径，静态口径非运行证据）
   全表 #19 第一原理：事务把多个操作绑成一个可提交/可回滚的状态转换，ACID 分别由不同机制兜底
   官方 17.2 InnoDB and the ACID Model：A=atomicity / C=consistency / I=isolation / D=durability
   A 原子性: 官方 17.2 关联功能=autocommit 设置、COMMIT、ROLLBACK → 一次状态转换，要么全提交要么全回滚
   C 一致性: 官方 17.2 关联功能=InnoDB 双写缓冲区、InnoDB 崩溃恢复 → 保护数据不受崩溃损坏；不是隔离级别给的
   I 隔离性: 官方 17.2 关联功能=autocommit、隔离级别与 SET TRANSACTION、InnoDB 锁低层细节 → INFORMATION_SCHEMA / Performance Schema data_locks、data_lock_waits 可查
   D 持久性: 官方 17.2 关联功能=双写缓冲、innodb_flush_log_at_trx_commit、sync_binlog、innodb_file_per_table → 还依赖硬件写缓冲、电池后备缓存、fsync()、UPS 与备份策略
   全表 #19 边界：一致性不是隔离级别给的，是约束+原子性+持久性共同结果
② 事务状态机：一次状态转换（教学模型实测）
   执行两条 UPDATE 后： T1: state=active ops=['UPDATE accounts SET balance=balance-100 WHERE id=1', 'UPDATE accounts SET balance=balance+100 WHERE id=2'] committed=[]
   COMMIT 后： T1: state=committed ops=['UPDATE accounts SET balance=balance-100 WHERE id=1', 'UPDATE accounts SET balance=balance+100 WHERE id=2'] committed=['UPDATE accounts SET balance=balance-100 WHERE id=1', 'UPDATE accounts SET balance=balance+100 WHERE id=2']
   回滚前： T2: state=active ops=['UPDATE accounts SET balance=balance-100 WHERE id=1'] committed=[]
   ROLLBACK 后： T2: state=rolled back ops=[] committed=[]
   原子性可检查判据：ops 全进 committed 或全清空，不存在半提交态= True
   官方 15.3.1：COMMIT 使当前事务变更永久生效，ROLLBACK 取消其变更
③ autocommit 边界（官方 15.3.1 / 17.7.2.2 口径台账）
   官方 15.3.1：By default, MySQL runs with autocommit mode enabled
   官方 15.3.1：each statement is atomic, as if it were surrounded by START TRANSACTION and COMMIT
   官方 17.7.2.2：In InnoDB, all user activity occurs inside a transaction
   官方 17.7.2.2：autocommit=0 时会话始终有一个打开的事务；COMMIT/ROLLBACK 结束当前并开始新事务
   官方 17.7.2.2：若 autocommit 禁用的会话未显式提交就结束，MySQL 回滚该事务
   autocommit=1 单条 UPDATE: 事务内语句数=1 → 每条语句自成一个事务
   START TRANSACTION 后两条 UPDATE: 事务内语句数=2 → 显式多语句事务
   autocommit=0 连续两条 UPDATE: 事务内语句数=2 → 会话始终有打开事务
   官方 15.3.1：START TRANSACTION 允许 WITH CONSISTENT SNAPSHOT / READ WRITE / READ ONLY 修饰符
④ 隐式提交语句分类台账（官方 15.3.3）
   官方 15.3.3：所列语句会隐式结束当前会话中的活动事务，如同执行过 COMMIT
   DDL（ALTER/CREATE/DROP TABLE 等）: 隐式提交=是 → CREATE TABLE/DROP TABLE 带 TEMPORARY 时不提交；对临时表的 ALTER TABLE/CREATE INDEX 仍提交；CREATE TABLE ... SELECT 前后各提交一次（非临时表）
   事务控制与锁（BEGIN、LOCK TABLES、SET autocommit=1、START TRANSACTION、UNLOCK TABLES）: 隐式提交=是 → SET autocommit=1 仅当原值不为 1；START TRANSACTION 隐式提交并防止嵌套事务；UNLOCK TABLES 仅在已取得非事务表锁时提交
   管理语句（ANALYZE/OPTIMIZE/REPAIR TABLE 等）: 隐式提交=是 → 官方清单还含 CACHE INDEX / CHECK TABLE / FLUSH / LOAD INDEX INTO CACHE / RESET（不含 RESET PERSIST）
   隐式使用或修改 mysql 库的账户管理语句: 隐式提交=是 → ALTER USER / CREATE USER / DROP USER / GRANT / RENAME USER / REVOKE / SET PASSWORD
   复制控制语句: 隐式提交=是 → START REPLICA / STOP REPLICA / RESET REPLICA / CHANGE REPLICATION SOURCE TO / CHANGE MASTER TO
   数据加载语句 LOAD DATA: 隐式提交=仅 NDB → LOAD DATA 仅对使用 NDB 存储引擎的表隐式提交
   官方 15.3.1：BEGIN 与 BEGIN ... END 复合语句的 BEGIN 不同，后者不开始事务
   官方 15.3.3：CREATE TEMPORARY TABLE 不触发隐式提交，但该语句本身也不能被 ROLLBACK 撤销
⑤ A 与 2PC / redo-undo 的口径（静态台账，联动《MySQL 全表》#28）
   原子性落到引擎：undo log 记旧版本供回滚，redo log 记新版本供崩溃恢复重放
   官方 17.2 把 autocommit/COMMIT/ROLLBACK 列为 A 的关联功能；崩溃后未提交事务回滚、已提交事务重放
   binlog 与 InnoDB 之间的一致性由内部 XA/两阶段提交协调（#28 口径），不属本份探针实测
   边界=本份只考"事务边界与状态转换"，redo/undo 的页级细节归 #27/#28
⑥ C 与约束 / 双写 / 崩溃恢复（官方 17.2 与 17.6.4 台账）
   官方 17.2 把"保护数据免受崩溃"列为 C 的关联功能：InnoDB 双写缓冲区与 InnoDB 崩溃恢复
   双写缓冲先写副本再写数据页，避免页部分写（partial page write）导致恢复无从下手
   业务一致性还依赖约束（主键/唯一/外键）、原子性与持久性共同结果——全表 #19 边界
   官方 17.2 原文口径：依赖 ACID 合规特性时，不需要重新发明一致性检查与崩溃恢复机制
⑦ I 与锁 / MVCC（官方 17.2 / 17.7.2.1 台账）
   官方 17.2：I 主要涉及 InnoDB 事务，尤其是适用于每个事务的隔离级别
   官方 17.2：关联 autocommit、隔离级别与 SET TRANSACTION、InnoDB 锁的低层细节
   可查视图=INFORMATION_SCHEMA 事务表（17.15.2）与 Performance Schema data_locks / data_lock_waits
   边界=隔离级别与四类读异常归《MySQL 全表》#20，MVCC ReadView 归 #21，锁体系归 #23/#24
⑧ D 与 WAL / 刷盘参数（官方 17.2 + 固定参数台账）
   官方 17.2 把 innodb_flush_log_at_trx_commit、sync_binlog 与双写缓冲列为 D 的关联功能
   innodb_flush_log_at_trx_commit=0: 每秒写并刷盘，提交时不主动刷 → mysqld 崩溃可丢上一秒事务
   innodb_flush_log_at_trx_commit=1（默认）: 每次提交写入并刷盘 → 最安全、ACID 合规常用；已提交事务不丢（未提交事务崩溃后回滚）
   innodb_flush_log_at_trx_commit=2: 每次提交写入但每秒刷盘 → 仅 OS 崩溃/断电才可能丢上一秒事务
   官方 17.14：The default setting of 1 is required for full ACID compliance；0/2 未刷盘事务崩溃可丢
   sync_binlog=1 为最安全值（每 N 次 binlog 写入后同步）；二者常被合称"双一"配置
   官方 17.2 还列：硬件写缓冲、电池后备缓存、fsync() 支持、UPS、备份策略——D 是软硬件合账
   边界=参数取值口径来自官方手册与云厂商参数说明，本探针未运行 MySQL，不测 fsync 耗时
⑨ 长事务代价（固定参数公式 + 台账，非 MySQL 实测）
   固定参数：事务持续 300 个时间片，每片新产生 20 个 undo 版本 → 待清理版本=6000
   待清理版本占表行数 10000 的 60.00%；固定参数下历史版本已达表行数六成，版本链读放大
   长事务代价台账=长期持有锁与 ReadView → purge 滞后、undo 膨胀、锁等待与回滚时间变长
   排查台账=information_schema.innodb_trx 的 trx_id / trx_state / trx_started / trx_mysql_thread_id / trx_query / trx_rows_modified（17.15.2）
   边界=上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化
⑩ SQLite 事务边界形态类比（BEGIN/COMMIT/ROLLBACK，非 MySQL 实测）
   事务内读到自己的未提交修改= 0
   ROLLBACK 后= 100
   COMMIT 后= 200
   形态类比：ROLLBACK 撤销整段、COMMIT 使变更可见；不映射 InnoDB redo/undo/MVCC 实现
⑪ 官方章节坐标台账（静态口径）
   17.2 InnoDB and the ACID Model：A/C/I/D 各自的关联功能
   15.3.1 START TRANSACTION, COMMIT, and ROLLBACK Statements：autocommit 默认、WITH CONSISTENT SNAPSHOT
   15.3.3 Statements That Cause an Implicit Commit：DDL、事务控制与锁、账户管理、复制控制、LOAD DATA(NDB)、管理语句六类清单
   15.3.7 SET TRANSACTION Statement：四个级别与 GLOBAL / SESSION / 下一事务作用域
   17.7.2.2 autocommit, Commit, and Rollback：会话始终有事务、结束未提交则回滚
   17.7.2.1 Transaction Isolation Levels / 17.7.2.3 Consistent Nonlocking Reads（归《MySQL》#20/#21）
   17.6.4 Doublewrite Buffer / 17.15.2 InnoDB INFORMATION_SCHEMA Transaction and Locking Information
   17.21.5 InnoDB Error Handling：语句报错时的提交/回滚行为取决于错误
⑫ 边界台账与交付结论
   全表 #19 边界：一致性不是隔离级别给的，是约束+原子性+持久性共同结果
   状态机/公式/分类台账均为教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 事务边界仅作形态类比，不映射 InnoDB 实现
   第一原理=事务把多个操作绑成一个可提交/可回滚的状态转换，ACID 分别由不同机制兜底
   三条可检查判据：状态转换是否原子 / 边界是否显式 / 每个字母各由哪套机制兜底
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 14 题逐段归因覆盖全链路。② 段刻意让 COMMIT 路径（`state=committed`）与 ROLLBACK 路径（`ops=[] committed=[]`）同段对照，才推出 `不存在半提交态= True`；⑨ 段四个固定常数（300 时间片 / 每片 20 版本 / 表行数 10000）使 `6000`、`60.00%` 可交叉验算且明写"不是 MySQL purge 实测"；⑩ 段是 SQLite 事务边界形态类比、不映射 InnoDB redo/undo/MVCC；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有状态机、公式、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**16. 版本演进线：本份相关的版本点怎么挂？【P7】**
- 高分回答：**结论**：本份核心是 **结构/语义事实**，没有"从哪版开始"的硬版本点；能挂的只有可观测性与变量名的演进——8.0 起锁信息在 Performance Schema 的 `data_locks`/`data_lock_waits`（5.7 为 `INFORMATION_SCHEMA.INNODB_LOCKS`/`INNODB_LOCK_WAITS` 体系）、8.0 变量名 `transaction_isolation`（5.7 的 `tx_isolation` 已移除）。**原理**：因为 ACID 模型、autocommit、隐式提交、`COMMIT`/`ROLLBACK` 是 InnoDB 与 SQL 标准的基础契约，跨版本稳定；随版本变的是**怎么查**与**叫什么名字**。**证据**：⑦ 段 `可查视图=INFORMATION_SCHEMA 事务表（17.15.2）与 Performance Schema data_locks / data_lock_waits`（官方 17.2 原文口径）；⑪ 段（本份）`17.15.2 InnoDB INFORMATION_SCHEMA Transaction and Locking Information` 坐标；⑧ 段 `innodb_flush_log_at_trx_commit`/`sync_binlog` 参数台账；⑪ 段 15.3.7 `SET TRANSACTION` 作用域坐标；官方 15.3.7 的 `--transaction-isolation` / `--transaction-read-only` 启动项口径。**边界**：`innodb_flush_log_at_trx_commit` 默认值 1 与 `sync_binlog` 的取值语义应核目标版本手册，不把云厂商参数文档当官方版本线；`FOR SHARE` 是 8.0 起的写法（5.7 为 `LOCK IN SHARE MODE`，归《MySQL 全表》#20/#23）；隔离级别与 ReadView 的版本演进归 #20/#21，不混挂到 ACID 边界题。反直觉点：ACID 这题最容易被"8.0 新特性"带偏——答案里真正需要版本限定的，几乎全是**排查用的表名与变量名**，四字母本身一个版本点都没有。
- 评分：❌ "ACID 是 8.0 才有的" 3 / ⭕ 结构事实无版本 + 可观测性/变量名演进 6 / ✅ 加 ⑦⑩⑧⑪ 段、17.2/15.3.7/17.15.2 口径、云厂商文档与 FOR SHARE 边界 10

**17. 体系联动：本份与《MySQL》全表及 Java SE 侧怎么接？【P7】**
- 高分回答：**结论**：本份管"事务边界与 ACID 机制归属"；隔离级别与四类读异常归 #20、MVCC ReadView 归 #21、快照读/当前读归 #22、锁体系归 #23/#24、redo/WAL 与 undo/binlog/2PC 归 #27/#28、成本模型与执行计划归 #30/#31、连接池与 JDBC 边界归 #43、分片事务归 #45/#46。**原理**：因为一次事务问题的诊断链是"边界对不对 → 隔离级别与快照怎么选 → 锁怎么加 → 日志怎么落 → 应用侧怎么管连接"，每层专责条目不同，混讲会把"隐式提交"当成"隔离级别不够"。**证据**：全表 #19 联动 8,20,27,28；⑤ 段 `边界=本份只考"事务边界与状态转换"，redo/undo 的页级细节归 #27/#28`；⑦ 段 `边界=隔离级别与四类读异常归《MySQL 全表》#20，MVCC ReadView 归 #21，锁体系归 #23/#24`；①⑥ 段 C 与双写/崩溃恢复（17.6.4）；⑨ 段 `innodb_trx` 排查台账（17.15.2）；与 Java SE 侧 `try-with-resources`/连接归还、"事务边界由谁管"是同型分层，但**不是同一套提交协议**。**边界**：不把分库分表的跨片一致性（#45/#46）、复制一致性（#37/#38/#39）拉进单机事务边界题；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的 MVCC 无 undo 版本链、用元组多版本与 VACUUM（对应方向条目），不套本份的 undo/redo 分工。反直觉点：Java 侧最常见的"事务不生效"，根因往往在**连接归属**（#43：连接不是同一个、或框架自开事务），而不是 InnoDB 的 ACID 实现——同型分层，不同故障面。
- 评分：❌ "事务慢就调隔离级别" 3 / ⭕ 边界/隔离/锁/日志/连接五层划界 + 跨方向编号纪律 6 / ✅ 加全表 #19 联动坐标、⑤⑦①⑥⑨ 段归口、Java SE 同构与 PG 边界 10

**18. 团队规约与判据：怎么把事务边界变成可检查约定？【P7】**
- 高分回答：**结论**：五条可检查约定——多语句业务操作必须显式起止事务、事务内禁 DDL 与管理语句、`autocommit` 由连接池统一声明、提交强度（双一）按业务分档并落配置、长事务设超时与 `innodb_trx` 巡检；一致性靠约束 + A/D 共同结果，不指望隔离级别。**原理**：因为每条都对应一个官方口径或探针已证伪的高频翻车点，写成规约比靠记忆可靠。**证据**：③② 段显式边界与状态机、④ 段六类隐式提交台账、⑧ 段刷盘三档、⑨ 段 `6000` 版本与排查字段、①⑥ 段 C 的归属与全表 #19 边界；官方 15.3.1 的 `START TRANSACTION` 修饰符、15.3.3 的隐式提交清单、17.7.2.2 的"结束未提交则回滚"、17.2 的 ACID 关联功能清单；⑫ 段三条可检查判据。**边界**：规约是团队一致性约定，不是"内核缺陷"；"双一"是安全与吞吐的权衡（第 7 题），不能一刀切；⑨ 段 60% 是固定参数公式不是告警阈值；`BEGIN ... END` 与 `BEGIN` 的区别（15.3.1）要在规约里写明，避免存储程序踩坑；跨版本升级须按目标版本重核表名与变量名（第 16 题）。反直觉点：把"事务内禁 DDL"写成规约，能一次性消灭**`ROLLBACK` 救不回来**的那半边事故；另外半边（会话断开未提交）靠的是连接池显式声明 `autocommit`，两类问题用同一句"注意事务"是管不住的。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ③②④⑧⑨①⑥⑫ 段坐标、15.3.1/15.3.3/17.7.2.2/17.2 口径、双一与版本回归边界 10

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
| 8 | P7 |  |  |
| 9 | P7 |  |  |
| 10 | P7 |  |  |
| 11 | P7 |  |  |
| 12 | P6 |  |  |
| 13 | P6 |  |  |
| 14 | P7 |  |  |
| 15 | P7 |  |  |
| 16 | P7 |  |  |
| 17 | P7 |  |  |
| 18 | P7 |  |  |
| **合计** | — | **/ 180** |  |

> **四处数字一致**：共 18 题 / 第二节标题「5 层 18 题」/ 满分 180 与评级分数段 / 记录表合计 180；难度分布 P5 3 / P6 6 / P7 9，与目标档列逐行一致。

### B 类节选（官方文档口径 + 探针可复现输出）

**节选 1 · MySQL 8.0 官方手册 17.2 / 15.3.1 / 15.3.3 / 15.3.7 / 17.7.2.2 / 17.7.2.3（口径节选，按章节分段标注）**

```text
[17.2 InnoDB and the ACID Model]
A: atomicity.  C: consistency.  I: isolation.  D: durability.
The atomicity aspect ... mainly involves InnoDB transactions. Related
MySQL features include: the autocommit setting; the COMMIT statement;
the ROLLBACK statement.
The consistency aspect ... mainly involves internal InnoDB processing
to protect data from crashes. Related MySQL features include: the
InnoDB doublewrite buffer; InnoDB crash recovery.
The isolation aspect ... mainly involves InnoDB transactions, in
particular the isolation level that applies to each transaction.
Related MySQL features include: the autocommit setting; transaction
isolation levels and the SET TRANSACTION statement; the low-level
details of InnoDB locking (INFORMATION_SCHEMA tables and Performance
Schema data_locks and data_lock_waits tables).
The durability aspect ... involves MySQL software features interacting
with your particular hardware configuration: the InnoDB doublewrite
buffer, innodb_flush_log_at_trx_commit, sync_binlog,
innodb_file_per_table, the write buffer in a storage device, a
battery-backed cache, fsync() support, a UPS, and your backup strategy.

[15.3.1 START TRANSACTION, COMMIT, and ROLLBACK Statements]
By default, MySQL runs with autocommit mode enabled. This means that,
when not otherwise inside a transaction, each statement is atomic, as
if it were surrounded by START TRANSACTION and COMMIT.
With START TRANSACTION, autocommit remains disabled until you end the
transaction with COMMIT or ROLLBACK. The autocommit mode then reverts
to its previous state.
The WITH CONSISTENT SNAPSHOT modifier ... provides a consistent snapshot
only if the current isolation level is one that permits a consistent
read. The only isolation level that permits a consistent read is
REPEATABLE READ. ... the clause is ignored and a warning is generated.
The BEGIN statement differs from the use of the BEGIN keyword that
starts a BEGIN ... END compound statement. The latter does not begin
a transaction.

[15.3.3 Statements That Cause an Implicit Commit]
The statements listed in this section (and any synonyms for them)
implicitly end any transaction active in the current session, as if
you had done a COMMIT before executing the statement.
CREATE TABLE and DROP TABLE statements do not commit a transaction
if the TEMPORARY keyword is used. (This does not apply to other
operations on temporary tables such as ALTER TABLE and CREATE INDEX,
which do cause a commit.) However, although no implicit commit occurs,
neither can the statement be rolled back. For example, if you use
CREATE TEMPORARY TABLE and then roll back the transaction, the table
remains in existence. CREATE TABLE ... SELECT causes an implicit
commit before and after the statement is executed when you are
creating nontemporary tables.
Transaction-control and locking statements: BEGIN, LOCK TABLES,
SET autocommit = 1 (if the value is not already 1), START TRANSACTION,
UNLOCK TABLES. Account-management, replication-control and LOAD DATA
(NDB only) statements form further categories in the same section.

[15.3.7 SET TRANSACTION Statement]
transaction_characteristic: { ISOLATION LEVEL level | access_mode }
level: { REPEATABLE READ | READ COMMITTED | READ UNCOMMITTED | SERIALIZABLE }
Without any SESSION or GLOBAL keyword: The statement applies only to the
next single transaction performed within the session.
A change to global transaction characteristics requires the
CONNECTION_ADMIN privilege (or the deprecated SUPER privilege).

[17.7.2.2 autocommit, Commit, and Rollback]
In InnoDB, all user activity occurs inside a transaction.
If autocommit mode is disabled within a session with SET autocommit = 0,
the session always has a transaction open. A COMMIT or ROLLBACK statement
ends the current transaction and a new one starts.
If a session that has autocommit disabled ends without explicitly
committing the final transaction, MySQL rolls back that transaction.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/mysql-acid.html（17.2）、commit.html（15.3.1）、implicit-commit.html（15.3.3）、set-transaction.html（15.3.7）、innodb-autocommit-commit-rollback.html（17.7.2.2）、innodb-consistent-read.html（17.7.2.3）、innodb-error-handling.html（17.21.5），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注，避免把不同章节的判据拼进同一段。ACID 四节功能清单、autocommit 默认与修饰符、隐式提交六类清单与 TEMPORARY 例外（ALTER TABLE / CREATE INDEX 仍提交）、SET TRANSACTION 作用域与权限、会话结束回滚均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②③⑧⑨⑩ 段，`AcidTransactionProbe.py`，状态机 + 固定公式 + SQLite 事务边界类比）**

```text
② 事务状态机：一次状态转换（教学模型实测）
   COMMIT 后： T1: state=committed ops=['UPDATE accounts SET balance=balance-100 WHERE id=1', 'UPDATE accounts SET balance=balance+100 WHERE id=2'] committed=['UPDATE accounts SET balance=balance-100 WHERE id=1', 'UPDATE accounts SET balance=balance+100 WHERE id=2']
   ROLLBACK 后： T2: state=rolled back ops=[] committed=[]
   原子性可检查判据：ops 全进 committed 或全清空，不存在半提交态= True
③ autocommit 边界（官方 15.3.1 / 17.7.2.2 口径台账）
   官方 15.3.1：each statement is atomic, as if it were surrounded by START TRANSACTION and COMMIT
   autocommit=1 单条 UPDATE: 事务内语句数=1 → 每条语句自成一个事务
   START TRANSACTION 后两条 UPDATE: 事务内语句数=2 → 显式多语句事务
⑧ D 与 WAL / 刷盘参数（官方 17.2 + 固定参数台账）
   innodb_flush_log_at_trx_commit=0: 每秒写并刷盘，提交时不主动刷 → mysqld 崩溃可丢上一秒事务
   innodb_flush_log_at_trx_commit=1（默认）: 每次提交写入并刷盘 → 最安全、ACID 合规常用；已提交事务不丢（未提交事务崩溃后回滚）
   官方 17.14：The default setting of 1 is required for full ACID compliance；0/2 未刷盘事务崩溃可丢
   innodb_flush_log_at_trx_commit=2: 每次提交写入但每秒刷盘 → 仅 OS 崩溃/断电才可能丢上一秒事务
⑨ 长事务代价（固定参数公式 + 台账，非 MySQL 实测）
   固定参数：事务持续 300 个时间片，每片新产生 20 个 undo 版本 → 待清理版本=6000
   待清理版本占表行数 10000 的 60.00%；固定参数下历史版本已达表行数六成，版本链读放大
⑩ SQLite 事务边界形态类比（BEGIN/COMMIT/ROLLBACK，非 MySQL 实测）
   事务内读到自己的未提交修改= 0
   ROLLBACK 后= 100
   COMMIT 后= 200
```
> 状态机、固定参数公式与分类台账均为教学模型与官方口径静态整理，非 MySQL 运行结果；⑨ 段 60.00% 由 300×20/10000 得出，不是告警阈值。⑩ 段为 SQLite 3.50.4 的显式 `BEGIN`/`COMMIT`/`ROLLBACK` 形态类比（连接设 `isolation_level=None` 关闭 Python 隐式事务），不映射 InnoDB redo/undo/MVCC。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| ACID 是 InnoDB 一个开关保证的 | ❌ 官方 17.2 按 A/C/I/D 四节分别列关联功能；双写缓冲还同时进 C 与 D |
| 一致性由隔离级别保证 | ❌ 全表 #19 边界：约束+原子性+持久性共同结果；17.2 把 C 归到双写缓冲与崩溃恢复 |
| 把级别调到 SERIALIZABLE 就能修好缺失的唯一约束 | ❌ 最高隔离只管并发正确性，不保证业务不变量（#19 边界） |
| ROLLBACK 是把数据改回原值的一条 UPDATE | ❌ ROLLBACK 结束事务并清空 ops；undo 提供逆操作，状态机只有三态（② 段） |
| ROLLBACK 后事务回到起点继续用 | ❌ autocommit=0 时 COMMIT/ROLLBACK 结束当前并开始新事务（17.7.2.2） |
| autocommit=1 时 InnoDB 不开启事务 | ❌ 官方 17.7.2.2：all user activity occurs inside a transaction；只是每条语句一个事务 |
| DDL 可以像 DML 一样回滚 | ❌ 15.3.3：DDL 等语句隐式结束当前事务，如同执行过 COMMIT；前段 DML 已落盘 |
| START TRANSACTION 可以嵌套开事务 | ❌ 15.3.3：它会隐式提交并防止嵌套事务；BEGIN ... END 的 BEGIN 才开始复合语句 |
| ALTER/CREATE/DROP TABLE 一律隐式提交 | ❌ 15.3.3：CREATE TABLE/DROP TABLE 带 TEMPORARY 时不提交，对临时表的 ALTER TABLE/CREATE INDEX 仍提交，且 CREATE TEMPORARY TABLE 本身不能被 ROLLBACK 撤销；UNLOCK TABLES 仅在已取得非事务表锁时提交 |
| 原子性全靠 undo log | ❌ undo 管正常回滚与 MVCC 旧版本，崩溃时把已提交事务补回来的是 redo（⑤ 段） |
| 原子性靠 COMMIT 语句，与 2PC 无关 | ❌ 涉及 InnoDB 与 binlog 的提交由内部 XA/两阶段提交协调（#28 口径） |
| 双一配置就一定不丢数据 | ❌ =1 下已提交事务不丢（官方 17.14，硬件兑现 fsync() 为前提）；但 D 是软硬件合账，17.2 还列硬件写缓冲、电池后备缓存、UPS 与备份策略 |
| innodb_flush_log_at_trx_commit=2 每次提交都刷盘 | ❌ 每次提交写入但每秒刷盘；=0 是每秒写并刷、提交时不主动刷（⑧ 段） |
| 隔离性就是 MVCC | ❌ 官方 17.2：关联 autocommit、SET TRANSACTION、InnoDB 锁低层细节；data_locks/data_lock_waits 可查 |
| 长事务只是占着连接 | ❌ 长期持有锁与 ReadView → purge 滞后、undo 膨胀、锁等待与回滚时间变长（⑨ 段） |
| 长事务的 60% 是官方告警阈值 | ❌ ⑨ 段：来自固定参数公式（300 片 ×20 版本 / 10000 行），不是 MySQL purge 实测 |
| SET TRANSACTION 改的是整个会话 | ❌ 15.3.7：不带 SESSION/GLOBAL 时只作用于下一个事务；改全局需 CONNECTION_ADMIN |
| WITH CONSISTENT SNAPSHOT 会提升隔离级别 | ❌ 15.3.1：不改变当前级别，只有 REPEATABLE READ 下生效，其余级别忽略并告警 |
| 8.0 变量名还是 tx_isolation | ❌ 8.0 为 transaction_isolation；5.7 的 tx_isolation 已移除，跨版本引用要带限定 |
| ACID 是 8.0 才有的 | ❌ 四字母与 autocommit/隐式提交是结构/语义事实；需版本限定的几乎全是排查表名与变量名 |
| SQLite 的 ROLLBACK 就是 InnoDB 回滚 | ❌ ⑩ 段仅作事务边界形态类比，不映射 InnoDB redo/undo/MVCC 实现 |
| 探针状态机数字是 MySQL 实测 | ❌ Python 3.12 + SQLite 3.50.4 沙盒无 MySQL 服务端；状态机/公式/台账均为教学模型与静态口径 |

---

> 考察逻辑：这是"多个操作怎么绑成一次状态转换、ACID 各由谁兜底"的题，**第一原理**是事务把多个操作绑成一个可提交/可回滚的状态转换、ACID 分别由不同机制兜底；这条决定了隐式提交、刷盘参数、长事务代价与一致性归属的全部答案。
> ACID 机制归属 → 事务状态机 → autocommit 边界 → 隐式提交 → A 与 2PC/redo-undo → C 与双写/约束 → I 与锁/MVCC → D 与刷盘/硬件 → 长事务代价 → SQLite 类比 → 官方坐标 → 线上排查 → 事务设计评审 → 综合探针逐段归因 → 六问设计 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"一致性不是隔离级别给的"、"DDL 把前半段事务悄悄提交了"、"undo 管回滚、redo 管重放"、"autocommit=1 时每条语句也是一个事务"、"SET TRANSACTION 不带作用域只管下一条事务"——讲通就是 P6+；再能讲清"双写缓冲同时进 C 与 D 两节"、"D 是软硬件合账"的体系划界，就是 P7+ 架构视角。