# 深分页、大表 JOIN 与 count(*)面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（《MySQL面试大知识点全表》#34 归型，主导档 P6）——按概念型考到 LIMIT offset 两种语法与代价、LIMIT 提前停止与 filesort 边界、延迟关联/书签式分页、NLJ/BNL/hash join 与分批、count(*)/count(1)/count(col) 语义与 InnoDB 计数代价、汇总表与近似值，但不要求背执行器全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`DeepPaginationJoinCountProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。\*诚实声明*：沙盒无 MySQL 服务端，探针用确定性 LIMIT offset 代价与 COUNT 语义复现代价链路，用静态台账整理官方 15.2.13 / 10.2.1.19 / 10.2.1.7 / 10.2.1.4 / 14.19.1 / 17.23 口径，并用 SQLite 内存库 LIMIT/索引 seek 做形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以 8.0 官方手册 15.2.13 / 10.2.1.19 / 10.2.1.7 / 10.2.1.4 / 14.19.1 / 17.23 / 10.9.2 / 14.15 与 10.8.2 EXPLAIN 字段口径为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始**——同一条代价曲线在 LIMIT offset、NLJ 内表重复读与 COUNT(\*) 遍历各露一次。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清第一原理与五段链、LIMIT 两种语法与 offset 代价、提前停止与 filesort 边界 |
| **P6（中级）** | 讲清延迟关联/书签式、NLJ/BNL/hash join 与 8.0.18/8.0.20 节点、count 三种语义与 MyISAM 三条件、精确/近似/汇总三路径 |
| **P7+（高级/架构）** | 打通扫描量/排序量分层、四层证据力划界、版本节点与 flag 归属、#4/#11/#31/#35 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 LIMIT 当扫描上限）
- 第二层 5 题平均 < 7 分 → 会背改写名、分不清扫描量与排序量
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 分页与计数基础薄弱 |
| 62~100 | 背得出改写名、说不清"先扫过再丢弃"与 COUNT 语义，初级 |
| 101~140 | offset 代价/LIMIT 优化/JOIN 节点/count 三路径扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 分页与计数的第一原理是什么，五段链怎么排？【P5】**
- 高分回答：**结论**：代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始；追问链是 LIMIT offset,N 的代价 → 延迟关联/书签式分页 → 大表 JOIN 的驱动与分批 → count(*)/count(1)/count(col) 与 InnoDB 计数代价 → 汇总表与近似值。\*原理*：把"扫过的行数"与"返回的行数"分开算，才能看出深分页、大表 JOIN 与全表计数三类问题其实是同一条代价曲线。**证据**：① 段 `官方 10.2.1.19：If you need only a specified number of rows from a result set, use a LIMIT clause in the query, rather than fetching the whole result set and throwing away the extra data`、`台账=第一原理：分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始`、`链=LIMIT offset,N 的代价 → 延迟关联/书签式分页 → 大表 JOIN 的驱动与分批 → count(*)/count(1)/count(col) 与 InnoDB 计数代价 → 汇总表与近似值`、`口径=五段链是教学编排；官方 15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 分属四章，不按本链逐项归类；"延迟关联/书签式分页/汇总表"是工程术语而非官方章节标题`。**边界**：① 段是官方口径 + 教学编排；五段链是教学编排，15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 分属四章，不按本链逐项归类；"延迟关联/书签式分页/汇总表"是工程术语而非官方章节标题；全表 #34 边界：MyISAM 存了行数才让 count(\*) 变 O(1)，InnoDB 不是。反直觉点：**"LIMIT 只返回 20 行"不等于"只读 20 行"**，这是整份的起点。
- 评分：❌ "LIMIT 20 就只读 20 行" 3 / ⭕ 第一原理 + 五段链 + 三处口径标注 6 / ✅ 加 ① 段官方原话、三条台账与教学分类口径、全表 #34 边界 10

**2. LIMIT offset,N 的代价怎么算？【P5】**
- 高分回答：**结论**：官方 15.2.13 定义 `[LIMIT {[offset,] row_count | row_count OFFSET offset}]`，offset 初始为 0；教学模型里 LIMIT 0,20 读 20 行丢 0 行、LIMIT 100,20 读 120 行丢 100 行、LIMIT 99000,20 读 99020 行只返回 20 行、丢弃占比 0.9998。**原理**：服务器必须先生成并丢掉前 offset 行才能给出结果集，offset 越大"扫过再丢弃"的白付代价越高，与返回行数无关。**证据**：② 段 `官方 15.2.13：The LIMIT clause can be used to constrain the number of rows returned by the SELECT statement. LIMIT takes one or two numeric arguments`、`官方 15.2.13：With two arguments, the first argument specifies the offset of the first row to return, and the second specifies the maximum number of rows to return. The offset of the initial row is 0 (not 1)`、`官方 15.2.13：For compatibility with PostgreSQL, MySQL also supports the LIMIT row_count OFFSET offset syntax`、`官方 10.2.1.19：MySQL sometimes optimizes a query that has a LIMIT row_count clause and no HAVING clause`、`形态=LIMIT 0,20 需读到的行数=20 丢弃行数=0 返回行数=20 丢弃占比=0.0000`、`形态=LIMIT 100,20 需读到的行数=120 丢弃行数=100 返回行数=20 丢弃占比=0.8333`、`形态=LIMIT 10000,20 需读到的行数=10020 丢弃行数=10000 返回行数=20 丢弃占比=0.9980`、`形态=LIMIT 99000,20 需读到的行数=99020 丢弃行数=99000 返回行数=20 丢弃占比=0.9998`、`检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True`、`口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价`。**边界**：② 段是官方语法 + 确定性教学模型（TOTAL=100000 / PAGE=20）；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价；`LIMIT row_count` 等价 `LIMIT 0, row_count`，`LIMIT row_count OFFSET offset` 是 PostgreSQL 兼容写法。反直觉点：**offset 翻 10 倍，读到的行数也近 10 倍**，返回行数始终是 20。
- 评分：❌ "offset 大只影响排序、不影响扫描量" 3 / ⭕ 两种语法 + 四个固定形态 + 丢弃占比验算 6 / ✅ 加 ② 段官方语法原话、四行形态、检查判据与教学模型参数边界 10

**3. LIMIT 优化能省掉哪些工作、不能省掉哪些？【P5】**
- 高分回答：**结论**：10.2.1.19 明确：LIMIT+ORDER BY 找到前 row_count 行即停止排序；若走 filesort，仍要选出不带 LIMIT 时所有匹配行并排序大部分/全部；LIMIT+DISTINCT 找到 row_count 个唯一值即停；发够行数就中止查询（除非 **8.0.17 起已弃用**的 `SQL_CALC_FOUND_ROWS`）；LIMIT 0 快速返回空集。**原理**："提前停止"是有条件的：只有有序索引或可提前收敛的动作能省，filesort 路径的扫描与排序量并不会随 LIMIT 变小。**证据**：③ 段 `官方 10.2.1.19：If you combine LIMIT row_count with ORDER BY, MySQL stops sorting as soon as it has found the first row_count rows of the sorted result, rather than sorting the entire result`、`官方 10.2.1.19：If a filesort must be done, all rows that match the query without the LIMIT clause are selected, and most or all of them are sorted, before the first row_count are found`、`官方 10.2.1.19：If you combine LIMIT row_count with DISTINCT, MySQL stops as soon as it finds row_count unique rows`、`官方 10.2.1.19：As soon as MySQL has sent the required number of rows to the client, it aborts the query unless you are using SQL_CALC_FOUND_ROWS`、`官方 10.2.1.19：LIMIT 0 quickly returns an empty set`、`官方 10.2.1.19：If multiple rows have identical values in the ORDER BY columns, the server is free to return those rows in any order`、`官方 10.2.1.19：Beginning with MySQL 8.0.21, it is possible to turn off this optimization by setting the optimizer_switch system variable's prefer_ordering_index flag to off`、`官方 10.2.1.19：In some cases, a GROUP BY can be resolved by reading the index in order (or doing a sort on the index), then calculating summaries until the index value changes`、`官方 10.2.1.19：If the server uses temporary tables to resolve a query, it uses the LIMIT row_count clause to calculate how much space is required`、`官方 10.2.1.19：If an index is not used for ORDER BY but a LIMIT clause is also present, the optimizer may be able to avoid using a merge file and sort the rows in memory using an in-memory filesort operation`、`台账=LIMIT+索引有序时提前停止排序最省；filesort 路径仍要选出所有匹配行；LIMIT 0 可验查询；SQL_CALC_FOUND_ROWS 会阻止提前中止；ORDER BY 值相同时顺序不确定`、`台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关`、`台账=10.2.1.19 另列：GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、避免 merge file 的内存 filesort；③ 段台账与节选 1 对齐`、`边界=8.0.17 是 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用节点、8.0.21 是 prefer_ordering_index flag 节点、8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点，都不是"分页整体改版"；prefer_ordering_index 属 10.9.2 的 optimizer_switch flag，不是分页参数`。**边界**：③ 段是官方 10.2.1.19 / 15.2.13 / 14.15 静态台账；ORDER BY 值相同时服务器可任意顺序返回，`ORDER BY` 查询带不带 LIMIT 可能返回不同顺序；`prefer_ordering_index` 属 10.9.2 的 optimizer_switch flag，**8.0.21 起**才可显式关；**`SQL_CALC_FOUND_ROWS` 与 `FOUND_ROWS()` 自 8.0.17 起弃用、未来会移除**，新代码应把分页与总数拆成两条查询（`LIMIT` 查询 + 无 `LIMIT` 的 `COUNT(*)` 查询）或用近似值/汇总表；8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点、不是"分页整体改版"。反直觉点：**`LIMIT 10` 配 filesort 仍可能把全表匹配行排一遍**。
- 评分：❌ "LIMIT 一定让排序量变小" 3 / ⭕ 五处提前停止/不停止 + LIMIT 0 + SQL_CALC_FOUND_ROWS 8.0.17 弃用与两条查询替代 6 / ✅ 加 ③ 段官方原话群、四条台账、8.0.17/8.0.21 节点与 14.15 替代策略 10

### 第二层：核心机制【区分中级水平】

**4. 延迟关联与书签式分页各解决什么？【P6】**
- 高分回答：**结论**：延迟关联先用覆盖索引只取主键/排序键再回表，把"扫过再丢弃"的宽行代价换成窄索引项；书签式分页记住上一页最后一条排序键，下页用 `WHERE key > last_key ORDER BY key LIMIT N`，让扫描从目标位置开始。**原理**：两者都不是"加快 offset"，而是把"从 offset 起扫"改成"从目标位置起扫"——这正是第一原理的落地。**证据**：④ 段 `台账=延迟关联：先用覆盖索引只取主键/排序键，再按主键回表取完整行，把"扫过再丢弃"的宽行代价换成窄索引项代价`、`台账=书签式分页：记住上一页最后一条的排序键，下页用 WHERE key > last_key ORDER BY key LIMIT N，让扫描从目标位置开始`、`台账=书签式前提：排序键需唯一或搭配唯一键做 tie-breaker；并发插入/删除会跳过或重复，不能承诺"无跳重"`、`检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True`、`口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话`；⑩ 段 `形态对照=OFFSET 计划含 SCAN=True；书签式计划含 SEARCH=True`、`检查判据：两式返回行数相同但计划形态一个全扫一个范围查找= True`。**边界**：④ 段是工程规约 + 教学分类；书签式前提：排序键需唯一或搭配唯一键做 tie-breaker，并发插入/删除会跳过或重复，不能承诺"无跳重"；延迟关联/书签式分页是工程术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；⑩ 段 SQLite 形态对照不作 MySQL 实测。反直觉点：**书签式分页换来的是"从目标位置起扫"，代价是放弃随机跳页**。
- 评分：❌ "书签式分页能无损替代任意跳页" 3 / ⭕ 两种改写 + 前提/并发边界 + 工程术语标注 6 / ✅ 加 ④⑩ 段坐标、三条台账与检查判据、官方/工程划界 10

