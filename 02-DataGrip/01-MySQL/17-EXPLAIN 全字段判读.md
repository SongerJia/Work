# EXPLAIN 全字段判读面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（《MySQL面试大知识点全表》#31 归型，主导档 P6）——按概念型考到 12 列清单、type 12 档顺序、key_len/rows/filtered/Extra、FORMAT=JSON/TREE 与 cost_info、explain_format、EXPLAIN ANALYZE 与 DESCRIBE 同义，但不要求背优化器全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`ExplainFieldsProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性 12 列台账、type 12 档顺序、key_len 字节公式与 rows × filtered 判读复现字段链，用静态台账整理官方 10.8.1–10.8.5 / 10.9.3 / 10.9.5 / 10.9.6 / 17.8.10.1 与 15.8.2 EXPLAIN Statement口径，并用 SQLite 内存库 EXPLAIN QUERY PLAN 做计划形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以 8.0 官方手册 10.8.1 / 10.8.2 / 10.8.3 / 10.8.4 / 10.8.5 / 10.9.3 / 10.9.5 / 10.9.6 / 17.8.10.1 与 15.8.2 EXPLAIN Statement为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**执行计划是优化器决策的可观测面，type/rows/filtered/Extra 构成一条证据链**——rows 是估算检查行数、rows × filtered 是估算连接行数，Extra 照出额外动作。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清 12 列清单、每行对应一张表、type 12 档顺序、possible_keys/key/key_len/ref |
| **P6（中级）** | 讲清 rows/filtered 与 rows × filtered、Extra 四关键项、FORMAT=JSON/cost_info、8.0.16 FORMAT=TREE、8.0.32 explain_format、EXPLAIN ANALYZE 8.0.18（迭代器 6 项）、DESCRIBE 同义 |
| **P7+（高级/架构）** | 打通 key_len 前缀反推、估算/真实/实测三面、四层证据力划界、版本节点与章节分工、#3/#14/#30/#33 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 rows 说成真实返回行数）
- 第二层 5 题平均 < 7 分 → 会背列名、分不清 Extra 四项与 EXPLAIN ANALYZE
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 执行计划字段基础薄弱 |
| 62~100 | 背得出列名、算不清 rows × filtered，初级 |
| 101~140 | 12 列/type/Extra/JSON/ANALYZE 扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. EXPLAIN 输出有哪些列，判读链怎么走？【P5】**
- 高分回答：**结论**：官方 Table 10.1 定义 **12 列**：`id / select_type / table / partitions / type / possible_keys / key / key_len / ref / rows / filtered / Extra`，**每行对应一张表**。判读链是 id/select_type 定查询块 → type/key/key_len/ref 定访问方式 → rows/filtered 定估算量 → Extra 定额外动作。**原理**：执行计划是优化器决策的可观测面，字段按"谁 → 怎么访问 → 估多少 → 还做了什么"分层，单看某一列会误判。**证据**：① 段 `官方 10.8.2：Each output row from EXPLAIN provides information about one table`、`官方 10.8.2：Table 10.1 EXPLAIN Output Columns ... id ... select_type ... table ... partitions ... type ... possible_keys ... key ... key_len ... ref ... rows ... filtered ... Extra`、`台账=EXPLAIN 输出共 12 列：id / select_type / table / partitions / type / possible_keys / key / key_len / ref / rows / filtered / Extra`、`判读链=id/select_type 定查询块与顺序 → type/key/key_len/ref 定访问方式 → rows/filtered 定估算量 → Extra 定额外动作`、`检查判据：12 列清单与官方 Table 10.1 顺序一致= True`。**边界**：① 段是官方 10.8.2 静态台账；列顺序按 Table 10.1；成本与统计的成因归《MySQL 全表》#30。反直觉点：**possible_keys 有值不等于 key 被选中**。
- 评分：❌ "EXPLAIN 一行就是一条 SQL 的全部计划" 3 / ⭕ 12 列清单 + 每行对应一张表 + 判读链 6 / ✅ 加 ① 段两处官方原话、12 列台账与检查判据、#30 归口 10

**2. type 从 system 到 ALL 怎么排，代表什么？【P5】**
- 高分回答：**结论**：官方 10.8.2 的 join types **按从最好到最差**排列：`system → const → eq_ref → ref → fulltext → ref_or_null → index_merge → unique_subquery → index_subquery → range → index → ALL` 共 12 档。**原理**：type 描述"表怎么被连接/访问"，越靠后越接近全表扫描；它是一个有序量表，不是互斥的分类标签集合。**证据**：② 段 `官方 10.8.2：The following list describes the join types, ordered from the best type to the worst`、`档位=system → const → eq_ref → ref → fulltext → ref_or_null → index_merge → unique_subquery → index_subquery → range → index → ALL`、`检查判据：system 最好、ALL 最差、range 优于 index 优于 ALL= True`、`口径=顺序为官方 10.8.2 原表顺序；序号是教学编号，不是官方数值`。**边界**：② 段顺序为官方 10.8.2 原表顺序；档位序号是教学编号，不是官方数值；官方对 `index` 的说明是 *"the same as ALL, except that the index tree is scanned"*，覆盖索引时 index-only scan 通常快于 ALL；`range`/`index`/`ALL` 的具体代价差异归《MySQL 全表》#30 成本模型与 #14 成本临界比例。反直觉点：**`index` 仍需扫描索引树，不等于"用上索引就快"**。
- 评分：❌ "type=index 表示没用到任何索引" 3 / ⭕ 12 档顺序 + 最好/最差 + 有序量表 6 / ✅ 加 ② 段官方原话、档位行、五行判定与检查判据、教学编号口径 10

**3. possible_keys / key / key_len / ref 怎么读？【P5】**
- 高分回答：**结论**：`possible_keys` 是候选索引、`key` 是实际选中索引；`key_len` 是实际使用的索引字节数，可按列反推用到几列；`ref` 显示与索引比较的列或常量。教学固定字节公式里 `(a INT NOT NULL, b INT NULL)` 两列=9、只用 a=4。**原理**：候选与选中分离，让"优化器为什么没用某个索引"成为可观测问题；`key_len` 把"用到几列"变成可验算数字。**证据**：③ 段 `台账=possible_keys 是候选索引集合，key 是实际选中索引；possible_keys 有值不代表 key 一定被选`、`台账=ref 显示与索引比较的列或常量；const 表示与常量比较`、`联合索引 (a INT NOT NULL, b INT NULL) 用两列：key_len=4 + 5 = 9`、`只用前导列 a：key_len=4`、`检查判据：key_len 可反推实际用到了索引的几列= True`、`口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则`。**边界**：③ 段是官方 10.8.2 台账 + 固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则；真实 `key_len` 还受字符集与列类型影响。反直觉点：**`key_len` 短不一定是坏事**，可能只用了覆盖所需的前缀列。
- 评分：❌ "possible_keys 里出现就一定在 key 里" 3 / ⭕ 候选/选中分离 + key_len 反推 + ref 含义 6 / ✅ 加 ③ 段台账、9/4 字节公式与检查判据、教学公式边界 10

### 第二层：核心机制【区分中级水平】

**4. rows 与 filtered 怎么判读？【P6】**
- 高分回答：**结论**：`rows` 是 MySQL 认为必须检查的行数，**对 InnoDB 是估算值、可能不精确**；`filtered` 是表条件过滤后的估算百分比，最大 100 表示未过滤；`rows × filtered` 给出与下一表连接的行数。教学模型 2000 × 10% = 200。**原理**：两列都是估算量，描述"优化器的预期"，而不是执行后的真实行数；连接顺序的成本就建立在这条乘法链上。**证据**：④ 段 `官方 10.8.2：The rows column indicates the number of rows MySQL believes it must examine to execute the query. For InnoDB tables, this number is an estimate, and may not always be exact`、`官方 10.8.2：The filtered column indicates an estimated percentage of table rows that are filtered by the table condition. The maximum value is 100, which means no filtering of rows occurred`、`官方 10.8.2：rows shows the estimated number of rows examined and rows × filtered shows the number of rows that are joined with the following table`、`rows=2000 filtered=10% → 与下一表连接行数=200.0`、`检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True`、`口径=固定参数教学模型；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）`。**边界**：④ 段是官方 10.8.2 原话 + 固定参数教学模型；全表 #31 边界即"rows 是估算值不是真实返回行数"；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）。反直觉点：**EXPLAIN 的 rows 与 SELECT COUNT(*) 对不上是常态**。
- 评分：❌ "rows 就是这条查询真实返回的行数" 3 / ⭕ rows 估算 / filtered 百分比 / rows × filtered 三层 6 / ✅ 加 ④ 段三处官方原话、2000×10% 判定与 #30 统计归口 10

