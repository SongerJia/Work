# MVCC：undo 版本链与 ReadView 可见性面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（《MySQL面试大知识点全表》#21 归型，主导档 P7）——按源码型考到三隐藏列、DB_ROLL_PTR 版本链、ReadView 四字段与可见性四步判定、RC/RR 视图时机、undo 两类与 purge、二级索引 MVCC 差异与覆盖索引禁用条件，但不要求背优化器全量源码行号；B 类节选给出官方手册与源码文档口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`MvccReadViewProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用教学 Version/ReadView 类确定性复现版本链与可见性判定，用静态台账整理官方 17.3/17.6.6/17.7.2.3 与 8.0 源码文档 ReadView/row0vers 坐标，用固定参数公式算 purge 历史量，并用 SQLite WAL 做快照形态类比；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以8.0 官方手册 17.3 / 17.6.6 / 17.7.2.3 / 17.7.2.1 / 17.7.1 / 17.6.2.1 / 17.8.9 / 17.15.2 / 15.3.1 与 8.0 源码文档 read0types.h、row0vers.h为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**一行数据有多个历史版本，读操作按事务快照选可见版本，从而读不加锁**——DB_TRX_ID 定"谁改的"、DB_ROLL_PTR 串"上一版在哪"，ReadView 四字段决定哪个版本可见，purge 回收边界又被最老的活跃视图钉住。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清三隐藏列、版本链怎么串、ReadView 四字段 |
| **P6（中级）** | 讲清可见性四步判定、RC/RR 视图时机、insert/update undo 与 purge 条件、二级索引 MVCC 差异 |
| **P7+（高级/架构）** | 打通 changes_visible 与两个 build 函数的路径分层、m_low_limit_no 与可见性上限的分离、purge 与长事务代价、官方/源码/教学三层证据力划界、#20/#22/#27/#28 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把隐藏字段说成主键/时间戳）
- 第二层 5 题平均 < 7 分 → 会背 MVCC 缩写、分不清可见性判定与 undo 回收条件
- 第三层 4 题偏低 → 不会按源码签名与官方口径归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 版本链与可见性基础薄弱 |
| 62~100 | 背得出三隐藏列、说不清四步判定与 purge 条件，初级 |
| 101~140 | 版本链/ReadView/undo/二级索引/源码坐标扎实，P6 水平 |
| 141+ | 源码口径归因 + 探针证据 + 三层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. InnoDB 给每行加了哪三个隐藏字段，各干什么？【P5】**
- 高分回答：**结论**：`DB_TRX_ID`（6 字节，最后插入或更新该行的事务 ID）、`DB_ROLL_PTR`（7 字节，指向 rollback segment 里 undo log 记录的回滚指针）、`DB_ROW_ID`（6 字节，单调递增行 ID）。**原理**：因为多版本需要"谁改的"与"上一版在哪"两条信息，前者定可见性、后者串版本链；行 ID 则服务于自动生成聚簇索引。**证据**：① 段三行台账 `DB_TRX_ID (6 字节): 最后插入或更新该行的事务 ID；删除内部视为更新并置删除标记位`、`DB_ROLL_PTR (7 字节): roll pointer，指向 rollback segment 里的 undo log 记录`、`DB_ROW_ID (6 字节): …仅当 InnoDB 自动生成聚簇索引时出现在索引中`；官方 17.3 *"A 6-byte DB_TRX_ID field indicates the transaction identifier for the last transaction that inserted or updated the row"*、*"A 7-byte DB_ROLL_PTR field called the roll pointer"。**边界*：官方 17.3 明确"删除在内部被视为更新，设置行中一个特殊位标记已删除"，不是另加字段；`DB_ROW_ID` 只在 InnoDB 自动生成聚簇索引（`GEN_CLUST_INDEX`）时才进索引（17.6.2.1）；二级索引记录不含这些隐藏字段（⑦ 段）。反直觉点：删除不是"从链上摘掉一行"，而是**写一条 update undo + 打删除标记位**——MVCC 让删除也变成版本。
- 评分：❌ "三个字段分别是主键、时间戳、版本号" 3 / ⭕ 三字段名称/字节数/职责 + 17.3 原话 6 / ✅ 加 ① 段台账、删除标记位与 DB_ROW_ID 出现条件 10

**2. undo 版本链是怎么串起来的，为什么读可以不加锁？【P5】**
- 高分回答：**结论**：每次更新把旧值写进 update undo log，当前行的 `DB_ROLL_PTR` 指向该记录，逐版回溯形成版本链；一致性读按 ReadView 沿链找可见版本，命中即返回，因此不必对行加锁。**原理**：因为"读旧版本"与"写新版本"操作的是不同位置（undo log 里的历史记录 vs 聚簇索引当前记录），读者不争锁、写者不被读者阻塞。**证据**：② 段 `依次写入 trx 90/99/102，DB_ROLL_PTR 串联： [(102, 200), (99, 150), (90, 100)]`、`当前行 DB_TRX_ID= 102 当前值= 200 版本链长度= 3`、`读不加锁的因果链=当前版本不可见 → 沿 DB_ROLL_PTR 回溯 → 命中可见版本即返回`；官方 17.3 *"If the row was updated, the undo log record contains the information necessary to rebuild the content of the row before it was updated"*；③ 段 `A consistent read does not set any locks on the tables it accesses`（17.7.2.3）。**边界**：全表 #21 边界——**MVCC 只对快照读生效，当前读仍加锁**（《MySQL 全表》#22）；版本链教学模型用 `Version.prev` 模拟 `DB_ROLL_PTR`，不映射 InnoDB 页内记录格式（⑫ 段）。反直觉点：读不加锁的代价不是"零成本"，而是**历史版本链要留着**、purge 不能提前回收（⑥ 段）。
- 评分：❌ "读不加锁是因为 InnoDB 不加任何锁" 3 / ⭕ DB_ROLL_PTR 串链 + ReadView 选版本 + 不争锁 6 / ✅ 加 ② 段实测、17.3/17.7.2.3 原话、当前读边界与 purge 代价 10

**3. ReadView 有哪四个核心字段？【P5】**
- 高分回答：**结论**：`m_ids`（快照建立时活跃的读写事务 ID 集合）、`m_up_limit_id`（严格小于此值的事务都应可见）、`m_low_limit_id`（trx id ≥ 此值的事务不应可见）、`m_creator_trx_id`（创建该视图的事务 ID）。**原理**：因为可见性本质是"这个版本在我建视图前是否已提交"，用两个边界先切掉大量情况，再用活跃集合区分中间区间，最后用 creator 认领自己的修改。**证据**：③ 段四行台账 `源码 read0types.h：m_ids=快照建立时活跃 RW 事务集合；m_up_limit_id=严格小于此值的事务都应可见`、`m_low_limit_id=trx id >= 此值的事务不应可见`、`m_creator_trx_id=创建该视图的事务 ID`；源码文档 read0types.h 的 ReadView 类成员原文 *"The read should not see any transaction with trx id >= this value"* 与 *"The read should see all trx ids which are strictly smaller (<) than this value"*；④ 段固定参数 `m_ids=[98, 100, 102], m_up_limit_id=98, m_low_limit_id=106, m_creator_trx_id=100`。**边界**：源码 read0types.h 另有 `m_low_limit_no`（回收下界）与 `m_view_low_limit_no`（read views 不需访问 undo 的下界，用于 debug）两个 purge 相关字段（③⑧ 段），二者不是同一个下界、也别与可见性四字段混（第 12 题）；本份考到状态机/函数名/官方章节但**不背优化器全量源码行号**（⑫ 段）。反直觉点：`m_up_limit_id` 与 `m_low_limit_id` 名字看着像"上下限"，实际是**活跃集合的最小 ID** 与**建视图时下一个将分配的 trx id**——名字极易反着理解。
- 评分：❌ "ReadView 就是一张已提交事务 ID 表" 3 / ⭕ 四字段名称与各自语义 + 源码成员口径 6 / ✅ 加 ③④ 段、read0types.h 成员原文、purge 字段划界与源码行号边界 10

### 第二层：核心机制【区分中级水平】

**4. ReadView 的可见性四步判定怎么走？【P6】**
- 高分回答：**结论**：① `DB_TRX_ID == creator_trx_id` → 可见；② `< m_up_limit_id` → 可见；③ `>= m_low_limit_id` → 不可见；④ 落在 `[up, low)` 时，在 `m_ids` 且非 creator → 不可见，不在 `m_ids` → 已提交、可见。**原理**：因为前两步覆盖"自己改的"与"视图前已提交的"，第三步挡掉"视图后才产生的"，第四步才需要查活跃集合；这是 `ReadView::changes_visible` 的判定结构。**证据**：③ 段 `ReadView::changes_visible 四步判定（教学复现顺序）` 四行；④ 段九组判定表（如 `DB_TRX_ID=99 (不在 m_ids): 可见=True → 落在 [up, low) 但不在 m_ids：已提交，可见`、`DB_TRX_ID=102 (在 m_ids): 可见=False`）；源码文档 `bool changes_visible(trx_id_t id, const table_name_t &name) const`（⑨ 段）；④ 段 `检查判据：可见性只由 ReadView 四字段与版本 DB_TRX_ID 决定，与当前行值无关= True`。**边界**：③ 段明写是"教学复现顺序"，不是源码执行；源码文档另有 `sees(trx_id_t id)`、`check_trx_id_sanity()` 等成员，四步判定是常见讲解口径而非逐行抄源码；可见性不决定"该不该加锁"，那是 #22 的分类问题。反直觉点：`m_ids` 里也**包含 creator 自己**（源码 `copy_complete()` 会把 creator 插入 `m_ids`，⑨ 段），所以第 1 步必须先判 creator，否则自己的修改会被误判不可见。
- 评分：❌ "小于 low 就可见、大于 up 就不可见" 3 / ⭕ 四步顺序 + 中间区间查 m_ids + creator 优先 6 / ✅ 加 ③④⑨ 段、changes_visible 签名、教学复现限定与 creator 在 m_ids 中的细节 10

