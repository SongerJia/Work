# 索引设计与 SQL 改写规约面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（《MySQL面试大知识点全表》#35 归型，主导档 P6）——按概念型考到区分度与选择性、等值列在前范围列在后、覆盖索引收益边界、前缀索引与 JOIN 列类型、OR/IN 改写与 index merge、多余索引代价与 type=ALL 排查、上线前 EXPLAIN 与灰度，但不要求背优化器全量源码行号；B 类节选给出官方手册口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`IndexDesignRewriteProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性选择性排序、最左前缀判定与形态-规约判定表复现设计链路，用静态台账整理官方 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 / 10.2.1.3 / 10.9.2 口径，并用 SQLite 内存库 EXPLAIN QUERY PLAN 做索引列/无索引列形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以 8.0 官方手册 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 / 10.2.1.16 / 10.2.1.3 / 10.9.2 / 15.8.2 / 10.8.2 与 10.2.1.19 LIMIT 口径为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"**——目标是把需要检查的行压到最小，而不是把索引数量堆到最多。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清第一原理与六段链、选择性与 most selective index、sorted array 与最左前缀 |
| **P6（中级）** | 讲清覆盖索引代价边界、前缀索引与 JOIN 列类型、index merge 四 flag、多余索引三重成本与 type=ALL 排查、官方口径与团队规约分野 |
| **P7+（高级/架构）** | 打通可行性 vs 代价选择、六形态与规约分工、四层证据力划界、#12/#14/#30/#31 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把"索引越多越好"当原则）
- 第二层 5 题平均 < 7 分 → 会背口诀、分不清官方口径与团队规约
- 第三层 4 题偏低 → 不会按官方口径与层级归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 索引设计基础薄弱 |
| 62~100 | 背得出口诀、说不清选择性与最左前缀，初级 |
| 101~140 | 选择性/前缀/覆盖索引/规约/ALL 排查扎实，P6 水平 |
| 141+ | 官方口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. 索引设计与改写的第一原理是什么？【P5】**
- 高分回答：**结论**：索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"；六段链是区分度与选择性 → 等值列在前、范围列在后 → 覆盖索引收益边界 → 避免 SELECT * → 分页/OR/IN 改写 → 上线前 EXPLAIN 与灰度。**原理**：两条动作指向同一个目标：把"需要检查的行"压到最小，而不是把"索引的数量"堆到最多。**证据**：① 段 `官方 10.3：The best way to improve the performance of SELECT operations is to create indexes on one or more of the columns that are tested in the query`、`官方 10.3：You must find the right balance to achieve fast queries using the optimal set of indexes`、`台账=第一原理：索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"`、`链=区分度与选择性 → 等值列在前、范围列在后 → 覆盖索引的收益边界 → 避免 SELECT * → 分页/OR/IN 改写 → 上线前 EXPLAIN 与灰度`、`口径=六段链是教学编排；官方 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 分属不同小节，不按本链逐项归类`、`口径="区分度""等值列在前、范围列在后""避免 SELECT *""上线前 EXPLAIN 与灰度"是工程/团队规约术语，官方只给"most selective index""leftmost prefix"等口径；不冒称官方原话`。**边界**：① 段是官方口径 + 教学编排；六段链是教学编排，官方 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 分属不同小节；"区分度""等值列在前、范围列在后""避免 SELECT *""上线前 EXPLAIN 与灰度"是工程/团队规约术语，官方只给 "most selective index""leftmost prefix" 等口径；全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"。反直觉点：\*\*"索引越多越好"恰好是官方 10.3 明确警告的反面\**。
- 评分：❌ "给每个查询列都建一个索引就行" 3 / ⭕ 第一原理 + 六段链 + 三处口径标注 6 / ✅ 加 ① 段官方原话、三条台账与教学/工程分类口径、全表 #35 边界 10

**2. 区分度与选择性怎么判定？【P5】**
- 高分回答：**结论**：官方 10.3.1：*"If there is a choice between multiple indexes, MySQL normally uses the index that finds the smallest number of rows (the most selective index)"*。教学模型 TOTAL=10000 下 user_id(distinct 8000) 选择性 0.8000、平均命中 1.2 行，created_day(365) 为 0.0365 / 27.4 行，status(3) 为 0.0003 / 3333.3 行，最优单列索引是 user_id。**原理**：选择性 = 不同值数 / 总行数，等值谓词平均命中行数 ≈ 总行数 / 不同值数；选择性越高，优化器越可能用它排除行。**证据**：② 段 `官方 10.3.1：To eliminate rows from consideration. If there is a choice between multiple indexes, MySQL normally uses the index that finds the smallest number of rows (the most selective index)`、`列=user_id distinct=8000 选择性=0.8000 等值平均命中行=1.2`、`列=created_day distinct=365 选择性=0.0365 等值平均命中行=27.4`、`列=status distinct=3 选择性=0.0003 等值平均命中行=3333.3`、`检查判据：选择性越高平均命中行越少，最优单列索引= user_id = True`、`口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图`。**边界**：② 段是官方 10.3.1 口径 + 确定性教学模型；"区分度"是工程词，官方用 "most selective index"，不映射 MySQL 的索引统计与直方图（#30）；固定 TOTAL=10000 与三个 distinct 值，不作 MySQL 实测。反直觉点：**低选择性列单独建索引通常收益低；能否进联合索引要看查询是否还需要它的排序/分组/覆盖能力，而不是一律当首列**——按 10.3.6 最左前缀做定位时，低选择性列放首列通常不推荐。
- 评分：❌ "status 选择性低，所以任何含它的索引都无效" 3 / ⭕ 选择性公式 + 三个固定列 + most selective index 口径 6 / ✅ 加 ② 段官方原话、三行形态、检查判据与教学模型参数边界 10

**3. "等值列在前、范围列在后"依据什么？【P5】**
- 高分回答：**结论**：官方 10.3.6 把多列索引视为 *"a sorted array"*，行值由索引列拼接而成，且 *"any leftmost prefix of the index can be used by the optimizer to look up rows"*，索引最多 16 列。教学判定里 `(tenant_id, status, created_at)` 支持等值+等值+范围、跳过 status 仍可用 tenant_id 前缀、单独范围 created_at 不可用、ORDER BY 前两列可用。**原理**：拼接值的排序数组只有在"前缀列都确定为等值"时才保持后续列有序；范围列之后的有序性消失，所以等值列要排在前面。**证据**：③ 段 `官方 10.3.6：A multiple-column index can be considered a sorted array, the rows of which contain values that are created by concatenating the values of the indexed columns`、`官方 10.3.6：If the table has a multiple-column index, any leftmost prefix of the index can be used by the optimizer to look up rows`、`官方 10.3.6：An index may consist of up to 16 columns`、`官方 10.3.1：To sort or group a table if the sorting or grouping is done on a leftmost prefix of a usable index`、`形态=等值 tenant_id + 等值 status + 范围 created_at 可用最左前缀=['tenant_id', 'status'] 判定=True`、`形态=等值 tenant_id + 范围 created_at（跳过 status） 可用最左前缀=['tenant_id'] 判定=True`、`形态=范围 created_at 单独 可用最左前缀=[] 判定=False`、`形态=ORDER BY tenant_id, status 可用最左前缀=['tenant_id', 'status'] 判定=True`、`检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= True`、`口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀`。**边界**：③ 段是官方 10.3.6 / 10.3.1 口径 + 教学判定；"等值列在前、范围列在后"是工程规约，官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀；10.3.1 另明确排序/分组落在可用索引最左前缀时可用索引；联合索引最左前缀细则归《MySQL 全表》#12。反直觉点：**"跳过 status 用 created_at 范围"不是索引失效**，而是只能用 tenant_id 这一段前缀。
- 评分：❌ "范围列之后的索引列完全不会被读取" 3 / ⭕ sorted array + 四个固定形态 + 口诀的规约属性 6 / ✅ 加 ③ 段官方原话群、四行判定、检查判据与 #12 归口 10

### 第二层：核心机制【区分中级水平】

**4. 覆盖索引的收益边界在哪？【P6】**
- 高分回答：**结论**：官方 10.3 把索引条目比作指向表行的指针，能快速确定哪些行匹配并取回其他列；10.2.1.16 明确 *"If the index does not contain all columns accessed by the query, the index is used only if index access is cheaper than other access methods"*。覆盖索引免回表，但前提是查询列都在索引里且索引访问更便宜。**原理**：覆盖索引省的是回表，代价是索引变宽；是否采用仍由代价比较决定，不是"建了就一定走"。**证据**：④ 段 `官方 10.3：The index entries act like pointers to the table rows, allowing the query to quickly determine which rows match a condition in the WHERE clause, and retrieve the other column values for those rows`、`官方 10.3.1：Indexes are used to find rows with specific column values quickly. Without an index, MySQL must begin with the first row and then read through the entire table to find the relevant rows`、`官方 10.3.1：An index that provides all the necessary results for a query is called a covering index`、`官方 10.2.1.16：If the index does not contain all columns accessed by the query, the index is used only if index access is cheaper than other access methods`、`台账=覆盖索引免回表，但只在"查询列都在索引里"且"索引访问比表扫描+排序便宜"时成立；SELECT * 会把回表代价推高，优化器可能放弃有序索引`、`口径="避免 SELECT *""覆盖索引"是工程规约与教学词；官方 10.2.1.16 的口径是代价比较，不是禁止 SELECT *`。**边界**：④ 段是官方 10.3 / 10.3.1 / 10.2.1.16 口径 + 工程规约；"避免 SELECT *""覆盖索引"是工程规约与教学词，官方 10.2.1.16 的口径是代价比较而非禁止 SELECT ；覆盖索引细则归《MySQL 全表》#12，EXPLAIN 的 `Using index` 字段归 #31。反直觉点：\*\*`SELECT *` 可能因回表代价压过有序索引*，优化器选的是代价不是"像不像能用索引"。
- 评分：❌ "覆盖索引一定比回表快，无需代价比较" 3 / ⭕ 指针口径 + 代价比较 + SELECT * 反例 6 / ✅ 加 ④ 段官方原话群、台账行与 #12/#31 归口 10

**5. 前缀索引与 JOIN 列类型要注意什么？【P6】**
- 高分回答：**结论**：官方 10.3.5：`col_name(N)` 只索引字符串前 N 个字符，`BLOB`/`TEXT` 必须指定前缀长度，DYNAMIC/COMPRESSED 行格式下 InnoDB 前缀上限 3072 字节，搜索词超过前缀长度时"index is used to exclude non-matching rows, and the remaining rows are examined"；10.3.1 另明确 JOIN 列声明为相同类型与大小时索引更高效。**原理**：前缀索引拿空间换 selectivity，超出前缀的部分要回行检查；JOIN 两侧类型/大小不一致会让索引使用变得低效。**证据**：⑤ 段 `官方 10.3.5：With col_name ( N ) syntax in an index specification for a string column, you can create an index that uses only the first N characters of the column`、`官方 10.3.5：When you index a BLOB or TEXT column, you must specify a prefix length for the index`、`官方 10.3.5：The prefix length limit is 3072 bytes for InnoDB tables that use the DYNAMIC or COMPRESSED row format`、`官方 10.3.5：If a search term exceeds the index prefix length, the index is used to exclude non-matching rows, and the remaining rows are examined for possible matches`、`官方 10.3.5 Note：Prefix limits are measured in bytes, whereas the prefix length in CREATE TABLE, ALTER TABLE, and CREATE INDEX statements is interpreted as number of characters for nonbinary string types (CHAR, VARCHAR, TEXT) and number of bytes for binary string types (BINARY, VARBINARY, BLOB)`、`官方 10.3.1：In joins, MySQL can use indexes on columns more efficiently if they are declared as the same type and size`、`台账=长字符串用前缀索引换索引体积；前缀长度要按选择性选，超过前缀长度时先排除再检查剩余行；JOIN 列类型与大小一致才更高效`、`边界=工程推论（非 10.3.5 明文）：前缀索引不能用于完整值的唯一性判断与覆盖索引；10.3.5 原文只给 col_name(N)、BLOB/TEXT 必选前缀、767/3072/1000 字节与超长"先排除再检查"；覆盖/排序限制不标成"10.3.5 口径"，也不是"前缀越长越好"`。**边界**：⑤ 段是官方 10.3.5 / 10.3.1 静态台账；**"前缀索引不能用于完整值唯一性判断与覆盖索引"是工程推论**，10.3.5 原文只给 `col_name(N)`、`BLOB`/`TEXT` 必选前缀、767/3072/1000 字节与超长"先排除再检查"，并没有这句明文，覆盖/排序限制不标成"10.3.5 口径"；官方 Note 明确**前缀限制按字节计**，而 `CREATE TABLE`/`ALTER TABLE`/`CREATE INDEX` 里的前缀长度对非二进制串按字符数、对二进制串按字节数解释；不是"前缀越长越好"。反直觉点：**前缀索引仍可能回行检查**，它只负责先排除明显不匹配的行。
- 评分：❌ "前缀索引能直接判断整列唯一性" 3 / ⭕ col_name(N) + 3072 字节 + 按字节计 Note + 超长排除再检查 + JOIN 类型一致 6 / ✅ 加 ⑤ 段官方原话群、按字节计 Note、工程推论标注与两条台账 10

**6. OR/IN 改写与 index merge 怎么划界？【P6】**
- 高分回答：**结论**：官方 10.2.1.3：index merge 用多次 range 扫描合并结果、且只合并单表索引扫描；10.9.2 给 `SET [GLOBAL|SESSION] optimizer_switch='command[,command]...'` 与四个 `index_merge*` flag（default on），另有 `prefer_ordering_index`、`condition_fanout_filter`。OR 跨两个单列索引可能触发 index merge，但好的联合索引通常更省一次合并。**原理**：index merge 是"事后拼多个单列索引"，联合索引是"事先按查询模式排好序列"；两者不是同一层设计决策。**证据**：⑥ 段 `官方 10.2.1.3：The Index Merge access method retrieves rows with multiple range scans and merges their results into one`、`官方 10.2.1.3：This access method merges index scans from a single table only, not scans across multiple tables`、`官方 10.9.2：SET [GLOBAL|SESSION] optimizer_switch='command[,command]...'`、`官方 10.9.2：index_merge / index_merge_union / index_merge_sort_union / index_merge_intersection（default on）`、`官方 10.9.2：prefer_ordering_index（default on）/ condition_fanout_filter（default on）`、`台账=OR 条件可能触发 index merge（只合并单表扫描），但好的联合索引通常更省；分页与 IN 改写属工程规约，10.2.1.19 只给 LIMIT 优化`、`台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；不把 optimizer_switch 当"改写手段"推销，它是限位开关`；⑧ 段 `形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge`。**边界**：⑥ 段是官方 10.2.1.3 / 10.9.2 / 15.8.2 口径 + 工程规约；分页与 IN 改写属工程规约，10.2.1.19 只给 LIMIT 优化；上线前 EXPLAIN 与灰度是团队规约，EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目；不把 optimizer_switch 当"改写手段"推销，它是限位开关。反直觉点：**关掉 `index_merge` flag 是限位手段，不是索引设计方案**。
- 评分：❌ "OR 一定要拆成 UNION ALL" 3 / ⭕ 单表限定 + 四 flag + 改写规约与 EXPLAIN 归口 6 / ✅ 加 ⑥⑧ 段坐标、官方原话群与两条台账、10.9.2/15.8.2/10.8.2 划界 10

**7. type=ALL 一定是索引设计失败吗？【P6】**
- 高分回答：**结论**：不是。10.2.1.23 列出常见情形：表太小（少于 10 行且行短）、ON/WHERE 无可用限制、常量覆盖表太大一部分、经另一列使用低基数键；排查手段是 `ANALYZE TABLE tbl_name` 更新键分布、`FORCE INDEX` 验证假设、`--max-seeks-for-key=1000` 作诊断假设。**原理**：优化器按代价选择全表扫描有时是正确解；规约的价值在于"能验证它是不是正确解"，而不是一律消灭 ALL。**证据**：⑦ 段 `官方 10.3：Although it can be tempting to create an indexes for every possible column used in a query, unnecessary indexes waste space and waste time for MySQL to determine which indexes to use`、`官方 10.3：Indexes also add to the cost of inserts, updates, and deletes because each index must be updated`、`官方 10.2.1.23：The output from EXPLAIN shows ALL in the type column when MySQL uses a full table scan to resolve a query`、`官方 10.2.1.23：The table is so small that it is faster to perform a table scan than to bother with a key lookup`、`官方 10.2.1.23：There are no usable restrictions in the ON or WHERE clause for indexed columns`、`官方 10.2.1.23：You are comparing indexed columns with constant values and MySQL has calculated (based on the index tree) that the constants cover too large a part of the table and that a table scan would be faster`、`官方 10.2.1.23：You are using a key with low cardinality (many rows match the key value) through another column`、`官方 10.2.1.23：Use ANALYZE TABLE tbl_name to update the key distributions for the scanned table`、`官方 10.2.1.23：Use FORCE INDEX for the scanned table to tell MySQL that table scans are very expensive compared to using the given index`、`官方 10.2.1.23：Start mysqld with the --max-seeks-for-key=1000 option or use SET max_seeks_for_key=1000`、`台账=索引占空间、拖慢 DML、还增加优化器挑索引的时间；type=ALL 有时是正确选择（表小/低基数/常量覆盖太大）`、`台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写`；⑥ 段 `台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目`。**边界**：⑦⑥ 段是官方 10.3 / 10.2.1.23 口径 + 工程规约；`FORCE INDEX` 只作假设验证，不当常规改写；`max_seeks_for_key` 是让优化器假设单次键扫描不超过 1000 次查找的诊断参数；`EXPLAIN` 的 `type` 字段定义归《MySQL 全表》#31。反直觉点：**"看到 ALL 就加索引"可能是在给一张 10 行的小表加负担**。
- 评分：❌ "type=ALL 必须消灭" 3 / ⭕ 四类情形 + 三种排查手段 + ALL 的字段归口 6 / ✅ 加 ⑦⑥ 段坐标、官方原话群与两条台账、#31 归口 10

**8. "索引越多越好"错在哪？【P6】**
- 高分回答：**结论**：官方 10.3 明确 *"unnecessary indexes waste space and waste time for MySQL to determine which indexes to use"*、*"Indexes also add to the cost of inserts, updates, and deletes because each index must be updated"*，并要求 *"find the right balance to achieve fast queries using the optimal set of indexes"。\*\*原理*：索引的收益在 SELECT，成本在空间、DML 与优化器挑索引的时间；规约要按查询模式选"最优集合"而非"全量集合"。**证据**：⑦ 段 `官方 10.3：Although it can be tempting to create an indexes for every possible column used in a query, unnecessary indexes waste space and waste time for MySQL to determine which indexes to use`、`官方 10.3：Indexes also add to the cost of inserts, updates, and deletes because each index must be updated`、`台账=索引占空间、拖慢 DML、还增加优化器挑索引的时间；type=ALL 有时是正确选择（表小/低基数/常量覆盖太大）`；① 段 `官方 10.3：You must find the right balance to achieve fast queries using the optimal set of indexes`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"`；⑧ 段 `检查判据：六形态各落一条规约且互不重复= True`、`口径=教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目`。**边界**：⑦⑧① 段是官方口径 + 教学判定表；全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；DDL/Online DDL 与索引变更归《MySQL 全表》#14，索引统计与代价归 #30。反直觉点：**加索引会让写入变慢，这是官方明写的成本，不是玄学**。
- 评分：❌ "索引越多越快，写慢一点无所谓" 3 / ⭕ 三重成本 + 最优集合 + 判定表分工 6 / ✅ 加 ⑦①⑧ 段坐标、官方原话群与全表 #35 边界、#14/#30 归口 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 六类形态分别落到哪条规约？【P7】**
- 高分回答：**结论**：教学判定表：高选择性等值列 → 单列索引或联合索引首列；等值+范围混合 → 等值列在前、范围列在后；只查少量列且高频 → 评估覆盖索引；OR 跨两个单列索引 → 评估联合索引并留意 index merge；深分页 → 书签式/延迟关联改写；上线前 → EXPLAIN + 灰度。**原理**：形态决定规约，规约决定"改索引还是改 SQL"；把两类动作混在一起，评审时就没法落到可检查项。**证据**：⑧ 段 `形态=高选择性等值列 → 规约=单列索引或联合索引首列`、`形态=等值 + 范围混合 → 规约=等值列在前、范围列在后`、`形态=只查少量列且高频 → 规约=评估覆盖索引`、`形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge`、`形态=深分页 → 规约=书签式/延迟关联改写`、`形态=上线前 → 规约=EXPLAIN + 灰度`、`检查判据：六形态各落一条规约且互不重复= True`、`口径=教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目`；③ 段 `口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀`；⑥ 段 `台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目`。**边界**：⑧ 段是确定性教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目；深分页改写归《MySQL 全表》#34，最左前缀与覆盖索引细则归 #12。反直觉点：**"上线前 EXPLAIN + 灰度"也是一条规约**，不是题目外的客套话。
- 评分：❌ "规约只管建索引，不管上线流程" 3 / ⭕ 六形态六规约 + 互不重复 + 教学/团队口径 6 / ✅ 加 ⑧③⑥ 段坐标、六行判定与检查判据、#12/#34 归口 10