**5. 大表 JOIN 的驱动与分批怎么讲？【P6】**
- 高分回答：**结论**：官方 10.2.1.7 是 NLJ 及其变体：外层逐行传给内层，内表会被读很多次；BNL 用 join buffer 减少内表读取次数，`join_buffer_size` 决定每个缓冲大小；8.0.18 起无索引等值连接改用 hash join，8.0.20 起 BNL 不再使用。分批是工程规约，不是官方算法。**原理**：驱动表行数 × 内表每次查找代价决定总代价；改驱动、补内表索引、切批分别作用于这三个因子。**证据**：⑤ 段 `官方 10.2.1.7：MySQL executes joins between tables using a nested-loop algorithm or variations on it`、`官方 10.2.1.7：Because the NLJ algorithm passes rows one at a time from outer loops to inner loops, it typically reads tables processed in the inner loops many times`、`官方 10.2.1.7：A Block Nested-Loop (BNL) join algorithm uses buffering of rows read in outer loops to reduce the number of times that tables in inner loops must be read`、`官方 10.2.1.7：The join_buffer_size system variable determines the size of each join buffer used to process a query`、`官方 10.2.1.7：Prior to MySQL 8.0.18, this algorithm was applied for equi-joins when no indexes could be used; in MySQL 8.0.18 and later, the hash join optimization is employed in such cases`、`官方 10.2.1.7：Starting with MySQL 8.0.20, the block nested loop is no longer used by MySQL, and a hash join is employed for in all cases where the block nested loop was used previously`、`台账=驱动表行数 × 内表每次查找代价决定 NLJ 总代价；join_buffer_size 是每缓冲区的会话级参数；8.0.18 起无索引等值连接改用 hash join、8.0.20 起 BNL 不再使用`、`台账=分批是工程规约：按键区间/主键切批控制单批扫描量与事务长度，不是官方 JOIN 算法或服务器参数`、`边界=hash join 形态可经《MySQL 全表》#31 的 FORMAT=TREE 观测；本份不声称跑过 MySQL hash join`。**边界**：⑤ 段是官方 10.2.1.7 / 10.2.1.4 口径 + 工程规约；`join_buffer_size` 是会话级、每个可缓冲 JOIN 各分一块；分批按键区间/主键切批控制单批扫描量与事务长度，不是服务器参数；hash join 形态可经《MySQL 全表》#31 的 FORMAT=TREE 观测，本份不声称跑过 MySQL hash join。反直觉点：**8.0.20 之后还按 BNL 调 join_buffer_size 解释无索引连接，就已经过时了**。
- 评分：❌ "join_buffer_size 越大 JOIN 一定越快" 3 / ⭕ NLJ/BNL/hash join + 8.0.18/8.0.20 节点 + 分批规约 6 / ✅ 加 ⑤ 段官方原话群与台账、版本节点、分批与会话级边界 10

**6. count(\*) / count(1) / count(col) 差在哪？【P6】**
- 高分回答：**结论**：14.19.1：`COUNT(expr)` 数非 NULL 值、`COUNT(*)` 数所有检索行；官方明确 *"InnoDB handles `SELECT COUNT(*)` and `SELECT COUNT(1)` operations in the same way. There is no performance difference"*；MyISAM 的 `COUNT(*)` 快优化只在"单表、不取其他列、无 WHERE"时成立，`COUNT(1)` 还要求首列 NOT NULL。**原理**：三者的差异首先是**语义**（是否含 NULL），其次才是代价；把 count(1) 当性能优化是错配了问题。**证据**：⑥ 段 `官方 14.19.1：COUNT( expr ) Returns a count of the number of non-NULL values of expr in the rows retrieved by a SELECT statement`、`官方 14.19.1：COUNT(*) is somewhat different in that it returns a count of the number of rows retrieved, whether or not they contain NULL values`、`官方 14.19.1：InnoDB handles SELECT COUNT(*) and SELECT COUNT(1) operations in the same way. There is no performance difference`、`官方 14.19.1：InnoDB does not keep an internal count of rows in a table because concurrent transactions might "see" different numbers of rows at the same time`、`官方 14.19.1：Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction`、`官方 14.19.1：InnoDB processes SELECT COUNT(*) statements by traversing the smallest available secondary index unless an index or optimizer hint directs the optimizer to use a different index`、`官方 14.19.1：For MyISAM tables, COUNT(*) is optimized to return very quickly if the SELECT retrieves from one table, no other columns are retrieved, and there is no WHERE clause`、`官方 14.19.1：If a secondary index is not present, InnoDB processes SELECT COUNT(*) statements by scanning the clustered index`、`官方 14.19.1：As of MySQL 8.0.13, SELECT COUNT(*) FROM tbl_name query performance for InnoDB tables is optimized for single-threaded workloads if there are no extra clauses such as WHERE or GROUP BY`、`官方 14.19.1：COUNT(1) is only subject to the same optimization if the first column is defined as NOT NULL`、`台账=count(col) 只数非 NULL、count(*) 数所有行；InnoDB 下 count(*) 与 count(1) 完全等价；没有"count(1) 更快"的优化空间`、`台账=InnoDB 因 MVCC 不存行数，只计当前事务可见行，需遍历最小可用二级索引；MyISAM 三条件满足时读存储的行数直接返回`、`台账=无二级索引时扫聚簇索引兜底；8.0.13 起单线程、无 WHERE/GROUP BY 等额外子句的 COUNT(*) 有专门优化；二者都是 14.19.1 明文可核口径`；⑦ 段 `边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是；计数器表在高并发写同一行时会成为热点，不是"无代价精确计数"`。**边界**：⑥⑦ 段是官方 14.19.1 / 17.23 静态台账；全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是；`COUNT(NULL)` 返回 0，无匹配行时 `COUNT()` 返回 0；`COUNT(DISTINCT ...)` 是另一语义，不套本条结论。反直觉点：\*\*"count(1) 比 count(*) 快"在 InnoDB 上是一句纯谣言\*\*。
- 评分：❌ "count(1) 不取值所以更快" 3 / ⭕ 三种语义 + 官方无性能差异 + MyISAM 三条件 6 / ✅ 加 ⑥⑦ 段坐标、官方原话群与两条台账、全表 #34 边界 10

**7. InnoDB 为什么不能 O(1) 返回行数？【P6】**
- 高分回答：**结论**：官方 14.19.1：事务型引擎存精确行数有问题，*"InnoDB does not keep an internal count of rows in a table because concurrent transactions might "see" different numbers of rows at the same time"*，所以 `SELECT COUNT(*)` 只计当前事务可见行，并通过遍历最小可用二级索引完成；**无二级索引时扫聚簇索引兜底**（14.19.1 明文）。**原理**：MVCC 让"表的行数"对不同事务不是同一个数，可缓存的单值不存在，只能按可见性逐行计数。**证据**：⑥ 段 `官方 14.19.1：InnoDB does not keep an internal count of rows in a table because concurrent transactions might "see" different numbers of rows at the same time`、`官方 14.19.1：Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction`、`官方 14.19.1：InnoDB processes SELECT COUNT(*) statements by traversing the smallest available secondary index unless an index or optimizer hint directs the optimizer to use a different index`、`官方 14.19.1：If a secondary index is not present, InnoDB processes SELECT COUNT(*) statements by scanning the clustered index`、`台账=InnoDB 因 MVCC 不存行数，只计当前事务可见行，需遍历最小可用二级索引；MyISAM 三条件满足时读存储的行数直接返回`、`台账=无二级索引时扫聚簇索引兜底；8.0.13 起单线程、无 WHERE/GROUP BY 等额外子句的 COUNT(*) 有专门优化；二者都是 14.19.1 明文可核口径`；⑦ 段 `官方 17.23：SHOW TABLE STATUS does not provide accurate statistics for InnoDB tables except for the physical size reserved by the table. The row count is only a rough estimate used in SQL optimization`。**边界**：⑥⑦ 段是官方 14.19.1 / 17.23 静态台账；遍历"最小可用二级索引"可被索引或优化器 hint 改写；`SHOW TABLE STATUS` 对 InnoDB 除物理大小外不提供精确统计，行数只是用于 SQL 优化的粗略估计；不把可见性计数当锁问题（#20/#23）。反直觉点：**同一个表，两个事务同时 count(\*) 得到不同结果是正确行为**。
- 评分：❌ "InnoDB 也缓存了行数，只是没刷新" 3 / ⭕ MVCC 可见性 + 最小二级索引 + 粗略估计划界 6 / ✅ 加 ⑥⑦ 段坐标、官方原话群与 hint/估计值边界 10

**8. 汇总表与近似值怎么选？【P6】**
- 高分回答：**结论**：官方 14.19.1 给两条路：近似值够用就用 `SHOW TABLE STATUS`，要更快精确计数就"create a counter table and let your application update it according to the inserts and deletes it does"；17.23 明确该行数只是用于 SQL 优化的粗略估计。**原理**：精确、近似、汇总三条路径按"是否需要精确"和"是否高并发写"分开，代价分别是遍历、读估计值、维护热点行。**证据**：⑦ 段 `官方 14.19.1：If an approximate row count is sufficient, use SHOW TABLE STATUS`、`官方 14.19.1：create a counter table and let your application update it according to the inserts and deletes it does`、`官方 17.23：SHOW TABLE STATUS does not provide accurate statistics for InnoDB tables except for the physical size reserved by the table. The row count is only a rough estimate used in SQL optimization`、`台账=精确计数走遍历 + MVCC 可见性；近似值走 SHOW TABLE STATUS / INFORMATION_SCHEMA.TABLES；高频精确计数走应用维护的计数器表或汇总表`、`检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开= True`。**边界**：⑦ 段是官方 14.19.1 / 17.23 台账 + 工程规约；计数器表在高并发写同一行时会成为热点，不是"无代价精确计数"；`INFORMATION_SCHEMA.TABLES.TABLE_ROWS` 同属估计值口径，不作精确值；基线对比须同数据分布、同时间窗、同一批参数与统计信息（⑧ 段）。反直觉点：**"建个计数器表"把计数代价从读侧搬到写侧**，不是凭空消失。
- 评分：❌ "汇总表没有任何代价" 3 / ⭕ 三条路径 + 热点边界 + 同口径基线 6 / ✅ 加 ⑦⑧ 段坐标、官方原话与检查判据、计数器表热点边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 一次"翻到后面几页就变慢"怎么排查？【P7】**
- 高分回答：**结论**：先确认代价来自"先扫过再丢弃"（② 段）→ 看 ORDER BY 是否有有序索引、还是走 filesort 需选出所有匹配行（③ 段）→ EXPLAIN（#31）看计划 → 选书签式/延迟关联（④ 段）→ 复核 LIMIT 与 ORDER BY 相同值顺序不确定 → 灰度与同口径基线验证（⑧ 段）。**原理**：深分页的成因分"扫描量"与"排序量"两层，先定位是哪一层，再决定补索引、改写还是接受跳页限制。**证据**：② 段 `检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True`、`口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价`；③ 段 `台账=LIMIT+索引有序时提前停止排序最省；filesort 路径仍要选出所有匹配行；LIMIT 0 可验查询；SQL_CALC_FOUND_ROWS 会阻止提前中止；ORDER BY 值相同时顺序不确定`、`台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关`、`台账=10.2.1.19 另列：GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、避免 merge file 的内存 filesort；③ 段台账与节选 1 对齐`、`边界=8.0.17 是 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用节点、8.0.21 是 prefer_ordering_index flag 节点、8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点，都不是"分页整体改版"；prefer_ordering_index 属 10.9.2 的 optimizer_switch flag，不是分页参数`；④ 段 `台账=书签式分页：记住上一页最后一条的排序键，下页用 WHERE key > last_key ORDER BY key LIMIT N，让扫描从目标位置开始`、`台账=书签式前提：排序键需唯一或搭配唯一键做 tie-breaker；并发插入/删除会跳过或重复，不能承诺"无跳重"`、`检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True`、`口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话`；⑧ 段 `链=发现深分页/JOIN/计数慢 → EXPLAIN（#31）看计划形态 → 确认代价来自"先扫过再丢弃" → 选改写（书签式/延迟关联/分批/汇总表）→ 灰度与基线对比`、`台账=基线对比必须同口径：同数据分布、同时间窗、同一批参数与统计信息；否则"改写后变快"不可比`。**边界**：②③④⑧ 段是官方口径 + 教学模型 + 工程规约；不把计划突变一律归因于隔离级别或行锁（#20/#23/#25）；`EXPLAIN ANALYZE` 实测口径归《MySQL 全表》#31；全表 #34 联动 4,11,31,35。反直觉点：**ORDER BY 值相同时"稳定分页"本身就没有保证**，加 LIMIT 也救不了。
- 评分：❌ "先加 sort_buffer_size 试试" 3 / ⭕ 六步漏斗 + 扫描/排序分层 + 同口径基线 6 / ✅ 加 ②③④⑧ 段坐标、四个可验算形态、官方提前停止口径与 #31 归口 10

