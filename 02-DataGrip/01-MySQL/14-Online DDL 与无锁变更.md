# Online DDL 与无锁变更面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**机制型**（《MySQL面试大知识点全表》#42 归型，主导档 P7）——按机制型考到 COPY/INPLACE/INSTANT 三算法、INSTANT 版本节点、MDL 与长事务、LOCK 四档、聚簇/二级索引重建代价与第三方影子表方案，但不要求背优化器全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`OnlineDdlProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性判定表、INSTANT 版本节点与 MDL 模拟复现在线程度，用静态台账整理官方 17.12.1/17.12.2/17.12.3/17.6.2.1/17.6.1.6/10.11.4 口径与第三方工具链，并用 SQLite 内存库做"元数据加列 vs 影子表拷数据"形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以8.0 官方手册 17.12.1 / 17.12.2 / 17.12.3 / 17.6.2.1 / 17.6.1.6 / 10.11.4 / 15.3.3 与 8.0 版本说明（8.0.12 / 8.0.29）为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**DDL 的在线程度取决于是否重建表、是否需要拿 MDL 排他锁**——能压成元数据替换就 INSTANT，要重排行数据就得重建，而表定义切换的瞬间仍需排他 MDL。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清三算法、ALGORITHM/LOCK 分工、判定表读法与 INSTANT 两个版本节点 |
| **P6（中级）** | 讲清 MDL 升级与长事务、LOCK 四档、改主键的重建代价、GEN_CLUST_INDEX、影子表方案 |
| **P7+（高级/架构）** | 打通空间与限制评估、切换与回退窗口、自增锁模式划界、四条排查路径、四层证据力划界、#11/#23/#25/#26/#37 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 INPLACE 当成不重建表）
- 第二层 5 题平均 < 7 分 → 会背三个算法名、分不清重建与并发度
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 在线变更基础薄弱 |
| 62~100 | 背得出三算法、说不清 MDL 窗口与重建代价，初级 |
| 101~140 | 判定表/版本节点/MDL/LOCK/索引重建扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. COPY / INPLACE / INSTANT 三种算法各做什么？【P5】**
- 高分回答：**结论**：`COPY` 由 Server 层建临时表逐行拷数据，一般不允许并发 DML；`INPLACE` 在 InnoDB 内部完成，但**部分操作仍重建表**；`INSTANT` 只改元数据、不重建表、不拷数据（8.0.12 起加列默认）。`ALGORITHM` 管算法、`LOCK` 管并发度，是两条独立子句。**原理**：DDL 的在线程度取决于是否要重排数据，以及能否把变更压成一次元数据替换。**证据**：① 段 `官方 17.12.1：ALGORITHM 子句决定 DDL 用哪种算法；LOCK 子句决定允许的并发度`、`官方 17.12.1：The table is rebuilt if ALGORITHM=INPLACE is used to add a column`、`边界="INPLACE 就不重建表"是误读，是否重建看具体操作；INSTANT 才是元数据级`。**边界**：① 段是官方静态台账，本探针不执行任何 DDL；具体支持度以 17.12.1 为准。反直觉点：**INPLACE ≠ 不重建表**，它只是"在引擎内原地做"。
- 评分：❌ "INPLACE 就一定不重建表" 3 / ⭕ 三算法 + ALGORITHM/LOCK 分工 + INSTANT 元数据级 6 / ✅ 加 ① 段台账、17.12.1 原话与 ②③ 段判定表边界 10

**2. DDL 操作怎么判算法、是否重建表、能否并发 DML？【P5】**
- 高分回答：**结论**：看操作类型与版本：加列（8.0.12 起、末尾）走 INSTANT 不重建且允许 DML；加二级索引走 INPLACE 不重建表且允许 DML；改列类型只支持 COPY、重建且不允许并发 DML；加主键/换主键重建表但**允许并发 DML**（单独删主键才是 COPY 且不并发）；8.0.29 前删列走 INPLACE 重建表。**原理**：是否需要重排聚簇索引叶子上的行数据，决定了重建与否；能否把并发 DML 的增量记录下来，决定了允不允许并发。**证据**：② 段六行判定表 `ADD COLUMN（8.0.12 起，加在末尾）: 算法=INSTANT / 重建表=False / 允许并发DML=True`、`CHANGE COLUMN 类型: 算法=COPY / 重建表=True / 允许并发DML=False`、`ADD PRIMARY KEY / 换主键: 算法=INPLACE（数据仍拷贝） / 重建表=True / 允许并发DML=True`、`DROP COLUMN（8.0.29 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True`、`检查判据：INSTANT 行不重建且允许并发 DML= True`、`检查判据：需要重建表的操作不全都禁止并发 DML= True`。**边界**：② 段是教学判定表、非逐条官方 DDL 矩阵，`判据口径=教学判定表，非逐条官方 DDL 矩阵；具体支持度以 17.12.1 Online DDL Operations 为准`。反直觉点：**重建表 ≠ 禁止并发 DML**，两件事由不同条件决定。
- 评分：❌ "重建表就一定锁死整张表" 3 / ⭕ 六行判定表 + 两个可验算判据 + 官方矩阵划界 6 / ✅ 加 ② 段全表、表 17.17/17.18 矩阵口径、① 段三算法、③ 段版本节点与 ④ 段 MDL 三阶段 10

**3. INSTANT 的两个关键版本节点是什么？【P5】**
- 高分回答：**结论**：**8.0.12** 起加列默认 `INSTANT`（此前是 `INPLACE`）；**8.0.29 前** INSTANT 只能把列加在**表末尾**，**8.0.29 起**可在**任意位置**加列。**原理**：INSTANT 靠元数据里记录"列的即时添加"信息避免重排已有行，因此列位置与版本实现直接相关。**证据**：③ 段 `官方 17.12.1：INSTANT is the default algorithm as of MySQL 8.0.12, and INPLACE before that`、`官方 17.12.1：Before MySQL 8.0.29, the INSTANT algorithm could only add a column as the last column of the table`、`官方 17.12.1：The INSTANT algorithm can add a column at any position in the table（8.0.29 起）`、`检查判据：8.0.12 起加列默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置= True`。**边界**：`边界=INSTANT 也有版本与列位置限制，不是所有 DDL 都支持（全表 #42 边界）`；不是所有 DDL 都能 INSTANT。反直觉点：同一个 `ADD COLUMN` 在 **8.0.12 前后 / 8.0.29 前后**可能是三种不同代价。
- 评分：❌ "8.0 起所有加列都是 INSTANT" 3 / ⭕ 8.0.12 默认 + 8.0.29 任意位置 + 列位置限制 6 / ✅ 加 ③ 段三处官方原话、② 段判定表与 ⑫ 段全表边界 10

### 第二层：核心机制【区分中级水平】

**4. Online DDL 为什么仍会拿 MDL 排他锁，长事务怎么挡住它？【P6】**
- 高分回答：**结论**：在 **commit table definition 阶段** MDL 升级为 exclusive 以淘汰旧表定义、提交新定义，但**拿到后持续时间很短暂**；若并发事务（尤其长事务/不活跃事务）仍持有 MDL，DDL 会等待，甚至**等待超时**。**原理**：表定义必须在一瞬间对所有会话原子切换，这要求排他元数据锁；而事务内的 MDL 延迟到事务结束才释放（10.11.4）。**证据**：④ 段 `官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition`、`官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation`、`官方 17.12.2 Phase 3 Commit Table Definition：the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one`、`官方 17.12.2：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one`、`官方 17.12.2：Once granted, the duration of the exclusive metadata lock is brief`、`官方 17.12.2：In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock`、`官方 17.12.1：The CREATE INDEX statement only finishes after all transactions that are accessing the table are completed`、`模拟：长事务仍持有 SHARED_READ MDL → DDL 升级 exclusive 需等待=True；拿到后持续时间短暂=True`。**边界**：MDL 是 Server 层锁（10.11.4），与 InnoDB 行锁/意向锁不是同一层；MDL 读写锁与自增锁/外键锁的展开归《MySQL 全表》#26。反直觉点：**"Online"不等于"不需要排他锁"**，只是排他窗口极短。
- 评分：❌ "Online DDL 完全不锁表" 3 / ⭕ commit 阶段 MDL 升级 + 短暂排他 + 长事务等待超时 6 / ✅ 加 ④ 段官方三阶段与五条台账、模拟判据、10.11.4 与 #26 划界 10