**10. 概念型题目该给到什么颗粒度？【P7】**
- 高分回答：**结论**：给**官方章节与结构口径**（10.3、10.3.1、10.3.5、10.3.6、10.2.1.23、10.2.1.3、10.9.2、15.8.2、10.8.2），**不背优化器全量源码行号**；教学判定、工程规约与静态台账必须显式标注。**原理**：概念型的考察点是"形态 → 规约 → 代价"这条因果链，确定性判定与官方口径可逐段复核，源码行号不构成证据。**证据**：⑪ 段 `10.3 Optimization and Indexes：索引收益、多余索引的代价、平衡最优索引集`、`10.3.1 How MySQL Uses Indexes：most selective index、最左前缀、ORDER BY/GROUP BY 最左前缀、JOIN 列同类型同大小`、`10.3.5 Column Indexes：col_name(N) 前缀索引、BLOB/TEXT 必须指定前缀、767/3072/1000 字节、前缀限制按字节计 Note、超过前缀先排除再检查`、`10.3.6 Multiple-Column Indexes：sorted array、最多 16 列、any leftmost prefix`、`10.2.1.23 Avoiding Full Table Scans：type=ALL 四类情形（表小 / 无可用限制 / 常量覆盖太大 / 低基数键）、ANALYZE TABLE / FORCE INDEX / max_seeks_for_key`、`10.2.1.3 Index Merge Optimization / 10.9.2 Switchable Optimizations / 15.8.2 EXPLAIN Statement / 10.8.2 EXPLAIN Output Format`；⑫ 段 `选择性排序、最左前缀判定、形态-规约判定表均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL 优化器、索引统计与 optimizer_switch 实现`。**边界**：本份考到章节与参数但不背全量源码行号；`EXPLAIN` 字段定义归《MySQL 全表》#31，慢日志与性能视图归 #32。反直觉点：**"概念型"不等于背参数默认值**，参数要挂在"它决定哪条规约"上讲。
- 评分：❌ "概念型就要报出优化器源码行号" 3 / ⭕ 章节/结构级口径 + 不背行号 + 四层标注 6 / ✅ 加 ⑪⑫ 段坐标与 #31/#32 归口 10