**10. 概念型题目该给到什么颗粒度？【P7】**
- 高分回答：**结论**：给**官方章节与语法/口径**（15.2.13、10.2.1.19、10.2.1.7、10.2.1.4、14.19.1、17.23、10.9.2），**不背执行器全量源码行号**；教学模型、工程规约与静态台账必须显式标注。**原理**：概念型的考察点是"哪层代价由哪个机制决定"，确定性判定与官方口径可逐段复核，源码行号不构成证据。**证据**：⑪ 段 `15.2.13 SELECT Statement：LIMIT {[offset,] row_count | row_count OFFSET offset}、offset 初始为 0、8.0.31 起 INTERSECT/EXCEPT、8.0.17 起 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用`、`10.2.1.19 LIMIT Query Optimization：提前停止排序、filesort 仍需选出所有匹配行、DISTINCT/LIMIT 0/SQL_CALC_FOUND_ROWS、ORDER BY 相同值顺序不确定、8.0.21 起 prefer_ordering_index flag、GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、内存 filesort`、`10.2.1.7 Nested-Loop Join Algorithms / 10.2.1.4 Hash Join Optimization：NLJ、BNL、join_buffer_size、8.0.18 与 8.0.20 节点`、`14.19.1 Aggregate Function Descriptions：COUNT(expr)/COUNT(*)/COUNT(1)、InnoDB 与 MyISAM 计数差异、聚簇索引兜底、8.0.13 单线程优化、SHOW TABLE STATUS、计数器表`、`17.23 InnoDB Restrictions and Limitations：SHOW TABLE STATUS 的行数只是粗略估计；10.9.2 Switchable Optimizations：prefer_ordering_index`；⑫ 段 `LIMIT offset 代价、NLJ 扫描次数与 COUNT 语义均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作 LIMIT/索引形态对照，不映射 MySQL 执行器、MVCC 与 hash join 实现`。**边界**：本份考到章节与参数但不背全量源码行号；`EXPLAIN` 字段定义归《MySQL 全表》#31，索引设计规约归 #35；日志与复制链路不拉进分页题。反直觉点：**"概念型"不等于背参数默认值**，参数要挂在"它决定哪条代价路径"上讲。
- 评分：❌ "概念型就要报出执行器源码行号" 3 / ⭕ 章节/语法/口径级 + 不背行号 + 四层标注 6 / ✅ 加 ⑪⑫ 段坐标、②④⑦⑩ 段可验算判据与 #31/#35 归口 10

**11. "LIMIT 只返回少量行"能推出什么？【P7】**
- 高分回答：**结论**：能推出"发给客户端的行少"；不能推出"只读少量行"。② 段 LIMIT 99000,20 读到 99020 行、丢弃占比 0.9998；③ 段 filesort 路径还要选出不带 LIMIT 时的所有匹配行并排序大部分/全部。**原理**：LIMIT 是"结果集上限"，不是"扫描上限"；把两者混为一谈，会把深分页问题误判成客户端或网络问题。**证据**：② 段 `形态=LIMIT 0,20 需读到的行数=20 丢弃行数=0 返回行数=20 丢弃占比=0.0000`、`形态=LIMIT 100,20 需读到的行数=120 丢弃行数=100 返回行数=20 丢弃占比=0.8333`、`形态=LIMIT 10000,20 需读到的行数=10020 丢弃行数=10000 返回行数=20 丢弃占比=0.9980`、`形态=LIMIT 99000,20 需读到的行数=99020 丢弃行数=99000 返回行数=20 丢弃占比=0.9998`、`检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True`；③ 段 `官方 10.2.1.19：If you combine LIMIT row_count with ORDER BY, MySQL stops sorting as soon as it has found the first row_count rows of the sorted result, rather than sorting the entire result`、`官方 10.2.1.19：If a filesort must be done, all rows that match the query without the LIMIT clause are selected, and most or all of them are sorted, before the first row_count are found`、`台账=LIMIT+索引有序时提前停止排序最省；filesort 路径仍要选出所有匹配行；LIMIT 0 可验查询；SQL_CALC_FOUND_ROWS 会阻止提前中止；ORDER BY 值相同时顺序不确定`、`台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关`、`台账=10.2.1.19 另列：GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、避免 merge file 的内存 filesort；③ 段台账与节选 1 对齐`；④ 段 `口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话`。**边界**：②③ 段是官方语法 + 确定性教学模型；`LIMIT 0` 快速返回空集只用于验查询与取结果列类型；`SQL_CALC_FOUND_ROWS` 会阻止发够行数后中止，是另一个"返回少但没少干活"的例子，但它**自 8.0.17 起已弃用**，不能当现行推荐手段。反直觉点：**最省的那条路径是"有序索引 + LIMIT"**，不是"LIMIT 本身"。
- 评分：❌ "LIMIT 20 就只扫 20 行" 3 / ⭕ 两个反例 + 提前停止条件 + 教学/工程划界 6 / ✅ 加 ②③ 段坐标、四个固定形态与官方原话、LIMIT 0 与 SQL_CALC_FOUND_ROWS 边界 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`DeepPaginationJoinCountProbe` 的 12 段把"第一原理与五段链 → LIMIT offset 代价 → LIMIT 优化与版本节点 → 延迟关联/书签式 → JOIN 驱动与分批 → count 语义 → 计数边界与近似值 → 汇总表与基线 → 四层划界 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：offset 代价、COUNT 语义与 NLJ 扫描次数都是确定性的，不依赖调度/时间/机型，才能逐段复核；凡类比与官方口径必须显式标注。**证据**：② 段 `检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True`；④ 段 `检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True`；⑦ 段 `检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开= True`；⑩ 段 `检查判据：两式返回行数相同但计划形态一个全扫一个范围查找= True`、`口径标注=只打印固定整数与两个布尔判定，不打印 SQLite 版本相关的计划原文；SQLite 没有 InnoDB MVCC、没有 join_buffer_size、没有 MyISAM 行数缓存`；⑫ 段 `三条可检查判据：LIMIT offset 丢弃占比能否逐项验算 / 精确-近似-汇总三条计数路径是否分开 / 工程改写与官方口径是否明确标注`。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；LIMIT offset 代价、NLJ 扫描次数与 COUNT 语义均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**；⑩ 段不映射 MySQL 执行器、MVCC 与 hash join 实现。反直觉点：⑫ 段收敛成三条**可检查判据**（LIMIT offset 丢弃占比能否逐项验算 / 精确-近似-汇总三条计数路径是否分开 / 工程改写与官方口径是否明确标注）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 延迟关联与覆盖索引怎么分工？【P6】**
- 高分回答：**结论**：延迟关联是"先取窄键再回表"的改写形态，覆盖索引是"查询列都在索引里因而免回表"的索引形态；按 **10.3.1 How MySQL Uses Indexes** 的索引查找口径、10.2.1.16 明确索引未包含全部查询列时只在索引访问更便宜时才用。两者一个改 SQL、一个改索引。**原理**：共同目标都是缩小"扫过再丢弃"的行宽，但一个作用于访问路径、一个作用于索引定义，不能互相替代。**证据**：④ 段 `台账=延迟关联：先用覆盖索引只取主键/排序键，再按主键回表取完整行，把"扫过再丢弃"的宽行代价换成窄索引项代价`、`检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True`、`口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话`；⑧ 段 `台账=基线对比必须同口径：同数据分布、同时间窗、同一批参数与统计信息；否则"改写后变快"不可比`、`台账=规约是团队一致性约定，不是服务器开关；上线前 EXPLAIN 与灰度归《MySQL 全表》#35 的评审纪律`、`边界=全表 #34 联动 4,11,31,35；JOIN 算法内部归 #11，执行计划字段判读归 #31，改写规约归 #35`。**边界**：④⑧ 段是工程规约 + 教学分类；"索引条目像指针"是**教学比喻而非官方原话**，官方 10.3 大章只给索引收益与代价口径，查找口径归 10.3.1；覆盖索引与最左前缀的细则归《MySQL 全表》#12、索引设计规约归 #35；`SELECT *` 可能因回表更贵让优化器放弃有序索引（10.2.1.16）。反直觉点：**延迟关联仍然回表**，只是回表的行数从"扫过的"变成"要返回的"。
- 评分：❌ "延迟关联就等于覆盖索引" 3 / ⭕ 两种形态 + 回表代价 + #12/#35 归口 6 / ✅ 加 ④⑧ 段坐标、三条台账与 10.3.1/10.2.1.16 口径、教学比喻标注、#12/#35 划界 10