**5. RC 与 RR 的 ReadView 生成时机差在哪，落在本份模型里是什么？【P6】**
- 高分回答：**结论**：RR 同一事务复用**首次一致读**建立的视图，RC **每条**一致读新建视图；落到 ④ 段的固定参数模型上，同一条版本链在旧视图读到 150、新视图读到 200。**原理**：因为视图内容是"建视图那一刻的活跃事务集合 + 下一个将分配的 trx id"，复用即冻结时间点，每次重建即推进时间点。**证据**：⑤ 段 `RR 首次读建视图：首次读到= 150`、`RR 复用同一视图再读= 150 → 事务内一致`、`RC 每次读新建视图：第一次= 150 第二次= 200`；官方 17.7.2.1 *"Consistent reads within the same transaction read the snapshot established by the first read"* 与 *"Each consistent read, even within the same transaction, sets and reads its own fresh snapshot"*；⑤ 段 `边界=ReadView 生成时机归《MySQL 全表》#20；本份只考视图内容与判定结构`。**边界**：`START TRANSACTION WITH CONSISTENT SNAPSHOT` 只在 RR 下生效、其他级别忽略并告警（15.3.1 /《MySQL 全表》#19）；⑤ 段 `rv_new` 用 `m_ids=[]`、`low=200` 模拟"新时间点"，是确定性教学参数不是 MySQL 真实 trx id 分配；视图的 prepare / copy_trx_ids 属源码实现（⑨ 段）。反直觉点：RR 的"可重复"不是版本链没变，而是**视图没换**——链上新增了 102 号版本，旧视图只是看不见它。
- 评分：❌ "RR 会复制一份旧数据供事务读" 3 / ⭕ 首次读 vs 每条读 + 视图内容决定可见性 6 / ✅ 加 ⑤ 段实测、17.7.2.1 两处原话、WITH CONSISTENT SNAPSHOT 与教学参数边界 10

**6. insert undo 与 update undo 有什么区别，purge 什么时候能回收？【P6】**
- 高分回答：**结论**：insert undo log 只在事务回滚时需要、提交后可立即丢弃；update undo log 还服务于一致性读，只有不存在"可能需它构建更早版本"的快照后才能丢弃；DELETE 不立即物理删行，丢弃该删除的 update undo 记录时才 purge 行与索引记录。**原理**：因为多版本读依赖的是**更新前的旧值**，而插入前根本没有旧值可重建；所以回收条件被"是否还有活跃 ReadView 需要这份历史"卡住。**证据**：⑥ 段五行台账 `官方 17.3：insert undo log 仅事务回滚需要，事务提交后可立即丢弃`、`官方 17.3：update undo log 也用于一致性读，只有不存在"可能需它构建更早版本"的快照后才能丢弃`、`官方 17.3：DELETE 不立即物理移除行，丢弃该删除的 update undo log 记录时才 purge 行与索引记录`、`因果链=ReadView 不结束 → update undo 不能丢 → 版本链留着 → purge 滞后`；官方 17.6.6 *"An undo log is a collection of undo log records associated with a single read-write transaction"* 与"每事务最多 4 个 undo log"口径（⑥ 段）。**边界**：官方 17.6.6 的 4 个 undo log 是按"普通表/临时表 × INSERT/UPDATE-DELETE"分配，不是"每行一个"；purge 线程滞后与 `innodb_max_purge_lag` 归 17.8.9（⑧ 段）；undo/redo 的分工与 2PC 归《MySQL 全表》#27/#28。反直觉点：DELETE 一条行在 MVCC 里**不释放空间**——它只是又写了一条 update undo 并打标记，真正回收要等最老的 ReadView 放手。
- 评分：❌ "提交后 undo log 立即全部删除" 3 / ⭕ 两类 undo 的用途 + 回收依赖快照 + purge 时机 6 / ✅ 加 ⑥ 段全台账、17.3/17.6.6 原话、4 个 undo log 分配口径与 #27/#28 归口 10

**7. 二级索引的 MVCC 为什么和聚簇索引不一样？【P6】**
- 高分回答：**结论**：聚簇索引记录就地更新、隐藏系统字段指向 undo log 条目可重建更早版本；二级索引记录**不含隐藏系统字段、也不就地更新**——列被更新时旧记录标记删除、插入新记录，必要时回聚簇索引查 `DB_TRX_ID` 再决定是否从 undo log 取正确版本。**原理**：因为版本链只能挂在含 `DB_TRX_ID`/`DB_ROLL_PTR` 的记录上，二级索引没有这两个字段，只能借聚簇索引判断可见性，或用"标记删除 + 插新记录"表达变化。**证据**：⑦ 段台账 `官方 17.3：二级索引记录不含隐藏系统字段、也不就地更新`、`官方 17.3：二级索引列被更新时，旧记录标记删除、插入新记录，标记删除的记录最终被 purge`、`官方 17.3：二级索引记录被标记删除或页被更新时，回聚簇索引查 DB_TRX_ID，必要时从 undo log 取正确版本`、`官方 17.3：If a secondary index record is marked for deletion or the secondary index page is updated by a newer transaction, the covering index technique is not used`、`官方 17.3：Instead of returning values from the index structure, InnoDB looks up the record in the clustered index`；① 段三隐藏列；⑦ 段 `边界=常规覆盖判据由列集决定（#11/#12）；但 delete-mark / 页被较新事务更新时官方 17.3 禁用覆盖索引、必须回聚簇查 DB_TRX_ID，这是两条独立条件`。**边界**：官方 17.3 还提到"二级索引页被较新的事务更新"时用页的 max trx id 粗判再回表，本份探针**未模拟**页级 max trx id；ICP 开启且 WHERE 可仅用索引字段判断时，无匹配记录可避免回聚簇查找、有匹配（含 delete-mark 记录）仍回聚簇（17.3）；锁体系归《MySQL 全表》#23/#24。反直觉点：二级索引记录被标记删除或页被较新事务更新时，官方 17.3 **明确规定不使用覆盖索引**、必须回聚簇索引查 `DB_TRX_ID`——即使列集全覆盖也不一定能免回表，与 #11/#12 的常规覆盖判据是两条独立条件。
- 评分：❌ "二级索引也有 DB_TRX_ID 和版本链，列集全就必免回表" 3 / ⭕ 就地更新 vs 标记删除插新 + 回聚簇查 trx_id + 覆盖索引被禁用 6 / ✅ 加 ⑦① 段全台账、17.3 覆盖索引禁用原话、ICP 例外、页 max trx id 未模拟与 #11/#12 两条独立条件 10

**8. 长事务为什么拖住 purge，怎么定量说？【P6】**
- 高分回答：**结论**：ReadView 不结束 → 需要的 update undo 不能丢 → 版本链继续留着 → purge 滞后、undo 膨胀、快照读跳更多版本；⑧ 段用固定参数把历史版本量做成可交叉验算的公式。**原理**：因为 purge 的回收边界由"最老的活跃视图还需不需要这份 undo"决定，源码里对应 `m_low_limit_no` 标定的下界；长事务把这条下界钉住不动。**证据**：⑧ 段 `固定参数：事务持续 300 个时间片，每片新产生 20 个 update undo 版本 → 待清理版本=6000`、`待清理版本占表行数 10000 的 60.00%；固定参数下历史版本已达表行数六成，版本链读放大`、`源码 read0types.h：m_low_limit_no 标定"该视图不再需要 undo log"的下界`；⑥ 段因果链；官方 17.3 *"the purge thread may lag behind, and the table can grow bigger because of all the 'dead' rows"* 与 `innodb_max_purge_lag` 口径（17.8.9，⑧ 段）。**边界**：⑧ 段明写"上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化"，**60% 不是告警线**；源码文档里 `m_low_limit_no` 的原文是"可据此移除 trx no 严格小于此值的事务的 undo logs"；`innodb_trx` 排查字段归《MySQL 全表》#19。反直觉点：长事务最贵的往往不是它自己执行的 SQL，而是**它一直不提交**——别人被迫读更长的版本链，purge 也一直欠着债。
- 评分：❌ "purge 滞后是因为磁盘慢" 3 / ⭕ 视图→undo→版本链→purge 因果 + 固定公式与 m_low_limit_no 6 / ✅ 加 ⑧⑥ 段、17.3/17.8.9 口径、教学公式性质与 #19 归口 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 源码里 ReadView 与版本构建函数怎么对应到机制？【P7】**
- 高分回答：**结论**：`ReadView::changes_visible(trx_id_t id, const table_name_t &name)` 判可见性；`row_vers_build_for_consistent_read(rec, ..., ReadView *view, ..., old_vers, ...)` 沿版本链构造快照读应见的版本；`row_vers_build_for_semi_consistent_read` 构造"半一致读应见的最后已提交版本"——后者**不带 `ReadView*` 参数**，正是《MySQL 全表》#22 的边界。**原理**：因为"判定"与"构造"是两步：先按视图四字段判断当前行版本是否可见，不可见才由版本构建函数回溯；源码函数签名把这条分层写死了。**证据**：⑨ 段七行源码/官方台账 `storage/innobase/include/read0types.h：bool changes_visible(...)`、`storage/innobase/include/row0vers.h：row_vers_build_for_consistent_read(rec, ..., ReadView *view, ..., old_vers, ...)`、`...返回 DB_SUCCESS 或 DB_MISSING_HISTORY`、`storage/innobase/read/read0read.cc 与 trx/trx0sys.cc：ReadView 的 prepare / copy_trx_ids / 视图链表`；源码文档 `ReadView` 类成员（③ 段）；源码文档 row0vers.h *"Constructs the version of a clustered index record which a consistent read should see"* 与 *"old_vers, old version, or NULL if the history is missing or the record does not exist in the view"。**边界*：⑨ 段坐标来自 8.0 源码文档 `dev.mysql.com/doc/dev/mysql-server/8.0.45/classReadView.html` 等页面，本份**不背优化器全量源码行号**、不声称执行过 InnoDB；`old_vers=NULL` 的两种情形（history missing / 记录是之后新插入）是源码文档原话；半一致读函数归 #22。反直觉点：`row_vers_build_for_consistent_read` 返回 `DB_MISSING_HISTORY`——历史被 purge 掉时，快照读不是"看到旧值"而是**报错**，这是版本链有寿命的直接证据。
- 评分：❌ "ReadView 是 MySQL 8.0 新加的一个 SQL 函数" 3 / ⭕ changes_visible 判定 + 两个 build 函数签名 + 返回码 6 / ✅ 加 ⑨③ 段全台账、源码文档原话、DB_MISSING_HISTORY 与 #22 划界 10