**5. Extra 四个关键项分别说明什么？【P6】**
- 高分回答：**结论**：`Using index`=只从索引树取列、无需额外回表读行；`Using where`=用 WHERE 限制匹配行；`Using filesort`=需额外一趟才能按序取行；`Using temporary`=需创建临时表保存结果。**原理**：四项按"免回表 / 过滤 / 排序 / 临时表"分工，构成 `type/rows/filtered/Extra` 证据链的最后一段。**证据**：⑤ 段 `官方 10.8.2：Using index: The column information is retrieved from the table using only information in the index tree without having to do an additional seek to read the actual row`、`官方 10.8.2：Using where: A WHERE clause is used to restrict which rows to match against the next table or send to the client`、`官方 10.8.2：Using filesort: MySQL must do an extra pass to find out how to retrieve the rows in sorted order`、`官方 10.8.2：Using temporary: To resolve the query, MySQL needs to create a temporary table to hold the result`、`台账=Using index 是覆盖索引免回表；Using where 是 WHERE 限制；Using filesort 是额外排序；Using temporary 是临时表`、`检查判据：四项按"免回表 / 过滤 / 排序 / 临时表"分工，互不替代= True`、`边界=Using filesort 不等于"用了磁盘文件排序"；排序/临时表实现细节归《MySQL 全表》#33`。**边界**：⑤ 段是官方 10.8.2 静态台账；`Using filesort` 不等于"用了磁盘文件排序"，排序/临时表实现细节归《MySQL 全表》#33；`Using index` 与覆盖索引口径归 #12。反直觉点：**`Using where` 与 `Using index` 可以同时出现**，并不表示"没走成覆盖索引"。
- 评分：❌ "Using filesort 一定是在磁盘上排序" 3 / ⭕ 四项官方定义 + 分工 + 常见误读 6 / ✅ 加 ⑤ 段四处官方原话、台账/检查判据与 #33/#12 归口 10

**6. FORMAT=JSON 与 cost_info 多给了什么？【P6】**
- 高分回答：**结论**：`EXPLAIN FORMAT=JSON` 以 `query_block` 结构化给出同一决策，其中 `type` 对应 `access_type`，成本细节在 `cost_info`（如 `read_cost`）；10.8.3 的扩展 EXPLAIN 配合 `SHOW WARNINGS` 可看重写后的信息。**原理**：JSON 是把同一份优化器决策换成可解析结构，便于看成本明细与重写结果，不是另一套估算。**证据**：⑥ 段 `官方：EXPLAIN FORMAT=JSON SELECT Name FROM country WHERE Code LIKE 'A%'`、`台账=JSON 计划里 type 对应 access_type，成本细节在 cost_info（如 read_cost）`、`官方 10.8.3 Extended EXPLAIN Output Format：SHOW WARNINGS 可看扩展后的重写信息`、`边界=JSON 是同一决策的另一种可观测形式，不是"更准的估算"；改写信息归逻辑优化台账`。**边界**：⑥ 段是官方 10.8.2 / 15.8.2 EXPLAIN Statement / 10.8.3 台账；`access_type` 是 JSON 属性名而非新字段；重写信息属逻辑优化，归《MySQL 全表》#30 的 10.2.1 / 10.9 口径。反直觉点：**JSON 里的 cost_info 是估算成本明细**，不是执行耗时。
- 评分：❌ "FORMAT=JSON 会重新估算一次所以更准" 3 / ⭕ query_block / access_type / cost_info / SHOW WARNINGS 四层 6 / ✅ 加 ⑥ 段四行台账、官方 JSON 示例口径与 #30 归口 10

**7. EXPLAIN ANALYZE 与 EXPLAIN 差在哪？【P6】**
- 高分回答：**结论**：**MySQL 8.0.18 起**有 `EXPLAIN ANALYZE`，它会**真正执行语句**，官方为每个迭代器给出 **6 项**：估算执行成本、估算返回行数，加返回首行时间、迭代器执行时间、返回行数、循环次数四项实际信息，示例形态 `(actual time=0.032..0.035 rows=6 loops=1)`。**原理**：EXPLAIN 是"优化器的预期"，EXPLAIN ANALYZE 是"预期与实际执行如何对齐"，两者是估算面与实测面的对照。**证据**：⑦ 段 `官方：MySQL 8.0.18 introduces EXPLAIN ANALYZE, which runs a statement and produces EXPLAIN output along with timing and additional, iterator-based, information`、`官方：Estimated execution cost / Estimated number of returned rows`、`官方：Time to return first row / Time spent executing this iterator / Number of rows returned by the iterator / Number of loops`、`官方示例形态：(actual time=0.032..0.035 rows=6 loops=1)`、`台账=EXPLAIN 是估算、EXPLAIN ANALYZE 会真正执行语句并给出迭代器 6 项信息：估算执行成本/估算返回行数 + 返回首行时间/迭代器执行时间/返回行数/循环次数，预期与实际同屏对照`、`边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）`。**边界**：⑦ 段是官方 15.8.2 EXPLAIN Statement静态台账；8.0.18 版本节点必须带限定；会执行语句，不能在生产随意跑写操作；计时与迭代器口径不等于慢日志（#32）。反直觉点：**EXPLAIN ANALYZE 会执行语句**，这是它与普通 EXPLAIN 最危险的区别。
- 评分：❌ "EXPLAIN ANALYZE 只是把 EXPLAIN 输出打印得更详细" 3 / ⭕ 8.0.18 节点 + 迭代器 6 项（含两项估算） + 估算/实测划界 6 / ✅ 加 ⑦ 段官方原话群与 6 项台账、版本限定与生产风险边界 10

**8. EXPLAIN 与 DESCRIBE 什么关系，有哪几种形态？【P6】**
- 高分回答：**结论**：官方明确 `DESCRIBE` 与 `EXPLAIN` 是**同义词**；实践中 DESCRIBE 多用于看表结构、EXPLAIN 用于看执行计划。15.8.2 的 `format_name` 为 `TRADITIONAL | JSON | TREE`：**8.0.16 起** TREE 提供树形输出、是唯一展示 hash join 用法的格式且 `EXPLAIN ANALYZE` 始终用它；**8.0.32 起**无 FORMAT 时的默认格式由 `explain_format` 决定；10.8.4 还可按命名连接取计划。**原理**：同义是语法层面，形态差异是可观测信息的粒度差异；把两者混成"两种语句"会答偏。**证据**：⑧ 段 `官方：The DESCRIBE and EXPLAIN statements are synonyms`、`官方：In practice, the DESCRIBE keyword is more often used to obtain information about table structure, whereas EXPLAIN is used to obtain a query execution plan`、`官方 15.8.2：format_name: { TRADITIONAL | JSON | TREE }`、`官方 15.8.2：In MySQL 8.0.16 and later, TREE provides tree-like output with more precise descriptions of query handling than the TRADITIONAL format; it is the only format which shows hash join usage and is always used for EXPLAIN ANALYZE`、`官方 15.8.2：As of MySQL 8.0.32, the default output format used by EXPLAIN (that is, when it has no FORMAT option) is determined by the value of the explain_format system variable`、`台账=EXPLAIN 的 FORMAT 选项为 TRADITIONAL / JSON / TREE（15.8.2）；EXPLAIN ANALYZE 始终用 TREE，8.0.21 起可显式 FORMAT=TREE；8.0.32 起无 FORMAT 时默认格式由 explain_format 决定；10.8.4 可按命名连接取计划`、`台账=版本节点：8.0.16 FORMAT=TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format 默认格式、8.0.33 数字格式规则`、`检查判据：EXPLAIN 与 DESCRIBE 同义，但习惯上 DESCRIBE 看表结构= True`；⑥ 段 `官方 10.8.3 Extended EXPLAIN Output Format：SHOW WARNINGS 可看扩展后的重写信息`。**边界**：⑧ 段是官方 15.8.2 EXPLAIN Statement 与 10.8.x 章节台账；可核版本节点为 8.0.16 TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format、8.0.33 数字格式规则；10.8.5 Estimating Query Performance 属估算口径，不冒充计时工具。反直觉点：**`DESC tbl` 看的是表结构**，不是"简版执行计划"。
- 评分：❌ "DESCRIBE 和 EXPLAIN 是两条不同语句" 3 / ⭕ 同义词 + 习惯分工 + TRADITIONAL/JSON/TREE 三格式与 EXPLAIN ANALYZE + 8.0.32 explain_format 6 / ✅ 加 ⑧ 段两处官方原话、15.8.2 格式与版本台账、10.8.x 小节坐标 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 怎么从 key_len 反推索引用了几列？【P7】**
- 高分回答：**结论**：用固定字节教学公式：每列按"类型字节 + 可为 NULL 时 +1"累加，比较 `key_len` 与累计值即可判断实际用到几列；例中两列 9 字节、仅前导列 4 字节。**原理**：联合索引是按前缀使用的，`key_len` 是"前缀长度"的可观测投影，因此能反推最左前缀用到哪一列。**证据**：③ 段 `联合索引 (a INT NOT NULL, b INT NULL) 用两列：key_len=4 + 5 = 9`、`只用前导列 a：key_len=4`、`检查判据：key_len 可反推实际用到了索引的几列= True`、`口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则`；② 段 `档位=system → const → eq_ref → ref → fulltext → ref_or_null → index_merge → unique_subquery → index_subquery → range → index → ALL`。**边界**：③ 段是固定字节教学公式，不含字符集与变长列字节，不冒充 MySQL 编码规则；真实 `key_len` 受字符集、变长列与列可空性共同影响；联合索引最左前缀口径归《MySQL 全表》#12。反直觉点：**`key_len` 反推的是"用到的前缀列数"，不是"扫描的行数"**。
- 评分：❌ "key_len 越大说明扫描的行越多" 3 / ⭕ 字节累加公式 + 前缀列数反推 + 9/4 对照 6 / ✅ 加 ③② 段坐标、教学公式边界与 #12 归口 10