**11. "高选择性"能当成执行结论吗？【P7】**
- 高分回答：**结论**：不能。② 段是确定性教学模型，官方 10.3.1 只说"normally uses the index that finds the smallest number of rows"；10.2.1.16 明确索引未含全部查询列时只在索引访问更便宜时才用，10.2.1.23 还给表太小/低基数/常量覆盖太大时全表扫描更快的情形。**原理**："理论上最优"是选择性判断，"会不会用"是代价选择；把教学判定当执行结论，会把模型输出误报成 MySQL 实测。**证据**：② 段 `口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图`；④ 段 `官方 10.2.1.16：If the index does not contain all columns accessed by the query, the index is used only if index access is cheaper than other access methods`、`台账=覆盖索引免回表，但只在"查询列都在索引里"且"索引访问比表扫描+排序便宜"时成立；SELECT * 会把回表代价推高，优化器可能放弃有序索引`；⑦ 段 `官方 10.2.1.23：The table is so small that it is faster to perform a table scan than to bother with a key lookup`、`官方 10.2.1.23：You are using a key with low cardinality (many rows match the key value) through another column`、`台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写`。**边界**：②④⑦ 段是官方口径 + 教学划界；成本模型与统计信息归《MySQL 全表》#30；ANALYZE TABLE 更新键分布、FORCE INDEX 验证假设才是排查顺序；不把探针输出当 MySQL 实测。反直觉点：**"选择性最高的列"常常正是优化器放弃它的理由之一**（回表代价）。
- 评分：❌ "选择性最高的索引一定出现在 EXPLAIN 的 key 里" 3 / ⭕ 可行性 vs 代价选择 + 三类 ALL 反例 + 排查顺序 6 / ✅ 加 ②④⑦ 段坐标、官方原话与 #30 归口 10

**12. 综合题：逐段归因 12 段输出并给出三条边界声明【P7】**
- 高分回答：**结论**：`IndexDesignRewriteProbe` 的 12 段把"第一原理与六段链 → 选择性判定 → 最左前缀与等值/范围 → 覆盖索引与 SELECT * → 前缀索引与列类型 → 改写规约与可切换优化 → 索引过多代价与全表扫描 → 形态-规约判定表 → 四层划界 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且连跑 3 次逐字一致。**原理**：选择性排序、最左前缀判定与形态-规约判定表都是确定性的，不依赖调度/时间/机型，才能逐段复核；凡类比与官方口径必须显式标注。**证据**：② 段 `检查判据：选择性越高平均命中行越少，最优单列索引= user_id = True`；③ 段 `检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= True`；⑧ 段 `检查判据：六形态各落一条规约且互不重复= True`；⑩ 段 `检查判据：索引列走查找、无索引列走全扫的布尔判定同时成立= True`、`口径标注=只打印固定布尔与中文说明，不打印 SQLite 计划原文；SQLite 没有 optimizer_switch、没有覆盖索引的 Using index 字段、没有 InnoDB 回表实现`；⑫ 段 `三条可检查判据：选择性排序与最左前缀能否逐项验算 / 六形态与规约是否互不串台 / 工程规约与官方口径是否明确标注`。**边界**：探针基线是 Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）；选择性排序、最左前缀判定、形态-规约判定表均为教学模型与官方口径静态整理、**不作 MySQL 运行结论**；⑩ 段不映射 MySQL 优化器、索引统计与 optimizer_switch 实现。反直觉点：⑫ 段收敛成三条**可检查判据**（选择性排序与最左前缀能否逐项验算 / 六形态与规约是否互不串台 / 工程规约与官方口径是否明确标注）。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与教学模型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 线上出现 type=ALL 怎么排查？【P6】**
- 高分回答：**结论**：先看 10.2.1.23 四类情形（表小 / 无可用限制 / 常量覆盖太大 / 低基数键）→ `ANALYZE TABLE tbl_name` 更新键分布 → 用 `FORCE INDEX` 验证"全表扫描很贵"的假设 → 必要时 `max_seeks_for_key=1000` 作诊断 → 再回到 #30 的统计与代价 → 最后才是 #35 的索引设计与改写规约。**原理**：`type=ALL` 是观测结果，成因可能在数据分布、谓词形态、统计信息、代价四处，不先建索引。**证据**：⑦ 段 `官方 10.2.1.23：The output from EXPLAIN shows ALL in the type column when MySQL uses a full table scan to resolve a query`、`官方 10.2.1.23：The table is so small that it is faster to perform a table scan than to bother with a key lookup`、`官方 10.2.1.23：There are no usable restrictions in the ON or WHERE clause for indexed columns`、`官方 10.2.1.23：You are comparing indexed columns with constant values and MySQL has calculated (based on the index tree) that the constants cover too large a part of the table and that a table scan would be faster`、`官方 10.2.1.23：You are using a key with low cardinality (many rows match the key value) through another column`、`官方 10.2.1.23：Use ANALYZE TABLE tbl_name to update the key distributions for the scanned table`、`官方 10.2.1.23：Use FORCE INDEX for the scanned table to tell MySQL that table scans are very expensive compared to using the given index`、`官方 10.2.1.23：Start mysqld with the --max-seeks-for-key=1000 option or use SET max_seeks_for_key=1000`、`台账=索引占空间、拖慢 DML、还增加优化器挑索引的时间；type=ALL 有时是正确选择（表小/低基数/常量覆盖太大）`、`台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写`；⑨ 段 `EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；分页/计数改写归 #34`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"`；⑧ 段 `形态=高选择性等值列 → 规约=单列索引或联合索引首列`、`形态=等值 + 范围混合 → 规约=等值列在前、范围列在后`、`形态=只查少量列且高频 → 规约=评估覆盖索引`、`形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge`、`形态=深分页 → 规约=书签式/延迟关联改写`、`形态=上线前 → 规约=EXPLAIN + 灰度`。**边界**：⑦⑨⑧ 段是官方口径 + 教学划界；别一上来归因于隔离级别或行锁（#20/#23/#25）；`EXPLAIN ANALYZE` 实测口径归《MySQL 全表》#31，慢日志归 #32。反直觉点：**`FORCE INDEX` 在这里是验假设的探针，不是上线方案**。
- 评分：❌ "看到 ALL 就先建个索引" 3 / ⭕ 四类成因 → 三种排查 → 统计代价 → 规约治理 6 / ✅ 加 ⑦⑨⑧ 段坐标、官方原话群与 #30/#31/#32/#35 划界 10