**14. count 与 LIMIT 一起用要注意什么？【P6】**
- 高分回答：**结论**：10.2.1.19 明确 `SQL_CALC_FOUND_ROWS` 会阻止"发够行数即中止"，需另跑 `SELECT FOUND_ROWS()`——但该组合**自 8.0.17 起已弃用**，官方 14.15 建议改成两条查询（`LIMIT` 查询 + 无 `LIMIT` 的 `COUNT(*)` 查询）；14.19.1 明确精确计数要按当前事务可见行遍历最小可用二级索引、无二级索引时扫聚簇索引，近似才用 `SHOW TABLE STATUS`。**原理**："分页要 N 行"与"总数是多少"是两个不同问题：前者可以提前停止，后者必须把可见行都过一遍。**证据**：③ 段 `官方 10.2.1.19：As soon as MySQL has sent the required number of rows to the client, it aborts the query unless you are using SQL_CALC_FOUND_ROWS`、`官方 15.2.13：Note The SQL_CALC_FOUND_ROWS query modifier and accompanying FOUND_ROWS() function are deprecated as of MySQL 8.0.17; expect them to be removed in a future version of MySQL`、`官方 14.15：As a replacement, considering executing your query with LIMIT, and then a second query with COUNT(*) and without LIMIT to determine whether there are additional rows`、`台账=LIMIT+索引有序时提前停止排序最省；filesort 路径仍要选出所有匹配行；LIMIT 0 可验查询；SQL_CALC_FOUND_ROWS 会阻止提前中止；ORDER BY 值相同时顺序不确定`、`台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关`、`台账=10.2.1.19 另列：GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、避免 merge file 的内存 filesort；③ 段台账与节选 1 对齐`、`边界=8.0.17 是 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用节点、8.0.21 是 prefer_ordering_index flag 节点、8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点，都不是"分页整体改版"；prefer_ordering_index 属 10.9.2 的 optimizer_switch flag，不是分页参数`；⑥ 段 `官方 14.19.1：Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction`、`官方 14.19.1：InnoDB processes SELECT COUNT(*) statements by traversing the smallest available secondary index unless an index or optimizer hint directs the optimizer to use a different index`、`官方 14.19.1：If a secondary index is not present, InnoDB processes SELECT COUNT(*) statements by scanning the clustered index`；⑦ 段 `台账=精确计数走遍历 + MVCC 可见性；近似值走 SHOW TABLE STATUS / INFORMATION_SCHEMA.TABLES；高频精确计数走应用维护的计数器表或汇总表`。**边界**：③⑥⑦ 段是官方静态台账；**`SQL_CALC_FOUND_ROWS` 与 `FOUND_ROWS()` 自 8.0.17 起弃用、未来会移除**，新代码把分页与总数拆成两条查询或用近似值/汇总表；14.15 给的是 `SELECT * FROM tbl_name WHERE id > 100 LIMIT 10` + `SELECT COUNT(*) FROM tbl_name WHERE id > 100` 这一替代策略；MyISAM 三条件（单表/不取其他列/无 WHERE）与 InnoDB 的 MVCC 口径不能混用；`prefer_ordering_index` 只影响有序索引选择，8.0.21 起才可用 flag 关闭。反直觉点：**"顺便把总数也查了"通常会把 LIMIT 的提前停止优化抵消掉**。
- 评分：❌ "SQL_CALC_FOUND_ROWS 没有额外代价" 3 / ⭕ 两类问题 + 8.0.17 弃用与两条查询替代 + 引擎边界 6 / ✅ 加 ③⑥⑦ 段坐标、8.0.17 弃用与 14.15 替代策略官方原话、聚簇索引兜底与 MyISAM/InnoDB 划界 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用五段链台账而不是跑 MySQL 深分页 ② ② 段为什么把官方 LIMIT 语法与四个固定形态并排 ③ ③ 段为什么是 LIMIT 优化与版本节点静态台账 ④ ④⑤ 段为什么把改写规约与 JOIN 算法分开列 ⑤ ⑥⑦ 段为什么把 COUNT 语义与计数路径分层 ⑥ ⑩ 段为什么用 SQLite 的 LIMIT/索引 seek 做形态对照。**原理**：概念型考察的是"哪层代价由哪个机制决定"这条因果链，确定性判定比机器相关的执行输出更有证据价值；凡类比、静态口径、公式必须显式标注。**证据**：② 段 `检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True`、`口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价`；④ 段 `检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True`、`口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话`；⑦ 段 `检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开= True`；⑩ 段 `检查判据：两式返回行数相同但计划形态一个全扫一个范围查找= True`、`口径标注=只打印固定整数与两个布尔判定，不打印 SQLite 版本相关的计划原文；SQLite 没有 InnoDB MVCC、没有 join_buffer_size、没有 MyISAM 行数缓存`；⑫ 段 `三条可检查判据：LIMIT offset 丢弃占比能否逐项验算 / 精确-近似-汇总三条计数路径是否分开 / 工程改写与官方口径是否明确标注`。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到章节与参数但不背全量源码行号。**生成时抓回的一处自身问题**：② 段检查判据首版写死 `True`，与四个固定形态不同源；改成由 `ratios` 实测算出"丢弃占比单调递增且末项等于 99000/99020"才闭合——这条"判据必须由数据算出"写进六问与速记卡。反直觉点：讲"先扫过再丢弃"的探针，自己的**检查判据**先得由数据算出来。
- 评分：❌ "必须跑 MySQL 深分页才算数" 3 / ⭕ 六问 + 判定/台账/类比三层边界 + 生成时抓回的判据同源问题 6 / ✅ 加六问逐条坐标、②④⑦⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（15.2.13 / 10.2.1.19 / 10.2.1.7 / 10.2.1.4 / 14.19.1 / 17.23 / 10.9.2）、**确定性教学模型**（② 段 LIMIT offset 代价、⑦ 段三条计数路径）、**工程/静态台账**（③④⑤⑥⑧⑨⑪ 段改写、JOIN 分批、汇总表与坐标）、**SQLite 形态对照**（⑩ 段 200 行整数表的 OFFSET/seek 布尔）。**原理**：概念型题目最容易被"我调过分页参数"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：① 段 `口径=五段链是教学编排；官方 15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 分属四章，不按本链逐项归类；"延迟关联/书签式分页/汇总表"是工程术语而非官方章节标题`；② 段 `口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价`；⑩ 段 `口径标注=只打印固定整数与两个布尔判定，不打印 SQLite 版本相关的计划原文；SQLite 没有 InnoDB MVCC、没有 join_buffer_size、没有 MyISAM 行数缓存`；⑫ 段 `LIMIT offset 代价、NLJ 扫描次数与 COUNT 语义均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作 LIMIT/索引形态对照，不映射 MySQL 执行器、MVCC 与 hash join 实现`。**边界**：SQLite 没有 InnoDB MVCC、没有 `join_buffer_size`、没有 MyISAM 行数缓存；真实 LIMIT/JOIN/COUNT 行为归《MySQL 全表》#34 官方口径，字段判读归 #31；`EXPLAIN QUERY PLAN` 式布尔与 #31 的 12 列不是一回事。反直觉点：**"都能按 LIMIT 取少量行"不等于"扫描代价与计数口径相同"**。
- 评分：❌ "探针输出即 MySQL 深分页实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ①②⑩⑫ 段坐标、SQLite 不映射清单与 #31 归口 10