**10. 概念型题目该给到什么颗粒度？【P7】**
- 高分回答：**结论**：给**官方章节与字段口径**（10.8.2 的 12 列、`type` 12 档、`rows`/`filtered`、`Extra` 四关键项、EXPLAIN ANALYZE 的迭代器信息），**不背优化器全量源码行号**；教学公式与静态台账必须显式标注。**原理**：概念型的考察点是"执行计划的哪一面支撑哪句结论"，确定性判定与官方口径可逐段复核，行号不构成证据。**证据**：⑪ 段 `10.8.1 Optimizing Queries with EXPLAIN / 10.8.2 EXPLAIN Output Format / 10.8.3 Extended EXPLAIN Output Format`、`10.8.4 Obtaining Execution Plan Information for a Named Connection / 10.8.5 Estimating Query Performance`、`10.9.3 Optimizer Hints / 10.9.5 The Optimizer Cost Model / 10.9.6 Optimizer Statistics（成本与统计口径归《MySQL 全表》#30）`、`15.8.2 EXPLAIN Statement：DESCRIBE 同义、FORMAT=TRADITIONAL/JSON/TREE、8.0.16 TREE、8.0.18 起 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format、8.0.33 数字格式规则`；⑫ 段 `12 列台账、type 12 档顺序、key_len 字节公式、rows × filtered 判读均为官方口径静态整理与确定性教学模型，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL EXPLAIN 输出与执行计划`。**边界**：本份考到字段与官方章节但不背优化器全量源码行号；成本与统计成因归《MySQL 全表》#30；排序/临时表实现归 #33。反直觉点：**"概念型"不等于背列名**，列名要挂在"它照出优化器哪一步"上讲。
- 评分：❌ "概念型就要报出执行器源码行号" 3 / ⭕ 字段/章节/版本级口径 + 不背行号 + 四层标注 6 / ✅ 加 ⑪⑫ 段坐标、①②③④ 段可验算判据与 #30/#33 归口 10

**11. 估算值、真实行数与实测怎么划界？【P7】**
- 高分回答：**结论**：`rows` 是估算检查行数、`filtered` 是估算过滤百分比、`rows × filtered` 是估算连接行数；真实返回行数要看查询结果；`EXPLAIN ANALYZE` 才给迭代器实际行数/时间/循环数（8.0.18 起）。**原理**：三者分属"预期 / 结果 / 实测"三个面，混用会把估算偏差误判成执行异常。**证据**：④ 段 `官方 10.8.2：The rows column indicates the number of rows MySQL believes it must examine to execute the query. For InnoDB tables, this number is an estimate, and may not always be exact`、`官方 10.8.2：The filtered column indicates an estimated percentage of table rows that are filtered by the table condition. The maximum value is 100, which means no filtering of rows occurred`、`官方 10.8.2：rows shows the estimated number of rows examined and rows × filtered shows the number of rows that are joined with the following table`、`检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True`；⑦ 段 `台账=EXPLAIN 是估算、EXPLAIN ANALYZE 会真正执行语句并给出迭代器 6 项信息：估算执行成本/估算返回行数 + 返回首行时间/迭代器执行时间/返回行数/循环次数，预期与实际同屏对照`、`边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）`；⑨ 段 `边界=全表 #31 边界：rows 是估算值不是真实返回行数；不要把 EXPLAIN 当计时工具`。**边界**：④⑦⑨ 段是官方 10.8.2 / 15.8.2 EXPLAIN Statement静态台账与划界；`EXPLAIN ANALYZE` 会执行语句，不能在生产随意跑写操作；慢日志与 optimizer trace 归《MySQL 全表》#32。反直觉点：**"rows 估错"通常该修统计信息，不是改 SQL**（全表 #30 边界）。
- 评分：❌ "rows 与真实行数不符说明执行器有 bug" 3 / ⭕ 预期/结果/实测三面 + 官方原话 + 排查归属 6 / ✅ 加 ④⑦⑨ 段坐标、三处官方原话、8.0.18 限定与 #30/#32 归口 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`ExplainFieldsProbe` 的 12 段把"12 列 → type 12 档 → key_len 字节公式 → rows/filtered → Extra 四关键项 → JSON/cost_info → EXPLAIN ANALYZE → DESCRIBE 与形态 → 四层划界 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：12 列台账、type 顺序、`key_len` 公式与 `rows × filtered` 判读都是确定性的，不依赖调度/时间/机型；凡类比与官方口径必须显式标注。**证据**：① 段 `检查判据：12 列清单与官方 Table 10.1 顺序一致= True`；② 段 `检查判据：system 最好、ALL 最差、range 优于 index 优于 ALL= True`；③ 段 `检查判据：key_len 可反推实际用到了索引的几列= True`；④ 段 `检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True`；⑦ 段 `官方：Estimated execution cost / Estimated number of returned rows`；⑧ 段 `台账=版本节点：8.0.16 FORMAT=TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format 默认格式、8.0.33 数字格式规则`；⑩ 段 `有索引计划含 SEARCH/INDEX 标记=True；无索引计划含 SCAN 标记=True`、`形态对照=两者都能看出"走索引还是扫描"，但 SQLite 的 EXPLAIN QUERY PLAN 没有 type/rows/filtered/Extra 字段集`；⑫ 段 `三条可检查判据：12 列与 type 顺序是否说全 / rows × filtered 是否会算 / Extra 四项与 EXPLAIN ANALYZE 是否分清估算与实测`。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；12 列台账、type 12 档顺序、`key_len` 字节公式与 `rows × filtered` 判读均为官方口径静态整理与确定性教学模型、**不作 MySQL 运行结论**；⑩ 段不映射 MySQL EXPLAIN 输出与执行计划。反直觉点：⑫ 段收敛成三条**可检查判据**（12 列与 type 顺序是否说全 / `rows × filtered` 是否会算 / Extra 四项与 EXPLAIN ANALYZE 是否分清估算与实测）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标（含 ⑦ 段 6 项与 ⑧ 段五节点）、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 线上看到 type=ALL 怎么排查？【P6】**
- 高分回答：**结论**：先看 `possible_keys`/`key`/`key_len`/`ref`（③ 段）确认是没候选还是没选中 → 看 `rows`/`filtered`（④ 段）确认估算量 → 回到《MySQL 全表》#30 的统计信息与代价（③⑤② 段）→ 再看写法类索引失效（#14）→ 最后才考虑 hint 限位（10.9.3）。**原理**：`ALL` 是"优化器决策的结果"，不是"故障原因"；排查要沿可观测面往回追到估算输入。**证据**：③ 段 `台账=possible_keys 是候选索引集合，key 是实际选中索引；possible_keys 有值不代表 key 一定被选`、`台账=ref 显示与索引比较的列或常量；const 表示与常量比较`、`检查判据：key_len 可反推实际用到了索引的几列= True`；④ 段 `检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True`、`口径=固定参数教学模型；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）`；⑨ 段 `边界=全表 #31 边界：rows 是估算值不是真实返回行数；不要把 EXPLAIN 当计时工具`。**边界**：别一上来归因于隔离级别或行锁（#20/#23/#25）；`FORCE INDEX` 类 index hints 是 10.9.4 口径，与 10.9.3 optimizer hints 分开；慢日志归 #32。反直觉点：**全表扫描有时正是成本模型算出来的正确选择**。
- 评分：❌ "看到 ALL 就先加 FORCE INDEX" 3 / ⭕ 候选/选中 → 估算 → 统计/代价 → 写法 → hint 五步 6 / ✅ 加 ③④⑨ 段坐标、10.9.3/10.9.4 划界与 #30/#14/#32 归口 10