**14. 改写规约与 optimizer_switch 怎么分治？【P7】**
- 高分回答：**结论**：规约作用于"SQL 与索引形态"（等值列在前、评估覆盖索引、书签式/延迟关联、避免 SELECT *）；`optimizer_switch` 的 `index_merge*`、`prefer_ordering_index`、`condition_fanout_filter` 是 10.9.2 的限位开关，不能替代设计。\*原理*：形态问题改查询与索引，限位问题才动 flag；顺序反了会把"设计欠账"固化为全局/会话开关。**证据**：⑥ 段 `官方 10.9.2：SET [GLOBAL|SESSION] optimizer_switch='command[,command]...'`、`官方 10.9.2：index_merge / index_merge_union / index_merge_sort_union / index_merge_intersection（default on）`、`官方 10.9.2：prefer_ordering_index（default on）/ condition_fanout_filter（default on）`、`台账=OR 条件可能触发 index merge（只合并单表扫描），但好的联合索引通常更省；分页与 IN 改写属工程规约，10.2.1.19 只给 LIMIT 优化`、`台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；不把 optimizer_switch 当"改写手段"推销，它是限位开关`；⑧ 段 `形态=高选择性等值列 → 规约=单列索引或联合索引首列`、`形态=等值 + 范围混合 → 规约=等值列在前、范围列在后`、`形态=只查少量列且高频 → 规约=评估覆盖索引`、`形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge`、`形态=深分页 → 规约=书签式/延迟关联改写`、`形态=上线前 → 规约=EXPLAIN + 灰度`、`检查判据：六形态各落一条规约且互不重复= True`；③ 段 `口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀`。**边界**：⑥⑧③ 段是官方 10.9.2 口径 + 工程规约；`SET [GLOBAL|SESSION]` 的作用域要写清，不把会话级试验写成全局变更；`EXPLAIN` 语法归 15.8.2、字段定义归 10.8.2；规约是团队一致性约定（全表 #35 边界）。反直觉点：**`index_merge=off` 只是关掉一种兜底形态**，不会把两个单列索引变成一个好联合索引。
- 评分：❌ "关掉 index_merge 就等于做好了索引设计" 3 / ⭕ 两类动作 + 四 flag + 作用域与规约属性 6 / ✅ 加 ⑥⑧③ 段坐标、官方原话与全表 #35 边界、15.8.2/10.8.2 归口 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用六段链台账而不是跑 MySQL 索引设计 ② ② 段为什么把 most selective index 口径与三个固定列并排 ③ ③ 段为什么把 sorted array 与四个前缀形态并排 ④ ④⑤ 段为什么把覆盖索引边界与前缀索引口径分开列 ⑤ ⑥⑦ 段为什么把改写规约与全表扫描排查分层 ⑥ ⑩ 段为什么用 SQLite 的索引列/无索引列计划做形态对照。**原理**：概念型考察的是"形态 → 规约 → 代价"这条因果链，确定性判定比机器相关的执行输出更有证据价值；凡类比、静态口径、公式必须显式标注。**证据**：② 段 `检查判据：选择性越高平均命中行越少，最优单列索引= user_id = True`、`口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图`；③ 段 `检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= True`、`口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀`；⑧ 段 `检查判据：六形态各落一条规约且互不重复= True`；⑩ 段 `口径标注=只打印固定布尔与中文说明，不打印 SQLite 计划原文；SQLite 没有 optimizer_switch、没有覆盖索引的 Using index 字段、没有 InnoDB 回表实现`；⑫ 段 `三条可检查判据：选择性排序与最左前缀能否逐项验算 / 六形态与规约是否互不串台 / 工程规约与官方口径是否明确标注`。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到章节与参数但不背全量源码行号。**生成时抓回的一处自身问题**：③ 段首版用 `IDX[:len(used)] == used` 判前缀，空前缀恒为 True，导致"单独范围 created_at"被误判可用、与检查判据文案自相矛盾；改成 `bool(used) and ...` 且检查判据由 `res == [True, True, False, True]` 实测算出才闭合——这条"判定与文案必须同源"写进六问与速记卡。反直觉点：讲"让谓词可索引"的探针，自己的**前缀判定**先得过一遍自检。
- 评分：❌ "必须跑 MySQL 索引设计才算数" 3 / ⭕ 六问 + 判定/台账/类比三层边界 + 生成时抓回的前缀判定自洽问题 6 / ✅ 加六问逐条坐标、②③⑧⑩ 段可证伪对照、⑩ 段 SQLite 取舍与文案稳定性原则 10

**16. 四层证据力怎么在每处显式标注？【P7】**
- 高分回答：**结论**：四层是**官方手册口径**（10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 / 10.2.1.3 / 10.9.2 / 15.8.2 / 10.8.2）、**确定性教学模型**（② 段选择性排序、③ 段最左前缀判定、⑧ 段形态-规约判定表）、**工程/静态台账**（①④⑤⑥⑦⑨⑪ 段规约、前缀索引与坐标）、**SQLite 形态对照**（⑩ 段索引列/无索引列计划布尔）。**原理**：概念型题目最容易被"我调过 optimizer_switch"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实行为对齐。**证据**：② 段 `口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图`；③ 段 `口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀`；⑧ 段 `口径=教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目`；⑩ 段 `口径标注=只打印固定布尔与中文说明，不打印 SQLite 计划原文；SQLite 没有 optimizer_switch、没有覆盖索引的 Using index 字段、没有 InnoDB 回表实现`；⑫ 段 `选择性排序、最左前缀判定、形态-规约判定表均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论`、`本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL 优化器、索引统计与 optimizer_switch 实现`。**边界**：SQLite 没有 `optimizer_switch`、没有覆盖索引的 `Using index` 字段、没有 InnoDB 回表实现；真实索引设计与改写行为归《MySQL 全表》#35 官方口径，字段判读归 #31。反直觉点：**"都能用索引查找"不等于"字段与参数口径相同"**。
- 评分：❌ "探针输出即 MySQL 索引设计实测" 3 / ⭕ 四层证据力划界 + 教学复现性质 + 三处未模拟声明 6 / ✅ 加 ②③⑧⑩⑫ 段坐标、SQLite 不映射清单与 #31 归口 10

**17. "上线前 EXPLAIN 与灰度"算不算官方口径？【P6】**
- 高分回答：**结论**：不算。EXPLAIN 的**语法**归 15.8.2 EXPLAIN Statement、字段定义归 10.8.2 EXPLAIN Output Format；"上线前 EXPLAIN 与灰度、回滚"是团队一致性规约，官方手册不提供这条流程。10.2.1.23 给的是 ANALYZE TABLE / FORCE INDEX / max_seeks_for_key 等排查手段。**原理**：把流程规约冒充官方条目，会在追问"手册哪一节写了灰度"时失守；正确做法是标明"官方给语法与字段，团队给评审纪律"。**证据**：⑥ 段 `台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；不把 optimizer_switch 当"改写手段"推销，它是限位开关`；⑦ 段 `官方 10.2.1.23：Use ANALYZE TABLE tbl_name to update the key distributions for the scanned table`、`官方 10.2.1.23：Use FORCE INDEX for the scanned table to tell MySQL that table scans are very expensive compared to using the given index`、`台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写`；① 段 `口径=六段链是教学编排；官方 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 分属不同小节，不按本链逐项归类`、`口径="区分度""等值列在前、范围列在后""避免 SELECT *""上线前 EXPLAIN 与灰度"是工程/团队规约术语，官方只给"most selective index""leftmost prefix"等口径；不冒称官方原话`。**边界**：⑥⑦① 段是官方口径 + 工程规约；全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；`EXPLAIN ANALYZE` 与 FORMAT=TREE 的字段口径归《MySQL 全表》#31，不与慢日志（#32）混用。反直觉点：**"官方支持 EXPLAIN"和"官方要求上线前灰度"是两回事**。
- 评分：❌ "上线前灰度是 MySQL 官方规约" 3 / ⭕ 语法/字段归口 + 规约属性 + 三种排查手段 6 / ✅ 加 ⑥⑦① 段坐标、官方原话与全表 #35 边界、#31/#32 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`IndexDesignRewriteProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
"""《索引设计与 SQL 改写规约》教学探针（MySQL #35）
确定性：选择性排序、最左前缀判定、形态-规约判定表、SQLite 计划形态布尔。
沙盒无 MySQL 服务端；不声称跑过 MySQL，不把输出当 MySQL 实测。
"""
import sqlite3

print('① 第一原理与六段链台账（全表 #35 / 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 官方口径 + 教学编排）')
print('   官方 10.3：The best way to improve the performance of SELECT operations is to create indexes on one or more of the columns that are tested in the query')
print('   官方 10.3：You must find the right balance to achieve fast queries using the optimal set of indexes')
print('   台账=第一原理：索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"')
print('   链=区分度与选择性 → 等值列在前、范围列在后 → 覆盖索引的收益边界 → 避免 SELECT * → 分页/OR/IN 改写 → 上线前 EXPLAIN 与灰度')
print('   口径=六段链是教学编排；官方 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 分属不同小节，不按本链逐项归类')
print('   口径="区分度""等值列在前、范围列在后""避免 SELECT *""上线前 EXPLAIN 与灰度"是工程/团队规约术语，官方只给"most selective index""leftmost prefix"等口径；不冒称官方原话')
print('   边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"')

print('② 区分度与选择性判定（10.3.1 官方口径 + 确定性教学模型实测）')
print('   官方 10.3.1：To eliminate rows from consideration. If there is a choice between multiple indexes, MySQL normally uses the index that finds the smallest number of rows (the most selective index)')
TOTAL = 10000
cols = [('status', 3), ('user_id', 8000), ('created_day', 365)]
ordered = sorted(cols, key=lambda x: -x[1])
for name, distinct in ordered:
    print(f'   列={name} distinct={distinct} 选择性={distinct/TOTAL:.4f} 等值平均命中行={TOTAL/distinct:.1f}')
ok = [x[1] / TOTAL for x in ordered] == sorted([x[1] / TOTAL for x in ordered], reverse=True) and ordered[0][0] == 'user_id'
print(f'   检查判据：选择性越高平均命中行越少，最优单列索引= {ordered[0][0]} = {ok}')
print('   口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图')

print('③ 等值列在前、范围列在后与最左前缀（10.3.6 / 10.3.1 官方口径 + 教学判定）')
print('   官方 10.3.6：A multiple-column index can be considered a sorted array, the rows of which contain values that are created by concatenating the values of the indexed columns')
print('   官方 10.3.6：If the table has a multiple-column index, any leftmost prefix of the index can be used by the optimizer to look up rows')
print('   官方 10.3.6：An index may consist of up to 16 columns')
print('   官方 10.3.1：To sort or group a table if the sorting or grouping is done on a leftmost prefix of a usable index')
IDX = ['tenant_id', 'status', 'created_at']
forms = [('等值 tenant_id + 等值 status + 范围 created_at', ['tenant_id', 'status']),
         ('等值 tenant_id + 范围 created_at（跳过 status）', ['tenant_id']),
         ('范围 created_at 单独', []),
         ('ORDER BY tenant_id, status', ['tenant_id', 'status'])]
res = []
for f, used in forms:
    ok = bool(used) and IDX[:len(used)] == used
    res.append(ok)
    print(f'   形态={f} 可用最左前缀={used} 判定={ok}')
print(f'   检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= {res == [True, True, False, True]}')
print('   口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀')