**10. 给出一组固定 ReadView 参数，怎么判一条版本链的首个可见版本？【P7】**
- 高分回答：**结论**：以 `m_ids=[98,100,102]`、`up=98`、`low=106`、`creator=100` 为例，版本链 `[(102,200),(99,150),(90,100)]` 的首个可见版本是 `(99,150)`——102 在活跃集合且非 creator 不可见，99 落在 `[up,low)` 但不在 `m_ids` 已提交可见。**原理**：因为可见性只由 ReadView 四字段与版本 `DB_TRX_ID` 决定，与当前行值无关；沿 `DB_ROLL_PTR` 从新到旧逐个套四步判定，首个 True 即返回。**证据**：④ 段九组判定表（含 `DB_TRX_ID=98 (在 m_ids): 可见=False`、`=100 (= creator): 可见=True`、`=106 (= low): 可见=False`）；④ 段 `沿版本链 [(102,200),(99,150),(90,100)] 读：命中= (99, 150) → 落在 [up, low) 但不在 m_ids：已提交，可见`、`检查判据：可见性只由 ReadView 四字段与版本 DB_TRX_ID 决定，与当前行值无关= True`；③ 段四步判定；⑨ 段 `changes_visible` 签名。**边界**：④ 段是固定参数下的确定性模拟，不是 MySQL 运行结果（⑫ 段）；`m_ids` 在源码里由 `copy_trx_ids` 从 trx_sys 活跃事务复制、`copy_complete` 会把 creator 插入（⑨③ 段），本模型用显式列表等价表达；`>= low` 的版本即使"看起来已提交"也判不可见，因为它在视图建立后才产生。反直觉点：当前行值是 200，快照读却返回 **150**——面试时说"读到的就是数据库里的值"，在这条链上直接答错。
- 评分：❌ "可见版本就是版本链最末尾那个" 3 / ⭕ 四步判定逐版本套用 + 命中 150 + 与当前值无关 6 / ✅ 加 ④③⑨ 段、九组判定表、copy_complete 细节与教学模型边界 10

**11. 删除在 MVCC 里怎么处理，为什么不会立刻释放空间？【P7】**
- 高分回答：**结论**：删除在内部被视为**更新**，设置行中一个特殊位标记已删除并写 update undo log；行与其索引记录只在丢弃该删除对应的 update undo 记录时才被 purge 物理移除。**原理**：因为"某行在视图建立时还存在"这件事必须能被重建出来，否则并发事务会看到凭空消失的行；把删除做成版本，就能对旧视图仍"可见"、对新视图不可见。**证据**：① 段 `DB_TRX_ID (6 字节): …删除内部视为更新并置删除标记位`；⑥ 段 `官方 17.3：DELETE 不立即物理移除行，丢弃该删除的 update undo log 记录时才 purge 行与索引记录`、`官方 17.3：update undo log 也用于一致性读…`；官方 17.3 *"In the InnoDB multi-versioning scheme, a row is not physically removed from the database immediately when you delete it with an SQL statement"* 与 *"This removal operation is called a purge, and it is quite fast"*；⑧ 段 purge 滞后台账。**边界**：官方 17.3 说 purge 通常"与执行删除的 SQL 语句同数量级的时间"，不要据此推断 purge 一定慢；小批量等速插入删除导致表膨胀时用 `innodb_max_purge_lag`（17.8.9）；当前读看到的是最新已提交状态，不按 ReadView 解释（《MySQL 全表》#22）。反直觉点：DELETE 之后空间没释放不是 bug，是**为了让别的事务还能读到"删除前的世界"**；真正让表变大的往往是 purge 跟不上（⑧ 段）。
- 评分：❌ "DELETE 立刻从 B+ 树删掉记录" 3 / ⭕ 删除=更新+标记位 + purge 依赖 update undo 回收 6 / ✅ 加 ①⑥⑧ 段、17.3 两处原话、purge 耗时口径与 #22 划界 10

**12. 源码里 purge 相关的下界字段说明什么？【P7】**
- 高分回答：**结论**：`m_low_limit_no` 与 `m_view_low_limit_no` 要**分开表述**——前者才是"trx no 严格小于此值的事务 undo logs 可在 purge 移除"的**回收下界**，因此最老的活跃 ReadView 决定回收边界；后者是"read views 不需访问 undo log 记录"的下界，purge 被 GTID 持久化阻塞时可能**高于** `m_low_limit_no`，目前用于 debug 变量 `INNODB_PURGE_VIEW_TRX_ID_AGE`，不宜并列成同一个下界。**原理**：因为可见性判定用的是 `DB_TRX_ID`，而 purge 回收用的是**事务提交序号 trx no**——两者不是同一个数；把"视图不再需要历史"与"视图不再访问 undo"分别记两个下界，才能在不破坏快照读的前提下回收。**证据**：③ 段 `源码 read0types.h：m_low_limit_no=trx no 严格小于此值的事务 undo logs 可在 purge 移除（回收下界）`、`源码 read0types.h：m_view_low_limit_no=read views 不需访问 undo log 的下界；GTID 持久化阻塞 purge 时可能高于 m_low_limit_no，目前用于 debug 变量`；⑧ 段 `源码 read0types.h：m_low_limit_no 标定"该视图不再需要 undo log"的下界，可据此判断 purge 回收边界`；源码文档 ReadView 类 *"The view does not need to see the undo logs for transactions whose transaction number is strictly smaller (<) than this value: they can be removed in purge if not needed by other views"* 与 *"The low limit number up to which read views don't need to access undo log records for MVCC"*、`low_limit_no()`、`reduce_low_limit(trx_no)` 等成员（⑨ 段）；⑥ 段因果链。**边界**：别把 `m_low_limit_no` 与 `m_low_limit_id` 混为一谈——前者管 purge、后者管可见性（③ 段已把两组字段分列）；也别把 `m_view_low_limit_no` 当成第二个回收下界（源码文档注明其"目前用于 debug 变量"）；源码文档另有 `reduce_low_limit` 可降低 `m_low_limit_no`，本份探针**未模拟**；具体 purge 线程行为归 17.8.9 与《MySQL 全表》#28。反直觉点：可见性看 `DB_TRX_ID`，回收看 **trx no**——同一个 ReadView 里两套"下限"，混用就会把"能回收"误判成"能看见"。
- 评分：❌ "m_low_limit_no 就是 m_low_limit_id 的别名，或与 m_view_low_limit_no 是同一个下界" 3 / ⭕ m_low_limit_no 回收下界与 m_view_low_limit_no 的 debug 口径分开 + 可见性上限分离 + 源码成员原文 6 / ✅ 加 ③⑧⑨ 段、read0types.h 两个成员原话、INNODB_PURGE_VIEW_TRX_ID_AGE、reduce_low_limit 未模拟与 #28 归口 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 线上排查：RR 事务里 SELECT 看不见的行，UPDATE 却改到了，怎么归因？【P6】**
- 高分回答：**结论**：四步——先确认是普通 `SELECT`（快照读）还是 `UPDATE`/`DELETE`（当前读）；再核对 ReadView 是否为首次一致读建立且被复用（⑤ 段）；再用 ④ 段四步判定解释"为什么看不见"；最后按官方 17.7.2.3 的 DML 快照限定解释"为什么改得到"。**原理**：因为快照读按视图选版本、DML 按最新已提交版本定位并加锁，两者不是同一套可见性规则；这类现象是**分类问题**，不是 MVCC 坏了。**证据**：⑤ 段 `RR 复用同一视图再读= 150 → 事务内一致`；④ 段 `命中= (99, 150)`；② 段版本链与 `读不加锁的因果链`；官方 17.7.2.3 *"The snapshot of the database state applies to SELECT statements within a transaction, not necessarily to DML statements"* 与 *"a DELETE or UPDATE statement issued from another concurrent REPEATABLE READ transaction could affect those just-committed rows, even though the session could not query them"*（《MySQL 全表》#20 / #22 口径）；⑨ 段 `row_vers_build_for_consistent_read` 签名。**边界**：别一上来调隔离级别或怀疑 purge 丢历史；`SELECT ... FOR UPDATE` 属当前读，不能套这条快照限定（《MySQL 全表》#22）；版本链被 purge 掉的极端情形是 `DB_MISSING_HISTORY`（⑨ 段），与本现象不同。反直觉点：排查时最该先问的不是"隔离级别是什么"，而是"这条语句是**快照读还是当前读**"——答案一半在 #21、一半在 #22。
- 评分：❌ "先查 undo log 是不是被清了" 3 / ⭕ 读分类 → 视图复用 → 四步判定 → DML 快照限定 6 / ✅ 加 ⑤④②⑨ 段坐标、17.7.2.3 两处原话、#22 归口与 DB_MISSING_HISTORY 区别 10

**14. 长事务与历史链：评审时哪些证据能证明 purge 被拖住？【P6】**
- 高分回答：**结论**：五条证据/判据按可查性分四类——〔SQL 可查〕`information_schema.innodb_trx` 的 `trx_started`/`trx_state` 找最老活跃事务、`innodb_max_purge_lag` 与 purge 线程滞后（17.8.9）；〔源码口径〕`m_low_limit_no` 标定的回收下界（③⑫ 段）；〔教学公式〕版本链长度与快照读延迟（⑧ 段公式）；〔配置评审〕是否有 RC/RR 混用导致视图频繁新建（⑤ 段）。真正能从 SQL 直接查的只有 `innodb_trx` 与 `innodb_max_purge_lag` 两条，`m_low_limit_no` 是 C++ 私有成员、60% 是固定参数公式，都不是 SQL 字段。**原理**：因为 purge 的回收边界由最老活跃 ReadView 决定，只要能定位"谁把视图钉住"，就能把"表变大"从猜测变成证据；不同证据力的判据必须分别标注，不能都说成"可查"。**证据**：⑧ 段 `待清理版本=6000`、`60.00%` 与 `边界=上面版本数来自固定参数公式，不是 MySQL purge 实测`（教学公式）；③ 段 `源码 read0types.h：m_low_limit_no=trx no 严格小于此值的事务 undo logs 可在 purge 移除（回收下界）`（源码口径）；⑥ 段 `因果链=ReadView 不结束 → update undo 不能丢 → 版本链留着 → purge 滞后`；官方 17.3 小批量等速插入删除导致表膨胀与 `innodb_max_purge_lag`；排查字段见《MySQL 全表》#19 探针 ⑨ 段（SQL 可查）。**边界**：60% 是教学公式不是告警阈值；`m_low_limit_no` 是源码私有成员、不是 SQL 字段（第 12 题）；`trx_state` 含 RUNNING / LOCK WAIT / ROLLING BACK 等；不要只凭 history list 长度下结论，还要看是否有长事务与复制/备份持视图；undo 表空间与 2PC 细节归《MySQL 全表》#27/#28。反直觉点：最老的那个事务常常**什么都没干**——只是没 COMMIT，却让整库的 purge 边界一起停住。
- 评分：❌ "直接调大 purge 线程数就行" 3 / ⭕ 五条证据/判据 + 可查性三类标注 + 最老 ReadView 决定回收边界 6 / ✅ 加 ⑧③⑥ 段、17.3/17.8.9/17.15.2 口径、教学公式性质与 #27/#28 归口 10