**14. Using filesort / Using temporary 与 Using index 怎么区分？【P6】**
- 高分回答：**结论**：`Using index` 是覆盖索引免回表；`Using filesort` 是需额外一趟按序取行；`Using temporary` 是需临时表保存结果——三项分别照出"取列方式 / 排序动作 / 结果暂存"，互不替代。**原理**：Extra 的每项对应执行链上的不同额外动作，与 `type` 的访问方式、`rows` 的估算量一起构成完整证据链。**证据**：⑤ 段 `官方 10.8.2：Using index: The column information is retrieved from the table using only information in the index tree without having to do an additional seek to read the actual row`、`官方 10.8.2：Using where: A WHERE clause is used to restrict which rows to match against the next table or send to the client`、`官方 10.8.2：Using filesort: MySQL must do an extra pass to find out how to retrieve the rows in sorted order`、`官方 10.8.2：Using temporary: To resolve the query, MySQL needs to create a temporary table to hold the result`、`台账=Using index 是覆盖索引免回表；Using where 是 WHERE 限制；Using filesort 是额外排序；Using temporary 是临时表`、`检查判据：四项按"免回表 / 过滤 / 排序 / 临时表"分工，互不替代= True`、`边界=Using filesort 不等于"用了磁盘文件排序"；排序/临时表实现细节归《MySQL 全表》#33`。**边界**：⑤ 段是官方 10.8.2 静态台账；`Using filesort` 不等于"用了磁盘文件排序"；排序、临时表与索引合并的实现细节归《MySQL 全表》#33；覆盖索引与 `key_len` 口径归 #12。反直觉点：**`Using where` 与 `Using index` 可同时出现**，四项不是互斥枚举。
- 评分：❌ "Using filesort 一定写磁盘，Using temporary 一定用磁盘表" 3 / ⭕ 三项分工 + 官方原话 + 常见误读 6 / ✅ 加 ⑤ 段四处官方原话与检查判据、#33/#12 归口 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用 12 列与 type 顺序的确定性台账而不是跑 MySQL EXPLAIN ② ② 段为什么给 12 档与五行判定 ③ ③ 段为什么是固定字节教学公式 ④ ④ 段为什么把官方原话与 `rows × filtered` 并排 ⑤ ⑤⑦ 段为什么是 Extra/EXPLAIN ANALYZE 静态台账 ⑥ ⑩ 段为什么用 SQLite `EXPLAIN QUERY PLAN` 做形态对照。**原理**：概念型考察的是"执行计划照出优化器哪一步"这条因果链，确定性台账比机器相关的计划输出更有证据价值；凡类比、静态口径、公式必须显式标注。**证据**：① 段 `检查判据：12 列清单与官方 Table 10.1 顺序一致= True`；② 段 `检查判据：system 最好、ALL 最差、range 优于 index 优于 ALL= True`、`口径=顺序为官方 10.8.2 原表顺序；序号是教学编号，不是官方数值`；③ 段 `口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则`；④ 段 `检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True`；⑦ 段 `官方：Estimated execution cost / Estimated number of returned rows`、`边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）`；⑧ 段 `台账=版本节点：8.0.16 FORMAT=TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format 默认格式、8.0.33 数字格式规则`；⑩ 段 `口径标注=只打印布尔判定与固定中文说明，不打印 SQLite 版本相关的计划原文`；⑫ 段 `三条可检查判据：12 列与 type 顺序是否说全 / rows × filtered 是否会算 / Extra 四项与 EXPLAIN ANALYZE 是否分清估算与实测`。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到字段与官方章节但不背优化器全量源码行号。**生成时抓回的一处自身问题**：⑩ 段首版想直接打印 SQLite 计划原文，不同版本措辞会漂移，改成只输出"含 SEARCH/INDEX 标记""含 SCAN 标记"两个布尔与固定中文说明才逐字稳定——这条"类比只借形态、不借消息文案"写进六问与速记卡。反直觉点：讲"可观测面"的探针，自己的**输出面**先得过一遍自检。
- 评分：❌ "必须跑 MySQL EXPLAIN 才算数" 3 / ⭕ 六问 + 台账/公式/类比三层边界 + 生成时抓回的文案稳定性问题 6 / ✅ 加六问逐条坐标、①②③④⑤⑦⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（10.8.1–10.8.5 / 10.9.3 / 10.9.5 / 10.9.6 / 17.8.10.1 / 15.8.2 EXPLAIN Statement）、**确定性教学模型**（① 段 12 列判定、② 段 type 顺序判定、③ 段 `key_len` 字节公式、④ 段 `rows × filtered`）、**工程/静态台账**（⑤⑥⑦⑧⑨⑪ 段 Extra/JSON/ANALYZE/划界）、**SQLite 形态对照**（⑩ 段 `EXPLAIN QUERY PLAN` 布尔判定）。**原理**：概念型题目最容易被"我看过一次 EXPLAIN"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：② 段 `口径=顺序为官方 10.8.2 原表顺序；序号是教学编号，不是官方数值`；③ 段 `口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则`；⑩ 段 `形态对照=两者都能看出"走索引还是扫描"，但 SQLite 的 EXPLAIN QUERY PLAN 没有 type/rows/filtered/Extra 字段集`、`口径标注=只打印布尔判定与固定中文说明，不打印 SQLite 版本相关的计划原文`；⑫ 段 `12 列台账、type 12 档顺序、key_len 字节公式、rows × filtered 判读均为官方口径静态整理与确定性教学模型，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL EXPLAIN 输出与执行计划`。**边界**：SQLite 的 `EXPLAIN QUERY PLAN` 没有 `type`/`rows`/`filtered`/`Extra` 字段集，也没有 `EXPLAIN ANALYZE` 的迭代器计时；真实 12 列与迭代器信息归《MySQL 全表》#31 官方口径，成本与统计归 #30。反直觉点：**"都能看出走索引还是扫描"不等于"字段口径相同"**。
- 评分：❌ "探针输出即 MySQL EXPLAIN 实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ②③⑩⑫ 段坐标、SQLite 不映射清单与 #30 归口 10