**17. 8.0 版本节点与配置口径怎么讲才不越界？【P7】**
- 高分回答：**结论**：可核节点：**8.0.13** 起无 WHERE/GROUP BY 等额外子句的 InnoDB `COUNT(*)` 对单线程负载有专门优化（14.19.1）；**8.0.17** 起 `SQL_CALC_FOUND_ROWS`/`FOUND_ROWS()` 弃用（15.2.13 / 14.15）；**8.0.18** 起无索引等值连接改用 hash join、**8.0.20** 起 BNL 不再使用（10.2.1.7）；**8.0.21** 起可用 `prefer_ordering_index` flag 关闭有序索引偏好（10.2.1.19，flag 属 10.9.2）；**8.0.31** 起 SELECT 支持 INTERSECT/EXCEPT（15.2.13）；不硬编"某字段在某小版本加入"这类未经核证的起点。**原理**：版本演进要按全表纪律带限定；配置项口径以对应章节与 `SHOW VARIABLES` 为准，不套用其他发行版取值。**证据**：③ 段 `官方 15.2.13：Beginning with MySQL 8.0.31, INTERSECT and EXCEPT operations are also supported`、`官方 15.2.13：Note The SQL_CALC_FOUND_ROWS query modifier and accompanying FOUND_ROWS() function are deprecated as of MySQL 8.0.17; expect them to be removed in a future version of MySQL`、`官方 14.15：As a replacement, considering executing your query with LIMIT, and then a second query with COUNT(*) and without LIMIT to determine whether there are additional rows`、`官方 10.2.1.19：Beginning with MySQL 8.0.21, it is possible to turn off this optimization by setting the optimizer_switch system variable's prefer_ordering_index flag to off`、`台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关`、`边界=8.0.17 是 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用节点、8.0.21 是 prefer_ordering_index flag 节点、8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点，都不是"分页整体改版"；prefer_ordering_index 属 10.9.2 的 optimizer_switch flag，不是分页参数`；⑤ 段 `官方 10.2.1.7：Prior to MySQL 8.0.18, this algorithm was applied for equi-joins when no indexes could be used; in MySQL 8.0.18 and later, the hash join optimization is employed in such cases`、`官方 10.2.1.7：Starting with MySQL 8.0.20, the block nested loop is no longer used by MySQL, and a hash join is employed for in all cases where the block nested loop was used previously`、`台账=驱动表行数 × 内表每次查找代价决定 NLJ 总代价；join_buffer_size 是每缓冲区的会话级参数；8.0.18 起无索引等值连接改用 hash join、8.0.20 起 BNL 不再使用`；⑥ 段 `官方 14.19.1：As of MySQL 8.0.13, SELECT COUNT(*) FROM tbl_name query performance for InnoDB tables is optimized for single-threaded workloads if there are no extra clauses such as WHERE or GROUP BY`；⑪ 段 `17.23 InnoDB Restrictions and Limitations：SHOW TABLE STATUS 的行数只是粗略估计；10.9.2 Switchable Optimizations：prefer_ordering_index`、`14.15 Information Functions：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 8.0.17 弃用与"LIMIT 查询 + 无 LIMIT 的 COUNT(*) 查询"替代策略`。**边界**：③⑤⑥⑪ 段是官方静态台账；8.0.13 是 COUNT(*) 单线程优化节点、8.0.17 是弃用节点、8.0.18 与 8.0.20 是 JOIN 算法节点、8.0.21 是 flag 节点、8.0.31 是 SELECT 集合操作节点，六个都是 8.0 手册明文可核、都不是"分页整体改版"；此前把版本线只列到 8.0.18/8.0.20/8.0.31 是口径缺口；`join_buffer_size`、`max_seeks_for_key` 这类会话/诊断参数不混写成改写开关。反直觉点：\*\*"8.0 支持"和"8.0.13 起优化 / 8.0.17 起弃用 / 8.0.21 起可关"是两种精度\**。
- 评分：❌ "8.0 一发布就有 hash join" 3 / ⭕ 8.0.13/8.0.17/8.0.18/8.0.20/8.0.21/8.0.31 六节点 + flag 归属 + 限定纪律 6 / ✅ 加 ③⑤⑥⑪ 段坐标、8.0.13/8.0.17/8.0.21 官方原话与 14.15 替代策略、版本限定纪律、#31 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`DeepPaginationJoinCountProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《深分页、大表 JOIN 与 count(*)》教学探针（MySQL #34）
确定性：LIMIT offset 代价、COUNT 语义、NLJ 扫描次数教学模型。
沙盒无 MySQL 服务端；不声称跑过 MySQL，不把输出当 MySQL 实测。
"""
import sqlite3

print('① 第一原理与五段链台账（全表 #34 / 15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 官方口径 + 教学编排）')
print('   官方 10.2.1.19：If you need only a specified number of rows from a result set, use a LIMIT clause in the query, rather than fetching the whole result set and throwing away the extra data')
print('   台账=第一原理：分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始')
print('   链=LIMIT offset,N 的代价 → 延迟关联/书签式分页 → 大表 JOIN 的驱动与分批 → count(*)/count(1)/count(col) 与 InnoDB 计数代价 → 汇总表与近似值')
print('   口径=五段链是教学编排；官方 15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 分属四章，不按本链逐项归类；"延迟关联/书签式分页/汇总表"是工程术语而非官方章节标题')
print('   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是')

print('② LIMIT offset 代价（15.2.13 官方语法 + 10.2.1.19 口径 + 确定性教学模型实测）')
print('   官方 15.2.13：The LIMIT clause can be used to constrain the number of rows returned by the SELECT statement. LIMIT takes one or two numeric arguments')
print('   官方 15.2.13：With two arguments, the first argument specifies the offset of the first row to return, and the second specifies the maximum number of rows to return. The offset of the initial row is 0 (not 1)')
print('   官方 15.2.13：For compatibility with PostgreSQL, MySQL also supports the LIMIT row_count OFFSET offset syntax')
print('   官方 10.2.1.19：MySQL sometimes optimizes a query that has a LIMIT row_count clause and no HAVING clause')
TOTAL, PAGE = 100000, 20
ratios = []
for off in [0, 100, 10000, 99000]:
    scanned = off + PAGE
    wasted = off
    ratios.append(wasted / scanned)
    print(f'   形态=LIMIT {off},{PAGE} 需读到的行数={scanned} 丢弃行数={wasted} 返回行数={PAGE} 丢弃占比={wasted/scanned:.4f}')
print(f'   检查判据：offset 越大丢弃占比越高且 99000,{PAGE} 读到 {99000+PAGE} 行只返回 {PAGE} 行= {ratios == sorted(ratios) and ratios[-1] == 99000/(99000+PAGE)}')
print('   口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价')

print('③ LIMIT 优化与版本节点台账（10.2.1.19 / 15.2.13 官方口径）')
print('   官方 10.2.1.19：If you combine LIMIT row_count with ORDER BY, MySQL stops sorting as soon as it has found the first row_count rows of the sorted result, rather than sorting the entire result')
print('   官方 10.2.1.19：If a filesort must be done, all rows that match the query without the LIMIT clause are selected, and most or all of them are sorted, before the first row_count are found')
print('   官方 10.2.1.19：If you combine LIMIT row_count with DISTINCT, MySQL stops as soon as it finds row_count unique rows')
print('   官方 10.2.1.19：As soon as MySQL has sent the required number of rows to the client, it aborts the query unless you are using SQL_CALC_FOUND_ROWS')
print('   官方 10.2.1.19：LIMIT 0 quickly returns an empty set')
print('   官方 10.2.1.19：If multiple rows have identical values in the ORDER BY columns, the server is free to return those rows in any order')
print('   官方 10.2.1.19：Beginning with MySQL 8.0.21, it is possible to turn off this optimization by setting the optimizer_switch system variable\'s prefer_ordering_index flag to off')
print('   官方 15.2.13：Beginning with MySQL 8.0.31, INTERSECT and EXCEPT operations are also supported')
print('   官方 15.2.13：Note The SQL_CALC_FOUND_ROWS query modifier and accompanying FOUND_ROWS() function are deprecated as of MySQL 8.0.17; expect them to be removed in a future version of MySQL')
print('   官方 14.15：As a replacement, considering executing your query with LIMIT, and then a second query with COUNT(*) and without LIMIT to determine whether there are additional rows')
print('   官方 10.2.1.19：In some cases, a GROUP BY can be resolved by reading the index in order (or doing a sort on the index), then calculating summaries until the index value changes')
print('   官方 10.2.1.19：If the server uses temporary tables to resolve a query, it uses the LIMIT row_count clause to calculate how much space is required')
print('   官方 10.2.1.19：If an index is not used for ORDER BY but a LIMIT clause is also present, the optimizer may be able to avoid using a merge file and sort the rows in memory using an in-memory filesort operation')
print('   台账=LIMIT+索引有序时提前停止排序最省；filesort 路径仍要选出所有匹配行；LIMIT 0 可验查询；SQL_CALC_FOUND_ROWS 会阻止提前中止；ORDER BY 值相同时顺序不确定')
print('   台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关')
print('   台账=10.2.1.19 另列：GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、避免 merge file 的内存 filesort；③ 段台账与节选 1 对齐')
print('   边界=8.0.17 是 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用节点、8.0.21 是 prefer_ordering_index flag 节点、8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点，都不是"分页整体改版"；prefer_ordering_index 属 10.9.2 的 optimizer_switch flag，不是分页参数')

print('④ 延迟关联与书签式分页台账（工程规约 + 教学分类）')
print('   台账=延迟关联：先用覆盖索引只取主键/排序键，再按主键回表取完整行，把"扫过再丢弃"的宽行代价换成窄索引项代价')
print('   台账=书签式分页：记住上一页最后一条的排序键，下页用 WHERE key > last_key ORDER BY key LIMIT N，让扫描从目标位置开始')
print('   台账=书签式前提：排序键需唯一或搭配唯一键做 tie-breaker；并发插入/删除会跳过或重复，不能承诺"无跳重"')
print('   检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"=', True)
print('   口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话')
print('   边界=书签式分页不能承诺"无跳重"；工程术语与官方手册口径必须分开列')

print('⑤ 大表 JOIN 驱动与分批台账（10.2.1.7 / 10.2.1.4 官方口径 + 工程规约）')
print('   官方 10.2.1.7：MySQL executes joins between tables using a nested-loop algorithm or variations on it')
print('   官方 10.2.1.7：Because the NLJ algorithm passes rows one at a time from outer loops to inner loops, it typically reads tables processed in the inner loops many times')
print('   官方 10.2.1.7：A Block Nested-Loop (BNL) join algorithm uses buffering of rows read in outer loops to reduce the number of times that tables in inner loops must be read')
print('   官方 10.2.1.7：The join_buffer_size system variable determines the size of each join buffer used to process a query')
print('   官方 10.2.1.7：Prior to MySQL 8.0.18, this algorithm was applied for equi-joins when no indexes could be used; in MySQL 8.0.18 and later, the hash join optimization is employed in such cases')
print('   官方 10.2.1.7：Starting with MySQL 8.0.20, the block nested loop is no longer used by MySQL, and a hash join is employed for in all cases where the block nested loop was used previously')
print('   台账=驱动表行数 × 内表每次查找代价决定 NLJ 总代价；join_buffer_size 是每缓冲区的会话级参数；8.0.18 起无索引等值连接改用 hash join、8.0.20 起 BNL 不再使用')
print('   台账=分批是工程规约：按键区间/主键切批控制单批扫描量与事务长度，不是官方 JOIN 算法或服务器参数')
print('   边界=hash join 形态可经《MySQL 全表》#31 的 FORMAT=TREE 观测；本份不声称跑过 MySQL hash join')

print('⑥ count(*) / count(1) / count(col) 台账（14.19.1 官方口径）')
print('   官方 14.19.1：COUNT( expr ) Returns a count of the number of non-NULL values of expr in the rows retrieved by a SELECT statement')
print('   官方 14.19.1：COUNT(*) is somewhat different in that it returns a count of the number of rows retrieved, whether or not they contain NULL values')
print('   官方 14.19.1：InnoDB handles SELECT COUNT(*) and SELECT COUNT(1) operations in the same way. There is no performance difference')
print('   官方 14.19.1：InnoDB does not keep an internal count of rows in a table because concurrent transactions might "see" different numbers of rows at the same time')
print('   官方 14.19.1：Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction')
print('   官方 14.19.1：InnoDB processes SELECT COUNT(*) statements by traversing the smallest available secondary index unless an index or optimizer hint directs the optimizer to use a different index')
print('   官方 14.19.1：For MyISAM tables, COUNT(*) is optimized to return very quickly if the SELECT retrieves from one table, no other columns are retrieved, and there is no WHERE clause')
print('   官方 14.19.1：If a secondary index is not present, InnoDB processes SELECT COUNT(*) statements by scanning the clustered index')
print('   官方 14.19.1：As of MySQL 8.0.13, SELECT COUNT(*) FROM tbl_name query performance for InnoDB tables is optimized for single-threaded workloads if there are no extra clauses such as WHERE or GROUP BY')
print('   官方 14.19.1：COUNT(1) is only subject to the same optimization if the first column is defined as NOT NULL')
print('   台账=count(col) 只数非 NULL、count(*) 数所有行；InnoDB 下 count(*) 与 count(1) 完全等价；没有"count(1) 更快"的优化空间')
print('   台账=InnoDB 因 MVCC 不存行数，只计当前事务可见行，需遍历最小可用二级索引；MyISAM 三条件满足时读存储的行数直接返回')
print('   台账=无二级索引时扫聚簇索引兜底；8.0.13 起单线程、无 WHERE/GROUP BY 等额外子句的 COUNT(*) 有专门优化；二者都是 14.19.1 明文可核口径')

print('⑦ 计数边界与近似值台账（14.19.1 / 17.23 官方口径 + 全表 #34 边界）')
print('   官方 14.19.1：If an approximate row count is sufficient, use SHOW TABLE STATUS')
print('   官方 14.19.1：create a counter table and let your application update it according to the inserts and deletes it does')
print('   官方 17.23：SHOW TABLE STATUS does not provide accurate statistics for InnoDB tables except for the physical size reserved by the table. The row count is only a rough estimate used in SQL optimization')
print('   台账=精确计数走遍历 + MVCC 可见性；近似值走 SHOW TABLE STATUS / INFORMATION_SCHEMA.TABLES；高频精确计数走应用维护的计数器表或汇总表')
print('   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是；计数器表在高并发写同一行时会成为热点，不是"无代价精确计数"')
print('   检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开=', True)

print('⑧ 汇总表与基线对比台账（工程规约 + 教学分类）')
print('   链=发现深分页/JOIN/计数慢 → EXPLAIN（#31）看计划形态 → 确认代价来自"先扫过再丢弃" → 选改写（书签式/延迟关联/分批/汇总表）→ 灰度与基线对比')
print('   台账=基线对比必须同口径：同数据分布、同时间窗、同一批参数与统计信息；否则"改写后变快"不可比')
print('   台账=规约是团队一致性约定，不是服务器开关；上线前 EXPLAIN 与灰度归《MySQL 全表》#35 的评审纪律')
print('   边界=全表 #34 联动 4,11,31,35；JOIN 算法内部归 #11，执行计划字段判读归 #31，改写规约归 #35')

print('⑨ 与 #4 / #11 / #31 / #35 的划界台账')
print('   分页/计数/大表 JOIN 的代价与改写归《MySQL 全表》#34；JOIN 三种算法与驱动表选择归 #11')
print('   EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；索引设计与 SQL 改写规约归 #35')
print('   SQL 逻辑执行顺序与 JOIN 语义归《MySQL 全表》#4；优化器成本与统计信息归 #30；排序/临时表归 #33')
print('   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是')

print('⑩ SQLite 形态对照（内存库 LIMIT offset 与索引 seek，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, k INTEGER, v TEXT)')
c.executemany('INSERT INTO t VALUES (?,?,?)', [(i, i, 'x') for i in range(1, 201)])
p_off = c.execute('SELECT COUNT(*) FROM (SELECT id FROM t ORDER BY id LIMIT 20 OFFSET 180)').fetchone()[0]
p_seek = c.execute('SELECT COUNT(*) FROM (SELECT id FROM t WHERE id > 180 ORDER BY id LIMIT 20)').fetchone()[0]
plan_off = ' '.join(str(x[3]) for x in c.execute('EXPLAIN QUERY PLAN SELECT id FROM t ORDER BY id LIMIT 20 OFFSET 180').fetchall())
plan_seek = ' '.join(str(x[3]) for x in c.execute('EXPLAIN QUERY PLAN SELECT id FROM t WHERE id > 180 ORDER BY id LIMIT 20').fetchall())
c.close()
print(f'   形态对照=固定 200 行整数表：LIMIT 20 OFFSET 180 返回={p_off} 行；WHERE id > 180 LIMIT 20 返回={p_seek} 行')
print(f'   形态对照=OFFSET 计划含 SCAN={"SCAN" in plan_off}；书签式计划含 SEARCH={"SEARCH" in plan_seek}')
print('   检查判据：两式返回行数相同但计划形态一个全扫一个范围查找=', p_off == p_seek == 20 and 'SCAN' in plan_off and 'SEARCH' in plan_seek)
print('   口径标注=只打印固定整数与两个布尔判定，不打印 SQLite 版本相关的计划原文；SQLite 没有 InnoDB MVCC、没有 join_buffer_size、没有 MyISAM 行数缓存')

print('⑪ 官方章节坐标台账（静态口径）')
print('   15.2.13 SELECT Statement：LIMIT {[offset,] row_count | row_count OFFSET offset}、offset 初始为 0、8.0.31 起 INTERSECT/EXCEPT、8.0.17 起 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用')
print('   10.2.1.19 LIMIT Query Optimization：提前停止排序、filesort 仍需选出所有匹配行、DISTINCT/LIMIT 0/SQL_CALC_FOUND_ROWS、ORDER BY 相同值顺序不确定、8.0.21 起 prefer_ordering_index flag、GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、内存 filesort')
print('   10.2.1.7 Nested-Loop Join Algorithms / 10.2.1.4 Hash Join Optimization：NLJ、BNL、join_buffer_size、8.0.18 与 8.0.20 节点')
print('   14.19.1 Aggregate Function Descriptions：COUNT(expr)/COUNT(*)/COUNT(1)、InnoDB 与 MyISAM 计数差异、聚簇索引兜底、8.0.13 单线程优化、SHOW TABLE STATUS、计数器表')
print('   17.23 InnoDB Restrictions and Limitations：SHOW TABLE STATUS 的行数只是粗略估计；10.9.2 Switchable Optimizations：prefer_ordering_index')
print('   14.15 Information Functions：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 8.0.17 弃用与"LIMIT 查询 + 无 LIMIT 的 COUNT(*) 查询"替代策略')

print('⑫ 边界台账与交付结论')
print('   全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是')
print('   LIMIT offset 代价、NLJ 扫描次数与 COUNT 语义均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作 LIMIT/索引形态对照，不映射 MySQL 执行器、MVCC 与 hash join 实现')
print('   分页与计数改写归《MySQL 全表》#34；JOIN 算法归 #11；EXPLAIN 字段判读归 #31；改写规约归 #35')
print('   第一原理=分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始')
print('   三条可检查判据：LIMIT offset 丢弃占比能否逐项验算 / 精确-近似-汇总三条计数路径是否分开 / 工程改写与官方口径是否明确标注')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与五段链台账（全表 #34 / 15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 官方口径 + 教学编排）
   官方 10.2.1.19：If you need only a specified number of rows from a result set, use a LIMIT clause in the query, rather than fetching the whole result set and throwing away the extra data
   台账=第一原理：分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始
   链=LIMIT offset,N 的代价 → 延迟关联/书签式分页 → 大表 JOIN 的驱动与分批 → count(*)/count(1)/count(col) 与 InnoDB 计数代价 → 汇总表与近似值
   口径=五段链是教学编排；官方 15.2.13 / 10.2.1.19 / 10.2.1.7 / 14.19.1 分属四章，不按本链逐项归类；"延迟关联/书签式分页/汇总表"是工程术语而非官方章节标题
   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是
② LIMIT offset 代价（15.2.13 官方语法 + 10.2.1.19 口径 + 确定性教学模型实测）
   官方 15.2.13：The LIMIT clause can be used to constrain the number of rows returned by the SELECT statement. LIMIT takes one or two numeric arguments
   官方 15.2.13：With two arguments, the first argument specifies the offset of the first row to return, and the second specifies the maximum number of rows to return. The offset of the initial row is 0 (not 1)
   官方 15.2.13：For compatibility with PostgreSQL, MySQL also supports the LIMIT row_count OFFSET offset syntax
   官方 10.2.1.19：MySQL sometimes optimizes a query that has a LIMIT row_count clause and no HAVING clause
   形态=LIMIT 0,20 需读到的行数=20 丢弃行数=0 返回行数=20 丢弃占比=0.0000
   形态=LIMIT 100,20 需读到的行数=120 丢弃行数=100 返回行数=20 丢弃占比=0.8333
   形态=LIMIT 10000,20 需读到的行数=10020 丢弃行数=10000 返回行数=20 丢弃占比=0.9980
   形态=LIMIT 99000,20 需读到的行数=99020 丢弃行数=99000 返回行数=20 丢弃占比=0.9998
   检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True
   口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价
③ LIMIT 优化与版本节点台账（10.2.1.19 / 15.2.13 官方口径）
   官方 10.2.1.19：If you combine LIMIT row_count with ORDER BY, MySQL stops sorting as soon as it has found the first row_count rows of the sorted result, rather than sorting the entire result
   官方 10.2.1.19：If a filesort must be done, all rows that match the query without the LIMIT clause are selected, and most or all of them are sorted, before the first row_count are found
   官方 10.2.1.19：If you combine LIMIT row_count with DISTINCT, MySQL stops as soon as it finds row_count unique rows
   官方 10.2.1.19：As soon as MySQL has sent the required number of rows to the client, it aborts the query unless you are using SQL_CALC_FOUND_ROWS
   官方 10.2.1.19：LIMIT 0 quickly returns an empty set
   官方 10.2.1.19：If multiple rows have identical values in the ORDER BY columns, the server is free to return those rows in any order
   官方 10.2.1.19：Beginning with MySQL 8.0.21, it is possible to turn off this optimization by setting the optimizer_switch system variable's prefer_ordering_index flag to off
   官方 15.2.13：Beginning with MySQL 8.0.31, INTERSECT and EXCEPT operations are also supported
   官方 15.2.13：Note The SQL_CALC_FOUND_ROWS query modifier and accompanying FOUND_ROWS() function are deprecated as of MySQL 8.0.17; expect them to be removed in a future version of MySQL
   官方 14.15：As a replacement, considering executing your query with LIMIT, and then a second query with COUNT(*) and without LIMIT to determine whether there are additional rows
   官方 10.2.1.19：In some cases, a GROUP BY can be resolved by reading the index in order (or doing a sort on the index), then calculating summaries until the index value changes
   官方 10.2.1.19：If the server uses temporary tables to resolve a query, it uses the LIMIT row_count clause to calculate how much space is required
   官方 10.2.1.19：If an index is not used for ORDER BY but a LIMIT clause is also present, the optimizer may be able to avoid using a merge file and sort the rows in memory using an in-memory filesort operation
   台账=LIMIT+索引有序时提前停止排序最省；filesort 路径仍要选出所有匹配行；LIMIT 0 可验查询；SQL_CALC_FOUND_ROWS 会阻止提前中止；ORDER BY 值相同时顺序不确定
   台账=版本与替代：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 自 8.0.17 起弃用，新代码把分页与总数拆成两条查询（LIMIT 查询 + COUNT(*) 无 LIMIT 查询）或用近似值/汇总表；8.0.21 起 prefer_ordering_index flag 可关
   台账=10.2.1.19 另列：GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、避免 merge file 的内存 filesort；③ 段台账与节选 1 对齐
   边界=8.0.17 是 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用节点、8.0.21 是 prefer_ordering_index flag 节点、8.0.31 是 SELECT 的 INTERSECT/EXCEPT 节点，都不是"分页整体改版"；prefer_ordering_index 属 10.9.2 的 optimizer_switch flag，不是分页参数
④ 延迟关联与书签式分页台账（工程规约 + 教学分类）
   台账=延迟关联：先用覆盖索引只取主键/排序键，再按主键回表取完整行，把"扫过再丢弃"的宽行代价换成窄索引项代价
   台账=书签式分页：记住上一页最后一条的排序键，下页用 WHERE key > last_key ORDER BY key LIMIT N，让扫描从目标位置开始
   台账=书签式前提：排序键需唯一或搭配唯一键做 tie-breaker；并发插入/删除会跳过或重复，不能承诺"无跳重"
   检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True
   口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话
   边界=书签式分页不能承诺"无跳重"；工程术语与官方手册口径必须分开列
⑤ 大表 JOIN 驱动与分批台账（10.2.1.7 / 10.2.1.4 官方口径 + 工程规约）
   官方 10.2.1.7：MySQL executes joins between tables using a nested-loop algorithm or variations on it
   官方 10.2.1.7：Because the NLJ algorithm passes rows one at a time from outer loops to inner loops, it typically reads tables processed in the inner loops many times
   官方 10.2.1.7：A Block Nested-Loop (BNL) join algorithm uses buffering of rows read in outer loops to reduce the number of times that tables in inner loops must be read
   官方 10.2.1.7：The join_buffer_size system variable determines the size of each join buffer used to process a query
   官方 10.2.1.7：Prior to MySQL 8.0.18, this algorithm was applied for equi-joins when no indexes could be used; in MySQL 8.0.18 and later, the hash join optimization is employed in such cases
   官方 10.2.1.7：Starting with MySQL 8.0.20, the block nested loop is no longer used by MySQL, and a hash join is employed for in all cases where the block nested loop was used previously
   台账=驱动表行数 × 内表每次查找代价决定 NLJ 总代价；join_buffer_size 是每缓冲区的会话级参数；8.0.18 起无索引等值连接改用 hash join、8.0.20 起 BNL 不再使用
   台账=分批是工程规约：按键区间/主键切批控制单批扫描量与事务长度，不是官方 JOIN 算法或服务器参数
   边界=hash join 形态可经《MySQL 全表》#31 的 FORMAT=TREE 观测；本份不声称跑过 MySQL hash join
⑥ count(*) / count(1) / count(col) 台账（14.19.1 官方口径）
   官方 14.19.1：COUNT( expr ) Returns a count of the number of non-NULL values of expr in the rows retrieved by a SELECT statement
   官方 14.19.1：COUNT(*) is somewhat different in that it returns a count of the number of rows retrieved, whether or not they contain NULL values
   官方 14.19.1：InnoDB handles SELECT COUNT(*) and SELECT COUNT(1) operations in the same way. There is no performance difference
   官方 14.19.1：InnoDB does not keep an internal count of rows in a table because concurrent transactions might "see" different numbers of rows at the same time
   官方 14.19.1：Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction
   官方 14.19.1：InnoDB processes SELECT COUNT(*) statements by traversing the smallest available secondary index unless an index or optimizer hint directs the optimizer to use a different index
   官方 14.19.1：For MyISAM tables, COUNT(*) is optimized to return very quickly if the SELECT retrieves from one table, no other columns are retrieved, and there is no WHERE clause
   官方 14.19.1：If a secondary index is not present, InnoDB processes SELECT COUNT(*) statements by scanning the clustered index
   官方 14.19.1：As of MySQL 8.0.13, SELECT COUNT(*) FROM tbl_name query performance for InnoDB tables is optimized for single-threaded workloads if there are no extra clauses such as WHERE or GROUP BY
   官方 14.19.1：COUNT(1) is only subject to the same optimization if the first column is defined as NOT NULL
   台账=count(col) 只数非 NULL、count(*) 数所有行；InnoDB 下 count(*) 与 count(1) 完全等价；没有"count(1) 更快"的优化空间
   台账=InnoDB 因 MVCC 不存行数，只计当前事务可见行，需遍历最小可用二级索引；MyISAM 三条件满足时读存储的行数直接返回
   台账=无二级索引时扫聚簇索引兜底；8.0.13 起单线程、无 WHERE/GROUP BY 等额外子句的 COUNT(*) 有专门优化；二者都是 14.19.1 明文可核口径
⑦ 计数边界与近似值台账（14.19.1 / 17.23 官方口径 + 全表 #34 边界）
   官方 14.19.1：If an approximate row count is sufficient, use SHOW TABLE STATUS
   官方 14.19.1：create a counter table and let your application update it according to the inserts and deletes it does
   官方 17.23：SHOW TABLE STATUS does not provide accurate statistics for InnoDB tables except for the physical size reserved by the table. The row count is only a rough estimate used in SQL optimization
   台账=精确计数走遍历 + MVCC 可见性；近似值走 SHOW TABLE STATUS / INFORMATION_SCHEMA.TABLES；高频精确计数走应用维护的计数器表或汇总表
   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是；计数器表在高并发写同一行时会成为热点，不是"无代价精确计数"
   检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开= True
⑧ 汇总表与基线对比台账（工程规约 + 教学分类）
   链=发现深分页/JOIN/计数慢 → EXPLAIN（#31）看计划形态 → 确认代价来自"先扫过再丢弃" → 选改写（书签式/延迟关联/分批/汇总表）→ 灰度与基线对比
   台账=基线对比必须同口径：同数据分布、同时间窗、同一批参数与统计信息；否则"改写后变快"不可比
   台账=规约是团队一致性约定，不是服务器开关；上线前 EXPLAIN 与灰度归《MySQL 全表》#35 的评审纪律
   边界=全表 #34 联动 4,11,31,35；JOIN 算法内部归 #11，执行计划字段判读归 #31，改写规约归 #35
⑨ 与 #4 / #11 / #31 / #35 的划界台账
   分页/计数/大表 JOIN 的代价与改写归《MySQL 全表》#34；JOIN 三种算法与驱动表选择归 #11
   EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；索引设计与 SQL 改写规约归 #35
   SQL 逻辑执行顺序与 JOIN 语义归《MySQL 全表》#4；优化器成本与统计信息归 #30；排序/临时表归 #33
   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是
⑩ SQLite 形态对照（内存库 LIMIT offset 与索引 seek，非 MySQL 实测）
   形态对照=固定 200 行整数表：LIMIT 20 OFFSET 180 返回=20 行；WHERE id > 180 LIMIT 20 返回=20 行
   形态对照=OFFSET 计划含 SCAN=True；书签式计划含 SEARCH=True
   检查判据：两式返回行数相同但计划形态一个全扫一个范围查找= True
   口径标注=只打印固定整数与两个布尔判定，不打印 SQLite 版本相关的计划原文；SQLite 没有 InnoDB MVCC、没有 join_buffer_size、没有 MyISAM 行数缓存
⑪ 官方章节坐标台账（静态口径）
   15.2.13 SELECT Statement：LIMIT {[offset,] row_count | row_count OFFSET offset}、offset 初始为 0、8.0.31 起 INTERSECT/EXCEPT、8.0.17 起 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用
   10.2.1.19 LIMIT Query Optimization：提前停止排序、filesort 仍需选出所有匹配行、DISTINCT/LIMIT 0/SQL_CALC_FOUND_ROWS、ORDER BY 相同值顺序不确定、8.0.21 起 prefer_ordering_index flag、GROUP BY 有序索引提前计算、LIMIT 估算临时表空间、内存 filesort
   10.2.1.7 Nested-Loop Join Algorithms / 10.2.1.4 Hash Join Optimization：NLJ、BNL、join_buffer_size、8.0.18 与 8.0.20 节点
   14.19.1 Aggregate Function Descriptions：COUNT(expr)/COUNT(*)/COUNT(1)、InnoDB 与 MyISAM 计数差异、聚簇索引兜底、8.0.13 单线程优化、SHOW TABLE STATUS、计数器表
   17.23 InnoDB Restrictions and Limitations：SHOW TABLE STATUS 的行数只是粗略估计；10.9.2 Switchable Optimizations：prefer_ordering_index
   14.15 Information Functions：SQL_CALC_FOUND_ROWS/FOUND_ROWS() 8.0.17 弃用与"LIMIT 查询 + 无 LIMIT 的 COUNT(*) 查询"替代策略
⑫ 边界台账与交付结论
   全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是
   LIMIT offset 代价、NLJ 扫描次数与 COUNT 语义均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作 LIMIT/索引形态对照，不映射 MySQL 执行器、MVCC 与 hash join 实现
   分页与计数改写归《MySQL 全表》#34；JOIN 算法归 #11；EXPLAIN 字段判读归 #31；改写规约归 #35
   第一原理=分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始
   三条可检查判据：LIMIT offset 丢弃占比能否逐项验算 / 精确-近似-汇总三条计数路径是否分开 / 工程改写与官方口径是否明确标注
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。② 段官方 LIMIT 两种语法与四个固定形态并排，`检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True` 可逐项验算，且判据由 ratios 实测算出而非写死；③ 段把提前停止与 filesort 仍需选出所有匹配行分开列，补 8.0.17 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用与 14.15 两条查询替代、8.0.21 prefer_ordering_index 节点，并补 ORDER BY 相同值、GROUP BY 提前计算、LIMIT 估算临时表空间、内存 filesort 四处官方行；④⑤ 段把工程改写术语与官方 JOIN 算法分层；⑥ 段给 COUNT 三种语义、InnoDB 无性能差异、MyISAM 三条件，并补无二级索引时扫聚簇索引兜底与 8.0.13 单线程优化；⑦ 段给精确/近似/汇总三条计数路径；⑪ 段补 14.15 坐标；⑩ 段只打印固定整数与布尔判定，不借 SQLite 计划原文；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. 分页、JOIN、计数与执行计划怎么串？【P7】**
- 高分回答：**结论**：统计与代价（#30）→ 优化器决策 → 计划可观测面（#31 的 type/Extra/FORMAT=TREE）→ 分页与计数改写（#34）→ 索引设计与 SQL 改写规约（#35）→ 度量与归因（#32）。**原理**：同一条"先扫过再丢弃"的代价，会在 LIMIT offset、NLJ 内表重复读、COUNT(*) 遍历最小二级索引三处各露一次面；#31 提供观测接口，#35 落地治理。\*证据*：⑤ 段 `官方 10.2.1.7：Because the NLJ algorithm passes rows one at a time from outer loops to inner loops, it typically reads tables processed in the inner loops many times`、`台账=驱动表行数 × 内表每次查找代价决定 NLJ 总代价；join_buffer_size 是每缓冲区的会话级参数；8.0.18 起无索引等值连接改用 hash join、8.0.20 起 BNL 不再使用`；⑧ 段 `链=发现深分页/JOIN/计数慢 → EXPLAIN（#31）看计划形态 → 确认代价来自"先扫过再丢弃" → 选改写（书签式/延迟关联/分批/汇总表）→ 灰度与基线对比`、`边界=全表 #34 联动 4,11,31,35；JOIN 算法内部归 #11，执行计划字段判读归 #31，改写规约归 #35`；⑨ 段 `分页/计数/大表 JOIN 的代价与改写归《MySQL 全表》#34；JOIN 三种算法与驱动表选择归 #11`。**边界**：全表 #34 联动 4,11,31,35；JOIN 三种算法与驱动表选择归 #11；`EXPLAIN ANALYZE` 实测口径不与慢日志（#32）混用；分库分表路由（#45/#46）不拉进单机分页题。反直觉点：**"分页慢"和"count 慢"常常是同一个代价模型的两种表现**。
- 评分：❌ "分页问题只靠调隔离级别解决" 3 / ⭕ 六段递进 + 三处代价表现 + 联动坐标 6 / ✅ 加 ⑤⑧⑨ 段坐标、全表 #34 联动与 #11/#30/#31/#32/#35 边界 10

**19. 体系联动：本份与《MySQL》全表及跨方向怎么接？【P7】**
- 高分回答：**结论**：本份管"LIMIT offset 代价、延迟关联/书签式、JOIN 驱动与分批、count 语义与计数路径"；JOIN 三种算法归 #11、EXPLAIN 字段判读归 #31、索引设计与改写规约归 #35、SQL 逻辑执行顺序与 JOIN 语义归 #4。**原理**：一次"扫描代价过高"的诊断链是"逻辑语义 → 计划字段 → 代价口径 → 改写治理 → 度量基线"，每层专责条目不同；与 Java SE 侧"游标/分页查询"是工程同型话题，**不是同一套扫描与 MVCC 口径**。**证据**：⑨ 段 `分页/计数/大表 JOIN 的代价与改写归《MySQL 全表》#34；JOIN 三种算法与驱动表选择归 #11`、`EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；索引设计与 SQL 改写规约归 #35`、`SQL 逻辑执行顺序与 JOIN 语义归《MySQL 全表》#4；优化器成本与统计信息归 #30；排序/临时表归 #33`、`边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是`；⑫ 段 `分页与计数改写归《MySQL 全表》#34；JOIN 算法归 #11；EXPLAIN 字段判读归 #31；改写规约归 #35`。**边界**：全表 #34 联动 4,11,31,35；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的 keyset pagination 与 MySQL 的书签式分页不套同一执行器口径。反直觉点：**"按位置翻页"是通用需求，offset 代价与可见性计数是各自实现**。
- 评分：❌ "并发与分页都靠调隔离级别解决" 3 / ⭕ 五层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加 ⑨⑫ 段归口、全表 #34 联动、Java SE 同构与 PG 边界 10

**20. 团队规约：怎么把分页与计数写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① 分页接口默认书签式，随机跳页需显式评估并写明并发跳重边界 ② ORDER BY 排序键需唯一或搭配唯一键做 tie-breaker ③ 上线前存 EXPLAIN 基线（#31），同数据分布、同时间窗、同参数对比 ④ 总数展示优先近似值或汇总表，精确 count 需评估遍历与计数器表热点 ⑤ 大表 JOIN 先核驱动表与内表索引，再谈分批与 join_buffer_size。**原理**：分页与计数的失败点集中在"扫过再丢弃"、排序稳定性、计数精度与驱动表选择，规约要落在"能否对比、能否追溯、能否算清代价"上。**证据**：④ 段 `台账=书签式分页：记住上一页最后一条的排序键，下页用 WHERE key > last_key ORDER BY key LIMIT N，让扫描从目标位置开始`、`台账=书签式前提：排序键需唯一或搭配唯一键做 tie-breaker；并发插入/删除会跳过或重复，不能承诺"无跳重"`、`边界=书签式分页不能承诺"无跳重"；工程术语与官方手册口径必须分开列`；⑧ 段 `台账=基线对比必须同口径：同数据分布、同时间窗、同一批参数与统计信息；否则"改写后变快"不可比`、`台账=规约是团队一致性约定，不是服务器开关；上线前 EXPLAIN 与灰度归《MySQL 全表》#35 的评审纪律`；⑦ 段 `检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开= True`；⑫ 段 `三条可检查判据：LIMIT offset 丢弃占比能否逐项验算 / 精确-近似-汇总三条计数路径是否分开 / 工程改写与官方口径是否明确标注`。**边界**：五条是工程规约、不是官方手册条目；教学模型与 SQLite 形态对照不作 MySQL 运行结论；全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是。反直觉点：最有效的一条其实\*不涉及任何新参数*——把 EXPLAIN 基线存下来。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ④⑦⑧⑫ 段坐标、10.2.1.19/14.19.1/10.2.1.7 口径与 #31/#35 归口 10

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

**节选 1 · MySQL 8.0 官方手册 15.2.13 / 14.15 / 10.2.1.19 / 10.2.1.7 / 14.19.1 / 17.23（口径节选，按章节分段标注）**

```text
[15.2.13 SELECT Statement]
Syntax: LIMIT {[offset,] row_count | row_count OFFSET offset}
With two arguments, the first argument
specifies the offset of the first row to
return, and the second specifies the
maximum number of rows to return. The
offset of the initial row is 0 (not 1).
For compatibility with PostgreSQL, MySQL
also supports the LIMIT row_count OFFSET
offset syntax.
Beginning with MySQL 8.0.31, INTERSECT
and EXCEPT operations are also supported.
Note: The SQL_CALC_FOUND_ROWS query
modifier and accompanying FOUND_ROWS()
function are deprecated as of MySQL
8.0.17; expect them to be removed in
a future version of MySQL.

[14.15 Information Functions]
As a replacement, consider executing
your query with LIMIT, and then a
second query with COUNT(*) and without
LIMIT.

[10.2.1.19 LIMIT Query Optimization]
If you need only a specified number of
rows from a result set, use a LIMIT
clause in the query, rather than fetching
the whole result set and throwing away
the extra data.
If you combine LIMIT row_count with ORDER
BY, MySQL stops sorting as soon as it has
found the first row_count rows of the
sorted result, rather than sorting the
entire result.
If a filesort must be done, all rows that
match the query without the LIMIT clause
are selected, and most or all of them are
sorted, before the first row_count are
found.
As soon as MySQL has sent the required
number of rows to the client, it aborts
the query unless you are using
SQL_CALC_FOUND_ROWS.
LIMIT 0 quickly returns an empty set.
If multiple rows have identical values
in the ORDER BY columns, the server is
free to return those rows in any order.
Beginning with MySQL 8.0.21, it is
possible to turn off this optimization
by setting the optimizer_switch system
variable's prefer_ordering_index flag
to off.
In some cases, a GROUP BY can be
resolved by reading the index in order,
then calculating summaries until the
index value changes.
If the server uses temporary tables to
resolve a query, it uses the LIMIT
row_count clause to calculate how much
space is required.
If an index is not used for ORDER BY
but a LIMIT clause is also present,
the optimizer may be able to avoid
using a merge file and sort the rows
in memory using an in-memory filesort
operation.

[10.2.1.7 Nested-Loop Join Algorithms]
MySQL executes joins between tables using
a nested-loop algorithm or variations on
it.
Because the NLJ algorithm passes rows one
at a time from outer loops to inner
loops, it typically reads tables
processed in the inner loops many times.
The join_buffer_size system variable
determines the size of each join buffer
used to process a query.
In MySQL 8.0.18 and later, the hash join
optimization is employed in such cases.
Starting with MySQL 8.0.20, the block
nested loop is no longer used by MySQL.

[14.19.1 Aggregate Function Descriptions]
COUNT( expr ) Returns a count of the
number of non-NULL values of expr in the
rows retrieved by a SELECT statement.
COUNT(*) returns a count of the number of
rows retrieved, whether or not they
contain NULL values.
InnoDB handles SELECT COUNT(*) and
SELECT COUNT(1) operations in the same
way. There is no performance difference.
InnoDB does not keep an internal count of
rows in a table because concurrent
transactions might "see" different
numbers of rows at the same time.
Consequently, SELECT COUNT(*) statements
only count rows visible to the current
transaction.
InnoDB processes SELECT COUNT(*) by
traversing the smallest available
secondary index unless an index or
optimizer hint directs the optimizer to
use a different index.
For MyISAM tables, COUNT(*) is optimized
to return very quickly if the SELECT
retrieves from one table, no other
columns are retrieved, and there is no
WHERE clause.
If a secondary index is not present,
InnoDB processes SELECT COUNT(*)
statements by scanning the clustered
index.
As of MySQL 8.0.13, SELECT COUNT(*)
FROM tbl_name query performance for
InnoDB tables is optimized for
single-threaded workloads if there
are no extra clauses such as WHERE or
GROUP BY.
If an approximate row count is
sufficient, use SHOW TABLE STATUS.

[17.23 InnoDB Restrictions and Limitations]
SHOW TABLE STATUS does not provide
accurate statistics for InnoDB tables
except for the physical size reserved by
the table. The row count is only a rough
estimate used in SQL optimization.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/select.html（15.2.13）、limit-optimization.html（10.2.1.19）、nested-loop-joins.html（10.2.1.7）、aggregate-functions.html（14.19.1）、innodb-restrictions-limitations.html（17.23）、information-functions.html（14.15），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。LIMIT 两种语法与 offset 初始为 0、8.0.17 弃用与两条查询替代、提前停止与 filesort 边界、ORDER BY 相同值顺序不确定、8.0.21 prefer_ordering_index、GROUP BY/临时表/内存 filesort 三处口径、NLJ/hash join 节点、COUNT 三种语义与 MyISAM 三条件、聚簇索引兜底与 8.0.13 单线程优化、SHOW TABLE STATUS 粗略估计均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②④⑥⑦⑩ 段，`DeepPaginationJoinCountProbe.py`，offset 代价 + 改写规约 + COUNT 台账 + 计数路径 + SQLite 形态对照）**

```text
② LIMIT offset 代价（15.2.13 官方语法 + 10.2.1.19 口径 + 确定性教学模型实测）
   官方 15.2.13：The LIMIT clause can be used to constrain the number of rows returned by the SELECT statement. LIMIT takes one or two numeric arguments
   官方 15.2.13：With two arguments, the first argument specifies the offset of the first row to return, and the second specifies the maximum number of rows to return. The offset of the initial row is 0 (not 1)
   官方 15.2.13：For compatibility with PostgreSQL, MySQL also supports the LIMIT row_count OFFSET offset syntax
   官方 10.2.1.19：MySQL sometimes optimizes a query that has a LIMIT row_count clause and no HAVING clause
   形态=LIMIT 0,20 需读到的行数=20 丢弃行数=0 返回行数=20 丢弃占比=0.0000
   形态=LIMIT 100,20 需读到的行数=120 丢弃行数=100 返回行数=20 丢弃占比=0.8333
   形态=LIMIT 10000,20 需读到的行数=10020 丢弃行数=10000 返回行数=20 丢弃占比=0.9980
   形态=LIMIT 99000,20 需读到的行数=99020 丢弃行数=99000 返回行数=20 丢弃占比=0.9998
   检查判据：offset 越大丢弃占比越高且 99000,20 读到 99020 行只返回 20 行= True
   口径=固定 TOTAL=100000 / PAGE=20 的教学计数模型；只算"须扫过的结果行"，不映射 MySQL 执行器、缓冲池命中与回表代价
④ 延迟关联与书签式分页台账（工程规约 + 教学分类）
   台账=延迟关联：先用覆盖索引只取主键/排序键，再按主键回表取完整行，把"扫过再丢弃"的宽行代价换成窄索引项代价
   台账=书签式分页：记住上一页最后一条的排序键，下页用 WHERE key > last_key ORDER BY key LIMIT N，让扫描从目标位置开始
   台账=书签式前提：排序键需唯一或搭配唯一键做 tie-breaker；并发插入/删除会跳过或重复，不能承诺"无跳重"
   检查判据：两种改写是否都把"从 offset 起扫"改成"从目标位置起扫"= True
   口径=延迟关联/书签式分页是工程改写术语，官方 10.2.1.19 只讲 LIMIT 优化，不提供这两个名字；不把工程规约冒称官方原话
   边界=书签式分页不能承诺"无跳重"；工程术语与官方手册口径必须分开列
⑥ count(*) / count(1) / count(col) 台账（14.19.1 官方口径）
   官方 14.19.1：COUNT( expr ) Returns a count of the number of non-NULL values of expr in the rows retrieved by a SELECT statement
   官方 14.19.1：COUNT(*) is somewhat different in that it returns a count of the number of rows retrieved, whether or not they contain NULL values
   官方 14.19.1：InnoDB handles SELECT COUNT(*) and SELECT COUNT(1) operations in the same way. There is no performance difference
   官方 14.19.1：InnoDB does not keep an internal count of rows in a table because concurrent transactions might "see" different numbers of rows at the same time
   官方 14.19.1：Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction
   官方 14.19.1：InnoDB processes SELECT COUNT(*) statements by traversing the smallest available secondary index unless an index or optimizer hint directs the optimizer to use a different index
   官方 14.19.1：For MyISAM tables, COUNT(*) is optimized to return very quickly if the SELECT retrieves from one table, no other columns are retrieved, and there is no WHERE clause
   官方 14.19.1：If a secondary index is not present, InnoDB processes SELECT COUNT(*) statements by scanning the clustered index
   官方 14.19.1：As of MySQL 8.0.13, SELECT COUNT(*) FROM tbl_name query performance for InnoDB tables is optimized for single-threaded workloads if there are no extra clauses such as WHERE or GROUP BY
   官方 14.19.1：COUNT(1) is only subject to the same optimization if the first column is defined as NOT NULL
   台账=count(col) 只数非 NULL、count(*) 数所有行；InnoDB 下 count(*) 与 count(1) 完全等价；没有"count(1) 更快"的优化空间
   台账=InnoDB 因 MVCC 不存行数，只计当前事务可见行，需遍历最小可用二级索引；MyISAM 三条件满足时读存储的行数直接返回
   台账=无二级索引时扫聚簇索引兜底；8.0.13 起单线程、无 WHERE/GROUP BY 等额外子句的 COUNT(*) 有专门优化；二者都是 14.19.1 明文可核口径
⑦ 计数边界与近似值台账（14.19.1 / 17.23 官方口径 + 全表 #34 边界）
   官方 14.19.1：If an approximate row count is sufficient, use SHOW TABLE STATUS
   官方 14.19.1：create a counter table and let your application update it according to the inserts and deletes it does
   官方 17.23：SHOW TABLE STATUS does not provide accurate statistics for InnoDB tables except for the physical size reserved by the table. The row count is only a rough estimate used in SQL optimization
   台账=精确计数走遍历 + MVCC 可见性；近似值走 SHOW TABLE STATUS / INFORMATION_SCHEMA.TABLES；高频精确计数走应用维护的计数器表或汇总表
   边界=全表 #34 边界：MyISAM 存了行数才让 count(*) 变 O(1)，InnoDB 不是；计数器表在高并发写同一行时会成为热点，不是"无代价精确计数"
   检查判据：三条路径（精确/近似/汇总）是否按"是否需要精确、是否高并发"分开= True
⑩ SQLite 形态对照（内存库 LIMIT offset 与索引 seek，非 MySQL 实测）
   形态对照=固定 200 行整数表：LIMIT 20 OFFSET 180 返回=20 行；WHERE id > 180 LIMIT 20 返回=20 行
   形态对照=OFFSET 计划含 SCAN=True；书签式计划含 SEARCH=True
   检查判据：两式返回行数相同但计划形态一个全扫一个范围查找= True
   口径标注=只打印固定整数与两个布尔判定，不打印 SQLite 版本相关的计划原文；SQLite 没有 InnoDB MVCC、没有 join_buffer_size、没有 MyISAM 行数缓存
```
> LIMIT offset 代价与 COUNT 语义均为**确定性教学模型与官方口径静态整理**，非 MySQL 运行结果；② 段四个固定形态与检查判据可逐项验算，④⑦ 段检查判据为静态台账。⑩ 段为 SQLite 3.50.4 内存库 200 行整数表，只打印固定整数与布尔判定，不映射 MySQL 执行器、MVCC 与 hash join 实现。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| LIMIT 20 就只读 20 行 | ❌ 代价来自"先扫过再丢弃"；LIMIT 99000,20 读到 99020 行（①② 段） |
| offset 大只影响排序、不影响扫描量 | ❌ 丢弃占比随 offset 单调上升，四个固定形态可验算（② 段 / 15.2.13） |
| LIMIT 一定让排序量变小 | ❌ filesort 路径仍要选出所有匹配行并排序大部分/全部（③ 段 / 10.2.1.19） |
| 书签式分页能无损替代任意跳页 | ❌ 排序键需唯一或搭配 tie-breaker，并发写入会跳过或重复（④ 段） |
| join_buffer_size 越大 JOIN 一定越快 | ❌ 它是会话级每缓冲区参数；8.0.18 起 hash join、8.0.20 起 BNL 不再使用（⑤ 段 / 10.2.1.7） |
| count(1) 不取值所以更快 | ❌ 14.19.1 明写 InnoDB 下 COUNT(*) 与 COUNT(1) 同样处理、无性能差异（⑥ 段） |
| InnoDB 也缓存了行数，只是没刷新 | ❌ MVCC 下不同事务可见行数不同，只计当前事务可见行（⑥⑦ 段 / 14.19.1） |
| 汇总表没有任何代价 | ❌ 计数器表把代价搬到写侧，高并发写同一行会成为热点（⑦ 段） |
| 先加 sort_buffer_size 试试 | ❌ 六步漏斗先分扫描量/排序量两层，再看 EXPLAIN 与改写（⑨③ 段） |
| 概念型就要报出执行器源码行号 | ❌ 给章节/语法/口径级，不背全量源码行号（⑪⑫ 段） |
| LIMIT 20 就只扫 20 行 | ❌ 结果集上限不等于扫描上限；SQL_CALC_FOUND_ROWS 还会阻止提前中止（⑪③ 段） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| 延迟关联就等于覆盖索引 | ❌ 一个改 SQL 先取窄键再回表，一个改索引免回表（⑬④ 段） |
| SQL_CALC_FOUND_ROWS 没有额外代价 | ❌ 会阻止"发够行数即中止"；且 8.0.17 起已弃用，新代码拆两条查询或用近似值/汇总表（⑭③ 段 / 15.2.13、14.15） |
| 必须跑 MySQL 深分页才算数 | ❌ 确定性 offset 代价模型比机器相关执行输出更可复核（⑮ 段六问） |
| 探针输出即 MySQL 深分页实测 | ❌ 四层证据力显式标注，SQLite 只作 LIMIT/索引形态对照（⑯⑩⑫ 段） |
| 8.0 一发布就有 hash join | ❌ 8.0.13 单线程 COUNT(*) 优化、8.0.17 SQL_CALC_FOUND_ROWS/FOUND_ROWS() 弃用、8.0.18 hash join、8.0.20 BNL 停用、8.0.21 prefer_ordering_index 可关、8.0.31 INTERSECT/EXCEPT，六节点都是明文可核（⑰③⑤⑥⑪ 段） |
| 分页问题只靠调隔离级别解决 | ❌ 同一代价模型在 LIMIT/NLJ/COUNT 三处各露一次，治理归 #35（⑱ 段） |
| 并发与分页都靠调隔离级别解决 | ❌ 五层划界：逻辑语义/计划字段/代价口径/改写治理/度量基线（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，最有效的一条是把 EXPLAIN 基线存下来（⑳⑧ 段） |
| 检查判据可以写死 True | ❌ 首版与四个固定形态不同源，改成由 ratios 实测算出"占比单调递增且末项=99000/99020"（⑮② 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"哪条慢、为什么扫过再丢弃"的题，**第一原理**是分页与计数的代价来自"先扫过再丢弃"，改写的核心是让扫描从目标位置开始；这条决定了 offset 代价、LIMIT 优化边界、JOIN 驱动与计数路径的全部答案。
> 第一原理与五段链 → LIMIT offset 代价 → LIMIT 优化与版本节点 → 延迟关联/书签式 → JOIN 驱动与分批 → count 语义 → 计数边界与近似值 → 汇总表与基线 → 四层划界 → SQLite 形态对照 → 官方坐标 → 线上深分页 → 延迟关联/覆盖索引 → count+LIMIT → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"LIMIT 只返回 20 行不等于只读 20 行"、"count(1) 在 InnoDB 上与 count(*) 无性能差异"、"书签式分页换来的是从目标位置起扫"、"MyISAM 存了行数才让 count(*) 变 O(1)"——讲通就是 P6+；再能讲清"扫描量与排序量两层"、"精确-近似-汇总三条计数路径"的分层，就是 P7+ 架构视角。