**15. 完整探针逐段归因：12 段输出各自证明了什么？【P7】**
- 高分回答：**结论**：`MvccReadViewProbe` 的 12 段把"三隐藏列 → 版本链 → ReadView 四字段 → 可见性判定表 → RC/RR 视图时机 → undo 两类与 purge → 二级索引 MVCC → purge 公式 → 源码坐标 → SQLite WAL 类比 → 官方坐标 → 边界"串成证据链，且**连跑 3 次逐字一致**。**原理**：因为版本链、可见性判定、固定参数公式与 SQLite WAL 事务边界都是确定性的，不依赖调度/时间/机型，才能逐段复核。**证据**：① 三行隐藏列台账；② `DB_ROLL_PTR 串联： [(102, 200), (99, 150), (90, 100)]`；③ 四步判定；④ 九组判定表与 `命中= (99, 150)`；⑤ `RR 复用同一视图再读= 150`、`RC 每次读新建视图：第一次= 150 第二次= 200`；⑥ 五行 undo/purge 台账；⑦ 段二级索引台账与 17.3 覆盖索引禁用原文；⑧ `待清理版本=6000`、`60.00%`；⑨ 七行源码/官方坐标；⑩ `SQLite journal_mode=wal；reader 事务内首次读=100`、`writer 提交 UPDATE 后 reader 复用快照再读=100；COMMIT 后新事务读=200`；⑪ 段 6 行覆盖 9 个官方章节坐标；⑫ 边界台账与三条可检查判据。**边界**：**探针基线是 Python 3.12 + SQLite 3.50.4**（沙盒无 MySQL 服务端）；版本链/ReadView/可见性判定/purge 公式均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**（⑫ 段）；⑩ 段不映射 InnoDB undo 版本链、ReadView 与 purge；⑧ 段 60% 是固定参数公式不是告警阈值；MySQL 侧口径以 8.0 官方手册 17.3 / 17.6.6 / 17.7.2.3 / 17.7.2.1 / 17.7.1 / 17.6.2.1 / 17.8.9 / 17.15.2 / 15.3.1 为准（⑪ 段）；源码坐标来自 8.0 源码文档，**不背优化器全量源码行号**。反直觉点：⑫ 段把交付物收敛成三条**可检查判据**（版本链怎么串 / ReadView 四字段怎么判 / 快照与 purge 怎么互相牵制），而不是背一遍 MVCC 缩写。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/类比三层标注、官方章节清单与源码行号边界 10

**16. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用教学 `Version`/`ReadView` 类而不是跑 MySQL ② ② 段为什么固定写入 90/99/102 三个 trx ③ ④ 段为什么用固定的 `m_ids=[98,100,102]` 且九组判定 ④ ⑤ 段为什么并列 RR 与 RC 两组视图 ⑤ ⑧ 段为什么用固定参数公式而不是真实耗时 ⑥ ⑩ 段为什么用 SQLite WAL。**原理**：因为源码型考察的是"版本链与可见性判定"这条因果链，确定性结构比一次机器相关的实测更有证据价值；凡类比、静态口径、伪证据必须显式标注。**证据**：① 基线声明（Python 3.12 + SQLite 3.50.4，沙盒无 MySQL 服务端）；② `版本链长度= 3`，三个 trx id 使 ④ 段"102 不可见、99 可见"可逐版验算；③ 九组判定覆盖 `<up`/在 `m_ids`/不在 `m_ids`/`=creator`/`=low`/`>=low` 全部四类分支，`检查判据…= True`；④ `RR 复用同一视图再读= 150` 与 `RC 每次读新建视图…第二次= 200` 让时机差异可数；⑤ ⑧ 段四个固定常数（`300` 时间片 / 每片 `20` 版本 / 表行数 `10000`）使 `6000`、`60.00%` 可交叉验算，且明写"不是 MySQL purge 实测"；⑥ `reader 复用快照再读=100` 与 `COMMIT 后新事务读=200` 且注明「不映射 InnoDB 的 undo 版本链、ReadView 与 purge 实现」。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到状态机/函数名/官方章节但不背优化器全量源码行号。**一处设计取舍（非报错）**：⑩ 段刻意用新连接读 `fresh=200`，把"结束读事务 → 开启新事务"这条边界显式画出来，而不是依赖同一连接 `COMMIT` 后的隐式状态；同一连接在 WAL 下 `COMMIT` 后继续读也能返回 200，换新连接是教学口径的表达选择、不是 SQLite 的必然要求——这条"快照类比显式结束读事务再开新事务"写进了第 5 题与速记卡。反直觉点：讲"复用快照"的探针，自己就得演示**什么时候该换视图**——用新连接读 200 恰好把边界画出来。
- 评分：❌ "必须跑 MySQL 才算数" 3 / ⭕ 六问 + 状态机/台账/类比三层边界 + WAL 新连接读的设计取舍 6 / ✅ 加六问逐条坐标、②③④ 段可证伪对照、⑤ 段常数验算链与 WAL 教训 10

**17. 教学模型、SQLite 类比与 InnoDB 真实实现怎么划界？【P7】**
- 高分回答：**结论**：三层证据力要在每处显式标注——**官方手册口径**（17.3/17.6.6/17.7.2.3 的隐藏列、undo、快照时机）、**源码文档坐标**（read0types.h 的 `ReadView::changes_visible`、row0vers.h 的两个 build 函数）、**确定性教学模型 + SQLite 形态类比**（`Version.prev`、`ReadView.visible()`、固定参数公式、WAL 快照）。**原理**：因为源码型题目最容易被"我跑过"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实 InnoDB 行为对齐。**证据**：①⑥⑦ 段官方台账；⑨ 段七行源码/官方坐标；②③④⑤⑧ 段教学模型实测；⑩ 段 WAL 类比与 `不映射 InnoDB 的 undo 版本链、ReadView 与 purge 实现`；⑫ 段 `版本链/ReadView/可见性判定/purge 公式均为教学模型与官方口径静态整理，不作 MySQL 运行结论`、`源码坐标来自 8.0 源码文档，不背优化器全量源码行号`；③ 段 `ReadView::changes_visible 四步判定（教学复现顺序）`。**边界**：`ReadView.visible()` 是四步判定的教学复现，不是 `changes_visible()` 的逐行抄写；`Version.prev` 不映射 InnoDB 页内记录格式；SQLite WAL 用整页快照，不产生 undo 版本链、`DB_TRX_ID` 或 `DB_ROLL_PTR`；官方 17.3 的"页 max trx id 粗判再回表"本探针未模拟（⑦ 段）；真实锁行为归《MySQL 全表》#23/#24。反直觉点：源码型不等于"背行号"——⑨ 段给的是**类名、函数签名与返回码**，用来支撑机制，不是让人默写 `read0read.cc` 第几行。
- 评分：❌ "探针输出即 InnoDB 实测" 3 / ⭕ 三层证据力划界 + 源码坐标的用途 + 四处未模拟声明 6 / ✅ 加 ①⑥⑦⑨⑩⑫ 段坐标、教学复现限定、WAL 不映射清单与 #23/#24 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`MvccReadViewProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
# MvccReadViewProbe：undo 版本链、ReadView 可见性与 purge 的「确定性判定模拟 + 源码/官方口径台账」探针
# 基线：Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）
# 诚实约定：版本链/ReadView/purge 均为教学模型与官方口径静态整理，不是 MySQL 运行结果；
#           ReadView 可见性按源码 ReadView::changes_visible 的判定结构复现，不声称跑过 InnoDB；
#           SQLite WAL 只作"读者复用快照、写者不阻塞"的形态类比，不映射 InnoDB undo 版本链。
import os
import sqlite3

# ---------- 教学模型：一行数据的多版本链 ----------
class Version:
    def __init__(self, trx_id, value, prev=None):
        self.trx_id = trx_id      # DB_TRX_ID：最后修改该版本的事务 ID
        self.value = value
        self.prev = prev          # DB_ROLL_PTR：指向 undo log 中用于重建前一版本的记录
    def chain(self):
        out = []
        p = self
        while p is not None:
            out.append(p)
            p = p.prev
        return out

class ReadView:
    """源码口径教学模型：m_ids / m_up_limit_id / m_low_limit_id / m_creator_trx_id。"""
    def __init__(self, m_ids, up, low, creator):
        self.m_ids = sorted(m_ids)
        self.up, self.low, self.creator = up, low, creator
    def visible(self, trx_id):
        # ReadView::changes_visible 的四步判定结构（教学复现，非源码执行）
        if trx_id == self.creator:
            return True, '等于 creator_trx_id：本事务自己的修改，可见'
        if trx_id < self.up:
            return True, '< m_up_limit_id：ReadView 建立前已提交，可见'
        if trx_id >= self.low:
            return False, '>= m_low_limit_id：ReadView 建立后才产生，不可见'
        if trx_id in self.m_ids:
            return False, '落在活跃集合 m_ids 中且非 creator：未提交，不可见'
        return True, '落在 [up, low) 但不在 m_ids：已提交，可见'
    def read(self, head):
        for v in head.chain():
            ok, why = self.visible(v.trx_id)
            if ok:
                return v, why
        return None, '版本链走完仍无可见版本'

print('① 第一原理与三隐藏列台账（官方 17.3 口径，静态口径非运行证据）')
print('   全表 #21 第一原理：一行数据有多个历史版本，读操作按事务快照选可见版本，从而读不加锁')
print('   官方 17.3 InnoDB Multi-Versioning：内部给每行加三个字段')
HIDDEN = [('DB_TRX_ID', '6 字节', '最后插入或更新该行的事务 ID；删除内部视为更新并置删除标记位'),
          ('DB_ROLL_PTR', '7 字节', 'roll pointer，指向 rollback segment 里的 undo log 记录，含重建更新前行内容所需信息'),
          ('DB_ROW_ID', '6 字节', '随新行插入单调递增的行 ID；仅当 InnoDB 自动生成聚簇索引时出现在索引中')]