print('④ 覆盖索引收益边界与避免 SELECT *（10.3.1 / 10.2.1.16 官方口径 + 工程规约）')
print('   官方 10.3：The index entries act like pointers to the table rows, allowing the query to quickly determine which rows match a condition in the WHERE clause, and retrieve the other column values for those rows')
print('   官方 10.3.1：Indexes are used to find rows with specific column values quickly. Without an index, MySQL must begin with the first row and then read through the entire table to find the relevant rows')
print('   官方 10.3.1：An index that provides all the necessary results for a query is called a covering index')
print('   官方 10.2.1.16：If the index does not contain all columns accessed by the query, the index is used only if index access is cheaper than other access methods')
print('   台账=覆盖索引免回表，但只在"查询列都在索引里"且"索引访问比表扫描+排序便宜"时成立；SELECT * 会把回表代价推高，优化器可能放弃有序索引')
print('   口径="避免 SELECT *""覆盖索引"是工程规约与教学词；官方 10.2.1.16 的口径是代价比较，不是禁止 SELECT *')

print('⑤ 前缀索引与列类型一致性台账（10.3.5 / 10.3.1 官方口径）')
print('   官方 10.3.5：With col_name ( N ) syntax in an index specification for a string column, you can create an index that uses only the first N characters of the column')
print('   官方 10.3.5：When you index a BLOB or TEXT column, you must specify a prefix length for the index')
print('   官方 10.3.5：The prefix length limit is 3072 bytes for InnoDB tables that use the DYNAMIC or COMPRESSED row format')
print('   官方 10.3.5：If a search term exceeds the index prefix length, the index is used to exclude non-matching rows, and the remaining rows are examined for possible matches')
print('   官方 10.3.5 Note：Prefix limits are measured in bytes, whereas the prefix length in CREATE TABLE, ALTER TABLE, and CREATE INDEX statements is interpreted as number of characters for nonbinary string types (CHAR, VARCHAR, TEXT) and number of bytes for binary string types (BINARY, VARBINARY, BLOB)')
print('   官方 10.3.1：In joins, MySQL can use indexes on columns more efficiently if they are declared as the same type and size')
print('   台账=长字符串用前缀索引换索引体积；前缀长度要按选择性选，超过前缀长度时先排除再检查剩余行；JOIN 列类型与大小一致才更高效')
print('   边界=工程推论（非 10.3.5 明文）：前缀索引不能用于完整值的唯一性判断与覆盖索引；10.3.5 原文只给 col_name(N)、BLOB/TEXT 必选前缀、767/3072/1000 字节与超长"先排除再检查"；覆盖/排序限制不标成"10.3.5 口径"，也不是"前缀越长越好"')

print('⑥ 改写规约与可切换优化台账（10.2.1.3 / 10.9.2 / 15.8.2 官方口径 + 工程规约）')
print('   官方 10.2.1.3：The Index Merge access method retrieves rows with multiple range scans and merges their results into one')
print('   官方 10.2.1.3：This access method merges index scans from a single table only, not scans across multiple tables')
print('   官方 10.9.2：SET [GLOBAL|SESSION] optimizer_switch=\'command[,command]...\'')
print('   官方 10.9.2：index_merge / index_merge_union / index_merge_sort_union / index_merge_intersection（default on）')
print('   官方 10.9.2：prefer_ordering_index（default on）/ condition_fanout_filter（default on）')
print('   台账=OR 条件可能触发 index merge（只合并单表扫描），但好的联合索引通常更省；分页与 IN 改写属工程规约，10.2.1.19 只给 LIMIT 优化')
print('   台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目')
print('   边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；不把 optimizer_switch 当"改写手段"推销，它是限位开关')

print('⑦ 索引过多的代价与全表扫描排查（10.3 / 10.2.1.23 官方口径）')
print('   官方 10.3：Although it can be tempting to create an indexes for every possible column used in a query, unnecessary indexes waste space and waste time for MySQL to determine which indexes to use')
print('   官方 10.3：Indexes also add to the cost of inserts, updates, and deletes because each index must be updated')
print('   官方 10.2.1.23：The output from EXPLAIN shows ALL in the type column when MySQL uses a full table scan to resolve a query')
print('   官方 10.2.1.23：The table is so small that it is faster to perform a table scan than to bother with a key lookup')
print('   官方 10.2.1.23：There are no usable restrictions in the ON or WHERE clause for indexed columns')
print('   官方 10.2.1.23：You are comparing indexed columns with constant values and MySQL has calculated (based on the index tree) that the constants cover too large a part of the table and that a table scan would be faster')
print('   官方 10.2.1.23：You are using a key with low cardinality (many rows match the key value) through another column')
print('   官方 10.2.1.23：Use ANALYZE TABLE tbl_name to update the key distributions for the scanned table')
print('   官方 10.2.1.23：Use FORCE INDEX for the scanned table to tell MySQL that table scans are very expensive compared to using the given index')
print('   官方 10.2.1.23：Start mysqld with the --max-seeks-for-key=1000 option or use SET max_seeks_for_key=1000')
print('   台账=索引占空间、拖慢 DML、还增加优化器挑索引的时间；type=ALL 有时是正确选择（表小/低基数/常量覆盖太大）')
print('   台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写')

print('⑧ 形态-规约判定表（确定性教学模型实测）')
forms = [('高选择性等值列', '单列索引或联合索引首列'), ('等值 + 范围混合', '等值列在前、范围列在后'),
         ('只查少量列且高频', '评估覆盖索引'), ('OR 跨两个单列索引', '评估联合索引，留意 index merge'),
         ('深分页', '书签式/延迟关联改写'), ('上线前', 'EXPLAIN + 灰度')]
for f, act in forms:
    print(f'   形态={f} → 规约={act}')
print('   检查判据：六形态各落一条规约且互不重复=', len({a for _, a in forms}) == 6)
print('   口径=教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目')

print('⑨ 与 #12 / #14 / #30 / #31 的划界台账')
print('   索引设计与 SQL 改写规约归《MySQL 全表》#35；联合索引最左前缀与覆盖索引归 #12')
print('   DDL/Online DDL 与索引变更归《MySQL 全表》#14；优化器成本与统计信息归 #30')
print('   EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；分页/计数改写归 #34')
print('   边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"')

print('⑩ SQLite 形态对照（内存库 EXPLAIN QUERY PLAN 布尔，非 MySQL 实测）')
c = sqlite3.connect(':memory:', isolation_level=None)
c.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, a INTEGER, b INTEGER)')
c.execute('CREATE INDEX i_a ON t(a)')
c.executemany('INSERT INTO t VALUES (?,?,?)', [(i, i % 7, i) for i in range(1, 101)])
p1 = ' '.join(str(x[3]) for x in c.execute('EXPLAIN QUERY PLAN SELECT a FROM t WHERE a = 3').fetchall())
p2 = ' '.join(str(x[3]) for x in c.execute('EXPLAIN QUERY PLAN SELECT b FROM t WHERE b = 3').fetchall())
c.close()
print(f'   形态对照=索引列 a 的计划含 INDEX={"INDEX" in p1 or "SEARCH" in p1}；无索引列 b 的计划含 SCAN={"SCAN" in p2}')
print('   检查判据：索引列走查找、无索引列走全扫的布尔判定同时成立=', ('INDEX' in p1 or 'SEARCH' in p1) and 'SCAN' in p2)
print('   口径标注=只打印固定布尔与中文说明，不打印 SQLite 计划原文；SQLite 没有 optimizer_switch、没有覆盖索引的 Using index 字段、没有 InnoDB 回表实现')

print('⑪ 官方章节坐标台账（静态口径）')
print('   10.3 Optimization and Indexes：索引收益、多余索引的代价、平衡最优索引集')
print('   10.3.1 How MySQL Uses Indexes：most selective index、最左前缀、ORDER BY/GROUP BY 最左前缀、JOIN 列同类型同大小')
print('   10.3.5 Column Indexes：col_name(N) 前缀索引、BLOB/TEXT 必须指定前缀、767/3072/1000 字节、前缀限制按字节计 Note、超过前缀先排除再检查')
print('   10.3.6 Multiple-Column Indexes：sorted array、最多 16 列、any leftmost prefix')
print('   10.2.1.23 Avoiding Full Table Scans：type=ALL 四类情形（表小 / 无可用限制 / 常量覆盖太大 / 低基数键）、ANALYZE TABLE / FORCE INDEX / max_seeks_for_key')
print('   10.2.1.3 Index Merge Optimization / 10.9.2 Switchable Optimizations / 15.8.2 EXPLAIN Statement / 10.8.2 EXPLAIN Output Format')

print('⑫ 边界台账与交付结论')
print('   全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"')
print('   选择性排序、最左前缀判定、形态-规约判定表均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论')
print('   本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL 优化器、索引统计与 optimizer_switch 实现')
print('   索引设计与改写规约归《MySQL 全表》#35；最左前缀归 #12；DDL 归 #14；成本统计归 #30；EXPLAIN 字段归 #31')
print('   第一原理=索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"')
print('   三条可检查判据：选择性排序与最左前缀能否逐项验算 / 六形态与规约是否互不串台 / 工程规约与官方口径是否明确标注')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与六段链台账（全表 #35 / 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 官方口径 + 教学编排）
   官方 10.3：The best way to improve the performance of SELECT operations is to create indexes on one or more of the columns that are tested in the query
   官方 10.3：You must find the right balance to achieve fast queries using the optimal set of indexes
   台账=第一原理：索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"
   链=区分度与选择性 → 等值列在前、范围列在后 → 覆盖索引的收益边界 → 避免 SELECT * → 分页/OR/IN 改写 → 上线前 EXPLAIN 与灰度
   口径=六段链是教学编排；官方 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 分属不同小节，不按本链逐项归类
   口径="区分度""等值列在前、范围列在后""避免 SELECT *""上线前 EXPLAIN 与灰度"是工程/团队规约术语，官方只给"most selective index""leftmost prefix"等口径；不冒称官方原话
   边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"
② 区分度与选择性判定（10.3.1 官方口径 + 确定性教学模型实测）
   官方 10.3.1：To eliminate rows from consideration. If there is a choice between multiple indexes, MySQL normally uses the index that finds the smallest number of rows (the most selective index)
   列=user_id distinct=8000 选择性=0.8000 等值平均命中行=1.2
   列=created_day distinct=365 选择性=0.0365 等值平均命中行=27.4
   列=status distinct=3 选择性=0.0003 等值平均命中行=3333.3
   检查判据：选择性越高平均命中行越少，最优单列索引= user_id = True
   口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图