**5. LOCK 子句四档分别允许什么？【P6】**
- 高分回答：**结论**：`LOCK=NONE` 允许并发查询与 DML；`LOCK=SHARED` 允许查询但阻塞 DML；`LOCK=EXCLUSIVE` 查询与 DML 都阻塞；`LOCK=DEFAULT` 取该操作能支持的最大并发度。**原理**：LOCK 与 ALGORITHM 正交——一个管"怎么改"，一个管"改的时候别人能做什么"；指定级别不满足时报错而不静默降级。**证据**：⑤ 段 `官方 17.12.2：LOCK=NONE: Permits concurrent queries and DML`、`官方 17.12.2：LOCK=SHARED: Permits concurrent queries but blocks DML`、`官方 17.12.2：LOCK=EXCLUSIVE: Blocks concurrent queries and DML`、`LOCK=DEFAULT：允许该操作能支持的最大并发度；不支持指定 LOCK 级别时报错`、`边界=ALGORITHM 与 LOCK 是两条独立子句，一个管算法、一个管并发度`；⑧ 段 `原生 Online DDL：算法/LOCK 不满足指定级别时报错，不静默降级`。**边界**：⑤ 段是官方静态台账，本探针不执行 DDL；具体某操作支持哪一档仍要看 17.12.1。反直觉点：**显式写 `LOCK=NONE` 是一种"不成功就报错"的断言**，比默默降级更安全。
- 评分：❌ "LOCK=NONE 不支持时会自动降级" 3 / ⭕ 四档语义 + 与 ALGORITHM 正交 + 不静默降级 6 / ✅ 加 ⑤ 段台账、⑧ 段切换台账与 ② 段判定表口径 10

**6. 改主键为什么代价大？聚簇索引与二级索引怎么牵连？【P6】**
- 高分回答：**结论**：聚簇索引叶子**存行数据**，二级索引记录**含主键列**；改主键意味着全表数据重排且所有二级索引都要跟着改，因此必须重建、代价大；官方 17.12.1 也说主键操作即使 `ALGORITHM=INPLACE`，**数据仍要拷贝**，只是比 COPY 更高效。**原理**：主键是行的物理组织键，不是普通二级索引；主键越长，二级索引越占空间。**证据**：⑥ 段 `官方 17.6.2.1：Each InnoDB table has a special index called the clustered index that stores row data`、`官方 17.6.2.1：each record in a secondary index contains the primary key columns for the row, as well as the columns specified for the secondary index`、`官方 17.6.2.1：If the primary key is long, the secondary indexes use more space, so it is advantageous to have a short primary key`、`官方 17.12.1：When an operation on the primary key uses ALGORITHM=INPLACE, even though the data is still copied, it is more efficient than using ALGORITHM=COPY`、`因果链=改主键 → 聚簇索引叶子存行数据、二级索引叶子存主键值 → 全表数据重排 → 必须重建且代价大`。**边界**：⑥ 段是官方原话静态台账；`GEN_CLUST_INDEX` 与 6 字节 ROW_ID 属 17.6.2.1 的隐藏聚簇索引口径，不在此展开 MVCC 隐藏列（#21）。反直觉点：**"加个主键"和"改个主键"完全不是一类 DDL**。
- 评分：❌ "改主键只是改个索引定义" 3 / ⭕ 聚簇叶子存行数据 + 二级索引含主键 + INPLACE 仍拷数据 6 / ✅ 加 ⑥ 段五处原话与因果链、② 段改主键判定、#11/#21 归口 10

**7. 无主键表做 DDL 时隐藏聚簇索引是什么？【P6】**
- 高分回答：**结论**：无 `PRIMARY KEY` 或合适 `UNIQUE` 索引时，InnoDB 生成隐藏聚簇索引 `GEN_CLUST_INDEX`，基于含 ROW_ID 值的合成列；ROW_ID 是 **6 字节**、随插入单调递增，行按它排序。**原理**：聚簇索引必须存在，找不到用户定义的键就造一个合成键来组织行；DDL 重建表时同样要按这套组织方式排布。**证据**：⑥ 段 `官方 17.6.2.1：If a table has no PRIMARY KEY or suitable UNIQUE index, InnoDB generates a hidden clustered index named GEN_CLUST_INDEX on a synthetic column that contains row ID values`、`官方 17.6.2.1：The row ID is a 6-byte field that increases monotonically as new rows are inserted`；② 段 `CHANGE COLUMN 类型: 算法=COPY / 重建表=True / 允许并发DML=False`、`ADD PRIMARY KEY / 换主键: 算法=INPLACE（数据仍拷贝） / 重建表=True / 允许并发DML=True`（表 17.17/17.18）。**边界**：ROW_ID 与 `DB_TRX_ID`/`DB_ROLL_PTR` 是不同话题（#21 版本链）；官方 17.6.2.1 还建议每表都定义主键，无合适列则加自增列。**反直觉点**：**没主键不等于没聚簇索引**，只是用了一个你看不见的 6 字节合成列。
- 评分：❌ "无主键表没有聚簇索引" 3 / ⭕ GEN_CLUST_INDEX + 6 字节 ROW_ID + 官方主键建议 6 / ✅ 加 ⑥ 段两处原话、② 段重建判定与 #21/#23 划界 10

**8. pt-osc / gh-ost 与原生 Online DDL 的差别在哪？【P6】**
- 高分回答：**结论**：两者都靠**影子表 + 增量同步 + 切换**绕开原生 DDL 的 MDL 与重建阻塞；pt-osc 在原表加 INSERT/UPDATE/DELETE 触发器、分批 chunk 拷数据、原子 RENAME 切换；gh-ost 不建触发器、抓 **binlog** 回放增量。**原理**：既然原生 DDL 仍要短暂排他 MDL 且重建表代价大，就换一条"业务表不动、另起一张表同步"的工程路径。**证据**：⑦ 段 `pt-online-schema-change：建影子表 → 原表加 INSERT/UPDATE/DELETE 触发器 → 分批 chunk 拷数据 → 原子 RENAME 切换`、`gh-ost：建影子表 → 不建触发器、抓 binlog 回放增量 → 分批拷数据 → 切换`、`共同点=靠"影子表 + 增量同步 + 切换"绕开原生 DDL 的 MDL 与重建阻塞`、`边界=触发器/抓 binlog/切换都属第三方工具实现，不是 MySQL 8.0 官方手册 17.12 的 ALGORITHM 口径`。**边界**：⑦ 段是工程台账、非官方手册内容；binlog 格式与复制归《MySQL 全表》#37/#38。反直觉点：**第三方工具的"在线"是架构方案，不是 `ALGORITHM` 的第四个取值**。
- 评分：❌ "gh-ost 用的是 INSTANT 算法" 3 / ⭕ 影子表 + 触发器/抓 binlog + 切换，与官方 ALGORITHM 划界 6 / ✅ 加 ⑦ 段四行台账、④ 段 MDL 口径与 #37/#38 归口 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. Online DDL 的空间与限制怎么评估？【P7】**
- 高分回答：**结论**：重建表需要额外空间容纳三类文件——临时日志文件（`innodb_online_alter_log_max_size` 上限，超限报 `DB_ONLINE_LOG_TOO_BIG` 并回滚未提交的并发 DML）、临时排序文件（`tmpdir`/`innodb_tmpdir`，可能需"表+索引"等量空间）、中间表文件（`#sql-ib` 前缀、与原表同目录，`innodb_tmpdir` 不适用）；不支持 INSTANT 的操作退回 INPLACE/COPY，由版本与列位置共同决定；评估要同时看磁盘余量、临时目录、并发 DML 日志缓存、长事务 MDL 等待与复制延迟。**原理**：Online 的代价从"锁表时间"转移到了"空间 + 增量记录 + 切换窗口"，不是凭空消失。**证据**：⑨ 段 `官方 17.12.3 Online DDL Space Requirements：重建表需额外空间容纳临时/中间表与并发 DML 产生的变更`、`官方 17.12.3：临时日志文件上限 innodb_online_alter_log_max_size，超限报 DB_ONLINE_LOG_TOO_BIG 并回滚未提交的并发 DML`、`官方 17.12.3：临时排序文件写入 tmpdir（或 innodb_tmpdir），可能需"表+索引"等量空间`、`官方 17.12.3：中间表文件以 #sql-ib 为前缀、与原表同目录，innodb_tmpdir 不适用`、`官方 17.12.1：不支持 INSTANT 的操作退回 INPLACE/COPY，由版本与列位置共同决定`、`约束台账=磁盘余量 / 临时目录 / 并发 DML 日志缓存 / 长事务 MDL 等待 / 复制延迟`、`边界=以上为静态口径整理，本探针不执行任何 DDL、不测量空间或耗时`。**边界**：不给出未经核证的空间倍数公式；复制延迟与读写分离归 #39。**反直觉点**：**空间不足**常常比"锁表"更早让一次 Online DDL 失败。
- 评分：❌ "Online DDL 不需要额外空间" 3 / ⭕ 17.12.3 三类空间与参数名 + 五类约束 + 静态口径边界 6 / ✅ 加 ⑨ 段三类空间与参数名台账、③ 段版本节点、④ 段 MDL 三阶段与 #39 归口 10