for k, size, why in HIDDEN:
    print(f'   {k} ({size}): {why}')
print('   官方 17.6.6 Undo Logs：undo log 是单个读写事务的 undo log record 集合，位于 undo log segment / rollback segment')
print('   源码坐标=ReadView::changes_visible（storage/innobase/include/read0types.h）、row_vers_build_for_consistent_read（row0vers.h）')
print('   全表 #21 边界：MVCC 只对快照读生效，当前读仍加锁（《MySQL 全表》#22）')

print('② undo 版本链构建（教学模型实测）')
v0 = Version(90, 100)
v1 = Version(99, 150, v0)
v2 = Version(102, 200, v1)
print('   依次写入 trx 90/99/102，DB_ROLL_PTR 串联：', [(v.trx_id, v.value) for v in v2.chain()])
print('   当前行 DB_TRX_ID=', v2.trx_id, '当前值=', v2.value, '版本链长度=', len(v2.chain()))
print('   官方 17.3：DB_ROLL_PTR 指向的 undo log record 含"重建更新前行内容所需信息"')
print('   读不加锁的因果链=当前版本不可见 → 沿 DB_ROLL_PTR 回溯 → 命中可见版本即返回')

print('③ ReadView 四字段与可见性判定结构（源码口径静态台账 + 教学模型）')
print('   源码 read0types.h：m_ids=快照建立时活跃 RW 事务集合；m_up_limit_id=严格小于此值的事务都应可见')
print('   源码 read0types.h：m_low_limit_id=trx id >= 此值的事务不应可见；m_creator_trx_id=创建该视图的事务 ID')
print('   源码 read0types.h：m_low_limit_no=trx no 严格小于此值的事务 undo logs 可在 purge 移除（回收下界）')
print('   源码 read0types.h：m_view_low_limit_no=read views 不需访问 undo log 的下界；GTID 持久化阻塞 purge 时可能高于 m_low_limit_no，目前用于 debug 变量')
print('   ReadView::changes_visible 四步判定（教学复现顺序）')
for i, s in enumerate(['等于 creator_trx_id → 可见（自己的修改）',
                       '< m_up_limit_id → 可见（视图建立前已提交）',
                       '>= m_low_limit_id → 不可见（视图建立后产生）',
                       '落在 [up, low)：在 m_ids 中且非 creator → 不可见；否则已提交 → 可见'], 1):
    print(f'   第{i}步：{s}')

print('④ 可见性判定表（固定 ReadView 参数，确定性模拟实测）')
rv = ReadView([98, 100, 102], up=98, low=106, creator=100)
print(f'   固定参数：m_ids={rv.m_ids}, m_up_limit_id={rv.up}, m_low_limit_id={rv.low}, m_creator_trx_id={rv.creator}')
CASES = [(90, '< up'), (97, '< up'), (98, '在 m_ids'), (99, '不在 m_ids'),
         (100, '= creator'), (102, '在 m_ids'), (105, '不在 m_ids'), (106, '= low'), (110, '>= low')]
for tid, tag in CASES:
    ok, why = rv.visible(tid)
    print(f'   DB_TRX_ID={tid} ({tag}): 可见={ok} → {why}')
hit, why = rv.read(v2)
print('   沿版本链 [(102,200),(99,150),(90,100)] 读：命中=', (hit.trx_id, hit.value), '→', why)
print('   检查判据：可见性只由 ReadView 四字段与版本 DB_TRX_ID 决定，与当前行值无关=', hit.value == 150)

print('⑤ RC 每次读新建 vs RR 首次读新建（确定性模拟实测）')
chain = Version(102, 200, Version(99, 150, Version(90, 100)))
rv_old = ReadView([98, 100, 102], 98, 106, 100)
rv_new = ReadView([], 106, 200, 100)
print('   RR 首次读建视图：首次读到=', rv_old.read(chain)[0].value)
print('   RR 复用同一视图再读=', rv_old.read(chain)[0].value, '→ 事务内一致')
print('   RC 每次读新建视图：第一次=', rv_old.read(chain)[0].value, '第二次=', rv_new.read(chain)[0].value)
print('   官方 17.7.2.1：Consistent reads within the same transaction read the snapshot established by the first read')
print('   官方 17.7.2.1：Each consistent read, even within the same transaction, sets and reads its own fresh snapshot')
print('   边界=ReadView 生成时机归《MySQL 全表》#20；本份只考视图内容与判定结构')

print('⑥ undo 两类与 purge 条件（官方 17.3 / 17.6.6 台账）')
print('   官方 17.6.6：一个事务最多分配 4 个 undo log（普通表 INSERT / 普通表 UPDATE-DELETE / 临时表两类）')
print('   官方 17.3：insert undo log 仅事务回滚需要，事务提交后可立即丢弃')
print('   官方 17.3：update undo log 也用于一致性读，只有不存在"可能需它构建更早版本"的快照后才能丢弃')
print('   官方 17.3：DELETE 不立即物理移除行，丢弃该删除的 update undo log 记录时才 purge 行与索引记录')
print('   官方 17.6.6：undo log 在 undo log segment 内，rollback segment 位于 undo tablespace 与全局临时表空间')
print('   因果链=ReadView 不结束 → update undo 不能丢 → 版本链留着 → purge 滞后')

print('⑦ 二级索引 MVCC 差异（官方 17.3 台账）')
print('   官方 17.3：聚簇索引记录就地更新，隐藏系统字段指向 undo log 条目可重建更早版本')
print('   官方 17.3：二级索引记录不含隐藏系统字段、也不就地更新')
print('   官方 17.3：二级索引列被更新时，旧记录标记删除、插入新记录，标记删除的记录最终被 purge')
print('   官方 17.3：二级索引记录被标记删除或页被更新时，回聚簇索引查 DB_TRX_ID，必要时从 undo log 取正确版本')
print('   官方 17.3：If a secondary index record is marked for deletion or the secondary index page is updated by a newer transaction, the covering index technique is not used')
print('   官方 17.3：Instead of returning values from the index structure, InnoDB looks up the record in the clustered index')
print('   边界=常规覆盖判据由列集决定（#11/#12）；但 delete-mark / 页被较新事务更新时官方 17.3 禁用覆盖索引、必须回聚簇查 DB_TRX_ID，这是两条独立条件')

print('⑧ purge 与历史版本长度（固定参数公式，非 MySQL 实测）')
N_ROWS, KEEP, PER = 10000, 300, 20
print(f'   固定参数：事务持续 {KEEP} 个时间片，每片新产生 {PER} 个 update undo 版本 → 待清理版本={KEEP*PER}')
print(f'   待清理版本占表行数 {N_ROWS} 的 {KEEP*PER/N_ROWS:.2%}；固定参数下历史版本已达表行数六成，版本链读放大')
print('   官方 17.3：小批量等速插入删除时 purge 线程可能落后，表因"失效行"变大，可用 innodb_max_purge_lag 调节（17.8.9）')
print('   源码 read0types.h：m_low_limit_no 标定"该视图不再需要 undo log"的下界，可据此判断 purge 回收边界')
print('   边界=上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化')

print('⑨ 源码与官方坐标台账（静态口径）')
print('   storage/innobase/include/read0types.h：ReadView 类、m_ids / m_up_limit_id / m_low_limit_id / m_creator_trx_id')
print('   storage/innobase/include/read0types.h：bool changes_visible(trx_id_t id, const table_name_t &name) const')
print('   storage/innobase/read/read0read.cc 与 trx/trx0sys.cc：ReadView 的 prepare / copy_trx_ids / 视图链表')
print('   storage/innobase/include/row0vers.h：row_vers_build_for_consistent_read(rec, ..., ReadView *view, ..., old_vers, ...)')
print('   storage/innobase/include/row0vers.h：row_vers_build_for_consistent_read 返回 DB_SUCCESS 或 DB_MISSING_HISTORY')
print('   官方 17.3 InnoDB Multi-Versioning / 17.6.6 Undo Logs / 17.7.2.3 Consistent Nonlocking Reads')
print('   官方 17.7.2.1 Transaction Isolation Levels / 17.7.1 InnoDB Locking / 17.8.9 Purge Configuration')

print('⑩ SQLite WAL 快照形态类比（读不阻塞写、读者复用快照，非 MySQL 实测）')
DB = '_mvcc_readview_wal_probe.db'   # 当前目录下固定文件名，保证从文档代码块抽取后可独立运行
for suf in ('', '-wal', '-shm'):
    if os.path.exists(DB + suf):
        os.remove(DB + suf)
con = sqlite3.connect(DB, isolation_level=None)
mode = con.execute('PRAGMA journal_mode=WAL').fetchone()[0]
con.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER)')
con.execute('INSERT INTO t VALUES (1, 100)')
r = sqlite3.connect(DB, isolation_level=None)
r.execute('BEGIN')
first = r.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
con.execute('UPDATE t SET v=200 WHERE id=1')
reused = r.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
r.execute('COMMIT')
r.close()
r2 = sqlite3.connect(DB, isolation_level=None)
fresh = r2.execute('SELECT v FROM t WHERE id=1').fetchone()[0]
r2.close()
print(f'   SQLite journal_mode={mode}；reader 事务内首次读={first}')
print(f'   writer 提交 UPDATE 后 reader 复用快照再读={reused}；COMMIT 后新事务读={fresh}')
print('   形态类比：读者复用快照、写者不阻塞读者；不映射 InnoDB 的 undo 版本链、ReadView 与 purge 实现')
con.close()
for suf in ('', '-wal', '-shm'):
    if os.path.exists(DB + suf):
        os.remove(DB + suf)

print('⑪ 官方章节坐标台账（静态口径）')
print('   17.3 InnoDB Multi-Versioning：三隐藏列、insert/update undo、purge、二级索引 MVCC 差异')
print('   17.6.6 Undo Logs：undo log / undo log segment / rollback segment / 每事务最多 4 个 undo log')
print('   17.7.2.3 Consistent Nonlocking Reads：RR/RC 快照时机、一致读不设锁、DML 快照限定')
print('   17.7.2.1 Transaction Isolation Levels：四级与默认 RR、RC 半一致读、SERIALIZABLE 转换')
print('   17.7.1 InnoDB Locking：record / gap / next-key / insert intention / AUTO-INC 锁')
print('   17.6.2.1 Clustered and Secondary Indexes / 17.8.9 Purge Configuration / 17.15.2 INFORMATION_SCHEMA 事务表')
print('   15.3.1 START TRANSACTION...：WITH CONSISTENT SNAPSHOT 仅 REPEATABLE READ 生效')