③ 等值列在前、范围列在后与最左前缀（10.3.6 / 10.3.1 官方口径 + 教学判定）
   官方 10.3.6：A multiple-column index can be considered a sorted array, the rows of which contain values that are created by concatenating the values of the indexed columns
   官方 10.3.6：If the table has a multiple-column index, any leftmost prefix of the index can be used by the optimizer to look up rows
   官方 10.3.6：An index may consist of up to 16 columns
   官方 10.3.1：To sort or group a table if the sorting or grouping is done on a leftmost prefix of a usable index
   形态=等值 tenant_id + 等值 status + 范围 created_at 可用最左前缀=['tenant_id', 'status'] 判定=True
   形态=等值 tenant_id + 范围 created_at（跳过 status） 可用最左前缀=['tenant_id'] 判定=True
   形态=范围 created_at 单独 可用最左前缀=[] 判定=False
   形态=ORDER BY tenant_id, status 可用最左前缀=['tenant_id', 'status'] 判定=True
   检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= True
   口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀
④ 覆盖索引收益边界与避免 SELECT *（10.3.1 / 10.2.1.16 官方口径 + 工程规约）
   官方 10.3：The index entries act like pointers to the table rows, allowing the query to quickly determine which rows match a condition in the WHERE clause, and retrieve the other column values for those rows
   官方 10.3.1：Indexes are used to find rows with specific column values quickly. Without an index, MySQL must begin with the first row and then read through the entire table to find the relevant rows
   官方 10.3.1：An index that provides all the necessary results for a query is called a covering index
   官方 10.2.1.16：If the index does not contain all columns accessed by the query, the index is used only if index access is cheaper than other access methods
   台账=覆盖索引免回表，但只在"查询列都在索引里"且"索引访问比表扫描+排序便宜"时成立；SELECT * 会把回表代价推高，优化器可能放弃有序索引
   口径="避免 SELECT *""覆盖索引"是工程规约与教学词；官方 10.2.1.16 的口径是代价比较，不是禁止 SELECT *
⑤ 前缀索引与列类型一致性台账（10.3.5 / 10.3.1 官方口径）
   官方 10.3.5：With col_name ( N ) syntax in an index specification for a string column, you can create an index that uses only the first N characters of the column
   官方 10.3.5：When you index a BLOB or TEXT column, you must specify a prefix length for the index
   官方 10.3.5：The prefix length limit is 3072 bytes for InnoDB tables that use the DYNAMIC or COMPRESSED row format
   官方 10.3.5：If a search term exceeds the index prefix length, the index is used to exclude non-matching rows, and the remaining rows are examined for possible matches
   官方 10.3.5 Note：Prefix limits are measured in bytes, whereas the prefix length in CREATE TABLE, ALTER TABLE, and CREATE INDEX statements is interpreted as number of characters for nonbinary string types (CHAR, VARCHAR, TEXT) and number of bytes for binary string types (BINARY, VARBINARY, BLOB)
   官方 10.3.1：In joins, MySQL can use indexes on columns more efficiently if they are declared as the same type and size
   台账=长字符串用前缀索引换索引体积；前缀长度要按选择性选，超过前缀长度时先排除再检查剩余行；JOIN 列类型与大小一致才更高效
   边界=工程推论（非 10.3.5 明文）：前缀索引不能用于完整值的唯一性判断与覆盖索引；10.3.5 原文只给 col_name(N)、BLOB/TEXT 必选前缀、767/3072/1000 字节与超长"先排除再检查"；覆盖/排序限制不标成"10.3.5 口径"，也不是"前缀越长越好"
⑥ 改写规约与可切换优化台账（10.2.1.3 / 10.9.2 / 15.8.2 官方口径 + 工程规约）
   官方 10.2.1.3：The Index Merge access method retrieves rows with multiple range scans and merges their results into one
   官方 10.2.1.3：This access method merges index scans from a single table only, not scans across multiple tables
   官方 10.9.2：SET [GLOBAL|SESSION] optimizer_switch='command[,command]...'
   官方 10.9.2：index_merge / index_merge_union / index_merge_sort_union / index_merge_intersection（default on）
   官方 10.9.2：prefer_ordering_index（default on）/ condition_fanout_filter（default on）
   台账=OR 条件可能触发 index merge（只合并单表扫描），但好的联合索引通常更省；分页与 IN 改写属工程规约，10.2.1.19 只给 LIMIT 优化
   台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目
   边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；不把 optimizer_switch 当"改写手段"推销，它是限位开关
⑦ 索引过多的代价与全表扫描排查（10.3 / 10.2.1.23 官方口径）
   官方 10.3：Although it can be tempting to create an indexes for every possible column used in a query, unnecessary indexes waste space and waste time for MySQL to determine which indexes to use
   官方 10.3：Indexes also add to the cost of inserts, updates, and deletes because each index must be updated
   官方 10.2.1.23：The output from EXPLAIN shows ALL in the type column when MySQL uses a full table scan to resolve a query
   官方 10.2.1.23：The table is so small that it is faster to perform a table scan than to bother with a key lookup
   官方 10.2.1.23：There are no usable restrictions in the ON or WHERE clause for indexed columns
   官方 10.2.1.23：You are comparing indexed columns with constant values and MySQL has calculated (based on the index tree) that the constants cover too large a part of the table and that a table scan would be faster
   官方 10.2.1.23：You are using a key with low cardinality (many rows match the key value) through another column
   官方 10.2.1.23：Use ANALYZE TABLE tbl_name to update the key distributions for the scanned table
   官方 10.2.1.23：Use FORCE INDEX for the scanned table to tell MySQL that table scans are very expensive compared to using the given index
   官方 10.2.1.23：Start mysqld with the --max-seeks-for-key=1000 option or use SET max_seeks_for_key=1000
   台账=索引占空间、拖慢 DML、还增加优化器挑索引的时间；type=ALL 有时是正确选择（表小/低基数/常量覆盖太大）
   台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写
⑧ 形态-规约判定表（确定性教学模型实测）
   形态=高选择性等值列 → 规约=单列索引或联合索引首列
   形态=等值 + 范围混合 → 规约=等值列在前、范围列在后
   形态=只查少量列且高频 → 规约=评估覆盖索引
   形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge
   形态=深分页 → 规约=书签式/延迟关联改写
   形态=上线前 → 规约=EXPLAIN + 灰度
   检查判据：六形态各落一条规约且互不重复= True
   口径=教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目
⑨ 与 #12 / #14 / #30 / #31 的划界台账
   索引设计与 SQL 改写规约归《MySQL 全表》#35；联合索引最左前缀与覆盖索引归 #12
   DDL/Online DDL 与索引变更归《MySQL 全表》#14；优化器成本与统计信息归 #30
   EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；分页/计数改写归 #34
   边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"
⑩ SQLite 形态对照（内存库 EXPLAIN QUERY PLAN 布尔，非 MySQL 实测）
   形态对照=索引列 a 的计划含 INDEX=True；无索引列 b 的计划含 SCAN=True
   检查判据：索引列走查找、无索引列走全扫的布尔判定同时成立= True
   口径标注=只打印固定布尔与中文说明，不打印 SQLite 计划原文；SQLite 没有 optimizer_switch、没有覆盖索引的 Using index 字段、没有 InnoDB 回表实现
⑪ 官方章节坐标台账（静态口径）
   10.3 Optimization and Indexes：索引收益、多余索引的代价、平衡最优索引集
   10.3.1 How MySQL Uses Indexes：most selective index、最左前缀、ORDER BY/GROUP BY 最左前缀、JOIN 列同类型同大小
   10.3.5 Column Indexes：col_name(N) 前缀索引、BLOB/TEXT 必须指定前缀、767/3072/1000 字节、前缀限制按字节计 Note、超过前缀先排除再检查
   10.3.6 Multiple-Column Indexes：sorted array、最多 16 列、any leftmost prefix
   10.2.1.23 Avoiding Full Table Scans：type=ALL 四类情形（表小 / 无可用限制 / 常量覆盖太大 / 低基数键）、ANALYZE TABLE / FORCE INDEX / max_seeks_for_key
   10.2.1.3 Index Merge Optimization / 10.9.2 Switchable Optimizations / 15.8.2 EXPLAIN Statement / 10.8.2 EXPLAIN Output Format
⑫ 边界台账与交付结论
   全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"
   选择性排序、最左前缀判定、形态-规约判定表均为确定性教学模型与官方口径静态整理，不作 MySQL 运行结论
   本探针无 MySQL 服务端；SQLite 内存库仅作计划形态对照，不映射 MySQL 优化器、索引统计与 optimizer_switch 实现
   索引设计与改写规约归《MySQL 全表》#35；最左前缀归 #12；DDL 归 #14；成本统计归 #30；EXPLAIN 字段归 #31
   第一原理=索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"
   三条可检查判据：选择性排序与最左前缀能否逐项验算 / 六形态与规约是否互不串台 / 工程规约与官方口径是否明确标注
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 12 题逐段归因覆盖全链路。② 段 most selective index 口径与三个固定列并排，`检查判据：选择性越高平均命中行越少，最优单列索引= user_id = True` 可逐项验算；③ 段 sorted array 与四个前缀形态并排，`检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= True` 由 res 实测算出（首版空前缀恒判 True 的自相矛盾已修）；④ 段补 covering index 官方定义；⑤ 段补前缀限制按字节计 Note，并把"前缀索引不能用于完整值唯一性判断与覆盖索引"明确标为工程推论；⑥⑦ 段把改写规约/限位开关与全表扫描排查分层，⑦ 段补齐 10.2.1.23 另两类情形原话使"四类情形"与探针证据逐行对应；⑧ 段六行形态-规约判定互不串台；⑩ 段只打印两个布尔与固定中文说明，不借 SQLite 计划原文；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. 索引设计、SQL 改写与执行计划怎么串？【P7】**
- 高分回答：**结论**：统计与代价（#30）→ 优化器决策 → 计划可观测面（#31 的 type/Extra）→ 索引设计与 SQL 改写规约（#35）→ 分页与计数改写（#34）→ 度量与归因（#32）。**原理**：`Extra` 里的 `Using index`/`Using filesort`/`Using temporary` 与 `type` 是从"观测"跨到"规约"的接口；规约又反过来决定优化器可选的访问路径。**证据**：⑧ 段 `形态=高选择性等值列 → 规约=单列索引或联合索引首列`、`形态=等值 + 范围混合 → 规约=等值列在前、范围列在后`、`形态=只查少量列且高频 → 规约=评估覆盖索引`、`形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge`、`形态=深分页 → 规约=书签式/延迟关联改写`、`形态=上线前 → 规约=EXPLAIN + 灰度`、`检查判据：六形态各落一条规约且互不重复= True`；⑨ 段 `索引设计与 SQL 改写规约归《MySQL 全表》#35；联合索引最左前缀与覆盖索引归 #12`、`DDL/Online DDL 与索引变更归《MySQL 全表》#14；优化器成本与统计信息归 #30`、`EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；分页/计数改写归 #34`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"`；⑦ 段 `官方 10.2.1.23：The output from EXPLAIN shows ALL in the type column when MySQL uses a full table scan to resolve a query`。**边界**：全表 #35 联动 12,14,30,31；联合索引最左前缀与覆盖索引归 #12、DDL/Online DDL 归 #14；`EXPLAIN ANALYZE` 实测口径不与慢日志（#32）混用；分库分表路由（#45/#46）不拉进单表索引设计题。反直觉点：**`Extra` 是观测面，不是优化器成本计算的输入**。
- 评分：❌ "Extra 出现 Using filesort 就说明成本表被改坏了" 3 / ⭕ 六段递进 + Extra 接口 + 联动坐标 6 / ✅ 加 ⑧⑨⑦ 段坐标、全表 #35 联动与 #12/#14/#30/#31/#32/#34 边界 10