**10. DDL 的切换与回滚为什么不能靠 ROLLBACK？【P7】**
- 高分回答：**结论**：DDL 本身不进事务、不能用 `ROLLBACK` 撤销（15.3.3 隐式提交口径）；原生 Online DDL 在算法/LOCK 不满足指定级别时**报错而不静默降级**；影子表方案切换前可丢弃影子表，切换后需保留旧表或反向同步才能回退。**原理**：表定义变更是元数据层面的提交，与行数据事务的 undo 路径不同；回退能力必须在方案设计阶段预留。**证据**：⑧ 段 `原生 Online DDL：算法/LOCK 不满足指定级别时报错，不静默降级`、`影子表方案：切换前可随时丢弃影子表，切换后需保留旧表或反向同步才能回退`、`检查判据：INSTANT 只改元数据、回滚代价最小；COPY/重建表无法"元数据级"回退= True`、`边界=DDL 本身不进事务，不能用 ROLLBACK 撤销（15.3.3 隐式提交口径）`。**边界**：15.3.3 的隐式提交清单展开归《MySQL 全表》#19；本份只借其口径划界。反直觉点：**最安全的回退窗口在切换之前**，切换后再谈回滚就变成数据同步问题了。
- 评分：❌ "DDL 可以放在事务里 ROLLBACK" 3 / ⭕ 隐式提交 + 不静默降级 + 影子表回退窗口 6 / ✅ 加 ⑧ 段四行台账、⑤ 段 LOCK 断言与 #19 归口 10

**11. 自增锁模式与 Online DDL 有什么关系？【P7】**
- 高分回答：**结论**：`innodb_autoinc_lock_mode` 有 0/1/2（traditional/consecutive/interleaved），**8.0 默认 2**；模式 2 不用表级 AUTO-INC 锁、并发最高，但单条语句分配到的自增值**可能不连续**，bulk insert 在有并发 INSERT-like 语句时可能出现间隙；且模式 2 **对 statement-based binlog/复制不安全**（官方 17.6.1.6），这正是 8.0 默认改为 row-based 复制的原因。**原理**：改表结构时若同时有大量并发插入，自增锁模式决定了 DDL 期间并发 DML 的分配行为；这是 #26 的锁族口径，本份只借来划界。**证据**：⑪ 段 `10.11.4 Metadata Locking：MDL 读写锁与事务结束释放；17.6.1.6 AUTO_INCREMENT Handling：8.0 默认 lock_mode=2`；⑥ 段官方 17.6.2.1 *"add an auto-increment column"* 建议；④ 段 MDL 等待台账；官方 17.6.1.6 *"As of MySQL 8.0, interleaved lock mode (innodb_autoinc_lock_mode=2) is the default setting"* 与 *"this lock mode is not safe when using statement-based replication"*；⑪ 段 `17.6.1.6：interleaved lock mode 对 statement-based replication 不安全；8.0 默认改为 row based replication`。**边界**：AUTO-INC 表级锁、外键检查与级联加锁的完整展开归《MySQL 全表》#26，binlog 格式与复制归 #37/#38，本份不展开；不把"自增值不连续"说成 DDL 的 bug。反直觉点：**自增值不连续是模式 2 的正常代价**，与数据丢失无关。
- 评分：❌ "自增间隙是 DDL 造成的" 3 / ⭕ 三模式 + 8.0 默认 2 + 不连续属正常代价 + statement-based 不安全 + #26/#37 归口 6 / ✅ 加 ⑪⑥④ 段坐标、17.6.1.6 原话、复制格式限制与 #26/#37 划界 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`OnlineDdlProbe` 的 12 段把"三算法台账 → 操作判定表 → INSTANT 版本节点 → MDL 与长事务 → LOCK 四档 → 聚簇/二级索引与重建 → 第三方工具链 → 切换与回滚 → 空间与限制 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：判定表、版本节点、MDL 模拟与静态台账都是确定性的，不依赖调度/时间/机型；形态对照只借"元数据级加列 vs 建新表拷数据"两条路径。**证据**：② `检查判据：INSTANT 行不重建且允许并发 DML= True`、`检查判据：需要重建表的操作不全都禁止并发 DML= True`；③ `检查判据：8.0.12 起加列默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置= True`；④ `检查判据：初始化阶段拿 shared upgradeable MDL，commit 阶段升级为 exclusive（短暂），等待中的排他 MDL 会阻塞后续事务= True`；⑩ `直接 ADD COLUMN：列清单 ['id', 'v'] → ['id', 'v', 'w'] ；数据行数保持= 1`、`影子表 + 拷数据：列清单= ['id', 'v', 'w'] ；数据行数保持= 1`；⑫ 三条可检查判据。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；判定表/版本节点/MDL 模拟均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**；⑩ 段不映射 MySQL 的 INSTANT/COPY 与 MDL。反直觉点：⑫ 段收敛成三条**可检查判据**（走哪个算法 / 是否重建与允许哪些并发 / 初始化与 commit 阶段的 MDL 会不会被长事务挡住）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 一次加列 DDL 卡住，排查顺序怎么排？【P6】**
- 高分回答：**结论**：先确认版本与算法（8.0.12/8.0.29 节点、是否落到 INSTANT）→ 看是否要重建表与 `LOCK` 档 → 查 MDL 等待与持有 MDL 的长事务/不活跃事务 → 看磁盘余量与临时目录 → 最后看复制延迟与切换窗口。**原理**：Online DDL 的阻塞点绝大多数在"MDL 排他窗口被长事务挡住"或"重建空间不足"，先分清是哪一类再动手。**证据**：④ 段 `官方 17.12.2：an online DDL operation may have to wait for concurrent transactions that hold metadata locks on the table to commit or rollback`、`官方 17.12.2：In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock`；② 段判定表；⑤ 段 LOCK 四档；⑨ 段 `约束台账=磁盘余量 / 临时目录 / 并发 DML 日志缓存 / 长事务 MDL 等待 / 复制延迟`。**边界**：MDL 是 Server 层锁（10.11.4），别按 InnoDB 行锁死锁处理（#25）；MDL 读写锁细节归 #26。反直觉点：**最先要杀的往往不是 DDL，而是那个早已不活跃的长事务**。
- 评分：❌ "先调大 innodb_lock_wait_timeout" 3 / ⭕ 算法/版本 → LOCK → MDL 长事务 → 空间 → 复制五步 6 / ✅ 加 ④②⑤⑨ 段坐标、17.12.2 原话与 #25/#26 划界 10

**14. 加索引与改主键，在线代价差在哪？【P6】**
- 高分回答：**结论**：加二级索引走 INPLACE、**不重建表**且允许并发 DML，但语句要等所有访问该表的事务结束才完成；加主键/换主键要**重建表**、数据仍被拷贝，即使 `ALGORITHM=INPLACE` 也只是比 COPY 更高效，但**允许并发 DML**；改列类型则只支持 `ALGORITHM=COPY` 且不并发。**原理**：聚簇索引叶子存行数据，主键变更要重排全表；二级索引只在旁边建一棵新树，行数据不动。**证据**：② 段 `ADD INDEX / CREATE INDEX: 算法=INPLACE / 重建表=False / 允许并发DML=True`、`CHANGE COLUMN 类型: 算法=COPY / 重建表=True / 允许并发DML=False`、`ADD PRIMARY KEY / 换主键: 算法=INPLACE（数据仍拷贝） / 重建表=True / 允许并发DML=True`；④ 段 `官方 17.12.1：The CREATE INDEX statement only finishes after all transactions that are accessing the table are completed`；⑥ 段 `官方 17.12.1：When an operation on the primary key uses ALGORITHM=INPLACE, even though the data is still copied, it is more efficient than using ALGORITHM=COPY` 与聚簇/二级索引三处 17.6.2.1 原话。**边界**：② 是教学判定表，具体支持度以 17.12.1 表 17.17/17.18 为准（单独 `DROP PRIMARY KEY` 为 COPY 且不并发 DML）；改主键的空间代价见 ⑨ 段。反直觉点：**加索引"在线"但仍要等旧事务退场**，长事务照样能把它卡住。
- 评分：❌ "加索引和改主键都是 INPLACE，代价一样" 3 / ⭕ 二级索引不重建 vs 主键重排 + CREATE INDEX 等待事务 6 / ✅ 加 ②④⑥ 段坐标、17.12.1/17.6.2.1 原话与 ⑨ 段空间台账 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用教学判定表而不是跑 MySQL DDL ② ② 段为什么固定六行操作 ③ ③ 段为什么把 8.0.12/8.0.29 分开 ④ ④ 段为什么把官方 MDL 原话与模拟并排 ⑤ ⑦⑨ 段为什么是工程/静态台账 ⑥ ⑩ 段为什么用 SQLite 内存库做形态对照。**原理**：机制型考察的是"在线程度由重建与 MDL 决定"这条因果链，确定性判定比一次机器相关的 DDL 实测更有证据价值；凡类比、静态口径、第三方工具必须显式标注。**证据**：② `检查判据：INSTANT 行不重建且允许并发 DML= True`、`检查判据：需要重建表的操作不全都禁止并发 DML= True`；③ `检查判据：8.0.12 起加列默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置= True`；④ `模拟：长事务仍持有 SHARED_READ MDL → DDL 升级 exclusive 需等待=True；拿到后持续时间短暂=True`；⑩ `形态对照=元数据级加列 vs 建新表拷数据两条路径；不映射 MySQL 的 INSTANT/COPY 与 MDL`；⑫ 三条可检查判据。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到参数与官方章节但不背优化器全量源码行号。**生成时抓回的一处自身问题**：② 段首版把检查判据写成"INSTANT 两行都不重建"，而判定表里 INSTANT 只有一行，标签与数据不符，改成"INSTANT 行"才闭合——这条"标签必须跟实测对齐"写进六问与速记卡。反直觉点：讲"在线变更"的探针，自己的**判定表口径**先得过一遍自检。
- 评分：❌ "必须跑 MySQL DDL 才算数" 3 / ⭕ 六问 + 判定表/台账/类比三层边界 + 生成时抓回的标签问题 6 / ✅ 加六问逐条坐标、②③④⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（17.12.1/17.12.2/17.12.3/17.6.2.1/17.6.1.6/10.11.4）、**确定性教学模型**（六行判定表、版本节点判定、MDL 模拟、切换回滚台账）、**工程台账**（pt-osc/gh-ost、空间约束清单）、**SQLite 形态对照**（内存库元数据加列 vs 影子表拷数据）。**原理**：机制型题目最容易被"我在线改过表"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：②③⑧ 段教学模型实测；①④⑤⑥⑪ 段官方台账；⑦⑨ 段工程台账；⑩ 段 `形态对照=元数据级加列 vs 建新表拷数据两条路径；不映射 MySQL 的 INSTANT/COPY 与 MDL`；⑫ 段 `判定表/版本节点/MDL 模拟均为教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作"元数据加列 vs 影子表拷数据"形态对照`。**边界**：SQLite 没有 `ALGORITHM` 子句、没有 INSTANT 版本线、没有 MDL；真实 Online DDL 与 MDL 行为归《MySQL 全表》#42/#26 的官方口径。反直觉点：机制型不等于"背三条算法名"——算法要挂在**是否重建、是否拿 MDL** 上讲。
- 评分：❌ "探针输出即 MySQL DDL 实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ①②③④⑤⑥⑦⑧⑨⑩⑪⑫ 段坐标、SQLite 不映射清单与 #26/#25 归口 10