print('⑫ 边界台账与交付结论')
print('   全表 #21 边界：MVCC 只对快照读生效，当前读仍加锁（《MySQL 全表》#22）')
print('   版本链/ReadView/可见性判定/purge 公式均为教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite WAL 仅作快照形态类比，不映射 InnoDB undo/ReadView 实现')
print('   源码坐标来自 8.0 源码文档，不背优化器全量源码行号；row_vers_build_for_semi_consistent_read 归《MySQL 全表》#22')
print('   第一原理=一行数据有多个历史版本，读操作按事务快照选可见版本，从而读不加锁')
print('   三条可检查判据：版本链怎么串 / ReadView 四字段怎么判 / 快照与 purge 怎么互相牵制')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与三隐藏列台账（官方 17.3 口径，静态口径非运行证据）
   全表 #21 第一原理：一行数据有多个历史版本，读操作按事务快照选可见版本，从而读不加锁
   官方 17.3 InnoDB Multi-Versioning：内部给每行加三个字段
   DB_TRX_ID (6 字节): 最后插入或更新该行的事务 ID；删除内部视为更新并置删除标记位
   DB_ROLL_PTR (7 字节): roll pointer，指向 rollback segment 里的 undo log 记录，含重建更新前行内容所需信息
   DB_ROW_ID (6 字节): 随新行插入单调递增的行 ID；仅当 InnoDB 自动生成聚簇索引时出现在索引中
   官方 17.6.6 Undo Logs：undo log 是单个读写事务的 undo log record 集合，位于 undo log segment / rollback segment
   源码坐标=ReadView::changes_visible（storage/innobase/include/read0types.h）、row_vers_build_for_consistent_read（row0vers.h）
   全表 #21 边界：MVCC 只对快照读生效，当前读仍加锁（《MySQL 全表》#22）
② undo 版本链构建（教学模型实测）
   依次写入 trx 90/99/102，DB_ROLL_PTR 串联： [(102, 200), (99, 150), (90, 100)]
   当前行 DB_TRX_ID= 102 当前值= 200 版本链长度= 3
   官方 17.3：DB_ROLL_PTR 指向的 undo log record 含"重建更新前行内容所需信息"
   读不加锁的因果链=当前版本不可见 → 沿 DB_ROLL_PTR 回溯 → 命中可见版本即返回
③ ReadView 四字段与可见性判定结构（源码口径静态台账 + 教学模型）
   源码 read0types.h：m_ids=快照建立时活跃 RW 事务集合；m_up_limit_id=严格小于此值的事务都应可见
   源码 read0types.h：m_low_limit_id=trx id >= 此值的事务不应可见；m_creator_trx_id=创建该视图的事务 ID
   源码 read0types.h：m_low_limit_no=trx no 严格小于此值的事务 undo logs 可在 purge 移除（回收下界）
   源码 read0types.h：m_view_low_limit_no=read views 不需访问 undo log 的下界；GTID 持久化阻塞 purge 时可能高于 m_low_limit_no，目前用于 debug 变量
   ReadView::changes_visible 四步判定（教学复现顺序）
   第1步：等于 creator_trx_id → 可见（自己的修改）
   第2步：< m_up_limit_id → 可见（视图建立前已提交）
   第3步：>= m_low_limit_id → 不可见（视图建立后产生）
   第4步：落在 [up, low)：在 m_ids 中且非 creator → 不可见；否则已提交 → 可见
④ 可见性判定表（固定 ReadView 参数，确定性模拟实测）
   固定参数：m_ids=[98, 100, 102], m_up_limit_id=98, m_low_limit_id=106, m_creator_trx_id=100
   DB_TRX_ID=90 (< up): 可见=True → < m_up_limit_id：ReadView 建立前已提交，可见
   DB_TRX_ID=97 (< up): 可见=True → < m_up_limit_id：ReadView 建立前已提交，可见
   DB_TRX_ID=98 (在 m_ids): 可见=False → 落在活跃集合 m_ids 中且非 creator：未提交，不可见
   DB_TRX_ID=99 (不在 m_ids): 可见=True → 落在 [up, low) 但不在 m_ids：已提交，可见
   DB_TRX_ID=100 (= creator): 可见=True → 等于 creator_trx_id：本事务自己的修改，可见
   DB_TRX_ID=102 (在 m_ids): 可见=False → 落在活跃集合 m_ids 中且非 creator：未提交，不可见
   DB_TRX_ID=105 (不在 m_ids): 可见=True → 落在 [up, low) 但不在 m_ids：已提交，可见
   DB_TRX_ID=106 (= low): 可见=False → >= m_low_limit_id：ReadView 建立后才产生，不可见
   DB_TRX_ID=110 (>= low): 可见=False → >= m_low_limit_id：ReadView 建立后才产生，不可见
   沿版本链 [(102,200),(99,150),(90,100)] 读：命中= (99, 150) → 落在 [up, low) 但不在 m_ids：已提交，可见
   检查判据：可见性只由 ReadView 四字段与版本 DB_TRX_ID 决定，与当前行值无关= True
⑤ RC 每次读新建 vs RR 首次读新建（确定性模拟实测）
   RR 首次读建视图：首次读到= 150
   RR 复用同一视图再读= 150 → 事务内一致
   RC 每次读新建视图：第一次= 150 第二次= 200
   官方 17.7.2.1：Consistent reads within the same transaction read the snapshot established by the first read
   官方 17.7.2.1：Each consistent read, even within the same transaction, sets and reads its own fresh snapshot
   边界=ReadView 生成时机归《MySQL 全表》#20；本份只考视图内容与判定结构
⑥ undo 两类与 purge 条件（官方 17.3 / 17.6.6 台账）
   官方 17.6.6：一个事务最多分配 4 个 undo log（普通表 INSERT / 普通表 UPDATE-DELETE / 临时表两类）
   官方 17.3：insert undo log 仅事务回滚需要，事务提交后可立即丢弃
   官方 17.3：update undo log 也用于一致性读，只有不存在"可能需它构建更早版本"的快照后才能丢弃
   官方 17.3：DELETE 不立即物理移除行，丢弃该删除的 update undo log 记录时才 purge 行与索引记录
   官方 17.6.6：undo log 在 undo log segment 内，rollback segment 位于 undo tablespace 与全局临时表空间
   因果链=ReadView 不结束 → update undo 不能丢 → 版本链留着 → purge 滞后
⑦ 二级索引 MVCC 差异（官方 17.3 台账）
   官方 17.3：聚簇索引记录就地更新，隐藏系统字段指向 undo log 条目可重建更早版本
   官方 17.3：二级索引记录不含隐藏系统字段、也不就地更新
   官方 17.3：二级索引列被更新时，旧记录标记删除、插入新记录，标记删除的记录最终被 purge
   官方 17.3：二级索引记录被标记删除或页被更新时，回聚簇索引查 DB_TRX_ID，必要时从 undo log 取正确版本
   官方 17.3：If a secondary index record is marked for deletion or the secondary index page is updated by a newer transaction, the covering index technique is not used
   官方 17.3：Instead of returning values from the index structure, InnoDB looks up the record in the clustered index
   边界=常规覆盖判据由列集决定（#11/#12）；但 delete-mark / 页被较新事务更新时官方 17.3 禁用覆盖索引、必须回聚簇查 DB_TRX_ID，这是两条独立条件
⑧ purge 与历史版本长度（固定参数公式，非 MySQL 实测）
   固定参数：事务持续 300 个时间片，每片新产生 20 个 update undo 版本 → 待清理版本=6000
   待清理版本占表行数 10000 的 60.00%；固定参数下历史版本已达表行数六成，版本链读放大
   官方 17.3：小批量等速插入删除时 purge 线程可能落后，表因"失效行"变大，可用 innodb_max_purge_lag 调节（17.8.9）
   源码 read0types.h：m_low_limit_no 标定"该视图不再需要 undo log"的下界，可据此判断 purge 回收边界
   边界=上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化
⑨ 源码与官方坐标台账（静态口径）
   storage/innobase/include/read0types.h：ReadView 类、m_ids / m_up_limit_id / m_low_limit_id / m_creator_trx_id
   storage/innobase/include/read0types.h：bool changes_visible(trx_id_t id, const table_name_t &name) const
   storage/innobase/read/read0read.cc 与 trx/trx0sys.cc：ReadView 的 prepare / copy_trx_ids / 视图链表
   storage/innobase/include/row0vers.h：row_vers_build_for_consistent_read(rec, ..., ReadView *view, ..., old_vers, ...)
   storage/innobase/include/row0vers.h：row_vers_build_for_consistent_read 返回 DB_SUCCESS 或 DB_MISSING_HISTORY
   官方 17.3 InnoDB Multi-Versioning / 17.6.6 Undo Logs / 17.7.2.3 Consistent Nonlocking Reads
   官方 17.7.2.1 Transaction Isolation Levels / 17.7.1 InnoDB Locking / 17.8.9 Purge Configuration
⑩ SQLite WAL 快照形态类比（读不阻塞写、读者复用快照，非 MySQL 实测）
   SQLite journal_mode=wal；reader 事务内首次读=100
   writer 提交 UPDATE 后 reader 复用快照再读=100；COMMIT 后新事务读=200
   形态类比：读者复用快照、写者不阻塞读者；不映射 InnoDB 的 undo 版本链、ReadView 与 purge 实现
⑪ 官方章节坐标台账（静态口径）
   17.3 InnoDB Multi-Versioning：三隐藏列、insert/update undo、purge、二级索引 MVCC 差异
   17.6.6 Undo Logs：undo log / undo log segment / rollback segment / 每事务最多 4 个 undo log
   17.7.2.3 Consistent Nonlocking Reads：RR/RC 快照时机、一致读不设锁、DML 快照限定
   17.7.2.1 Transaction Isolation Levels：四级与默认 RR、RC 半一致读、SERIALIZABLE 转换
   17.7.1 InnoDB Locking：record / gap / next-key / insert intention / AUTO-INC 锁
   17.6.2.1 Clustered and Secondary Indexes / 17.8.9 Purge Configuration / 17.15.2 INFORMATION_SCHEMA 事务表
   15.3.1 START TRANSACTION...：WITH CONSISTENT SNAPSHOT 仅 REPEATABLE READ 生效