**19. 体系联动：本份与《MySQL》全表及跨方向怎么接？【P7】**
- 高分回答：**结论**：本份管"区分度与选择性、等值/范围列序、覆盖索引边界、前缀索引、改写规约与上线纪律"；最左前缀与覆盖索引归 #12、DDL/Online DDL 归 #14、成本与统计归 #30、EXPLAIN 字段判读归 #31、分页/计数改写归 #34。**原理**：一次"扫描范围过大"的诊断链是"查询模式 → 索引形态 → 计划字段 → 代价口径 → 改写规约 → 灰度验证"，每层专责条目不同；与 Java SE 侧"代码规范/评审清单"是工程同型话题，**不是同一套索引与代价口径**。**证据**：⑨ 段 `索引设计与 SQL 改写规约归《MySQL 全表》#35；联合索引最左前缀与覆盖索引归 #12`、`DDL/Online DDL 与索引变更归《MySQL 全表》#14；优化器成本与统计信息归 #30`、`EXPLAIN 字段判读与 FORMAT=TREE 归《MySQL 全表》#31；分页/计数改写归 #34`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"`；⑫ 段 `索引设计与改写规约归《MySQL 全表》#35；最左前缀归 #12；DDL 归 #14；成本统计归 #30；EXPLAIN 字段归 #31`。**边界**：全表 #35 联动 12,14,30,31；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 的部分索引/表达式索引与 MySQL 的前缀索引不套同一语法与上限。反直觉点：**"评审清单"是通用工程思想，索引能力与上限是各自产品**。
- 评分：❌ "并发与索引问题都靠调隔离级别解决" 3 / ⭕ 五层划界 + 联动坐标 + 跨方向编号纪律 6 / ✅ 加 ⑨⑫ 段归口、全表 #35 联动、Java SE 同构与 PG 边界 10

**20. 团队规约：怎么把索引设计写成可检查项？【P7】**
- 高分回答：**结论**：五条可检查约定——① ORDER BY/GROUP BY 与联合索引顺序进评审清单（#12）② 上线前存 EXPLAIN 基线，看 type/Extra（#31）③ 长字符串列用前缀索引须核选择性、不拿它做唯一性/覆盖索引判断 ④ 索引变更走 Online DDL 与灰度（#14），先算 DML 与空间成本 ⑤ OR/IN/深分页改写先评估联合索引与书签式，不靠 optimizer_switch 兜底。**原理**：索引设计的失败点集中在形态、前缀能力、变更成本与评审纪律，规约要落在"能否对比、能否追溯、能否算清写入代价"上。**证据**：⑤ 段 `台账=长字符串用前缀索引换索引体积；前缀长度要按选择性选，超过前缀长度时先排除再检查剩余行；JOIN 列类型与大小一致才更高效`、`边界=工程推论（非 10.3.5 明文）：前缀索引不能用于完整值的唯一性判断与覆盖索引；10.3.5 原文只给 col_name(N)、BLOB/TEXT 必选前缀、767/3072/1000 字节与超长"先排除再检查"；覆盖/排序限制不标成"10.3.5 口径"，也不是"前缀越长越好"`；⑥ 段 `台账=上线前 EXPLAIN 与灰度是团队规约：EXPLAIN 语法归 15.8.2、字段定义归 10.8.2，灰度与回滚不是官方手册条目`、`边界=全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"；不把 optimizer_switch 当"改写手段"推销，它是限位开关`；⑦ 段 `官方 10.3：Indexes also add to the cost of inserts, updates, and deletes because each index must be updated`；⑫ 段 `三条可检查判据：选择性排序与最左前缀能否逐项验算 / 六形态与规约是否互不串台 / 工程规约与官方口径是否明确标注`。**边界**：五条是工程规约、不是官方手册条目；教学判定与 SQLite 形态对照不作 MySQL 运行结论；全表 #35 边界：规约是团队一致性约定，不是"索引越多越好"。反直觉点：最有效的一条其实**不涉及任何新参数**——把 EXPLAIN 基线存下来。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ⑤⑥⑦⑫ 段坐标、10.3.5/10.9.2/15.8.2/10.3 口径与 #12/#14/#31 归口 10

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
| 14 | P7 |  |  |
| 15 | P7 |  |  |
| 16 | P7 |  |  |
| 17 | P6 |  |  |
| 18 | P7 |  |  |
| 19 | P7 |  |  |
| 20 | P7 |  |  |
| **合计** | — | **/ 200** |  |

> **四处数字一致**：共 20 题 / 第二节标题「5 层 20 题」/ 满分 200 与评级分数段 / 记录表合计 200；难度分布 P5 3 / P6 7 / P7 10，与目标档列逐行一致。

### B 类节选（官方文档口径 + 探针可复现输出）

**节选 1 · MySQL 8.0 官方手册 10.3 / 10.3.1 / 10.3.5 / 10.3.6 / 10.2.1.23 / 10.9.2（口径节选，按章节分段标注）**

```text
[10.3 Optimization and Indexes]
The best way to improve the performance
of SELECT operations is to create
indexes on one or more of the columns
that are tested in the query.
The index entries act like pointers to
the table rows.
Although it can be tempting to create an
indexes for every possible column used
in a query, unnecessary indexes waste
space and waste time for MySQL to
determine which indexes to use.
Indexes also add to the cost of inserts,
updates, and deletes because each index
must be updated.
You must find the right balance to
achieve fast queries using the optimal
set of indexes.

[10.3.1 How MySQL Uses Indexes]
Indexes are used to find rows with
specific column values quickly. Without
an index, MySQL must begin with the
first row and then read through the
entire table to find the relevant rows.
If there is a choice between multiple
indexes, MySQL normally uses the index
that finds the smallest number of rows
(the most selective index).
If the table has a multiple-column
index, any leftmost prefix of the index
can be used by the optimizer to look up
rows.
To sort or group a table if the sorting
or grouping is done on a leftmost prefix
of a usable index.
In joins, MySQL can use indexes on
columns more efficiently if they are
declared as the same type and size.
An index that provides all the necessary
results for a query is called a
covering index.
Indexes are less important for queries
on small tables, or big tables where
report queries process most or all of
the rows. When a query needs to access
most of the rows, reading sequentially
is faster than working through an index.

[10.3.5 Column Indexes]
With col_name ( N ) syntax in an index
specification for a string column, you
can create an index that uses only the
first N characters of the column.
When you index a BLOB or TEXT column,
you must specify a prefix length for
the index.
The prefix length limit is 3072 bytes
for InnoDB tables that use the DYNAMIC
or COMPRESSED row format.
If a search term exceeds the index
prefix length, the index is used to
exclude non-matching rows, and the
remaining rows are examined for possible
matches.
Note: Prefix limits are measured in
bytes, whereas the prefix length in
CREATE TABLE, ALTER TABLE, and CREATE
INDEX statements is interpreted as
number of characters for nonbinary
string types and number of bytes for
binary string types.

[10.3.6 Multiple-Column Indexes]
A multiple-column index can be
considered a sorted array, the rows of
which contain values that are created
by concatenating the values of the
indexed columns.
An index may consist of up to 16
columns.

[10.2.1.23 Avoiding Full Table Scans]
The output from EXPLAIN shows ALL in the
type column when MySQL uses a full table
scan to resolve a query.
The table is so small that it is faster
to perform a table scan than to bother
with a key lookup.
There are no usable restrictions in the
ON or WHERE clause for indexed columns.
You are comparing indexed columns with
constant values and MySQL has calculated
(based on the index tree) that the
constants cover too large a part of the
table and that a table scan would be
faster.
You are using a key with low cardinality
(many rows match the key value) through
another column.
Use ANALYZE TABLE tbl_name to update the
key distributions for the scanned table.
Use FORCE INDEX for the scanned table.

[10.9.2 Switchable Optimizations]
SET [GLOBAL|SESSION]
optimizer_switch='command[,command]...';
index_merge / index_merge_union /
index_merge_sort_union /
index_merge_intersection (default on)
prefer_ordering_index (default on)
condition_fanout_filter (default on)
```
> 来源：dev.mysql.com/doc/refman/8.0/en/optimization-indexes.html（10.3）、mysql-indexes.html（10.3.1）、column-indexes.html（10.3.5）、multiple-column-indexes.html（10.3.6）、table-scan-avoidance.html（10.2.1.23）、switchable-optimizations.html（10.9.2），按主题与章节精简摘录、非逐字照抄；各段用 [章节号] 标注。索引快速查找与 most selective index、covering index 定义、小表/报表查询索引不重要、最左前缀与 sorted array、前缀索引 3072 字节/按字节计 Note/超长排除、多余索引的 DML 成本、type=ALL 四类情形与排查手段、optimizer_switch 四 flag 均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②③⑦⑧⑩ 段，`IndexDesignRewriteProbe.py`，选择性 + 前缀判定 + 索引代价 + 形态-规约判定表 + SQLite 形态对照）**