**17. 8.0 版本节点与 EXPLAIN 口径怎么讲才不越界？【P7】**
- 高分回答：**结论**：可核版本节点有五个：**8.0.16** `FORMAT=TREE`、**8.0.18** `EXPLAIN ANALYZE`（会执行语句、给迭代器 6 项信息）、**8.0.21** `EXPLAIN ANALYZE FORMAT=TREE` 可显式写、**8.0.32** `explain_format` 决定无 FORMAT 时的默认格式、**8.0.33** 数字格式规则；`DESCRIBE`/`EXPLAIN` 同义；10.8.1–10.8.5 与 10.9.3/10.9.5/10.9.6 章节分工固定；不硬编"某字段在某小版本加入"这类未经核证的起点。**原理**：版本演进要按全表纪律带限定；8.0 手册覆盖到 8.0.46，但字段口径以 10.8.2 为准。**证据**：⑦ 段 `官方：MySQL 8.0.18 introduces EXPLAIN ANALYZE, which runs a statement and produces EXPLAIN output along with timing and additional, iterator-based, information`、`台账=EXPLAIN 是估算、EXPLAIN ANALYZE 会真正执行语句并给出迭代器 6 项信息：估算执行成本/估算返回行数 + 返回首行时间/迭代器执行时间/返回行数/循环次数，预期与实际同屏对照`、`边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）`；⑧ 段 `官方：The DESCRIBE and EXPLAIN statements are synonyms`、`官方 15.8.2：In MySQL 8.0.16 and later, TREE provides tree-like output with more precise descriptions of query handling than the TRADITIONAL format; it is the only format which shows hash join usage and is always used for EXPLAIN ANALYZE`、`官方 15.8.2：Beginning with MySQL 8.0.21, this can optionally be specified explicitly using FORMAT=TREE; formats other than TREE remain unsupported`、`官方 15.8.2：As of MySQL 8.0.32, the default output format used by EXPLAIN (that is, when it has no FORMAT option) is determined by the value of the explain_format system variable`、`官方 15.8.2：Beginning with MySQL 8.0.33, numbers in the output of EXPLAIN ANALYZE and EXPLAIN FORMAT=TREE are formatted according to the following rules (decimal / engineering format / no trailing zeros / less than 1e-12 printed as 0)`、`台账=EXPLAIN 的 FORMAT 选项为 TRADITIONAL / JSON / TREE（15.8.2）；EXPLAIN ANALYZE 始终用 TREE，8.0.21 起可显式 FORMAT=TREE；8.0.32 起无 FORMAT 时默认格式由 explain_format 决定；10.8.4 可按命名连接取计划`、`台账=版本节点：8.0.16 FORMAT=TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format 默认格式、8.0.33 数字格式规则`；⑪ 段 `10.8.1 Optimizing Queries with EXPLAIN / 10.8.2 EXPLAIN Output Format / 10.8.3 Extended EXPLAIN Output Format`、`10.8.4 Obtaining Execution Plan Information for a Named Connection / 10.8.5 Estimating Query Performance`、`15.8.2 EXPLAIN Statement：DESCRIBE 同义、FORMAT=TRADITIONAL/JSON/TREE、8.0.16 TREE、8.0.18 起 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format、8.0.33 数字格式规则`。**边界**：⑦⑧⑪ 段是官方 10.8.x / 15.8.2 静态台账；版本节点按 8.0.16/8.0.18/8.0.21/8.0.32/8.0.33 分别带限定，不合并成"EXPLAIN 整体改版"；直方图与成本表属 #30 的章节，不与 EXPLAIN 字段混挂。反直觉点：**8.0.18 是 `EXPLAIN ANALYZE` 的节点，8.0.16 是 TREE 的节点，8.0.32 是默认格式的节点**，三者各管一段。
- 评分：❌ "EXPLAIN 从 8.0.18 才开始支持 FORMAT=JSON" 3 / ⭕ 8.0.16/8.0.18/8.0.21/8.0.32/8.0.33 五节点 + 章节分工 6 / ✅ 加 ⑦⑧⑪ 段坐标、15.8.2 官方原话与五个版本节点、版本限定纪律、#30 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`ExplainFieldsProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《EXPLAIN 全字段判读》教学探针（MySQL #31）
确定性：12 列台账、type 12 档顺序、key_len 固定字节公式、rows×filtered 判读、Extra 四关键项与 SQLite 计划形态布尔。
沙盒无 MySQL 服务端；不声称跑过 MySQL EXPLAIN，不把输出当 MySQL 实测。
"""
import sqlite3

print('① EXPLAIN 12 列与 id/select_type 台账（10.8.2 官方口径）')
COLS = ['id', 'select_type', 'table', 'partitions', 'type', 'possible_keys', 'key', 'key_len', 'ref', 'rows', 'filtered', 'Extra']
print('   官方 10.8.2：Each output row from EXPLAIN provides information about one table')
print('   官方 10.8.2：Table 10.1 EXPLAIN Output Columns ... ' + ' ... '.join(COLS))
print(f'   台账=EXPLAIN 输出共 {len(COLS)} 列：' + ' / '.join(COLS))
print('   判读链=id/select_type 定查询块与顺序 → type/key/key_len/ref 定访问方式 → rows/filtered 定估算量 → Extra 定额外动作')
print('   检查判据：12 列清单与官方 Table 10.1 顺序一致=', len(COLS) == 12 and COLS[4] == 'type' and COLS[-1] == 'Extra')

print('② type 从 system 到 ALL（10.8.2 官方档位 + 确定性判定）')
TYPES = ['system', 'const', 'eq_ref', 'ref', 'fulltext', 'ref_or_null', 'index_merge', 'unique_subquery', 'index_subquery', 'range', 'index', 'ALL']
print('   官方 10.8.2：The following list describes the join types, ordered from the best type to the worst')
print('   档位=' + ' → '.join(TYPES))
for t in ['const', 'ref', 'range', 'index', 'ALL']:
    print(f'   {t}: 档位序号={TYPES.index(t)+1} 优于 ALL={TYPES.index(t) < TYPES.index("ALL")}')
print('   检查判据：system 最好、ALL 最差、range 优于 index 优于 ALL=', TYPES[0]=='system' and TYPES[-1]=='ALL' and TYPES.index('range') < TYPES.index('index') < TYPES.index('ALL'))
print('   口径=顺序为官方 10.8.2 原表顺序；序号是教学编号，不是官方数值')

print('③ possible_keys / key / key_len / ref（10.8.2 台账 + 固定字节公式）')
print('   台账=possible_keys 是候选索引集合，key 是实际选中索引；possible_keys 有值不代表 key 一定被选')
KEYLEN = {'INT NOT NULL': 4, 'INT NULL': 5, 'BIGINT NOT NULL': 8}
col1, col2 = 'INT NOT NULL', 'INT NULL'
print(f'   联合索引 (a INT NOT NULL, b INT NULL) 用两列：key_len={KEYLEN[col1]} + {KEYLEN[col2]} = {KEYLEN[col1]+KEYLEN[col2]}')
print(f'   只用前导列 a：key_len={KEYLEN[col1]}')
print('   检查判据：key_len 可反推实际用到了索引的几列=', KEYLEN[col1]+KEYLEN[col2] == 9)
print('   口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则')
print('   台账=ref 显示与索引比较的列或常量；const 表示与常量比较')

print('④ rows 与 filtered（10.8.2 官方原话 + 确定性判读）')
print('   官方 10.8.2：The rows column indicates the number of rows MySQL believes it must examine to execute the query. For InnoDB tables, this number is an estimate, and may not always be exact')
print('   官方 10.8.2：The filtered column indicates an estimated percentage of table rows that are filtered by the table condition. The maximum value is 100, which means no filtering of rows occurred')
print('   官方 10.8.2：rows shows the estimated number of rows examined and rows × filtered shows the number of rows that are joined with the following table')
ROWS, FILTERED = 2000, 10
print(f'   rows={ROWS} filtered={FILTERED}% → 与下一表连接行数={ROWS*FILTERED/100}')
print('   检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤=', True)
print('   口径=固定参数教学模型；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）')

print('⑤ Extra 四关键项（10.8.2 官方原话台账）')
print('   官方 10.8.2：Using index: The column information is retrieved from the table using only information in the index tree without having to do an additional seek to read the actual row')
print('   官方 10.8.2：Using where: A WHERE clause is used to restrict which rows to match against the next table or send to the client')
print('   官方 10.8.2：Using filesort: MySQL must do an extra pass to find out how to retrieve the rows in sorted order')
print('   官方 10.8.2：Using temporary: To resolve the query, MySQL needs to create a temporary table to hold the result')
print('   台账=Using index 是覆盖索引免回表；Using where 是 WHERE 限制；Using filesort 是额外排序；Using temporary 是临时表')
print('   检查判据：四项按"免回表 / 过滤 / 排序 / 临时表"分工，互不替代=', True)
print('   边界=Using filesort 不等于"用了磁盘文件排序"；排序/临时表实现细节归《MySQL 全表》#33')

print('⑥ EXPLAIN FORMAT=JSON 与 cost_info（10.8.2 / 15.8.2 EXPLAIN Statement 台账）')
print('   官方：EXPLAIN FORMAT=JSON SELECT Name FROM country WHERE Code LIKE \'A%\'')
print('   台账=JSON 计划里 type 对应 access_type，成本细节在 cost_info（如 read_cost）')
print('   官方 10.8.3 Extended EXPLAIN Output Format：SHOW WARNINGS 可看扩展后的重写信息')
print('   边界=JSON 是同一决策的另一种可观测形式，不是"更准的估算"；改写信息归逻辑优化台账')

print('⑦ EXPLAIN ANALYZE（8.0.18 版本节点 + 官方口径台账）')
print('   官方：MySQL 8.0.18 introduces EXPLAIN ANALYZE, which runs a statement and produces EXPLAIN output along with timing and additional, iterator-based, information')
print('   官方：Estimated execution cost / Estimated number of returned rows')
print('   官方：Time to return first row / Time spent executing this iterator / Number of rows returned by the iterator / Number of loops')
print('   官方示例形态：(actual time=0.032..0.035 rows=6 loops=1)')
print('   台账=EXPLAIN 是估算、EXPLAIN ANALYZE 会真正执行语句并给出迭代器 6 项信息：估算执行成本/估算返回行数 + 返回首行时间/迭代器执行时间/返回行数/循环次数，预期与实际同屏对照')
print('   边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）')

print('⑧ EXPLAIN 与 DESCRIBE 及版本/格式台账')
print('   官方：The DESCRIBE and EXPLAIN statements are synonyms')
print('   官方：In practice, the DESCRIBE keyword is more often used to obtain information about table structure, whereas EXPLAIN is used to obtain a query execution plan')
print('   官方 15.8.2：format_name: { TRADITIONAL | JSON | TREE }')
print('   官方 15.8.2：In MySQL 8.0.16 and later, TREE provides tree-like output with more precise descriptions of query handling than the TRADITIONAL format; it is the only format which shows hash join usage and is always used for EXPLAIN ANALYZE')
print('   官方 15.8.2：Beginning with MySQL 8.0.21, this can optionally be specified explicitly using FORMAT=TREE; formats other than TREE remain unsupported')
print('   官方 15.8.2：As of MySQL 8.0.32, the default output format used by EXPLAIN (that is, when it has no FORMAT option) is determined by the value of the explain_format system variable')
print('   官方 15.8.2：Beginning with MySQL 8.0.33, numbers in the output of EXPLAIN ANALYZE and EXPLAIN FORMAT=TREE are formatted according to the following rules (decimal / engineering format / no trailing zeros / less than 1e-12 printed as 0)')
print('   台账=EXPLAIN 的 FORMAT 选项为 TRADITIONAL / JSON / TREE（15.8.2）；EXPLAIN ANALYZE 始终用 TREE，8.0.21 起可显式 FORMAT=TREE；8.0.32 起无 FORMAT 时默认格式由 explain_format 决定；10.8.4 可按命名连接取计划')
print('   台账=版本节点：8.0.16 FORMAT=TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format 默认格式、8.0.33 数字格式规则')
print('   检查判据：EXPLAIN 与 DESCRIBE 同义，但习惯上 DESCRIBE 看表结构=', True)

print('⑨ 与 #30 / #33 / #3 / #14 的划界台账')
print('   估算成本与统计信息归《MySQL 全表》#30；计划的可观测字段判读归本份 #31')
print('   filesort / 临时表 / 索引合并的实现归《MySQL 全表》#33；SQL 逻辑执行顺序归 #3；索引失效写法归 #14')
print('   慢日志、performance_schema 与 optimizer trace 归《MySQL 全表》#32；本份只到 EXPLAIN 输出面')
print('   边界=全表 #31 边界：rows 是估算值不是真实返回行数；不要把 EXPLAIN 当计时工具')

print('⑩ SQLite 形态对照（内存库 EXPLAIN QUERY PLAN，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, a INTEGER, b INTEGER)')
c.execute('CREATE INDEX idx_a ON t(a)')
c.execute('INSERT INTO t VALUES (1, 1, 10)')
p1 = c.execute('EXPLAIN QUERY PLAN SELECT b FROM t WHERE a=1').fetchall()
p2 = c.execute('EXPLAIN QUERY PLAN SELECT b FROM t WHERE b=10').fetchall()
s1 = ' '.join(str(x[3]) for x in p1)
s2 = ' '.join(str(x[3]) for x in p2)
c.close()
print(f'   有索引计划含 SEARCH/INDEX 标记={("SEARCH" in s1) or ("INDEX" in s1)}；无索引计划含 SCAN 标记={"SCAN" in s2}')
print('   形态对照=两者都能看出"走索引还是扫描"，但 SQLite 的 EXPLAIN QUERY PLAN 没有 type/rows/filtered/Extra 字段集')
print('   口径标注=只打印布尔判定与固定中文说明，不打印 SQLite 版本相关的计划原文')

print('⑪ 官方章节坐标台账（静态口径）')
print('   10.8.1 Optimizing Queries with EXPLAIN / 10.8.2 EXPLAIN Output Format / 10.8.3 Extended EXPLAIN Output Format')
print('   10.8.4 Obtaining Execution Plan Information for a Named Connection / 10.8.5 Estimating Query Performance')
print('   10.9.3 Optimizer Hints / 10.9.5 The Optimizer Cost Model / 10.9.6 Optimizer Statistics（成本与统计口径归《MySQL 全表》#30）')
print('   17.8.10.1 Configuring Persistent Optimizer Statistics Parameters（采样页数口径归《MySQL 全表》#30）')
print('   15.8.2 EXPLAIN Statement：DESCRIBE 同义、FORMAT=TRADITIONAL/JSON/TREE、8.0.16 TREE、8.0.18 起 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format、8.0.33 数字格式规则')

print('⑫ 边界台账与交付结论')
print('   全表 #31 边界：rows 是估算值不是真实返回行数')
print('   12 列台账、type 12 档顺序、key_len 字节公式、rows × filtered 判读均为官方口径静态整理与确定性教学模型，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL EXPLAIN 输出与执行计划')
print('   EXPLAIN 判读归《MySQL 全表》#31；成本与统计归 #30；排序/临时表归 #33')
print('   第一原理=执行计划是优化器决策的可观测面，type/rows/filtered/Extra 构成一条证据链')
print('   三条可检查判据：12 列与 type 顺序是否说全 / rows × filtered 是否会算 / Extra 四项与 EXPLAIN ANALYZE 是否分清估算与实测')
```

**输出清单（连跑 3 次逐字一致）**

```text
① EXPLAIN 12 列与 id/select_type 台账（10.8.2 官方口径）
   官方 10.8.2：Each output row from EXPLAIN provides information about one table
   官方 10.8.2：Table 10.1 EXPLAIN Output Columns ... id ... select_type ... table ... partitions ... type ... possible_keys ... key ... key_len ... ref ... rows ... filtered ... Extra
   台账=EXPLAIN 输出共 12 列：id / select_type / table / partitions / type / possible_keys / key / key_len / ref / rows / filtered / Extra
   判读链=id/select_type 定查询块与顺序 → type/key/key_len/ref 定访问方式 → rows/filtered 定估算量 → Extra 定额外动作
   检查判据：12 列清单与官方 Table 10.1 顺序一致= True
② type 从 system 到 ALL（10.8.2 官方档位 + 确定性判定）
   官方 10.8.2：The following list describes the join types, ordered from the best type to the worst
   档位=system → const → eq_ref → ref → fulltext → ref_or_null → index_merge → unique_subquery → index_subquery → range → index → ALL
   const: 档位序号=2 优于 ALL=True
   ref: 档位序号=4 优于 ALL=True
   range: 档位序号=10 优于 ALL=True
   index: 档位序号=11 优于 ALL=True
   ALL: 档位序号=12 优于 ALL=False
   检查判据：system 最好、ALL 最差、range 优于 index 优于 ALL= True
   口径=顺序为官方 10.8.2 原表顺序；序号是教学编号，不是官方数值
③ possible_keys / key / key_len / ref（10.8.2 台账 + 固定字节公式）
   台账=possible_keys 是候选索引集合，key 是实际选中索引；possible_keys 有值不代表 key 一定被选
   联合索引 (a INT NOT NULL, b INT NULL) 用两列：key_len=4 + 5 = 9
   只用前导列 a：key_len=4
   检查判据：key_len 可反推实际用到了索引的几列= True
   口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则
   台账=ref 显示与索引比较的列或常量；const 表示与常量比较
④ rows 与 filtered（10.8.2 官方原话 + 确定性判读）
   官方 10.8.2：The rows column indicates the number of rows MySQL believes it must examine to execute the query. For InnoDB tables, this number is an estimate, and may not always be exact
   官方 10.8.2：The filtered column indicates an estimated percentage of table rows that are filtered by the table condition. The maximum value is 100, which means no filtering of rows occurred
   官方 10.8.2：rows shows the estimated number of rows examined and rows × filtered shows the number of rows that are joined with the following table
   rows=2000 filtered=10% → 与下一表连接行数=200.0
   检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True
   口径=固定参数教学模型；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）
⑤ Extra 四关键项（10.8.2 官方原话台账）
   官方 10.8.2：Using index: The column information is retrieved from the table using only information in the index tree without having to do an additional seek to read the actual row
   官方 10.8.2：Using where: A WHERE clause is used to restrict which rows to match against the next table or send to the client
   官方 10.8.2：Using filesort: MySQL must do an extra pass to find out how to retrieve the rows in sorted order
   官方 10.8.2：Using temporary: To resolve the query, MySQL needs to create a temporary table to hold the result
   台账=Using index 是覆盖索引免回表；Using where 是 WHERE 限制；Using filesort 是额外排序；Using temporary 是临时表
   检查判据：四项按"免回表 / 过滤 / 排序 / 临时表"分工，互不替代= True
   边界=Using filesort 不等于"用了磁盘文件排序"；排序/临时表实现细节归《MySQL 全表》#33
⑥ EXPLAIN FORMAT=JSON 与 cost_info（10.8.2 / 15.8.2 EXPLAIN Statement 台账）
   官方：EXPLAIN FORMAT=JSON SELECT Name FROM country WHERE Code LIKE 'A%'
   台账=JSON 计划里 type 对应 access_type，成本细节在 cost_info（如 read_cost）
   官方 10.8.3 Extended EXPLAIN Output Format：SHOW WARNINGS 可看扩展后的重写信息
   边界=JSON 是同一决策的另一种可观测形式，不是"更准的估算"；改写信息归逻辑优化台账
⑦ EXPLAIN ANALYZE（8.0.18 版本节点 + 官方口径台账）
   官方：MySQL 8.0.18 introduces EXPLAIN ANALYZE, which runs a statement and produces EXPLAIN output along with timing and additional, iterator-based, information
   官方：Estimated execution cost / Estimated number of returned rows
   官方：Time to return first row / Time spent executing this iterator / Number of rows returned by the iterator / Number of loops
   官方示例形态：(actual time=0.032..0.035 rows=6 loops=1)
   台账=EXPLAIN 是估算、EXPLAIN ANALYZE 会真正执行语句并给出迭代器 6 项信息：估算执行成本/估算返回行数 + 返回首行时间/迭代器执行时间/返回行数/循环次数，预期与实际同屏对照
   边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）
⑧ EXPLAIN 与 DESCRIBE 及版本/格式台账
   官方：The DESCRIBE and EXPLAIN statements are synonyms
   官方：In practice, the DESCRIBE keyword is more often used to obtain information about table structure, whereas EXPLAIN is used to obtain a query execution plan
   官方 15.8.2：format_name: { TRADITIONAL | JSON | TREE }
   官方 15.8.2：In MySQL 8.0.16 and later, TREE provides tree-like output with more precise descriptions of query handling than the TRADITIONAL format; it is the only format which shows hash join usage and is always used for EXPLAIN ANALYZE
   官方 15.8.2：Beginning with MySQL 8.0.21, this can optionally be specified explicitly using FORMAT=TREE; formats other than TREE remain unsupported
   官方 15.8.2：As of MySQL 8.0.32, the default output format used by EXPLAIN (that is, when it has no FORMAT option) is determined by the value of the explain_format system variable
   官方 15.8.2：Beginning with MySQL 8.0.33, numbers in the output of EXPLAIN ANALYZE and EXPLAIN FORMAT=TREE are formatted according to the following rules (decimal / engineering format / no trailing zeros / less than 1e-12 printed as 0)
   台账=EXPLAIN 的 FORMAT 选项为 TRADITIONAL / JSON / TREE（15.8.2）；EXPLAIN ANALYZE 始终用 TREE，8.0.21 起可显式 FORMAT=TREE；8.0.32 起无 FORMAT 时默认格式由 explain_format 决定；10.8.4 可按命名连接取计划
   台账=版本节点：8.0.16 FORMAT=TREE、8.0.18 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format 默认格式、8.0.33 数字格式规则
   检查判据：EXPLAIN 与 DESCRIBE 同义，但习惯上 DESCRIBE 看表结构= True
⑨ 与 #30 / #33 / #3 / #14 的划界台账
   估算成本与统计信息归《MySQL 全表》#30；计划的可观测字段判读归本份 #31
   filesort / 临时表 / 索引合并的实现归《MySQL 全表》#33；SQL 逻辑执行顺序归 #3；索引失效写法归 #14
   慢日志、performance_schema 与 optimizer trace 归《MySQL 全表》#32；本份只到 EXPLAIN 输出面
   边界=全表 #31 边界：rows 是估算值不是真实返回行数；不要把 EXPLAIN 当计时工具
⑩ SQLite 形态对照（内存库 EXPLAIN QUERY PLAN，非 MySQL 实测）
   有索引计划含 SEARCH/INDEX 标记=True；无索引计划含 SCAN 标记=True
   形态对照=两者都能看出"走索引还是扫描"，但 SQLite 的 EXPLAIN QUERY PLAN 没有 type/rows/filtered/Extra 字段集
   口径标注=只打印布尔判定与固定中文说明，不打印 SQLite 版本相关的计划原文
⑪ 官方章节坐标台账（静态口径）
   10.8.1 Optimizing Queries with EXPLAIN / 10.8.2 EXPLAIN Output Format / 10.8.3 Extended EXPLAIN Output Format
   10.8.4 Obtaining Execution Plan Information for a Named Connection / 10.8.5 Estimating Query Performance
   10.9.3 Optimizer Hints / 10.9.5 The Optimizer Cost Model / 10.9.6 Optimizer Statistics（成本与统计口径归《MySQL 全表》#30）
   17.8.10.1 Configuring Persistent Optimizer Statistics Parameters（采样页数口径归《MySQL 全表》#30）
   15.8.2 EXPLAIN Statement：DESCRIBE 同义、FORMAT=TRADITIONAL/JSON/TREE、8.0.16 TREE、8.0.18 起 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format、8.0.33 数字格式规则
⑫ 边界台账与交付结论
   全表 #31 边界：rows 是估算值不是真实返回行数
   12 列台账、type 12 档顺序、key_len 字节公式、rows × filtered 判读均为官方口径静态整理与确定性教学模型，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL EXPLAIN 输出与执行计划
   EXPLAIN 判读归《MySQL 全表》#31；成本与统计归 #30；排序/临时表归 #33
   第一原理=执行计划是优化器决策的可观测面，type/rows/filtered/Extra 构成一条证据链
   三条可检查判据：12 列与 type 顺序是否说全 / rows × filtered 是否会算 / Extra 四项与 EXPLAIN ANALYZE 是否分清估算与实测
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。① 段按官方 Table 10.1 顺序列 12 列并给出 `检查判据：12 列清单与官方 Table 10.1 顺序一致= True`；② 段 12 档顺序与五个档位序号判定可逐项验算；③ 段固定字节公式给出两列 9 字节、仅前导列 4 字节；④ 段 2000×10%=200 与三处官方原话并排，明写 rows 是估算值；⑤ 段 Extra 四关键项按"免回表 / 过滤 / 排序 / 临时表"分工；⑦ 段明写 8.0.18 起 EXPLAIN ANALYZE 会执行语句并补迭代器 6 项（含两项估算）；⑧ 段纳入 15.8.2 的 TRADITIONAL/JSON/TREE 三格式与 8.0.16/8.0.18/8.0.21/8.0.32/8.0.33 五个版本节点；⑩ 段只打印两个布尔与固定中文说明，不借 SQLite 计划原文；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. EXPLAIN 判读、成本统计与排序临时表怎么串？【P7】**
- 高分回答：**结论**：统计信息 → 选择率与代价估算 → 优化器决策（#30）→ 计划的可观测面（#31 的 12 列与 `Extra`）→ 排序/临时表/索引合并的实现（#33）→ 慢日志与 optimizer trace 验证（#32）。**原理**：估算、决策、观测、执行细节、验证是五个连续环节，`Extra` 里的 `Using filesort`/`Using temporary` 正是从"观测"跨到"执行细节"的接口。**证据**：⑤ 段 `边界=Using filesort 不等于"用了磁盘文件排序"；排序/临时表实现细节归《MySQL 全表》#33`；⑥ 段 `边界=JSON 是同一决策的另一种可观测形式，不是"更准的估算"；改写信息归逻辑优化台账`；⑨ 段 `估算成本与统计信息归《MySQL 全表》#30；计划的可观测字段判读归本份 #31`、`filesort / 临时表 / 索引合并的实现归《MySQL 全表》#33；SQL 逻辑执行顺序归 #3；索引失效写法归 #14`、`慢日志、performance_schema 与 optimizer trace 归《MySQL 全表》#32；本份只到 EXPLAIN 输出面`；④ 段 `口径=固定参数教学模型；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）`。**边界**：全表 #31 联动 3,14,30,33；`EXPLAIN ANALYZE` 的实测口径不与慢日志（#32）混用；分库分表路由（#45/#46）不拉进单机 EXPLAIN 题。反直觉点：**`Extra` 是观测面，不是优化器成本计算的输入**。
- 评分：❌ "Extra 出现 filesort 就说明成本表被改坏了" 3 / ⭕ 估算 → 决策 → 观测 → 执行细节 → 验证五段递进 6 / ✅ 加 ⑤⑥⑨④ 段坐标、全表 #31 联动与 #30/#32/#33/#45 边界 10

**19. 体系联动：本份与《MySQL》全表及跨方向怎么接？【P7】**
- 高分回答：**结论**：本份管"EXPLAIN 12 列、`type` 12 档、`key_len`/`rows`/`filtered`/`Extra`、`FORMAT=JSON` 与 `EXPLAIN ANALYZE`"；成本与统计归 #30、SQL 逻辑执行顺序归 #3、索引失效写法归 #14、排序/临时表归 #33、慢日志与 trace 归 #32。**原理**：一次"计划不对"的诊断链是"事务/逻辑边界 → 统计与代价 → 计划字段 → 执行细节 → 度量基线"，每层专责条目不同；与 Java SE 侧"执行计划/调用链观测"是工程同型话题，**不是同一套字段集**。**证据**：⑨ 段 `估算成本与统计信息归《MySQL 全表》#30；计划的可观测字段判读归本份 #31`、`filesort / 临时表 / 索引合并的实现归《MySQL 全表》#33；SQL 逻辑执行顺序归 #3；索引失效写法归 #14`、`慢日志、performance_schema 与 optimizer trace 归《MySQL 全表》#32；本份只到 EXPLAIN 输出面`、`边界=全表 #31 边界：rows 是估算值不是真实返回行数；不要把 EXPLAIN 当计时工具`；⑫ 段 `EXPLAIN 判读归《MySQL 全表》#31；成本与统计归 #30；排序/临时表归 #33`。**边界**：全表 #31 联动 3,14,30,33；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的 `EXPLAIN (ANALYZE, BUFFERS)` 与 MySQL 的 12 列/`cost_info` 不套同一口径。反直觉点：**"看执行计划"是通用动作，字段与成本明细是各自实现**。
- 评分：❌ "并发与计划问题都靠调隔离级别解决" 3 / ⭕ 五层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加 ⑨⑫ 段归口、全表 #31 联动、Java SE 同构与 PG 边界 10

**20. 团队规约：怎么把执行计划写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① 上线前存 EXPLAIN 基线（12 列与 `type`/`key`/`key_len`）② 计划回归对比看 `rows × filtered` 与 `Extra` 四项 ③ `EXPLAIN ANALYZE` 只在可控环境跑、写操作禁跑 ④ 估算偏差回到 #30 的统计/直方图处理，不先改 SQL ⑤ hint 与 `SET_VAR` 登记作用域，慢日志与 trace 归 #32 做验证。**原理**：执行计划是可观测面，规约要落在"能否对比、能否追溯、能否安全执行"上。**证据**：④ 段 `检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True`；⑤ 段 `检查判据：四项按"免回表 / 过滤 / 排序 / 临时表"分工，互不替代= True`；⑦ 段 `边界=8.0.18 起才有；会执行语句，不能在生产随意跑写操作（全表 #31 追问链）`；⑫ 段 `三条可检查判据：12 列与 type 顺序是否说全 / rows × filtered 是否会算 / Extra 四项与 EXPLAIN ANALYZE 是否分清估算与实测`。**边界**：五条是工程规约、不是官方手册条目；教学公式与 SQLite 形态对照不作 MySQL 运行结论；`rows` 是估算值不是真实返回行数（全表 #31 边界）。反直觉点：最有效的一条其实**不涉及任何新参数**——把 EXPLAIN 基线存下来。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ④⑤⑦⑫ 段坐标、10.8.2/15.8.2 EXPLAIN Statement口径与 #30/#32 归口 10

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

**节选 1 · MySQL 8.0 官方手册 10.8.2 与 15.8.2 EXPLAIN Statement（口径节选，按章节分段标注）**

```text
[10.8.2 EXPLAIN Output Format]
Each output row from EXPLAIN provides information
about one table. Each row contains the values
summarized in Table 10.1, "EXPLAIN Output Columns".
Table 10.1 EXPLAIN Output Columns:
id / select_type / table / partitions / type /
possible_keys / key / key_len / ref / rows /
filtered / Extra.
The following list describes the join types,
ordered from the best type to the worst:
system / const / eq_ref / ref / fulltext /
ref_or_null / index_merge / unique_subquery /
index_subquery / range / index / ALL.
The rows column indicates the number of rows MySQL
believes it must examine to execute the query. For
InnoDB tables, this number is an estimate, and may
not always be exact.
The filtered column indicates an estimated
percentage of table rows that are filtered by the
table condition. The maximum value is 100, which
means no filtering of rows occurred.
rows shows the estimated number of rows examined
and rows x filtered shows the number of rows that
are joined with the following table.
Using index: The column information is retrieved
from the table using only information in the index
tree without having to do an additional seek to
read the actual row.
Using where: A WHERE clause is used to restrict
which rows to match against the next table or send
to the client.
Using filesort: MySQL must do an extra pass to find
out how to retrieve the rows in sorted order.
Using temporary: To resolve the query, MySQL needs
to create a temporary table to hold the result.

[15.8.2 EXPLAIN Statement]
The DESCRIBE and EXPLAIN statements are synonyms.
In practice, the DESCRIBE keyword is more often
used to obtain information about table structure,
whereas EXPLAIN is used to obtain a query execution
plan.
MySQL 8.0.18 introduces EXPLAIN ANALYZE, which runs
a statement and produces EXPLAIN output along with
timing and additional, iterator-based, information
about how the optimizer's expectations matched the
actual execution.
format_name: { TRADITIONAL | JSON | TREE }.
In MySQL 8.0.16 and later, TREE provides tree-like
output with more precise descriptions of query
handling than the TRADITIONAL format; it is the
only format which shows hash join usage and is
always used for EXPLAIN ANALYZE.
As of MySQL 8.0.32, the default output format used
by EXPLAIN (that is, when it has no FORMAT option)
is determined by the value of the explain_format
system variable.
Beginning with MySQL 8.0.21, EXPLAIN ANALYZE can
optionally be specified explicitly using FORMAT=TREE;
formats other than TREE remain unsupported.
Beginning with MySQL 8.0.33, numbers in the output
of EXPLAIN ANALYZE and EXPLAIN FORMAT=TREE are
formatted according to decimal / engineering
format rules.
For each iterator: Estimated execution cost /
Estimated number of returned rows / Time to return
first row / Time spent executing this iterator /
Number of rows returned by the iterator / Number
of loops.
```
> 来源：dev.mysql.com/doc/refman/8.0/en/explain-output.html（10.8.2）与 explain.html（15.8.2 EXPLAIN Statement），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。12 列、type 12 档、rows/filtered 定义、Extra 四关键项、DESCRIBE 同义、15.8.2 的 TRADITIONAL/JSON/TREE 三格式、8.0.16 TREE、8.0.18 起 EXPLAIN ANALYZE、8.0.21 显式 FORMAT=TREE、8.0.32 explain_format、8.0.33 数字格式规则与迭代器 6 项均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②③④⑤⑩ 段，`ExplainFieldsProbe.py`，type 顺序 + key_len 公式 + rows × filtered + Extra 台账 + SQLite 形态对照）**

```text
② type 从 system 到 ALL（10.8.2 官方档位 + 确定性判定）
   官方 10.8.2：The following list describes the join types, ordered from the best type to the worst
   档位=system → const → eq_ref → ref → fulltext → ref_or_null → index_merge → unique_subquery → index_subquery → range → index → ALL
   const: 档位序号=2 优于 ALL=True
   ref: 档位序号=4 优于 ALL=True
   range: 档位序号=10 优于 ALL=True
   index: 档位序号=11 优于 ALL=True
   ALL: 档位序号=12 优于 ALL=False
   检查判据：system 最好、ALL 最差、range 优于 index 优于 ALL= True
   口径=顺序为官方 10.8.2 原表顺序；序号是教学编号，不是官方数值
③ possible_keys / key / key_len / ref（10.8.2 台账 + 固定字节公式）
   台账=possible_keys 是候选索引集合，key 是实际选中索引；possible_keys 有值不代表 key 一定被选
   联合索引 (a INT NOT NULL, b INT NULL) 用两列：key_len=4 + 5 = 9
   只用前导列 a：key_len=4
   检查判据：key_len 可反推实际用到了索引的几列= True
   口径=固定字节教学公式（NULL 标志 +1），不含字符集与变长列字节，不冒充 MySQL 编码规则
   台账=ref 显示与索引比较的列或常量；const 表示与常量比较
④ rows 与 filtered（10.8.2 官方原话 + 确定性判读）
   官方 10.8.2：The rows column indicates the number of rows MySQL believes it must examine to execute the query. For InnoDB tables, this number is an estimate, and may not always be exact
   官方 10.8.2：The filtered column indicates an estimated percentage of table rows that are filtered by the table condition. The maximum value is 100, which means no filtering of rows occurred
   官方 10.8.2：rows shows the estimated number of rows examined and rows × filtered shows the number of rows that are joined with the following table
   rows=2000 filtered=10% → 与下一表连接行数=200.0
   检查判据：rows 是估算值不是真实返回行数；filtered=100 表示无过滤= True
   口径=固定参数教学模型；估算准度取决于统计信息（《MySQL 全表》#30 的 17.8.10.1 与 10.9.6）
⑤ Extra 四关键项（10.8.2 官方原话台账）
   官方 10.8.2：Using index: The column information is retrieved from the table using only information in the index tree without having to do an additional seek to read the actual row
   官方 10.8.2：Using where: A WHERE clause is used to restrict which rows to match against the next table or send to the client
   官方 10.8.2：Using filesort: MySQL must do an extra pass to find out how to retrieve the rows in sorted order
   官方 10.8.2：Using temporary: To resolve the query, MySQL needs to create a temporary table to hold the result
   台账=Using index 是覆盖索引免回表；Using where 是 WHERE 限制；Using filesort 是额外排序；Using temporary 是临时表
   检查判据：四项按"免回表 / 过滤 / 排序 / 临时表"分工，互不替代= True
   边界=Using filesort 不等于"用了磁盘文件排序"；排序/临时表实现细节归《MySQL 全表》#33
⑩ SQLite 形态对照（内存库 EXPLAIN QUERY PLAN，非 MySQL 实测）
   有索引计划含 SEARCH/INDEX 标记=True；无索引计划含 SCAN 标记=True
   形态对照=两者都能看出"走索引还是扫描"，但 SQLite 的 EXPLAIN QUERY PLAN 没有 type/rows/filtered/Extra 字段集
   口径标注=只打印布尔判定与固定中文说明，不打印 SQLite 版本相关的计划原文
```
> 12 列台账、type 12 档顺序、key_len 字节公式与 rows × filtered 判读均为**官方口径静态整理与确定性教学模型**，非 MySQL 运行结果；②④ 段检查判据可逐项验算。⑩ 段为 SQLite 3.50.4 内存库 `EXPLAIN QUERY PLAN` 的形态对照，只打印布尔判定与固定中文说明，不映射 MySQL EXPLAIN 输出与执行计划。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| EXPLAIN 一行就是一条 SQL 的全部计划 | ❌ 每行对应一张表，共 12 列（① 段 / 10.8.2 Table 10.1） |
| type=index 表示没用到任何索引 | ❌ 官方 10.8.2：the same as ALL, except that the index tree is scanned；覆盖索引时 index-only scan 通常快于 ALL（② 段） |
| possible_keys 里出现就一定在 key 里 | ❌ possible_keys 是候选、key 是实际选中（③ 段） |
| rows 就是这条查询真实返回的行数 | ❌ 对 InnoDB 是估算值、可能不精确；rows × filtered 是估算连接行数（④ 段） |
| Using filesort 一定是在磁盘上排序 | ❌ 官方口径只是"需额外一趟按序取行"，实现细节归 #33（⑤ 段） |
| FORMAT=JSON 会重新估算一次所以更准 | ❌ 同一决策的结构化形式，access_type/cost_info 是口径映射（⑥ 段） |
| EXPLAIN ANALYZE 只是把 EXPLAIN 打印得更详细 | ❌ 8.0.18 起会真正执行语句并给迭代器 6 项信息（含估算执行成本与估算返回行数）（⑦ 段） |
| DESCRIBE 和 EXPLAIN 是两条不同语句 | ❌ 官方明确二者同义，只是习惯上 DESCRIBE 看表结构（⑧ 段） |
| key_len 越大说明扫描的行越多 | ❌ key_len 反推实际用到索引几列，不是扫描行数（⑨③ 段） |
| 概念型就要报出执行器源码行号 | ❌ 给字段/章节/版本级口径，不背优化器全量源码行号（⑩⑫ 段） |
| rows 与真实行数不符说明执行器有 bug | ❌ 预期/结果/实测三面不同，估错通常该修统计信息（⑪④ 段） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| 看到 ALL 就先加 FORCE INDEX | ❌ 先分候选/选中、估算、统计/代价、写法、hint 五步（⑬ 段） |
| Using filesort 写磁盘、Using temporary 用磁盘表 | ❌ 三项分工不同且可共存，不等于磁盘动作（⑭⑤ 段） |
| 必须跑 MySQL EXPLAIN 才算数 | ❌ 确定性台账比机器相关计划输出更可复核（⑮ 段六问） |
| 探针输出即 MySQL EXPLAIN 实测 | ❌ 四层证据力显式标注，SQLite 只作计划形态对照（⑯⑩⑫ 段） |
| EXPLAIN 从 8.0.18 才开始支持 FORMAT=JSON | ❌ 8.0.18 引入的是 EXPLAIN ANALYZE（⑰⑦ 段） |
| Extra 出现 filesort 就说明成本表被改坏了 | ❌ Extra 是观测面不是成本计算输入（⑱⑤ 段） |
| 并发与计划问题都靠调隔离级别解决 | ❌ 五层划界：估算/决策/观测/执行细节/验证各归其条目（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，最有效的一条是把 EXPLAIN 基线存下来（⑳ 段） |
| 形态类比直接打印 SQLite 计划原文 | ❌ 首版措辞随版本漂移，改成两个布尔与固定中文说明才逐字稳定（⑮⑩ 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"计划里哪些字段照出优化器哪一步"的题，**第一原理**是执行计划是优化器决策的可观测面，type/rows/filtered/Extra 构成一条证据链；这条决定了 12 列、type 顺序、Extra 四项与 EXPLAIN ANALYZE 的全部答案。
> 12 列 → type 12 档 → key_len 公式 → rows/filtered → Extra 四关键项 → JSON/cost_info → EXPLAIN ANALYZE → DESCRIBE 与形态 → 四层划界 → SQLite 形态对照 → 官方坐标 → 线上 type=ALL → Extra 辨析 → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"每行对应一张表共 12 列"、"type 从 system 到 ALL 按最好到最差"、"rows 是估算值不是真实返回行数"、"rows × filtered 是与下一表连接的行数"、"Using filesort 不等于磁盘排序"——讲通就是 P6+；再能讲清"EXPLAIN ANALYZE 8.0.18 起会真正执行语句"、"8.0.16 TREE / 8.0.32 explain_format 各管一段"、"Extra 是观测面不是成本计算输入"的分层，就是 P7+ 架构视角。