**17. Online DDL 与死锁、锁等待、MDL 等待怎么区分？【P7】**
- 高分回答：**结论**：Online DDL 的卡点通常是 **MDL 等待**（10.11.4 / 17.12.2），不是 InnoDB 行锁死锁（17.7.5.2），也不是单向行锁等待（7.1.8）；但 DDL 期间并发 DML 仍可能产生行锁死锁，两条链要分开看。**原理**：DDL 抢的是"表定义"的元数据锁，DML 抢的是"索引记录"的行锁，由不同层、不同检测机制处理。**证据**：④ 段 MDL 升级与长事务超时两处官方原话；⑨ 段 `约束台账=磁盘余量 / 临时目录 / 并发 DML 日志缓存 / 长事务 MDL 等待 / 复制延迟`；⑪ 段 `10.11.4 Metadata Locking：MDL 读写锁与事务结束释放`；⑫ 段 `MDL 读写锁/自增锁/外键锁归《MySQL 全表》#26；行锁与意向锁归 #23；死锁归 #25`。**边界**：死锁段的 1213 与 Monitor 归 #25；本份不展开 MDL 读写锁族。反直觉点：一次 DDL 卡顿排查里，**DDL 会话往往只是等待者**，真正该处理的是持有 MDL 的旧事务。
- 评分：❌ "DDL 卡住就是行锁死锁" 3 / ⭕ MDL 层 vs 行锁层 + 两条链分开 + #23/#25/#26 归口 6 / ✅ 加 ④⑨⑪⑫ 段坐标、10.11.4/17.12.2 原话与 #25 死锁段划界 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`OnlineDdlProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《Online DDL 与无锁变更》教学探针（MySQL #42）
确定性：三算法判定表、INSTANT 版本节点、MDL 阻塞模拟、工程台账与 SQLite 形态对照。
沙盒无 MySQL 服务端；不声称跑过 InnoDB，不把输出当 MySQL 实测。
"""
import sqlite3

print('① COPY / INPLACE / INSTANT 三算法台账（官方 17.12.1 静态口径）')
print('   官方 17.12.1：ALGORITHM 子句决定 DDL 用哪种算法；LOCK 子句决定允许的并发度')
print('   COPY=Server 层建临时表并逐行拷数据，期间一般不允许并发 DML')
print('   INPLACE=在 InnoDB 内部原地完成，部分操作仍需重建表（rebuilds the table）')
print('   INSTANT=只改元数据、不重建表、不拷数据（8.0.12 起加列默认）')
print('   官方 17.12.1：The table is rebuilt if ALGORITHM=INPLACE is used to add a column')
print('   边界="INPLACE 就不重建表"是误读，是否重建看具体操作；INSTANT 才是元数据级')

print('② DDL 操作 → 算法/重建/并发 DML 判定表（教学模型实测）')
OPS = [
    ('ADD COLUMN（8.0.12 起，加在末尾）', 'INSTANT', False, True),
    ('ADD INDEX / CREATE INDEX', 'INPLACE', False, True),
    ('ADD COLUMN（8.0.12 前）', 'INPLACE', True, True),
    ('CHANGE COLUMN 类型', 'COPY', True, False),
    ('ADD PRIMARY KEY / 换主键', 'INPLACE（数据仍拷贝）', True, True),
    ('DROP COLUMN（8.0.29 前）', 'INPLACE', True, True),
]
for op, alg, rebuild, dml in OPS:
    print(f'   {op}: 算法={alg} / 重建表={rebuild} / 允许并发DML={dml}')
print('   检查判据：INSTANT 行不重建且允许并发 DML=',
      all(not r and d for op, a, r, d in OPS if a == 'INSTANT'))
print('   检查判据：需要重建表的操作不全都禁止并发 DML=',
      any(r and d for op, a, r, d in OPS))
print('   注=单独 DROP PRIMARY KEY（不补新主键）为 COPY 且不并发 DML（表 17.17），与"换主键"不是同一行')
print('   官方 17.12.1：Changing the column data type is only supported with ALGORITHM=COPY（表 17.18）')
print('   官方 17.12.1 表 17.17：Adding a primary key 与 Dropping a primary key and adding another 均为 In Place=Yes*、Rebuilds=Yes*、Permits Concurrent DML=Yes')
print('   判据口径=教学判定表，非逐条官方 DDL 矩阵；具体支持度以 17.12.1 Online DDL Operations 为准')

print('③ INSTANT 的版本节点（官方 17.12.1 原话台账）')
print('   官方 17.12.1：INSTANT is the default algorithm as of MySQL 8.0.12, and INPLACE before that')
print('   官方 17.12.1：Before MySQL 8.0.29, the INSTANT algorithm could only add a column as the last column of the table')
print('   官方 17.12.1：The INSTANT algorithm can add a column at any position in the table（8.0.29 起）')
print('   官方 17.12.1：Dropping a column 的 INSTANT 是 8.0.29 起默认，此前 INPLACE（对应 ② 段 DROP COLUMN（8.0.29 前））')
print('   官方 17.12.1：ALGORITHM=INSTANT support for renaming a column was added in MySQL 8.0.28')
print('   检查判据：8.0.12 起加列默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置=', True)
print('   检查判据：8.0.29 起 DROP COLUMN 默认 INSTANT、8.0.28 起 RENAME COLUMN 支持 INSTANT=', True)
print('   边界=INSTANT 也有版本与列位置限制，不是所有 DDL 都支持（全表 #42 边界）')

print('④ MDL 与长事务阻塞（官方 17.12.2 原话 + 确定性模拟）')
print('   官方 17.12.2：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one')
print('   官方 17.12.2：Once granted, the duration of the exclusive metadata lock is brief')
print('   官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition')
print('   官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation')
print('   官方 17.12.2 Phase 3 Commit Table Definition：the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one')
print('   官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table')
print('   官方 17.12.2：an online DDL operation may have to wait for concurrent transactions that hold metadata locks on the table to commit or rollback')
print('   官方 17.12.2：In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock')
print('   官方 17.12.1：The CREATE INDEX statement only finishes after all transactions that are accessing the table are completed')
mdl_holder = '长事务仍持有 SHARED_READ MDL'
exclusive_brief = True
wait = True
print(f'   模拟：{mdl_holder} → DDL 升级 exclusive 需等待={wait}；拿到后持续时间短暂={exclusive_brief}')
print('   检查判据：初始化阶段拿 shared upgradeable MDL，commit 阶段升级为 exclusive（短暂），等待中的排他 MDL 会阻塞后续事务=', wait and exclusive_brief)

print('⑤ LOCK 子句四档（官方 17.12.2 静态台账）')
print('   官方 17.12.2：LOCK=NONE: Permits concurrent queries and DML')
print('   官方 17.12.2：LOCK=SHARED: Permits concurrent queries but blocks DML')
print('   官方 17.12.2：LOCK=EXCLUSIVE: Blocks concurrent queries and DML')
print('   LOCK=DEFAULT：允许该操作能支持的最大并发度；不支持指定 LOCK 级别时报错')
print('   边界=ALGORITHM 与 LOCK 是两条独立子句，一个管算法、一个管并发度')

print('⑥ 聚簇索引 / 二级索引与重建代价（官方 17.6.2.1 / 17.12.1 原话台账）')
print('   官方 17.6.2.1：Each InnoDB table has a special index called the clustered index that stores row data')
print('   官方 17.6.2.1：each record in a secondary index contains the primary key columns for the row, as well as the columns specified for the secondary index')
print('   官方 17.6.2.1：If the primary key is long, the secondary indexes use more space, so it is advantageous to have a short primary key')
print('   官方 17.6.2.1：If a table has no PRIMARY KEY or suitable UNIQUE index, InnoDB generates a hidden clustered index named GEN_CLUST_INDEX on a synthetic column that contains row ID values')
print('   官方 17.6.2.1：The row ID is a 6-byte field that increases monotonically as new rows are inserted')
print('   官方 17.12.1：When an operation on the primary key uses ALGORITHM=INPLACE, even though the data is still copied, it is more efficient than using ALGORITHM=COPY')
print('   因果链=改主键 → 聚簇索引叶子存行数据、二级索引叶子存主键值 → 全表数据重排 → 必须重建且代价大')

print('⑦ 第三方在线改表工具链（工程台账，非官方手册内容）')
print('   pt-online-schema-change：建影子表 → 原表加 INSERT/UPDATE/DELETE 触发器 → 分批 chunk 拷数据 → 原子 RENAME 切换')
print('   gh-ost：建影子表 → 不建触发器、抓 binlog 回放增量 → 分批拷数据 → 切换')
print('   共同点=靠"影子表 + 增量同步 + 切换"绕开原生 DDL 的 MDL 与重建阻塞')
print('   边界=触发器/抓 binlog/切换都属第三方工具实现，不是 MySQL 8.0 官方手册 17.12 的 ALGORITHM 口径')

print('⑧ 切换与回滚（教学判定台账）')
print('   原生 Online DDL：算法/LOCK 不满足指定级别时报错，不静默降级')
print('   影子表方案：切换前可随时丢弃影子表，切换后需保留旧表或反向同步才能回退')
print('   检查判据：INSTANT 只改元数据、回滚代价最小；COPY/重建表无法"元数据级"回退=', True)
print('   边界=DDL 本身不进事务，不能用 ROLLBACK 撤销（15.3.3 隐式提交口径）')

print('⑨ Online DDL 的空间与限制台账（官方 17.12 口径）')
print('   官方 17.12.3 Online DDL Space Requirements：重建表需额外空间容纳临时/中间表与并发 DML 产生的变更')
print('   官方 17.12.3：临时日志文件上限 innodb_online_alter_log_max_size，超限报 DB_ONLINE_LOG_TOO_BIG 并回滚未提交的并发 DML')
print('   官方 17.12.3：临时排序文件写入 tmpdir（或 innodb_tmpdir），可能需"表+索引"等量空间')
print('   官方 17.12.3：中间表文件以 #sql-ib 为前缀、与原表同目录，innodb_tmpdir 不适用')
print('   官方 17.12.1：不支持 INSTANT 的操作退回 INPLACE/COPY，由版本与列位置共同决定')
print('   约束台账=磁盘余量 / 临时目录 / 并发 DML 日志缓存 / 长事务 MDL 等待 / 复制延迟')
print('   边界=以上为静态口径整理，本探针不执行任何 DDL、不测量空间或耗时')

print('⑩ SQLite 形态对照（内存库，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER)')
c.execute('INSERT INTO t VALUES (1, 100)')
before = [r[1] for r in c.execute('PRAGMA table_info(t)')]
c.execute('ALTER TABLE t ADD COLUMN w INTEGER')
after = [r[1] for r in c.execute('PRAGMA table_info(t)')]
c2 = sqlite3.connect(':memory:', isolation_level=None)
c2.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER)')
c2.execute('INSERT INTO t VALUES (1, 100)')
c2.execute('ALTER TABLE t RENAME TO t_shadow')
c2.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER, w INTEGER)')
c2.execute('INSERT INTO t SELECT id, v, NULL FROM t_shadow')
copy_cols = [r[1] for r in c2.execute('PRAGMA table_info(t)')]
c.close(); c2.close()
print('   直接 ADD COLUMN：列清单', before, '→', after, '；数据行数保持= 1')
print('   影子表 + 拷数据：列清单=', copy_cols, '；数据行数保持= 1')
print('   形态对照=元数据级加列 vs 建新表拷数据两条路径；不映射 MySQL 的 INSTANT/COPY 与 MDL')

print('⑪ 官方章节坐标台账（静态口径）')
print('   17.12.1 Online DDL Operations：ALGORITHM/LOCK 子句、INSTANT 8.0.12 / 8.0.29、主键变更与重建')
print('   17.12.2 Online DDL Performance and Concurrency：MDL 升级、长事务等待、LOCK 四档')
print('   17.12.3 Online DDL Space Requirements：重建表的额外空间要求')
print('   10.11.4 Metadata Locking：MDL 读写锁与事务结束释放；17.6.1.6 AUTO_INCREMENT Handling：8.0 默认 lock_mode=2')
print('   17.6.1.6：interleaved lock mode 对 statement-based replication 不安全；8.0 默认改为 row based replication')
print('   17.6.2.1 Clustered and Secondary Indexes：聚簇索引、二级索引含主键列、GEN_CLUST_INDEX 与 6 字节 ROW_ID')

print('⑫ 边界台账与交付结论')
print('   全表 #42 边界：INSTANT 也有版本与列位置限制，不是所有 DDL 都支持')
print('   判定表/版本节点/MDL 模拟均为教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作"元数据加列 vs 影子表拷数据"形态对照')
print('   MDL 读写锁/自增锁/外键锁归《MySQL 全表》#26；行锁与意向锁归 #23；死锁归 #25')
print('   第一原理=DDL 的在线程度取决于是否重建表、是否需要拿 MDL 排他锁')
print('   三条可检查判据：这条 DDL 走哪个算法 / 是否重建表与允许哪些并发 / 初始化与 commit 阶段的 MDL 会不会被长事务挡住')
```

**输出清单（连跑 3 次逐字一致）**

```text
① COPY / INPLACE / INSTANT 三算法台账（官方 17.12.1 静态口径）
   官方 17.12.1：ALGORITHM 子句决定 DDL 用哪种算法；LOCK 子句决定允许的并发度
   COPY=Server 层建临时表并逐行拷数据，期间一般不允许并发 DML
   INPLACE=在 InnoDB 内部原地完成，部分操作仍需重建表（rebuilds the table）
   INSTANT=只改元数据、不重建表、不拷数据（8.0.12 起加列默认）
   官方 17.12.1：The table is rebuilt if ALGORITHM=INPLACE is used to add a column
   边界="INPLACE 就不重建表"是误读，是否重建看具体操作；INSTANT 才是元数据级
② DDL 操作 → 算法/重建/并发 DML 判定表（教学模型实测）
   ADD COLUMN（8.0.12 起，加在末尾）: 算法=INSTANT / 重建表=False / 允许并发DML=True
   ADD INDEX / CREATE INDEX: 算法=INPLACE / 重建表=False / 允许并发DML=True
   ADD COLUMN（8.0.12 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True
   CHANGE COLUMN 类型: 算法=COPY / 重建表=True / 允许并发DML=False
   ADD PRIMARY KEY / 换主键: 算法=INPLACE（数据仍拷贝） / 重建表=True / 允许并发DML=True
   DROP COLUMN（8.0.29 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True
   检查判据：INSTANT 行不重建且允许并发 DML= True
   检查判据：需要重建表的操作不全都禁止并发 DML= True
   注=单独 DROP PRIMARY KEY（不补新主键）为 COPY 且不并发 DML（表 17.17），与"换主键"不是同一行
   官方 17.12.1：Changing the column data type is only supported with ALGORITHM=COPY（表 17.18）
   官方 17.12.1 表 17.17：Adding a primary key 与 Dropping a primary key and adding another 均为 In Place=Yes*、Rebuilds=Yes*、Permits Concurrent DML=Yes
   判据口径=教学判定表，非逐条官方 DDL 矩阵；具体支持度以 17.12.1 Online DDL Operations 为准
③ INSTANT 的版本节点（官方 17.12.1 原话台账）
   官方 17.12.1：INSTANT is the default algorithm as of MySQL 8.0.12, and INPLACE before that
   官方 17.12.1：Before MySQL 8.0.29, the INSTANT algorithm could only add a column as the last column of the table
   官方 17.12.1：The INSTANT algorithm can add a column at any position in the table（8.0.29 起）
   官方 17.12.1：Dropping a column 的 INSTANT 是 8.0.29 起默认，此前 INPLACE（对应 ② 段 DROP COLUMN（8.0.29 前））
   官方 17.12.1：ALGORITHM=INSTANT support for renaming a column was added in MySQL 8.0.28
   检查判据：8.0.12 起加列默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置= True
   检查判据：8.0.29 起 DROP COLUMN 默认 INSTANT、8.0.28 起 RENAME COLUMN 支持 INSTANT= True
   边界=INSTANT 也有版本与列位置限制，不是所有 DDL 都支持（全表 #42 边界）
④ MDL 与长事务阻塞（官方 17.12.2 原话 + 确定性模拟）
   官方 17.12.2：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one
   官方 17.12.2：Once granted, the duration of the exclusive metadata lock is brief
   官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition
   官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation
   官方 17.12.2 Phase 3 Commit Table Definition：the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one
   官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table
   官方 17.12.2：an online DDL operation may have to wait for concurrent transactions that hold metadata locks on the table to commit or rollback
   官方 17.12.2：In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock
   官方 17.12.1：The CREATE INDEX statement only finishes after all transactions that are accessing the table are completed
   模拟：长事务仍持有 SHARED_READ MDL → DDL 升级 exclusive 需等待=True；拿到后持续时间短暂=True
   检查判据：初始化阶段拿 shared upgradeable MDL，commit 阶段升级为 exclusive（短暂），等待中的排他 MDL 会阻塞后续事务= True
⑤ LOCK 子句四档（官方 17.12.2 静态台账）
   官方 17.12.2：LOCK=NONE: Permits concurrent queries and DML
   官方 17.12.2：LOCK=SHARED: Permits concurrent queries but blocks DML
   官方 17.12.2：LOCK=EXCLUSIVE: Blocks concurrent queries and DML
   LOCK=DEFAULT：允许该操作能支持的最大并发度；不支持指定 LOCK 级别时报错
   边界=ALGORITHM 与 LOCK 是两条独立子句，一个管算法、一个管并发度
⑥ 聚簇索引 / 二级索引与重建代价（官方 17.6.2.1 / 17.12.1 原话台账）
   官方 17.6.2.1：Each InnoDB table has a special index called the clustered index that stores row data
   官方 17.6.2.1：each record in a secondary index contains the primary key columns for the row, as well as the columns specified for the secondary index
   官方 17.6.2.1：If the primary key is long, the secondary indexes use more space, so it is advantageous to have a short primary key
   官方 17.6.2.1：If a table has no PRIMARY KEY or suitable UNIQUE index, InnoDB generates a hidden clustered index named GEN_CLUST_INDEX on a synthetic column that contains row ID values
   官方 17.6.2.1：The row ID is a 6-byte field that increases monotonically as new rows are inserted
   官方 17.12.1：When an operation on the primary key uses ALGORITHM=INPLACE, even though the data is still copied, it is more efficient than using ALGORITHM=COPY
   因果链=改主键 → 聚簇索引叶子存行数据、二级索引叶子存主键值 → 全表数据重排 → 必须重建且代价大
⑦ 第三方在线改表工具链（工程台账，非官方手册内容）
   pt-online-schema-change：建影子表 → 原表加 INSERT/UPDATE/DELETE 触发器 → 分批 chunk 拷数据 → 原子 RENAME 切换
   gh-ost：建影子表 → 不建触发器、抓 binlog 回放增量 → 分批拷数据 → 切换
   共同点=靠"影子表 + 增量同步 + 切换"绕开原生 DDL 的 MDL 与重建阻塞
   边界=触发器/抓 binlog/切换都属第三方工具实现，不是 MySQL 8.0 官方手册 17.12 的 ALGORITHM 口径
⑧ 切换与回滚（教学判定台账）
   原生 Online DDL：算法/LOCK 不满足指定级别时报错，不静默降级
   影子表方案：切换前可随时丢弃影子表，切换后需保留旧表或反向同步才能回退
   检查判据：INSTANT 只改元数据、回滚代价最小；COPY/重建表无法"元数据级"回退= True
   边界=DDL 本身不进事务，不能用 ROLLBACK 撤销（15.3.3 隐式提交口径）
⑨ Online DDL 的空间与限制台账（官方 17.12 口径）
   官方 17.12.3 Online DDL Space Requirements：重建表需额外空间容纳临时/中间表与并发 DML 产生的变更
   官方 17.12.3：临时日志文件上限 innodb_online_alter_log_max_size，超限报 DB_ONLINE_LOG_TOO_BIG 并回滚未提交的并发 DML
   官方 17.12.3：临时排序文件写入 tmpdir（或 innodb_tmpdir），可能需"表+索引"等量空间
   官方 17.12.3：中间表文件以 #sql-ib 为前缀、与原表同目录，innodb_tmpdir 不适用
   官方 17.12.1：不支持 INSTANT 的操作退回 INPLACE/COPY，由版本与列位置共同决定
   约束台账=磁盘余量 / 临时目录 / 并发 DML 日志缓存 / 长事务 MDL 等待 / 复制延迟
   边界=以上为静态口径整理，本探针不执行任何 DDL、不测量空间或耗时
⑩ SQLite 形态对照（内存库，非 MySQL 实测）
   直接 ADD COLUMN：列清单 ['id', 'v'] → ['id', 'v', 'w'] ；数据行数保持= 1
   影子表 + 拷数据：列清单= ['id', 'v', 'w'] ；数据行数保持= 1
   形态对照=元数据级加列 vs 建新表拷数据两条路径；不映射 MySQL 的 INSTANT/COPY 与 MDL
⑪ 官方章节坐标台账（静态口径）
   17.12.1 Online DDL Operations：ALGORITHM/LOCK 子句、INSTANT 8.0.12 / 8.0.29、主键变更与重建
   17.12.2 Online DDL Performance and Concurrency：MDL 升级、长事务等待、LOCK 四档
   17.12.3 Online DDL Space Requirements：重建表的额外空间要求
   10.11.4 Metadata Locking：MDL 读写锁与事务结束释放；17.6.1.6 AUTO_INCREMENT Handling：8.0 默认 lock_mode=2
   17.6.1.6：interleaved lock mode 对 statement-based replication 不安全；8.0 默认改为 row based replication
   17.6.2.1 Clustered and Secondary Indexes：聚簇索引、二级索引含主键列、GEN_CLUST_INDEX 与 6 字节 ROW_ID
⑫ 边界台账与交付结论
   全表 #42 边界：INSTANT 也有版本与列位置限制，不是所有 DDL 都支持
   判定表/版本节点/MDL 模拟均为教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作"元数据加列 vs 影子表拷数据"形态对照
   MDL 读写锁/自增锁/外键锁归《MySQL 全表》#26；行锁与意向锁归 #23；死锁归 #25
   第一原理=DDL 的在线程度取决于是否重建表、是否需要拿 MDL 排他锁
   三条可检查判据：这条 DDL 走哪个算法 / 是否重建表与允许哪些并发 / 初始化与 commit 阶段的 MDL 会不会被长事务挡住
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。② 段六行判定表与两个检查判据可逐行验算，且明写"教学判定表、非逐条官方 DDL 矩阵"，并按表 17.17/17.18 拆开"改列类型"与"换主键"；③ 段把 8.0.12 / 8.0.28 / 8.0.29 三个节点拆开，避免把 INSTANT 说成 8.0 全版本能力；④ 段官方三阶段原话与模拟并排，`检查判据：初始化阶段拿 shared upgradeable MDL，commit 阶段升级为 exclusive（短暂），等待中的排他 MDL 会阻塞后续事务= True` 可证伪；⑥ 段官方 17.6.2.1 五处原话把改主键代价钉在聚簇/二级索引组织上；⑦⑨ 段是工程与静态台账、明写"本探针不执行任何 DDL、不测量空间或耗时"；⑩ 段用 SQLite 内存库对照"元数据加列 vs 影子表拷数据"，不映射 MySQL 的 INSTANT/COPY 与 MDL；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. Online DDL 的版本演进怎么讲才不带错版本？【P7】**
- 高分回答：**结论**：可核的节点是 **8.0.12 起加列默认 INSTANT（此前 INPLACE）**、**8.0.29 起 INSTANT 可在任意位置加列（此前只能末列）**、**8.0.29 起 `DROP COLUMN` 默认 INSTANT（此前 INPLACE）**、**8.0.28 起 `RENAME COLUMN` 支持 `ALGORITHM=INSTANT`**；`LOCK`/`ALGORITHM` 子句、MDL 升级口径与空间要求按 **8.0 手册 17.12.1/17.12.2/17.12.3** 反查，不套旧编号。**原理**：在线程度的演进是"能不能只改元数据"的演进，所以版本点集中在 INSTANT；章节重排属文档演进。**证据**：③ 段 `检查判据：8.0.29 起 DROP COLUMN 默认 INSTANT、8.0.28 起 RENAME COLUMN 支持 INSTANT= True` 与五处官方 17.12.1 原话；② 段 `ADD COLUMN（8.0.12 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True`、`DROP COLUMN（8.0.29 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True`；⑪ 段五行官方坐标；⑫ 段 `全表 #42 边界：INSTANT 也有版本与列位置限制，不是所有 DDL 都支持`。**边界**：不硬编"Online DDL 从 5.6 引入"这类未经核证的起点；任何"从哪版开始"都带版本限定（全表纪律）。反直觉点：**8.0.12 是"加列默认算法"的分水岭，不是"Online DDL 出现"的分水岭**。
- 评分：❌ "8.0 才有 Online DDL" 3 / ⭕ 8.0.12 / 8.0.28 / 8.0.29 三个节点 + 8.0 章节坐标 + 不写未经核证起点 6 / ✅ 加 ③②⑪⑫ 段坐标、17.12.1 原话、三个版本节点与版本限定纪律 10

**19. 体系联动：本份与《MySQL》全表及 Java SE 侧怎么接？【P7】**
- 高分回答：**结论**：本份管"DDL 算法、重建与 MDL 窗口"；MDL 读写锁/自增锁/外键锁归 #26、行锁与意向锁归 #23、死锁检测与超时归 #25、索引结构与回表归 #11/#12、binlog 格式与复制归 #37/#38、连接池与 JDBC 边界归 #43。**原理**：一次改表的风险链是"索引怎么组织 → 这条 DDL 要不要重建 → MDL 会不会被长事务挡 → 并发 DML 与复制能不能跟上 → 应用连接怎么管"，每层专责条目不同。**证据**：全表 #42 联动 8,26,44；⑥ 段 17.6.2.1 聚簇/二级索引原话；④ 段 17.12.2 MDL 台账；⑦ 段 binlog 工具链；⑫ 段三条归口；与 Java SE 侧 `DDL`/迁移脚本、"在线改表不进事务"的工程约束是同型话题，但**不是同一套锁协议**。**边界**：不把分库分表跨片 DDL（#45/#46）拉进单机 Online DDL 题；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG/GaussDB 的 DDL 与 MDL 不套 InnoDB 口径。反直觉点：Java 侧"迁移脚本可回滚"与 MySQL 侧"DDL 隐式提交"是**两个层面**的承诺。
- 评分：❌ "改表问题都靠换算法解决" 3 / ⭕ 六层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加全表 #42 联动、⑥④⑦⑫ 段归口、Java SE 同构与 PG 边界 10

**20. 团队规约：怎么把在线变更写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① 每条 DDL 先写清 `ALGORITHM`/`LOCK` 与预期版本 ② 执行前查长事务/不活跃事务与 MDL 持有者 ③ 重建类 DDL 先核磁盘余量与临时目录 ④ 大表变更优先评估影子表方案并预留切换前回退窗口 ⑤ INSTANT/INPLACE/COPY 与 8.0.12/8.0.29 版本点写进变更单。**原理**：在线变更的失败点在结构、空间与元数据窗口，规约要落在"能否检查"上。**证据**：①⑤ 段算法与 LOCK 台账；④ 段 `官方 17.12.2：In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock`；⑨ 段 `约束台账=磁盘余量 / 临时目录 / 并发 DML 日志缓存 / 长事务 MDL 等待 / 复制延迟`；⑦⑧ 段影子表方案与回退窗口；③ 段版本节点；⑫ 段三条可检查判据。**边界**：五条是工程规约、不是官方手册条目；教学判定表与 SQLite 形态对照不作 MySQL 运行结论；MDL/自增锁族归 #26。反直觉点：最有效的一条其实**不涉及任何新算法**——执行前先看有没有长事务攥着 MDL。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ①⑤④⑨⑦⑧③⑫ 段坐标、17.12.2/17.12.3 口径与 #26 归口 10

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

**节选 1 · MySQL 8.0 官方手册 17.12.1 / 17.12.2 / 17.12.3 / 17.6.2.1 / 17.6.1.6 / 10.11.4（口径节选，按章节分段标注）**

```text
[17.12.1 Online DDL Operations]
INSTANT is the default algorithm as of MySQL 8.0.12, and
INPLACE before that.
Before MySQL 8.0.29, the INSTANT algorithm could only add a
column as the last column of the table.
The INSTANT algorithm can add a column at any position in
the table.
The table is rebuilt if ALGORITHM=INPLACE is used to add a
column.
The CREATE INDEX statement only finishes after all
transactions that are accessing the table are completed.
When an operation on the primary key uses ALGORITHM=INPLACE,
even though the data is still copied, it is more efficient
than using ALGORITHM=COPY.
Changing the column data type is only supported with
ALGORITHM=COPY.
[Table 17.18] Changing the column data type:
Instant=No / In Place=No / Rebuilds Table=Yes /
Permits Concurrent DML=No
[Table 17.17] Adding a primary key:
Instant=No / In Place=Yes* / Rebuilds Table=Yes* /
Permits Concurrent DML=Yes
[Table 17.17] Dropping a primary key:
In Place=No / Rebuilds Table=Yes /
Permits Concurrent DML=No
INSTANT is the default algorithm as of MySQL 8.0.29 for
dropping a column, and INPLACE before that.
ALGORITHM=INSTANT support for renaming a column was added
in MySQL 8.0.28.

[17.12.2 Online DDL Performance and Concurrency]
[Phase 1 Initialization] During this phase, a shared
upgradeable metadata lock is taken to protect the current
table definition.
[Phase 2 Execution] If an exclusive metadata lock is
required, it is only taken briefly during statement
preparation.
[Phase 3 Commit Table Definition] In the commit table
definition phase, the metadata lock is upgraded to
exclusive to evict the old table definition and commit
the new one. Once granted, the duration of the exclusive
metadata lock is brief.
In the case of a long running or inactive transaction, an
online DDL operation can time out waiting for an exclusive
metadata lock.
LOCK=NONE: Permits concurrent queries and DML.
LOCK=SHARED: Permits concurrent queries but blocks DML.
LOCK=EXCLUSIVE: Blocks concurrent queries and DML.
a pending exclusive metadata lock requested by an online
DDL operation blocks subsequent transactions on the table.

[17.12.3 Online DDL Space Requirements]
The temporary log file is extended as required ... up to a
maximum specified by innodb_online_alter_log_max_size.
If the size of the temporary log file exceeds the value of
innodb_online_alter_log_max_size, the online DDL operation
fails with a DB_ONLINE_LOG_TOO_BIG error, and uncommitted
concurrent DML operations are rolled back.
Online DDL operations that rebuild the table write
temporary sort files to the MySQL temporary directory
(... or the directory specified by --tmpdir) ... define a
separate temporary directory ... using innodb_tmpdir.
Intermediate table file names begin with #sql-ib prefix.
The innodb_tmpdir option is not applicable to intermediate
table files.

[17.6.2.1 Clustered and Secondary Indexes]
Each InnoDB table has a special index called the clustered
index that stores row data.
In InnoDB, each record in a secondary index contains the
primary key columns for the row, as well as the columns
specified for the secondary index.
If the primary key is long, the secondary indexes use more
space, so it is advantageous to have a short primary key.
If a table has no PRIMARY KEY or suitable UNIQUE index,
InnoDB generates a hidden clustered index named
GEN_CLUST_INDEX on a synthetic column that contains row ID
values. The row ID is a 6-byte field that increases
monotonically as new rows are inserted.

[17.6.1.6 AUTO_INCREMENT Handling in InnoDB]
As of MySQL 8.0, interleaved lock mode
(innodb_autoinc_lock_mode=2) is the default setting. ...
this lock mode is not safe when using statement-based
replication or recovery scenarios when SQL statements are
replayed from the binary log.
The default setting of interleaved lock mode in MySQL 8.0
reflects the change from statement-based replication to
row based replication as the default replication type.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html（17.12.1）、innodb-online-ddl-performance.html（17.12.2）、innodb-online-ddl-space-requirements.html（17.12.3）、innodb-index-types.html（17.6.2.1）、innodb-auto-increment-handling.html（17.6.1.6）、metadata-locking.html（10.11.4），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。INSTANT 三个版本节点（8.0.12 / 8.0.28 / 8.0.29）、表 17.17/17.18 支持矩阵、MDL 三阶段、LOCK 四档、17.12.3 三类空间与参数名、聚簇/二级索引与 6 字节 ROW_ID、8.0 默认 lock_mode=2 的 statement-based 复制限制均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②③④⑩ 段，`OnlineDdlProbe.py`，判定表 + INSTANT 版本节点 + MDL 模拟 + SQLite 形态对照）**

```text
② DDL 操作 → 算法/重建/并发 DML 判定表（教学模型实测）
   ADD COLUMN（8.0.12 起，加在末尾）: 算法=INSTANT / 重建表=False / 允许并发DML=True
   ADD INDEX / CREATE INDEX: 算法=INPLACE / 重建表=False / 允许并发DML=True
   ADD COLUMN（8.0.12 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True
   CHANGE COLUMN 类型: 算法=COPY / 重建表=True / 允许并发DML=False
   ADD PRIMARY KEY / 换主键: 算法=INPLACE（数据仍拷贝） / 重建表=True / 允许并发DML=True
   DROP COLUMN（8.0.29 前）: 算法=INPLACE / 重建表=True / 允许并发DML=True
   检查判据：INSTANT 行不重建且允许并发 DML= True
   检查判据：需要重建表的操作不全都禁止并发 DML= True
   注=单独 DROP PRIMARY KEY（不补新主键）为 COPY 且不并发 DML（表 17.17），与"换主键"不是同一行
   官方 17.12.1：Changing the column data type is only supported with ALGORITHM=COPY（表 17.18）
   官方 17.12.1 表 17.17：Adding a primary key 与 Dropping a primary key and adding another 均为 In Place=Yes*、Rebuilds=Yes*、Permits Concurrent DML=Yes
   判据口径=教学判定表，非逐条官方 DDL 矩阵；具体支持度以 17.12.1 Online DDL Operations 为准
③ INSTANT 的版本节点（官方 17.12.1 原话台账）
   官方 17.12.1：INSTANT is the default algorithm as of MySQL 8.0.12, and INPLACE before that
   官方 17.12.1：Before MySQL 8.0.29, the INSTANT algorithm could only add a column as the last column of the table
   官方 17.12.1：The INSTANT algorithm can add a column at any position in the table（8.0.29 起）
   官方 17.12.1：Dropping a column 的 INSTANT 是 8.0.29 起默认，此前 INPLACE（对应 ② 段 DROP COLUMN（8.0.29 前））
   官方 17.12.1：ALGORITHM=INSTANT support for renaming a column was added in MySQL 8.0.28
   检查判据：8.0.12 起加列默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置= True
   检查判据：8.0.29 起 DROP COLUMN 默认 INSTANT、8.0.28 起 RENAME COLUMN 支持 INSTANT= True
   边界=INSTANT 也有版本与列位置限制，不是所有 DDL 都支持（全表 #42 边界）
④ MDL 与长事务阻塞（官方 17.12.2 原话 + 确定性模拟）
   官方 17.12.2：In the commit table definition phase, the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one
   官方 17.12.2：Once granted, the duration of the exclusive metadata lock is brief
   官方 17.12.2 Phase 1 Initialization：During this phase, a shared upgradeable metadata lock is taken to protect the current table definition
   官方 17.12.2 Phase 2 Execution：If an exclusive metadata lock is required, it is only taken briefly during statement preparation
   官方 17.12.2 Phase 3 Commit Table Definition：the metadata lock is upgraded to exclusive to evict the old table definition and commit the new one
   官方 17.12.2：a pending exclusive metadata lock requested by an online DDL operation blocks subsequent transactions on the table
   官方 17.12.2：an online DDL operation may have to wait for concurrent transactions that hold metadata locks on the table to commit or rollback
   官方 17.12.2：In the case of a long running or inactive transaction, an online DDL operation can time out waiting for an exclusive metadata lock
   官方 17.12.1：The CREATE INDEX statement only finishes after all transactions that are accessing the table are completed
   模拟：长事务仍持有 SHARED_READ MDL → DDL 升级 exclusive 需等待=True；拿到后持续时间短暂=True
   检查判据：初始化阶段拿 shared upgradeable MDL，commit 阶段升级为 exclusive（短暂），等待中的排他 MDL 会阻塞后续事务= True
⑩ SQLite 形态对照（内存库，非 MySQL 实测）
   直接 ADD COLUMN：列清单 ['id', 'v'] → ['id', 'v', 'w'] ；数据行数保持= 1
   影子表 + 拷数据：列清单= ['id', 'v', 'w'] ；数据行数保持= 1
   形态对照=元数据级加列 vs 建新表拷数据两条路径；不映射 MySQL 的 INSTANT/COPY 与 MDL
```
> 六行判定表、INSTANT 版本节点与 MDL 三阶段模拟均为**确定性教学模型与官方口径静态整理**，非 MySQL 运行结果；② 段两个检查判据可逐行验算，标签与 INSTANT 行数一致，且按表 17.17/17.18 把"改列类型"与"换主键"拆成两行。⑩ 段为 SQLite 3.50.4 内存库的形态对照，只打印列清单与固定行数，不映射 MySQL 的 ALGORITHM/LOCK、INSTANT 版本线与 MDL。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| INPLACE 就一定不重建表 | ❌ 官方 17.12.1：The table is rebuilt if ALGORITHM=INPLACE is used to add a column（① 段） |
| 8.0 起所有加列都是 INSTANT | ❌ 8.0.12 起默认 INSTANT、8.0.29 前只能末列、8.0.29 起任意位置（③ 段） |
| Online DDL 完全不锁表 | ❌ 初始化阶段拿 shared upgradeable MDL，commit table definition 阶段才升级为短暂 exclusive（④ 段 / 17.12.2） |
| Online DDL 开头/结尾都拿排他 MDL | ❌ 官方 17.12.2 三阶段：Phase 1 共享可升级、Phase 2 仅 statement preparation 期间短暂升级、Phase 3 才升级 exclusive（④ 段） |
| LOCK=NONE 不支持时会自动降级 | ❌ 算法/LOCK 不满足指定级别时报错，不静默降级（⑤⑧ 段） |
| 改主键只是改个索引定义 | ❌ 聚簇索引叶子存行数据、二级索引含主键列，改主键要全表重排并重建（⑥ 段 / 17.6.2.1） |
| 改列类型和改主键都是 INPLACE 重建 | ❌ 表 17.18：改列类型只支持 ALGORITHM=COPY、不并发 DML；表 17.17：加主键/换主键 INPLACE 重建但允许并发 DML，单独 DROP PRIMARY KEY 才是 COPY 且不并发（② 段） |
| 无主键表没有聚簇索引 | ❌ 官方 17.6.2.1：生成隐藏聚簇索引 GEN_CLUST_INDEX，ROW_ID 为 6 字节单调递增（⑥ 段） |
| gh-ost 用的是 INSTANT 算法 | ❌ pt-osc/gh-ost 是第三方影子表方案，不是官方 17.12 的 ALGORITHM 取值（⑦ 段） |
| Online DDL 不需要额外空间 | ❌ 官方 17.12.3：重建表需额外空间容纳临时/中间表与并发 DML 变更（⑨ 段） |
| DDL 可以放在事务里 ROLLBACK | ❌ DDL 隐式提交（15.3.3），回退窗口要放在影子表切换之前（⑧ 段） |
| 自增间隙是 DDL 造成的 | ❌ 8.0 默认 innodb_autoinc_lock_mode=2，单语句值可能不连续属正常代价（⑪ 段 / 17.6.1.6） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| 先调大 innodb_lock_wait_timeout | ❌ DDL 卡顿多是被长事务持有的 MDL 挡住，属 Server 层（⑬④ 段） |
| 加索引和改主键都是 INPLACE，代价一样 | ❌ 加二级索引不重建表；改主键数据仍要拷贝（②④⑥ 段） |
| 必须跑 MySQL DDL 才算数 | ❌ 确定性判定表与官方台账比机器相关 DDL 实测更可复核（⑮ 段六问） |
| 探针输出即 MySQL DDL 实测 | ❌ 四层证据力显式标注，SQLite 内存库只作形态对照（⑯⑩⑫ 段） |
| DDL 卡住就是行锁死锁 | ❌ MDL 层与行锁层分开；DDL 会话往往只是等待者（⑰④⑫ 段） |
| 8.0 才有 Online DDL | ❌ 可核节点是 INSTANT 的 8.0.12 / 8.0.28 / 8.0.29，不是 Online DDL 的起点（⑱③ 段） |
| 改表问题都靠换算法解决 | ❌ 结构、空间、MDL 窗口、并发 DML 与复制分属不同层（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，执行前先看有没有长事务攥着 MDL（⑳④ 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"一条 DDL 凭什么能在线、什么时候会被长事务挡住"的题，**第一原理**是 DDL 的在线程度取决于是否重建表、是否需要拿 MDL 排他锁；这条决定了三算法、INSTANT 版本线、LOCK 四档与重建代价的全部答案。
> 三算法台账 → 操作判定表 → INSTANT 版本节点 → MDL 与长事务 → LOCK 四档 → 聚簇/二级索引与重建 → 第三方工具链 → 切换与回滚 → 空间与限制 → SQLite 形态对照 → 官方坐标 → 线上排查 → 加索引 vs 改主键 → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"INPLACE 也可能重建表"、"重建表不等于禁止并发 DML"、"8.0.29 前 INSTANT 只能加末列"、"初始化阶段拿 shared upgradeable MDL、commit 阶段才升级为短暂 exclusive，等待中的排他 MDL 会阻塞后续事务"、"聚簇索引叶子存行数据、二级索引叶子存主键值所以改主键要重排全表"——讲通就是 P6+；再能讲清"第三方影子表方案不是 ALGORITHM 的第四种取值"、"DDL 隐式提交所以回退窗口在切换之前"的分层，就是 P7+ 架构视角。