⑫ 边界台账与交付结论
   全表 #21 边界：MVCC 只对快照读生效，当前读仍加锁（《MySQL 全表》#22）
   版本链/ReadView/可见性判定/purge 公式均为教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite WAL 仅作快照形态类比，不映射 InnoDB undo/ReadView 实现
   源码坐标来自 8.0 源码文档，不背优化器全量源码行号；row_vers_build_for_semi_consistent_read 归《MySQL 全表》#22
   第一原理=一行数据有多个历史版本，读操作按事务快照选可见版本，从而读不加锁
   三条可检查判据：版本链怎么串 / ReadView 四字段怎么判 / 快照与 purge 怎么互相牵制
```

**逐问归因**：第 16 题六问已逐条落到 12 段；第 15 题逐段归因覆盖全链路。② 段固定写入 90/99/102 三个 trx，才让 ④ 段"102 不可见、99 可见"可逐版验算；④ 段九组判定覆盖 `<up`/在 `m_ids`/不在 `m_ids`/`=creator`/`=low`/`>=low` 全部四类分支，并给出 `检查判据…= True`；⑤ 段 RR 复用视图（150）与 RC 新建视图（200）同段对照；⑧ 段四个固定常数（300 时间片 / 每片 20 版本 / 表行数 10000）使 `6000`、`60.00%` 可交叉验算且明写"不是 MySQL purge 实测"；⑦ 段补 17.3 覆盖索引禁用原文，说明 delete-mark 场景下列集全覆盖也须回聚簇；⑩ 段是 SQLite WAL 快照形态类比、不映射 InnoDB undo 版本链/ReadView/purge；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. 版本演进线：本份相关的版本点怎么挂？【P7】**
- 高分回答：**结论**：MVCC 三隐藏列、版本链、ReadView 判定结构是 **InnoDB 基础契约**，没有"从哪版开始"的硬版本点；能挂的只有可观测性与写法的演进——8.0 起 `SELECT ... FOR SHARE`（5.7 对应 `LOCK IN SHARE MODE`）、8.0 变量名 `transaction_isolation`（5.7 的 `tx_isolation` 已移除）、8.0 的 Performance Schema `data_locks`/`data_lock_waits` 视图，以及 17.6.6 的 undo tablespace / rollback segment 体系口径。**原理**：因为标准与引擎机制描述的是"怎么判可见性"，随版本变的是**语法、变量名、可观测性与 undo 表空间管理**，不是可见性四步判定本身。**证据**：⑪ 段 `17.3 InnoDB Multi-Versioning / 17.6.6 Undo Logs / 17.7.2.3 Consistent Nonlocking Reads`、`17.7.1 InnoDB Locking / 17.8.9 Purge Configuration / 17.15.2 INFORMATION_SCHEMA 事务表`、`15.3.1 START TRANSACTION...：WITH CONSISTENT SNAPSHOT 仅 REPEATABLE READ 生效`；⑨ 段源码文档版本为 8.0.45 的 ReadView 类页面；③ 段四字段口径；官方 17.6.6 *"Each undo tablespace and the global temporary tablespace individually support a maximum of 128 rollback segments"。**边界*：`FOR SHARE` 属写法差异，跨版本引用要限定；源码文档页面版本（8.0.45）只是文档快照，不等于"该字段在 8.0.45 才引入"；`binlog_format`/`MIXED` 与复制侧归《MySQL 全表》#37/#38；RC 半一致读的版本归属归 #22。反直觉点：这题几乎不需要版本点——面试官追问"8.0 的 MVCC 有什么新特性"时，准确答案往往是"判定结构没变，变的是写法、查法与 undo 表空间管理"。
- 评分：❌ "ReadView 是 8.0 才有的" 3 / ⭕ 基础契约无版本 + 写法/变量名/视图/undo 体系演进 6 / ✅ 加 ⑪⑨③ 段、17.6.6 原话、源码文档版本性质与 #37/#38/#22 归口 10

**19. 体系联动：本份与《MySQL》全表及 Java SE 侧怎么接？【P7】**
- 高分回答：**结论**：本份管"版本链与可见性判定"；隔离级别与异常矩阵归 #20、快照读/当前读/半一致读归 #22、锁体系与 Next-Key 归 #23/#24、redo/WAL 与 undo/binlog/2PC 归 #27/#28、聚簇/二级索引结构归 #11、执行计划与成本归 #30/#31、事务边界与 ACID 归 #19。**原理**：因为一次并发读问题的诊断链是"边界对不对 → 级别与视图怎么选 → 这条 SQL 属于哪类读 → 锁怎么加 → undo/redo 怎么落 → 应用侧怎么管连接"，每层专责条目不同，混讲会把"当前读"当成"ReadView 坏了"。**证据**：全表 #21 联动 20,22,27,28；① 段 `全表 #21 边界：MVCC 只对快照读生效，当前读仍加锁（《MySQL 全表》#22）`；⑤ 段 `边界=ReadView 生成时机归《MySQL 全表》#20；本份只考视图内容与判定结构`；⑦ 段二级索引结构与 #11/#12 划界；⑥⑧ 段 undo/purge 与 #27/#28 归口；与 Java SE 侧 `volatile`/`ReadWriteLock` 的"可见性 vs 互斥"是同型分层，但**不是同一套提交协议**。**边界**：不把分库分表跨片一致性（#45/#46）、复制延迟与读写分离（#39）拉进单机可见性题；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 用元组多版本与 VACUUM、无 undo 版本链与 `DB_ROLL_PTR`（对应方向条目），不套本份机制。反直觉点：Java 里"可见性"靠内存屏障、MySQL 里靠 ReadView——两者都在回答"我能看见谁的写入"，但一个管 CPU 缓存、一个管 undo 版本链，同型不同层。
- 评分：❌ "并发问题都靠调隔离级别解决" 3 / ⭕ 边界/级别/读分类/锁/日志/连接六层划界 + 跨方向编号纪律 6 / ✅ 加全表 #21 联动坐标、①⑤⑦⑥⑧ 段归口、Java SE 同构与 PG 边界 10

**20. 团队规约与判据：怎么把 MVCC 变成可检查约定？【P7】**
- 高分回答：**结论**：五条可检查约定——隔离级别由部署配置显式声明、事务内区分快照读与当前读并核对索引、读改写用加锁读/原子 `UPDATE`/版本号防丢失更新、长事务设超时与 `innodb_trx` 巡检、purge 与 undo 表空间设监控但不把固定公式当告警阈值。**原理**：因为每条都对应一个官方口径或探针已证伪的高频翻车点，写成规约比靠记忆可靠。**证据**：⑤ 段 RR/RC 视图时机与 ⑪ 段 15.3.1/15.3.7 作用域；②⑥ 段版本链与 purge 因果；⑧ 段 `待清理版本=6000`、`60.00%` 与其"不是 MySQL purge 实测"边界；③④ 段四步判定与 `命中= (99, 150)`；⑨⑪ 段源码与官方坐标；⑫ 段三条可检查判据；官方 17.3 的 purge 滞后与 `innodb_max_purge_lag`、17.7.2.3 的 DML 快照限定。**边界**：规约是团队一致性约定，不是"内核缺陷"；"快照读不阻塞写"只对一致性非锁定读成立，当前读仍加锁（全表 #21 边界 / #22）；⑨ 段 `DB_MISSING_HISTORY` 提示历史被 purge 后快照读可能报错，规约里要留排查项；跨版本升级须按目标版本重核 `FOR SHARE` 写法与变量名（第 18 题）。反直觉点：把"事务里别混用快照读与当前读"写成规约，能一次性消灭**看不见却改得到**那半边事故；另外半边（长事务拖 purge）靠的是超时与巡检，两类问题用同一句"注意 MVCC"是管不住的。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ⑤⑪②⑥⑧③④⑨⑫ 段坐标、17.3/17.7.2.3/15.3.7 口径、DB_MISSING_HISTORY 与版本回归边界 10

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

**节选 1 · MySQL 8.0 官方手册 17.3 / 17.6.6 / 17.7.2.3 / 17.7.2.1 与 8.0 源码文档（口径节选，按章节分段标注）**

```text
[17.3 InnoDB Multi-Versioning]
Internally, InnoDB adds three fields to each row stored in the
database. A 6-byte DB_TRX_ID field indicates the transaction
identifier for the last transaction that inserted or updated the
row. Also, a deletion is treated internally as an update where a
special bit in the row is set to mark it as deleted.
A 7-byte DB_ROLL_PTR field called the roll pointer. The roll pointer
points to an undo log record written to the rollback segment. If the
row was updated, the undo log record contains the information
necessary to rebuild the content of the row before it was updated.
A 6-byte DB_ROW_ID field contains a row ID that increases
monotonically as new rows are inserted. If InnoDB generates a
clustered index automatically, the index includes row ID values.
Undo logs in the rollback segment are divided into insert and
update undo logs. Insert undo logs are needed only in transaction
rollback and can be discarded as soon as the transaction commits.
Update undo logs are used also in consistent reads, but they can be
discarded only after there is no transaction present for which InnoDB
has assigned a snapshot that in a consistent read could require the
information in the update undo log to build an earlier version of a
database row.
In the InnoDB multi-versioning scheme, a row is not physically
removed from the database immediately when you delete it with an SQL
statement. InnoDB only physically removes the corresponding row and
its index records when it discards the update undo log record
written for the deletion. This removal operation is called a purge.
Unlike clustered index records, secondary index records do not
contain hidden system columns and are not updated in place.
If a secondary index record is marked for deletion or the
secondary index page is updated by a newer transaction, the
covering index technique is not used. Instead of returning
values from the index structure, InnoDB looks up the record in
the clustered index.
In the clustered index, the record's DB_TRX_ID is checked, and
the correct version of the record is retrieved from the undo log
if the record was modified after the reading transaction was
initiated.

[17.6.6 Undo Logs]
An undo log is a collection of undo log records associated with a
single read-write transaction. Undo logs exist within undo log
segments, which are contained within rollback segments. Rollback
segments reside in undo tablespaces and in the global temporary
tablespace. Each undo tablespace and the global temporary tablespace
individually support a maximum of 128 rollback segments.

[17.7.2.3 Consistent Nonlocking Reads]
Consistent read is the default mode in which InnoDB processes SELECT
statements in READ COMMITTED and REPEATABLE READ isolation levels.
A consistent read does not set any locks on the tables it accesses.
If the transaction isolation level is REPEATABLE READ (the default
level), all consistent reads within the same transaction read the
snapshot established by the first such read in that transaction.
With READ COMMITTED isolation level, each consistent read within a
transaction sets and reads its own fresh snapshot.
The snapshot of the database state applies to SELECT statements
within a transaction, not necessarily to DML statements.

[17.7.2.1 Transaction Isolation Levels]
Consistent reads within the same transaction read the snapshot
established by the first read.
Each consistent read, even within the same transaction, sets and
reads its own fresh snapshot.

[源码文档 read0types.h · ReadView 类（8.0 源码文档节选）]
m_low_limit_id: The read should not see any transaction with trx id
>= this value.
m_up_limit_id: The read should see all trx ids which are strictly
smaller (<) than this value.
m_ids: Set of RW transactions that was active when this snapshot was
taken.
m_low_limit_no: The view does not need to see the undo logs for
transactions whose transaction number is strictly smaller (<) than
this value: they can be removed in purge if not needed by other views.
m_view_low_limit_no: The low limit number up to which read views
don't need to access undo log records for MVCC. This could be
higher than m_low_limit_no if purge is blocked for GTID persistence.
Currently used for debug variable INNODB_PURGE_VIEW_TRX_ID_AGE.
bool changes_visible(trx_id_t id, const table_name_t &name) const
```
> 来源：dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html（17.3）、innodb-undo-logs.html（17.6.6）、innodb-consistent-read.html（17.7.2.3）、innodb-transaction-isolation-levels.html（17.7.2.1），以及 dev.mysql.com/doc/dev/mysql-server/8.0.45/classReadView.html（源码文档），按主题与章节精简摘录、非逐字照抄；各段用 [章节号/文档] 标注，避免把不同章节的判据拼进同一段。三隐藏列、insert/update undo、purge 定义、二级索引 MVCC 差异与覆盖索引禁用原话、快照时机与 DML 限定、ReadView 两个 purge 成员与 changes_visible 签名均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②④⑤⑧⑩ 段，`MvccReadViewProbe.py`，版本链 + 可见性判定 + 固定公式 + WAL 类比）**