```text
② 区分度与选择性判定（10.3.1 官方口径 + 确定性教学模型实测）
   官方 10.3.1：To eliminate rows from consideration. If there is a choice between multiple indexes, MySQL normally uses the index that finds the smallest number of rows (the most selective index)
   列=user_id distinct=8000 选择性=0.8000 等值平均命中行=1.2
   列=created_day distinct=365 选择性=0.0365 等值平均命中行=27.4
   列=status distinct=3 选择性=0.0003 等值平均命中行=3333.3
   检查判据：选择性越高平均命中行越少，最优单列索引= user_id = True
   口径=固定 TOTAL=10000 与三个 distinct 值的教学模型；"区分度"是工程词，官方 10.3.1 用 "most selective index"，不映射 MySQL 的索引统计与直方图
③ 等值列在前、范围列在后与最左前缀（10.3.6 / 10.3.1 官方口径 + 教学判定）
   官方 10.3.6：A multiple-column index can be considered a sorted array, the rows of which contain values that are created by concatenating the values of the indexed columns
   官方 10.3.6：If the table has a multiple-column index, any leftmost prefix of the index can be used by the optimizer to look up rows
   官方 10.3.6：An index may consist of up to 16 columns
   官方 10.3.1：To sort or group a table if the sorting or grouping is done on a leftmost prefix of a usable index
   形态=等值 tenant_id + 等值 status + 范围 created_at 可用最左前缀=['tenant_id', 'status'] 判定=True
   形态=等值 tenant_id + 范围 created_at（跳过 status） 可用最左前缀=['tenant_id'] 判定=True
   形态=范围 created_at 单独 可用最左前缀=[] 判定=False
   形态=ORDER BY tenant_id, status 可用最左前缀=['tenant_id', 'status'] 判定=True
   检查判据：前两形态与 ORDER BY 形态可用前缀、第三形态不可用= True
   口径="等值列在前、范围列在后"是工程规约：因索引是拼接值的排序数组，范围列之后的前缀不再有序；官方 10.3.6 只给最左前缀与 16 列上限，不给这条口诀
⑦ 索引过多的代价与全表扫描排查（10.3 / 10.2.1.23 官方口径）
   官方 10.3：Although it can be tempting to create an indexes for every possible column used in a query, unnecessary indexes waste space and waste time for MySQL to determine which indexes to use
   官方 10.3：Indexes also add to the cost of inserts, updates, and deletes because each index must be updated
   官方 10.2.1.23：The output from EXPLAIN shows ALL in the type column when MySQL uses a full table scan to resolve a query
   官方 10.2.1.23：The table is so small that it is faster to perform a table scan than to bother with a key lookup
   官方 10.2.1.23：There are no usable restrictions in the ON or WHERE clause for indexed columns
   官方 10.2.1.23：You are comparing indexed columns with constant values and MySQL has calculated (based on the index tree) that the constants cover too large a part of the table and that a table scan would be faster
   官方 10.2.1.23：You are using a key with low cardinality (many rows match the key value) through another column
   官方 10.2.1.23：Use ANALYZE TABLE tbl_name to update the key distributions for the scanned table
   官方 10.2.1.23：Use FORCE INDEX for the scanned table to tell MySQL that table scans are very expensive compared to using the given index
   官方 10.2.1.23：Start mysqld with the --max-seeks-for-key=1000 option or use SET max_seeks_for_key=1000
   台账=索引占空间、拖慢 DML、还增加优化器挑索引的时间；type=ALL 有时是正确选择（表小/低基数/常量覆盖太大）
   台账=排查顺序：ANALYZE TABLE 更新键分布 → FORCE INDEX 验证假设 → max_seeks_for_key 只作诊断假设；不把 FORCE INDEX 当常规改写
⑧ 形态-规约判定表（确定性教学模型实测）
   形态=高选择性等值列 → 规约=单列索引或联合索引首列
   形态=等值 + 范围混合 → 规约=等值列在前、范围列在后
   形态=只查少量列且高频 → 规约=评估覆盖索引
   形态=OR 跨两个单列索引 → 规约=评估联合索引，留意 index merge
   形态=深分页 → 规约=书签式/延迟关联改写
   形态=上线前 → 规约=EXPLAIN + 灰度
   检查判据：六形态各落一条规约且互不重复= True
   口径=教学判定表与团队规约，不映射 MySQL 优化器代价选择；"不是索引越多越好"贯穿全部条目
⑩ SQLite 形态对照（内存库 EXPLAIN QUERY PLAN 布尔，非 MySQL 实测）
   形态对照=索引列 a 的计划含 INDEX=True；无索引列 b 的计划含 SCAN=True
   检查判据：索引列走查找、无索引列走全扫的布尔判定同时成立= True
   口径标注=只打印固定布尔与中文说明，不打印 SQLite 计划原文；SQLite 没有 optimizer_switch、没有覆盖索引的 Using index 字段、没有 InnoDB 回表实现
```
> 选择性排序、最左前缀判定与形态-规约判定表均为**官方口径静态整理与确定性教学模型**，非 MySQL 运行结果；② 段三个固定列与检查判据可逐项验算，③ 段四个固定形态可逐项验算，⑧ 段六行判定互不串台。⑩ 段为 SQLite 3.50.4 内存库 `EXPLAIN QUERY PLAN` 的形态对照，只打印两个布尔与固定中文说明，不映射 MySQL 优化器、索引统计与 optimizer_switch 实现。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| 给每个查询列都建一个索引就行 | ❌ 10.3 明写多余索引浪费空间/挑索引时间并拖慢 DML（①⑧ 段 / 全表 #35 边界） |
| status 选择性低，所以任何含它的索引都无效 | ❌ 低选择性列单独建索引通常收益低；能否进联合索引要看排序/分组/覆盖能力，而非一律当首列（② 段 / 10.3.1、10.3.6） |
| 范围列之后的索引列完全不会被读取 | ❌ 是"有序性消失、只能用范围列之前的前缀"；口诀属工程规约（③ 段 / 10.3.6） |
| 覆盖索引一定比回表快，无需代价比较 | ❌ 10.2.1.16 明确索引未含全部查询列时只在索引访问更便宜时才用（④ 段） |
| 前缀索引能直接判断整列唯一性 | ❌ 超前缀时先排除再回行检查（10.3.5 原话）；"不能做完整值唯一性/覆盖判断"是工程推论、非手册明文（⑤ 段） |
| OR 一定要拆成 UNION ALL | ❌ 先评估联合索引；index merge 只合并单表多次 range 扫描，四个 flag 属 10.9.2（⑥ 段） |
| type=ALL 必须消灭 | ❌ 表小/低基数/常量覆盖太大时全表扫描是正确解（⑦ 段 / 10.2.1.23） |
| 索引越多越快，写慢一点无所谓 | ❌ 10.3 明写索引增加 INSERT/UPDATE/DELETE 成本，要找最优集合（⑧⑦ 段） |
| 规约只管建索引，不管上线流程 | ❌ 六形态里"上线前 EXPLAIN + 灰度"就是一条规约（⑧⑥ 段；⑨ 段是跨条目划界台账） |
| 概念型就要报出优化器源码行号 | ❌ 给章节/结构级口径，不背全量源码行号（⑪⑫ 段；⑩ 段是 SQLite 对照） |
| 选择性最高的索引一定出现在 EXPLAIN 的 key 里 | ❌ 可行性不等于代价选择，回表代价与四类 ALL 情形都会改写结论（⑪②④⑦ 段） |
| 照着输出念一遍 | ❌ 12 段要逐段归因并给出三条可检查判据与三条边界声明（⑫ 段） |
| 看到 ALL 就先建个索引 | ❌ 先走四类成因 → ANALYZE TABLE / FORCE INDEX / max_seeks_for_key（⑬⑦ 段） |
| 关掉 index_merge 就等于做好了索引设计 | ❌ optimizer_switch 是限位开关，规约作用于 SQL 与索引形态（⑭⑥ 段） |
| 必须跑 MySQL 索引设计才算数 | ❌ 确定性选择性与前缀判定比机器相关执行输出更可复核（⑮ 段六问） |
| 探针输出即 MySQL 索引设计实测 | ❌ 四层证据力显式标注，SQLite 只作计划形态对照（⑯⑩⑫ 段） |
| 上线前灰度是 MySQL 官方规约 | ❌ 官方给 15.8.2 语法与 10.8.2 字段，灰度/回滚是团队规约（⑰⑥ 段） |
| Extra 出现 Using filesort 就说明成本表被改坏了 | ❌ Extra 是观测面、不是优化器成本计算的输入（⑱ 段正文；本份 ⑨ 段是跨条目划界台账，不含此句） |
| 并发与索引问题都靠调隔离级别解决 | ❌ 五层划界：查询模式/索引形态/计划字段/代价口径/改写规约（⑲ 段） |
| 靠 DBA 兜底 | ❌ 五条可检查规约，最有效的一条是把 EXPLAIN 基线存下来（⑳⑥ 段） |
| 空前缀也是可用最左前缀 | ❌ 首版空前缀恒判 True 与文案冲突，改成 bool(used) 且判据由 res 实测算出（⑮③ 段） |
| 探针输出与文中清单可凭印象写 | ❌ 从文档代码块重新抽取后连跑 3 次逐字一致，是每份交付的硬约束 |

---

> 考察逻辑：这是"按什么顺序建索引、怎么改 SQL 让谓词可索引"的题，**第一原理**是索引设计是"按查询模式排序列"，改写是"让谓词可索引、让扫描范围最小"；这条决定了选择性、列序、覆盖索引与改写规约的全部答案。
> 第一原理与六段链 → 选择性判定 → 最左前缀与等值/范围 → 覆盖索引与 SELECT * → 前缀索引与列类型 → 改写规约与可切换优化 → 索引过多代价与全表扫描 → 形态-规约判定表 → 四层划界 → SQLite 形态对照 → 官方坐标 → 线上 ALL 排查 → 规约与 flag 分治 → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 灰度规约属性 → 体系联动 → 团队规约。
> 最能照妖的是"索引越多越好恰好是 10.3 明确警告的反面"、"等值列在前是工程口诀、官方只给最左前缀"、"count 式可行性不等于代价选择"、"上线前灰度是团队规约不是手册条目"——讲通就是 P6+；再能讲清"官方给语法与字段、团队给评审纪律"、"Extra 是观测面不是成本输入"的分层，就是 P7+ 架构视角。