```text
② undo 版本链构建（教学模型实测）
   依次写入 trx 90/99/102，DB_ROLL_PTR 串联： [(102, 200), (99, 150), (90, 100)]
   当前行 DB_TRX_ID= 102 当前值= 200 版本链长度= 3
④ 可见性判定表（固定 ReadView 参数，确定性模拟实测）
   固定参数：m_ids=[98, 100, 102], m_up_limit_id=98, m_low_limit_id=106, m_creator_trx_id=100
   DB_TRX_ID=99 (不在 m_ids): 可见=True → 落在 [up, low) 但不在 m_ids：已提交，可见
   DB_TRX_ID=102 (在 m_ids): 可见=False → 落在活跃集合 m_ids 中且非 creator：未提交，不可见
   沿版本链 [(102,200),(99,150),(90,100)] 读：命中= (99, 150) → 落在 [up, low) 但不在 m_ids：已提交，可见
   检查判据：可见性只由 ReadView 四字段与版本 DB_TRX_ID 决定，与当前行值无关= True
⑤ RC 每次读新建 vs RR 首次读新建（确定性模拟实测）
   RR 首次读建视图：首次读到= 150
   RR 复用同一视图再读= 150 → 事务内一致
   RC 每次读新建视图：第一次= 150 第二次= 200
⑧ purge 与历史版本长度（固定参数公式，非 MySQL 实测）
   固定参数：事务持续 300 个时间片，每片新产生 20 个 update undo 版本 → 待清理版本=6000
   待清理版本占表行数 10000 的 60.00%；固定参数下历史版本已达表行数六成，版本链读放大
   边界=上面版本数来自固定参数公式，不是 MySQL purge 实测；具体阈值随 workload 变化
⑩ SQLite WAL 快照形态类比（读不阻塞写、读者复用快照，非 MySQL 实测）
   SQLite journal_mode=wal；reader 事务内首次读=100
   writer 提交 UPDATE 后 reader 复用快照再读=100；COMMIT 后新事务读=200
   形态类比：读者复用快照、写者不阻塞读者；不映射 InnoDB 的 undo 版本链、ReadView 与 purge 实现
```
> 版本链 / `ReadView.visible()` / 可见性判定表 / purge 公式均为教学模型与官方口径静态整理，非 MySQL 运行结果；⑧ 段 60.00% 由 300×20/10000 得出，不是告警阈值。⑩ 段为 SQLite 3.50.4 的 WAL 快照形态类比（reader 用 `BEGIN` 建读事务、writer 独立连接提交、`COMMIT` 后换新连接读），不映射 InnoDB undo 版本链、ReadView 与 purge。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 三个隐藏字段是主键、时间戳、版本号 | ❌ 官方 17.3：DB_TRX_ID 6B / DB_ROLL_PTR 7B / DB_ROW_ID 6B |
| 删除会立刻从 B+ 树摘掉记录 | ❌ 官方 17.3：删除内部视为更新并置删除标记位，purge 丢弃 update undo 记录时才物理移除 |
| DB_ROW_ID 一定出现在每个索引中 | ❌ 官方 17.3：仅当 InnoDB 自动生成聚簇索引时出现在索引中（17.6.2.1） |
| 读不加锁是因为 InnoDB 不加任何锁 | ❌ 17.7.2.3：一致读不设锁；全表 #21 边界——当前读仍加锁（《MySQL 全表》#22） |
| ReadView 就是一张已提交事务 ID 表 | ❌ 源码 read0types.h：m_ids / m_up_limit_id / m_low_limit_id / m_creator_trx_id 四字段 |
| m_up_limit_id 是上限、m_low_limit_id 是下限 | ❌ up=活跃集合最小事务 ID（小于即已提交可见），low=建视图时下一个将分配的 trx id（≥ 即不可见） |
| 小于 m_low_limit_id 就可见 | ❌ 还要查 m_ids：在活跃集合且非 creator 则不可见（④ 段九组判定表） |
| 自己的修改会被 m_ids 判成不可见 | ❌ 四步判定第 1 步先判 creator_trx_id；源码 copy_complete() 会把 creator 插入 m_ids |
| RR 会复制一份旧数据供事务读 | ❌ RR 复用首次一致读建立的 ReadView，版本链照旧增长，旧视图只是看不见新版本（⑤ 段） |
| RR 快照在 START TRANSACTION 时建立 | ❌ 17.7.2.1/17.7.2.3：由第一次一致读建立；除非用 WITH CONSISTENT SNAPSHOT（仅 RR 生效） |
| 提交后 undo log 立即全部删除 | ❌ insert undo 提交后可丢；update undo 要等没有快照需要它才能丢（17.3 / ⑥ 段） |
| 二级索引也有 DB_TRX_ID 和版本链 | ❌ 官方 17.3：二级索引记录不含隐藏系统字段、不就地更新；必要时回聚簇索引查 DB_TRX_ID |
| 覆盖索引说明二级索引能提供多版本，且列集全就必免回表 | ❌ 常规覆盖判据由列集决定（#11/#12）；但 17.3 明确：二级索引记录 delete-mark 或页被较新事务更新时禁用覆盖索引、必须回聚簇查 DB_TRX_ID，两条独立条件 |
| m_low_limit_no 就是 m_low_limit_id 的别名，或与 m_view_low_limit_no 是同一个下界 | ❌ 前者管 purge 回收（按 trx no）、m_low_limit_id 管可见性（按 DB_TRX_ID）；m_view_low_limit_no 是 read views 不需访问 undo 的下界，GTID 阻塞 purge 时可能更高，目前用于 debug 变量 INNODB_PURGE_VIEW_TRX_ID_AGE |
| 长事务的 60% 是官方告警阈值 | ❌ ⑧ 段：来自固定参数公式（300 片 ×20 版本 / 10000 行），不是 MySQL purge 实测 |
| purge 滞后是因为磁盘慢 | ❌ ⑥ 段因果链：ReadView 不结束 → update undo 不能丢 → 版本链留着 → purge 滞后；17.8.9 可调 innodb_max_purge_lag |
| row_vers_build_for_semi_consistent_read 也是快照读 | ❌ 其签名不带 ReadView*，构造"半一致读应见的最后已提交版本"（归《MySQL 全表》#22） |
| 历史被 purge 掉时快照读会看到旧值 | ❌ 源码文档：row_vers_build_for_consistent_read 可返回 DB_MISSING_HISTORY，old_vers 为 NULL |
| ReadView 是 8.0 才有的 | ❌ 三隐藏列/版本链/判定结构是 InnoDB 基础契约；需版本限定的几乎全是写法、变量名与可观测视图 |
| SQLite WAL 类比就是 InnoDB 的 MVCC | ❌ ⑩ 段：WAL 用整页快照，不产生 undo 版本链、DB_TRX_ID 或 DB_ROLL_PTR |
| 源码型就得背源码行号 | ❌ ⑨ 段给的是类名、函数签名与返回码，用来支撑机制；⑫ 段明写不背优化器全量源码行号 |
| 探针版本链数字是 MySQL 实测 | ❌ Python 3.12 + SQLite 3.50.4 沙盒无 MySQL 服务端；版本链/ReadView/公式均为教学模型与静态口径 |

---

> 考察逻辑：这是"一行数据怎么有多个版本、读怎么选版本"的题，**第一原理**是一行数据有多个历史版本，读操作按事务快照选可见版本，从而读不加锁；这条决定了三隐藏列、可见性四步、视图时机、undo 回收与 purge 边界的全部答案。
> 三隐藏列 → undo 版本链 → ReadView 四字段 → 可见性判定表 → RC/RR 视图时机 → undo 两类与 purge → 二级索引 MVCC → purge 公式 → 源码坐标 → WAL 类比 → 官方坐标 → 线上排查 → 长事务评审 → 综合探针逐段归因 → 六问设计 → 三层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"当前行值是 200，快照读却返回 150"、"m_up_limit_id 是活跃集合最小 ID、m_low_limit_id 是下一个将分配的 trx id"、"删除只是写一条 update undo 加标记位"、"二级索引没有隐藏系统字段，delete-mark 时官方 17.3 禁用覆盖索引、必须回聚簇索引查 DB_TRX_ID"——讲通就是 P6+；再能讲清"m_low_limit_no 管 purge 回收、m_low_limit_id 管可见性、m_view_low_limit_no 仅用于 debug/GTID 阻塞"、"row_vers_build_for_semi_consistent_read 不带 ReadView*"的证据分层，就是 P7+ 架构视角。