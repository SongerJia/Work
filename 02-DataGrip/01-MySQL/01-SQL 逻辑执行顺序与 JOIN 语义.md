# SQL 逻辑执行顺序与 JOIN 语义面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**概念型**（《MySQL面试大知识点全表》#3 归型，主导档 P5）——不考 MySQL 源码行号，而以逻辑求值次序、JOIN 补 NULL 语义、ON/WHERE 分工、三值逻辑、聚合分层与版本线撑起 18 题；B 类节选给出官方手册口径与探针可复现输出。
> 共 **18 题 / 满分 180**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`SqlLogicalOrderProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针只验证关系代数里跨方言稳定的语义 / 用确定性公式做概念判定模拟；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以8.0 官方手册 15.2.13 SELECT Statement 与 5.7.5 / 8.0 版本说明 为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**SQL 是声明式语言，逻辑执行顺序由子句决定而与书写顺序不同，JOIN 的语义核心是「先按 ON 生成连接虚表、再按 JOIN 类型补 NULL、最后 WHERE 过滤」**——因为关系代数把"生成虚表 → 连接 → 行过滤 → 分组 → 投影 → 排序截断"拆成有序算子，优化器才能在语义等价的算子里重排、下推、裁剪；补 NULL 这一步又决定了 ON 与 WHERE 的全部差别。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清逻辑执行顺序、四类 JOIN、别名可见性、ON/WHERE 差别 |
| **P6（中级）** | 讲清 WHERE/HAVING 分层、三值逻辑与 NOT IN、DISTINCT/ORDER BY/LIMIT 组合、ONLY_FULL_GROUP_BY |
| **P7+（高级/架构）** | 打通逻辑顺序 ≠ 物理计划、官方 15.2.13 扩展口径、5.7.5/8.0 版本线、与 #4/#6/#30/#31 的体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（背不出逻辑顺序、把 ON 与 WHERE 当一回事）
- 第二层 4 题平均 < 7 分 → 会写 SELECT、判不了外连接与三值逻辑
- 第三层 4 题偏低 → 不会按官方口径与逻辑顺序归因，上限 P6
- 第四层 5 题（尤其第 14/15 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 180）

| 总分 | 评级 |
| --- | --- |
| < 56 | SQL 语义基础薄弱 |
| 56~90 | 名词背诵到位、逻辑次序不清，初级 |
| 91~126 | 逻辑顺序/ON-WHERE/三值逻辑/版本线扎实，P6 水平 |
| 127+ | 官方口径归因 + 探针证据 + 体系联动，P7+ 潜力 |

## 二、5 层 18 题

### 第一层：概念辨析【门槛题】

**1. SQL 逻辑执行顺序是什么，为什么和书写顺序不一样？【P5】**
- 高分回答：**结论**：SQL 是声明式语言，逻辑求值次序由子句固定为 `FROM/JOIN → ON → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`，与 `SELECT…FROM…WHERE…` 的书写次序不同。**原理**：因为关系代数把"从哪些表生成虚表 → 按什么连接条件 → 按什么谓词过滤 → 怎么折叠成组 → 怎么投影 → 怎么排序截断"拆成有序算子，编译器才能把"写什么"与"怎么执行"解耦，优化器在语义等价的算子里重排、下推、裁剪。**证据**：① 段台账；官方 15.2.13 SELECT Statement 明确 *"clauses used must be given in exactly the order shown in the syntax description"*，并给出 `HAVING` *"applied nearly last, just before items are sent to the client, with no optimization"*、`LIMIT` 在 `HAVING` 之后的口径；② 段 `ORDER BY 引用 SELECT 别名= [(800,)]`、⑦ 段 `DISTINCT 后 ORDER BY 再 LIMIT= [(99,), (3,)]`。**边界**：逻辑顺序只定义**语义等价**的求值次序，不等于物理执行计划（第 8 题）；MySQL 允许 `HAVING` 引用 SELECT 列表列，属 SQL 标准扩展（官方 15.2.13）；`WINDOW` 是 8.0 起新增子句，插在 `HAVING` 与 `ORDER BY` 之间。反直觉点：`LIMIT` 几乎最后才生效，所以"先 LIMIT 再排序"在语义上根本不是同一条查询。
- 评分：❌ "按 SELECT 从前往后执行" 3 / ⭕ 背出逻辑顺序 6 / ✅ 加官方 15.2.13 原话、①⑦ 段实测、HAVING/LIMIT 口径与"逻辑≠物理"边界 10

**2. INNER/LEFT/RIGHT/CROSS JOIN 各自的语义是什么？【P5】**
- 高分回答：**结论**：JOIN 的语义是"先用 ON 生成连接虚表，再按 JOIN 类型决定未匹配行是否补 NULL"。**原理**：`INNER` 只留两侧都匹配的行；`LEFT` 保留左表全部行、右表无匹配时补 NULL；`RIGHT` 反之；`CROSS` 不带 ON、直接笛卡尔积。因为外连接要"保住一侧的全部行"，才有补 NULL 这一步，也才有 ON 与 WHERE 的分工（第 3 题）。**证据**：⑥ 段 `INNER 行数= 5 / LEFT 行数= 6 / LEFT 含补 NULL 行= True / CROSS 行数=笛卡尔积= 24 = 4*6`；③ 段 ON 版 `ON 带 status 条件行数= 5 / 仍保留无匹配客户= True`；⑧ 段 `用 WHERE IS NULL 找「没有订单的客户」= [(4,)]`。**边界**：**MySQL 没有 FULL OUTER JOIN**（SQLite 3.39+ 支持，⑥⑫ 段标为方言差异），要全外连接需 `LEFT UNION RIGHT`；`CROSS JOIN` 与逗号分隔的 `FROM a,b` 在 MySQL 里语义等价但优先级/写法有历史坑；`STRAIGHT_JOIN` 不是 JOIN 类型而是驱动顺序提示（联动本份第 4 题与《MySQL面试大知识点全表》#4）。反直觉点：给 `LEFT JOIN … ON c.id=o.cust_id` 再加右表过滤条件，匹配行数只会减少，结果行数**不会大于无 ON 过滤的 LEFT JOIN**；又因保住驱动表全部行，**不小于左表行数**（③ 段 6→5 但 4 行客户全保留）。
- 评分：❌ "LEFT JOIN 就是 INNER JOIN 加个条件" 3 / ⭕ 四类 JOIN 语义 + 补 NULL 6 / ✅ 加 ⑥③⑧ 段实测、FULL JOIN 缺失与 CROSS 笛卡尔积、STRAIGHT_JOIN 划界 10

**3. 别名可见性：SELECT 别名能在哪些子句里用？【P5】**
- 高分回答：**结论**：SELECT 列表里的别名按逻辑顺序诞生最晚，**SQL 标准仅 `ORDER BY` 可用；`GROUP BY`/`HAVING` 能用别名是 MySQL 扩展**，`WHERE` 不可用。**原理**：因为 `WHERE` 在 `SELECT` 之前求值，此时别名还不存在；`ORDER BY` 在 `SELECT` 之后，别名已经在结果列里。要用 WHERE 里的表达式只能重复写一遍表达式或套派生表/CTE。**证据**：② 段 `ORDER BY 引用 SELECT 别名= [(800,)]`、`GROUP BY / HAVING 引用别名= [('paid', 5)]`；官方 15.2.13 明确 *"A select_expr can be given an alias using AS alias_name. The alias … can be used in GROUP BY, ORDER BY, or HAVING clauses"* 与 *"Standard SQL also does not permit aliases in GROUP BY clauses. MySQL extends standard SQL to permit aliases"*（14.19.3 GROUP BY Handling），并给出 *"The SQL standard requires that HAVING must reference only columns in the GROUP BY clause… However, MySQL supports an extension…"。**边界*：`SQLite WHERE 引用 SELECT 别名= 无异常` 是**方言差异**，MySQL 8.0 不允许（②⑫ 段标注）；`ORDER BY` 可用位置序号（如 `ORDER BY 2`），但该写法已被 SQL 标准弃用、可读性差；别名与真实列名冲突时解析规则也随方言不同。反直觉点：`HAVING` 能引用 SELECT 别名、`GROUP BY` 能引用别名都是**MySQL 扩展**，SQL 标准只保证 `ORDER BY` 可用、且标准不允许 WHERE 引用别名（B.3.4.4 Problems with Column Aliases）。
- 评分：❌ "别名到处都能用" 3 / ⭕ WHERE 不行 / ORDER BY 可以 6 / ✅ 加 ② 段实测与方言标注、官方 15.2.13/14.19.3/B.3.4.4 三处原话、位置序号边界 10

### 第二层：核心机制【区分中级水平】

**4. ON 与 WHERE 对 LEFT JOIN 的差别，为什么是最高频陷阱？【P6】**
- 高分回答：**结论**：ON 作用在**生成虚表时**（决定右表哪些行能匹配、匹配不上就补 NULL），WHERE 作用在**虚表生成之后**（把补 NULL 行也一起过滤掉），于是 `LEFT JOIN … WHERE 右表列=…` 常常退化成 INNER JOIN。**原理**：因为外连接"保住驱动表全部行"的承诺只在 ON 阶段成立，WHERE 是全局谓词，对补 NULL 行求值得到 UNKNOWN 就被丢弃。**证据**：③ 段 `ON 带 status 条件行数= 5 / 仍保留无匹配客户= True`、`WHERE 直接过滤行数= 4 / 无匹配客户被丢掉= True`、`ON 条件改变匹配行数= 6 → 5 / 但驱动表 4 行全保留= True`；⑧ 段 `加 o.amount > 0 后剩余行数= 4 / 补 NULL 行全被丢掉= True`。**边界**：ON 条件**会改变匹配行数**（6→5），但不丢驱动表行，别把它说成"ON 完全不减行数"；想保留无匹配行又过滤右表，条件放 ON；想找"没有订单的客户"反而要用 `WHERE o.id IS NULL`（⑧ 段）；优化器可能把 WHERE 谓词下推，但下推必须保持外连接语义，所以不是所有谓词都能推（第 8 题）。反直觉点：内连接里 ON 与 WHERE 等价，外连接里不等价——判据就是"有没有补 NULL 这一步"。
- 评分：❌ "ON 和 WHERE 只是写法不同" 3 / ⭕ ON 决定匹配、WHERE 事后过滤 6 / ✅ 加 ③⑧ 段四组实测、驱动表行保留、退化 INNER 与谓词下推边界 10

**5. WHERE 与 HAVING 怎么分层，聚合为什么不能进 WHERE？【P6】**
- 高分回答：**结论**：WHERE 对**行**过滤（分组前），HAVING 对**组**过滤（分组后），聚合函数只能出现在 HAVING 及之后。**原理**：因为聚合需要先有组才能算，而 WHERE 在 GROUP BY 之前求值；把聚合放 WHERE 会造成"用尚未存在的值去过滤行"的循环依赖。**证据**：④ 段 `WHERE 先过滤再分组= [(1, 1), (2, 1), (99, 1)]`、`HAVING 对组过滤= [(1, 2), (2, 2)]`、`聚合用在 WHERE 的探针异常= OperationalError`（SQLite 方言；MySQL 8.0 为 `ER_INVALID_USE_OF_GROUP` / 1111）；⑩ 段 `无 GROUP BY 时整表是一组= (6, 830)`；官方 15.2.13 *"The HAVING clause is applied nearly last, just before items are sent to the client, with no optimization. (LIMIT is applied after HAVING.)"。**边界*：HAVING 几乎最后应用且**不做优化**，所以能用 WHERE 提前过滤就不要留给 HAVING；`COUNT(*)` 计行、`COUNT(col)` 跳过 NULL（⑤ 段 `(6, 5)`）；`WITH ROLLUP` 与窗口函数（8.0）会再叠一层求值次序，窗口函数在 `HAVING` 之后、`ORDER BY` 之前。反直觉点：没有 GROUP BY 时整张表**隐式构成一个组**，所以 `SELECT COUNT(*) FROM t` 合法且 HAVING 也可用。
- 评分：❌ "HAVING 就是 WHERE 的别名" 3 / ⭕ 行过滤 vs 组过滤 6 / ✅ 加 ④⑤⑩ 段实测、官方 15.2.13 原话、1111 错误码与窗口/ROLLUP 边界 10

**6. 三值逻辑与 NULL 怎么传导，NOT IN 为什么是陷阱？【P6】**
- 高分回答：**结论**：NULL 表示"未知"，比较结果可能是第三个真值 UNKNOWN；`WHERE` 只保留 TRUE，UNKNOWN 与 FALSE 一样被丢。**原理**：因为 `NOT IN (1, NULL)` 展开成 `x<>1 AND x<>NULL`，后者恒为 UNKNOWN，`TRUE AND UNKNOWN = UNKNOWN`，于是整个谓词永不成立、结果为空集；`NOT EXISTS` 逐行做存在性判断，不产生这种"全表污染"。**证据**：⑤ 段 `NULL = NULL 的结果= None`、`NOT IN 含 NULL 的结果数= 0`、`NOT EXISTS 对照/安全替代写法结果数= 1`、`COUNT(*) vs COUNT(amount)= (6, 5)`；⑨ 段 `集合无 NULL 时 IN 与 EXISTS 一致= True`；判定一律用 `IS NULL`，`SELECT NULL IS NULL` 得 `1`。**边界**：`NULL = NULL` 不是 true 也不是 false，而是 UNKNOWN（探针里显示为 Python `None`）；外连接补出来的 NULL 与真实存储的 NULL 在谓词里行为一致（第 7 题）；`<=>`（NULL-safe equal，MySQL 扩展）把 NULL 当成可比较值，是例外；`DISTINCT`/`GROUP BY`/`ORDER BY` 把多个 NULL 视为同一组，《MySQL》#7 管字符集与三值逻辑的完整口径。反直觉点：子查询集合里只要混进一个 NULL，`NOT IN` 就从"排除几个值"变成"一行都不返回"。
- 评分：❌ "NULL 就是空字符串/0" 3 / ⭕ UNKNOWN 与 IS NULL 6 / ✅ 加 ⑤⑨ 段实测、NOT IN 展开式推导、<=> 与聚合/分组边界 10

**7. 别名、DISTINCT、ORDER BY、LIMIT 与补 NULL 的组合反例？【P6】**
- 高分回答：**结论**：`DISTINCT → ORDER BY → LIMIT` 是固定次序，补 NULL 行在外连接后又会被 WHERE 的普通谓词误伤。**原理**：因为 DISTINCT 先折叠重复、ORDER BY 再排序、LIMIT 最后截断，改变次序就会得到不同的行集合；补 NULL 行参与 DISTINCT/ORDER BY，但在 `WHERE 右表列 > 0` 里因 UNKNOWN 被丢弃。**证据**：⑦ 段 `DISTINCT 后 ORDER BY 再 LIMIT= [(99,), (3,)]`、`ORDER BY 后 LIMIT= [(3,), (99,)]`、`与无 ORDER BY 的 LIMIT 结果不同= True`；⑧ 段 `用 WHERE IS NULL 找「没有订单的客户」= [(4,)]` 与 `加 o.amount > 0 后剩余行数= 4 / 补 NULL 行全被丢掉= True`；⑥ 段 `CROSS 行数=笛卡尔积= 24 = 4*6`。**边界**：`LIMIT offset,N` 的代价来自"先扫过再丢弃"，深分页属于《MySQL》#34 的范畴；`ORDER BY` 与 `DISTINCT` 同时使用时，8.0 以前要求 ORDER BY 表达式出现在 SELECT 列表里（第 10 题）；`LIMIT` 不带 ORDER BY 时返回行序**未定义**，不能当作"按主键顺序"。反直觉点：`LEFT JOIN` + `WHERE 右表列 IS NULL` 是标准的"反连接（antijoin）"写法，而 `WHERE 右表列 = 某值` 会把它变成内连接。
- 评分：❌ "LIMIT 在 ORDER BY 之前" 3 / ⭕ 三段次序 + 反连接写法 6 / ✅ 加 ⑦⑧⑥ 段实测、深分页/8.0 前 ORDER BY 限制与行序未定义边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**8. 逻辑顺序为什么不等于物理执行计划？【P7】**
- 高分回答：**结论**：逻辑顺序定义"语义上按什么次序求值"，优化器在保持结果等价的前提下自由重排、下推与裁剪，物理计划由成本模型决定。**原理**：因为声明式语言只承诺结果关系，不承诺算子顺序，所以 `WHERE` 谓词可以下推到 JOIN 之前甚至存储引擎层（ICP，《MySQL》#13），投影可以裁掉没用到的列，子查询可以改写成 semijoin/派生表合并（《MySQL》#6/#30）。**证据**：⑪ 段台账；官方 15.2.13 的 HAVING "with no optimization" 恰好反证其它子句是被优化过的；`EXPLAIN` / `EXPLAIN ANALYZE`（8.0.18）是可观测面（《MySQL》#31）。**边界**：下推必须保持外连接语义——`ON` 阶段的谓词与 `WHERE` 阶段的补 NULL 行为不能互换（第 4 题）；逻辑顺序里 `SELECT` 在 `ORDER BY` 前，但物理上可能为排序读取更多列；"优化器把条件下推了"必须由 EXPLAIN 证据支撑，不能凭 SQL 书写猜。反直觉点：`HAVING` 官方明说"nearly last…with no optimization"，是少数几个**确实按逻辑顺序执行**的子句。
- 评分：❌ "SQL 就是按写的顺序执行" 3 / ⭕ 逻辑 vs 物理、能下推 6 / ✅ 加 ⑪ 段台账、官方 HAVING 原话、ICP/semijoin 联动与外连接下推限制 10

**9. ONLY_FULL_GROUP_BY 与函数依赖检测改变了什么？【P7】**
- 高分回答：**结论**：5.7.5 起 `ONLY_FULL_GROUP_BY` 默认开启，拒绝 SELECT/HAVING 中出现既不聚合、又不在 GROUP BY、也不函数依赖于分组列的非聚合列。**原理**：因为旧行为允许"每组随便挑一个值"（官方口径 *"The server is free to choose any value from each group"*），值不确定且不能用 ORDER BY 影响；5.7 引入函数依赖检测后，能在保持标准兼容的同时承认 `GROUP BY 主键` 时同表其它列合法。**证据**：⑫ 段版本台账；5.7.5 起默认 `sql_mode` 含 `ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,…`；典型报错 `Expression #1 of SELECT list is not in GROUP BY clause…incompatible with sql_mode=only_full_group_by`（1055 / ER_WRONG_FIELD_WITH_GROUP）；③ 段的 `GROUP BY / HAVING 引用别名` 是另一层扩展，不冲突。**边界**：`ORDER BY` 不能影响组内取值（官方明确 *"Result set sorting occurs after values have been chosen"*）；关闭该 sql_mode 可恢复旧行为，但值仍不确定，属兼容性兜底而非修复；`ANY_VALUE()`（5.7 起）是显式声明"接受不确定值"的正规出口。反直觉点：升级 5.7.5 后 SQL 报错不是优化器变笨，而是默认把不确定行为挡在编译期。
- 评分：❌ "只是把 GROUP BY 变严格了" 3 / ⭕ 非聚合列 + 函数依赖 6 / ✅ 加 ⑫ 段版本点、1055 报错、官方"free to choose any value"原话与 ANY_VALUE 边界 10

**10. GROUP BY / DISTINCT / ORDER BY 的标准演进与 MySQL 扩展怎么划界？【P7】**
- 高分回答：**结论**：SQL 标准把 `HAVING` 限定为只引用 GROUP BY 列或聚合表达式，MySQL 扩展到 SELECT 列表列与外层子查询列；8.0 又新增窗口函数与 CTE，求值链再长一层。**原理**：因为 MySQL 长期以"易用性扩展"容忍非标准写法，5.7.5 的 ONLY_FULL_GROUP_BY 与 8.0 的窗口/CTE 才把它拉回标准轨道，代价是升级期的兼容性回归。**证据**：官方 15.2.13 原话 *"MySQL supports an extension to this behavior, and permits HAVING to refer to columns in the SELECT list and columns in outer subqueries as well"*；② 段 `GROUP BY / HAVING 引用别名= [('paid', 5)]`；⑫ 段版本台账；窗口 `WINDOW` 子句在 8.0 语法里位于 `HAVING` 与 `ORDER BY` 之间（官方 SELECT 语法）。**边界**：8.0 之前 `ORDER BY` 表达式与 `DISTINCT` 同时出现时必须在 SELECT 列表里，8.0 起放宽；递归 CTE 需 `WITH RECURSIVE` 且受 `cte_max_recursion_depth` 限制；窗口函数不能出现在 WHERE/HAVING 里（它们在窗口计算之前求值），这是逻辑顺序决定的硬限制。反直觉点：`HAVING` 能引用 SELECT 别名是**扩展**，而窗口函数不能进 WHERE 是**逻辑顺序**，两者性质不同。
- 评分：❌ "MySQL 与标准完全一致" 3 / ⭕ 扩展 vs 标准、窗口层级 6 / ✅ 加官方 15.2.13 原话、②⑫ 段、8.0 放宽与窗口不能进 WHERE 的边界 10

**11. 三值逻辑在 JOIN 谓词、反连接与子查询里怎么传导？【P7】**
- 高分回答：**结论**：UNKNOWN 在 AND/OR/NOT 下按三值真值表传导，最终只有 TRUE 进入结果；这决定了 JOIN 谓词、NOT IN/NOT EXISTS、外连接补 NULL 的全部反直觉行为。**原理**：`UNKNOWN AND TRUE = UNKNOWN`、`UNKNOWN AND FALSE = FALSE`、`NOT UNKNOWN = UNKNOWN`，所以"含 NULL 的连接列"在等值 JOIN 里永不匹配，而在 `NOT IN` 子查询里会污染整个谓词。**证据**：⑤ 段 `NOT IN 含 NULL 的结果数= 0` 与 `NOT EXISTS 对照/安全替代写法结果数= 1`；⑨ 段 `IN 结果= [(1,), (2,), (3,)]`、`EXISTS 结果= [(1,), (2,), (3,)]`、`集合无 NULL 时 IN 与 EXISTS 一致= True`；⑥ 段 `LEFT 含补 NULL 行= True`；③ 段 ON 与 WHERE 分工。**边界**：`<=>` 是 MySQL 的 NULL-safe 等值，可让 NULL 与 NULL 相等，但不等价于标准 `=`；`IS NULL` / `IS NOT NULL` 返回确定的 TRUE/FALSE，是判定 NULL 的唯一标准写法；正因为两者不等价（⑤ 段 0 vs 1），优化器把 `NOT IN` 转 antijoin 时才必须额外处理 NULL、保持 NULL 语义，否则改写会改变结果（《MySQL》#6/#30）。反直觉点：`NOT IN` 与 `NOT EXISTS` 只在"子查询集合可能含 NULL"时语义分叉，这也是面试里判断"能不能改写"的判据。
- 评分：❌ "NULL 只影响显示" 3 / ⭕ 三值真值表 + NOT IN 陷阱 6 / ✅ 加 ⑤⑨⑥ 段实测、<=> / IS NULL、antijoin 改写不变式与《MySQL》#6/#30 联动 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**12. 线上排查：LEFT JOIN 结果比预期少，怎么定位？【P6】**
- 高分回答：**结论**：先判"是不是退化成 INNER JOIN"，再判统计口径与重复行，最后用 EXPLAIN 看连接算法与驱动顺序。**原理**：最常见根因是右表过滤条件误写进 WHERE（第 4 题），其次是多对一/一对多 JOIN 放大行数导致聚合重复计数，再次是字符集/排序规则不一致引起隐式转换与连接列失效（《MySQL》#7/#14）。**证据**：③ 段 ON/WHERE 对照、⑧ 段 `WHERE IS NULL` 反连接、⑥ 段 `CROSS 行数=笛卡尔积= 24`；`EXPLAIN` 的 `type/key/rows/Extra` 与 `EXPLAIN ANALYZE`（8.0.18）是《MySQL》#31/#32 的工具链。**边界**：别一上来加 `DISTINCT` 掩盖行数放大——先弄清是一对多还是真重复；`STRAIGHT_JOIN` 强制驱动顺序只作为诊断手段，不是修复；补 NULL 行与真实 NULL 值在 WHERE 里行为一致，排查时要同时看两边数据。反直觉点：`SELECT COUNT(*)` 在 LEFT JOIN 后变多，往往不是数据多了，而是右侧一对多把左侧行复制了多份。
- 评分：❌ "加个 DISTINCT 就好" 3 / ⭕ 四类根因 + EXPLAIN 6 / ✅ 加 ③⑧⑥ 段实测、字符集/索引失效联动、DISTINCT 掩盖问题的边界 10

**13. 分页、去重与计数的语义陷阱怎么避？【P6】**
- 高分回答：**结论**：`LIMIT` 在 `ORDER BY` 之后、`DISTINCT` 在 `ORDER BY` 之前，计数要看聚合发生在 JOIN 之前还是之后。**原理**：因为逻辑次序固定，任何"先截断再排序/先去重再计数"的设想都不成立；JOIN 放大行数后再 `COUNT(*)` 会把复制的行一起数进去。**证据**：⑦ 段 `DISTINCT 后 ORDER BY 再 LIMIT= [(99,), (3,)]`、`与无 ORDER BY 的 LIMIT 结果不同= True`；⑤ 段 `COUNT(*) vs COUNT(amount)= (6, 5)`；⑩ 段 `分组行数= 4 / 无 GROUP BY 时整表是一组= (6, 830)`；⑥ 段 `CROSS 行数=笛卡尔积= 24 = 4*6`。**边界**：`LIMIT offset,N` 的代价属于《MySQL》#34 深分页；`COUNT(col)` 跳过 NULL、`COUNT(DISTINCT col)` 也跳过 NULL；不带 ORDER BY 的 LIMIT 行序未定义，分页必须有稳定排序键。反直觉点：`ORDER BY` 后 `LIMIT 2` 与无 ORDER BY 的 `LIMIT 2` 得到完全不同的 cust_id 集合（⑦ 段实测），这不是"数据库不稳定"而是逻辑顺序的必然结果。
- 评分：❌ "LIMIT 就是取前几行" 3 / ⭕ 三段次序 + 计数口径 6 / ✅ 加 ⑦⑤⑩⑥ 段实测、深分页联动、稳定排序键与 NULL 计数边界 10

**14. 完整探针逐段归因：12 段输出各自证明了什么？【P7】**
- 高分回答：**结论**：`SqlLogicalOrderProbe` 的 12 段输出是一张"逻辑顺序 → JOIN 语义 → 三值逻辑 → 方言边界"的证据链，且**连跑 3 次逐字一致**。**原理**：因为探针把每条语义都折成确定的布尔/集合断言（不打印浮动行数之外的内容、不依赖当前时间/默认排序未定义之处），才能把声明式语义变成可复核输出。**证据**：① 逻辑顺序台账；② 别名可见性与 SQLite 方言；③ ON/WHERE 四组断言（`ON 条件改变匹配行数= 6 → 5 / 但驱动表 4 行全保留= True` 是最硬的一条）；④ WHERE/HAVING 分层；⑤ 三值逻辑与 NOT IN/NOT EXISTS 对照；⑥ JOIN 类型与补 NULL；⑦ DISTINCT/ORDER BY/LIMIT；⑧ 反连接与补 NULL 被丢；⑨ IN/EXISTS 与 NULL；⑩ 分组折叠；⑪ 逻辑≠物理台账；⑫ 方言与版本台账。**边界**：**探针基线是 Python 3.12 + SQLite 3.50.4**（沙盒无 MySQL 服务端），只验证关系代数里跨方言稳定的部分；`SQLite WHERE 引用 SELECT 别名= 无异常`、`SQLite 3.39+ 支持 RIGHT/FULL OUTER JOIN`、`聚合用在 WHERE 的探针异常= OperationalError` 三条都是**方言差异**，不作 MySQL 结论；MySQL 侧口径以 8.0 官方手册 15.2.13 与 5.7.5 / 8.0 版本说明为准。反直觉点：③ 段首版把"ON 条件不减行数"写进标签，实测却是 `6 → 5`，改成"改变匹配行数但驱动表 4 行全保留"才自洽——**标签必须跟着实测走**。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 逐段归因 + 核心三条断言 6 / ✅ 加 12 段全链路、诚实基线/方言标注、③ 段标签修正史与"标签跟实测走"原则 10

**15. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问分别是 ① 为什么用 SQLite 而不是 MySQL ② ③ 段为什么拆四条断言 ③ ⑤ 段 NOT IN/NOT EXISTS 为何要成对 ④ ⑦ 段为什么要补"与无 ORDER BY 的 LIMIT 结果不同" ⑤ ⑧ 段标签为什么重写 ⑥ ⑪⑫ 段为什么是静态台账。**原理**：因为"可执行类比"要能自证边界，凡是方言差异、静态口径、伪证据都必须显式标注，否则读者会把类比输出当成目标数据库的实测。**证据**：① 基线声明（Python 3.12 + SQLite 3.50.4，沙盒无 MySQL 服务端）；② ③ 段给出 ON 版行数、WHERE 版行数、驱动表 id 集合、无 ON 过滤行数四条，才能区分"匹配数变化"与"驱动表行丢弃"；③ ⑤ 段 `NOT IN 含 NULL 的结果数= 0` 与 `NOT EXISTS 对照/安全替代写法结果数= 1` 成对才有对照——标签特意不写"等价写法"，正因为两者不等价，优化器把 `NOT IN` 转 antijoin 时才必须额外处理 NULL；④ ⑦ 段补 `与无 ORDER BY 的 LIMIT 结果不同= True`，让"LIMIT 在 ORDER BY 后"成为实测而非推论；⑤ ⑧ 段原 `直接 WHERE…会丢掉补 NULL 行= 4` 标签与值不符，改成 `加 o.amount > 0 后剩余行数= 4 / 补 NULL 行全被丢掉= True`；⑥ ⑪⑫ 段静态台账明确标"非运行证据"。**边界**：示例不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；方言差异共 3 条逐条标注；本份不考源码、不考 EXPLAIN 字段逐行（归《MySQL》#31）。反直觉点：一个"没跑过 MySQL"的探针，只要把类比边界钉死，仍然能支撑起 18 题的证据层。
- 评分：❌ "示例必须跑 MySQL 才算数" 3 / ⭕ 六问 + 边界声明 6 / ✅ 加六问逐条坐标、四条断言设计、标签修正史与三条方言差异 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`SqlLogicalOrderProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
# SqlLogicalOrderProbe：SQL 逻辑执行顺序与 JOIN 语义的「可执行类比」探针
# 基线：Python 3.12 + SQLite 3.50.4 内存库（沙盒无 MySQL 服务端）
# 诚实约定：只验证关系代数里跨方言稳定的语义；方言差异逐条标注，不把 SQLite 输出当 MySQL 实测。
import sqlite3

con = sqlite3.connect(':memory:')
con.execute('CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT)')
con.execute('CREATE TABLE orders (id INTEGER PRIMARY KEY, cust_id INTEGER, amount INTEGER, status TEXT)')
con.execute('CREATE TABLE items (id INTEGER PRIMARY KEY, order_id INTEGER, sku TEXT)')
con.executemany('INSERT INTO customers VALUES (?,?)', [(1, 'A'), (2, 'B'), (3, 'C'), (4, 'D')])
con.executemany('INSERT INTO orders VALUES (?,?,?,?)', [
    (101, 1, 50, 'paid'), (102, 1, 150, 'paid'), (103, 2, 200, 'paid'),
    (104, 2, 30, 'draft'), (105, 99, 400, 'paid'), (106, 3, None, 'paid')])
con.executemany('INSERT INTO items VALUES (?,?,?)', [(1, 101, 'x'), (2, 101, 'y'), (3, 103, 'z'), (4, 999, 'w')])


def q(sql, params=()):
    return [tuple(r) for r in con.execute(sql, params).fetchall()]


def call(fn):
    try:
        fn()
        return '无异常'
    except Exception as e:
        return type(e).__name__


print('① 逻辑顺序台账（静态口径，非运行证据）')
print('   FROM/JOIN → ON → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT')
print('   书写顺序=SELECT…FROM…WHERE…GROUP BY…HAVING…ORDER BY…LIMIT，二者不同')

print('② 别名可见性：SELECT 别名在 ORDER BY 可用，在 WHERE 属于方言扩展')
print('   ORDER BY 引用 SELECT 别名=', q('SELECT amount * 2 AS d FROM orders ORDER BY d DESC LIMIT 1'))
print('   GROUP BY / HAVING 引用别名=', q('SELECT status AS s, COUNT(*) AS n FROM orders GROUP BY s HAVING n > 1'))
where_alias = call(lambda: q('SELECT amount * 2 AS d FROM orders WHERE d > 100'))
print('   SQLite WHERE 引用 SELECT 别名=', where_alias, '（方言差异；MySQL 8.0 不允许，需派生表/重复表达式）')

print('③ ON 与 WHERE 对 LEFT JOIN 的差别（本探针核心）')
on_only = q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id AND o.status = \'paid\' ORDER BY c.id, o.id')
where_on = q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id WHERE o.status = \'paid\' OR o.id IS NULL ORDER BY c.id, o.id')
strict = q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id WHERE o.status = \'paid\' ORDER BY c.id, o.id')
print('   ON 带 status 条件行数=', len(on_only), '/ 仍保留无匹配客户=', any(r[1] is None for r in on_only))
print('   WHERE 直接过滤行数=', len(strict), '/ 无匹配客户被丢掉=', not any(r[1] is None for r in strict))
plain = q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id')
print('   ON 条件改变匹配行数=', len(plain), '→', len(on_only), '/ 但驱动表 4 行全保留=', sorted({r[0] for r in on_only}) == [1,2,3,4])

print('④ WHERE 与 HAVING 分层')
w = q('SELECT cust_id, COUNT(*) FROM orders WHERE amount > 100 GROUP BY cust_id')
h = q('SELECT cust_id, COUNT(*) FROM orders GROUP BY cust_id HAVING COUNT(*) > 1')
print('   WHERE 先过滤再分组=', w)
print('   HAVING 对组过滤=', h)
print('   聚合用在 WHERE 的探针异常=', call(lambda: q('SELECT cust_id FROM orders WHERE COUNT(*) > 1')), '（SQLite 方言；MySQL 8.0 为 ER_INVALID_USE_OF_GROUP / 1111）')

print('⑤ 三值逻辑与 NULL')
print('   NULL = NULL 的结果=', q('SELECT NULL = NULL')[0][0], '（NULL→Python None；用 IS NULL 判定=', q('SELECT NULL IS NULL')[0][0], '）')
print('   NOT IN 含 NULL 的结果数=', len(q('SELECT 1 WHERE 2 NOT IN (1, NULL)')))
print('   NOT EXISTS 对照/安全替代写法结果数=', len(q('SELECT 1 WHERE NOT EXISTS (SELECT * FROM (SELECT 1 AS x UNION ALL SELECT NULL) t WHERE t.x = 2)')))
print('   COUNT(*) vs COUNT(amount)=', q('SELECT COUNT(*), COUNT(amount) FROM orders')[0])

print('⑥ JOIN 类型与补 NULL')
print('   INNER 行数=', len(q('SELECT c.id, o.id FROM customers c JOIN orders o ON c.id = o.cust_id')))
print('   LEFT 行数=', len(q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id')))
print('   LEFT 含补 NULL 行=', any(r[1] is None for r in q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id')))
print('   CROSS 行数=笛卡尔积=', len(q('SELECT c.id, o.id FROM customers c CROSS JOIN orders o')), '= 4*6')
print('   MySQL 无 FULL OUTER JOIN（SQLite 3.39+ 支持，方言差异）')

print('⑦ DISTINCT / ORDER BY / LIMIT 的位置')
print('   DISTINCT 后 ORDER BY 再 LIMIT=', q('SELECT DISTINCT cust_id FROM orders ORDER BY cust_id DESC LIMIT 2'))
print('   ORDER BY 后 LIMIT=', q('SELECT cust_id FROM orders ORDER BY id DESC LIMIT 2'))
print('   与无 ORDER BY 的 LIMIT 结果不同=', q('SELECT cust_id FROM orders ORDER BY id DESC LIMIT 2') != q('SELECT cust_id FROM orders LIMIT 2'))

print('⑧ 外连接补 NULL 与 WHERE 的组合反直觉')
null_rows = q('SELECT c.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id WHERE o.id IS NULL')
print('   用 WHERE IS NULL 找「没有订单的客户」=', null_rows)
pos = q('SELECT c.id, o.id FROM customers c LEFT JOIN orders o ON c.id = o.cust_id WHERE o.amount > 0')
print('   加 o.amount > 0 后剩余行数=', len(pos), '/ 补 NULL 行全被丢掉=', not any(r[1] is None for r in pos))

print('⑨ 子查询 IN / EXISTS 与 NULL 传导')
print('   IN 结果=', q('SELECT id FROM customers WHERE id IN (SELECT cust_id FROM orders)'))
print('   本表 orders.cust_id 无 NULL=', q('SELECT cust_id FROM orders WHERE cust_id IS NULL') == [], '（NOT IN 陷阱由 ⑤ 段构造的含 NULL 集合复现）')
print('   EXISTS 结果=', q('SELECT id FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.cust_id = c.id)'))
print('   集合无 NULL 时 IN 与 EXISTS 一致=', q('SELECT id FROM customers WHERE id IN (SELECT cust_id FROM orders)') == q('SELECT id FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.cust_id = c.id)'))

print('⑩ GROUP BY 与聚合折叠')
print('   分组行数=', len(q('SELECT cust_id, SUM(amount) FROM orders GROUP BY cust_id')))
print('   无 GROUP BY 时整表是一组=', q('SELECT COUNT(*), SUM(amount) FROM orders')[0])

print('⑪ 逻辑顺序 ≠ 物理执行计划（口径台账，非运行证据）')
print('   优化器可把 WHERE 条件下推到 JOIN 前、把投影裁剪掉；逻辑顺序只定义「语义等价的求值次序」')
print('   HAVING 官方口径：applied nearly last, just before items are sent to the client, with no optimization；LIMIT 在 HAVING 后')

print('⑫ 方言与版本边界台账')
print('   MySQL 5.7.5 起 ONLY_FULL_GROUP_BY 默认启用（含函数依赖检测）')
print('   MySQL 允许 HAVING 引用 SELECT 列表列（SQL 标准的扩展）；WHERE 引用 SELECT 别名不允许')
print('   SQLite 允许 WHERE 引用 SELECT 别名、支持 RIGHT/FULL OUTER JOIN，均为方言差异，不作 MySQL 结论')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 逻辑顺序台账（静态口径，非运行证据）
   FROM/JOIN → ON → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
   书写顺序=SELECT…FROM…WHERE…GROUP BY…HAVING…ORDER BY…LIMIT，二者不同
② 别名可见性：SELECT 别名在 ORDER BY 可用，在 WHERE 属于方言扩展
   ORDER BY 引用 SELECT 别名= [(800,)]
   GROUP BY / HAVING 引用别名= [('paid', 5)]
   SQLite WHERE 引用 SELECT 别名= 无异常 （方言差异；MySQL 8.0 不允许，需派生表/重复表达式）
③ ON 与 WHERE 对 LEFT JOIN 的差别（本探针核心）
   ON 带 status 条件行数= 5 / 仍保留无匹配客户= True
   WHERE 直接过滤行数= 4 / 无匹配客户被丢掉= True
   ON 条件改变匹配行数= 6 → 5 / 但驱动表 4 行全保留= True
④ WHERE 与 HAVING 分层
   WHERE 先过滤再分组= [(1, 1), (2, 1), (99, 1)]
   HAVING 对组过滤= [(1, 2), (2, 2)]
   聚合用在 WHERE 的探针异常= OperationalError （SQLite 方言；MySQL 8.0 为 ER_INVALID_USE_OF_GROUP / 1111）
⑤ 三值逻辑与 NULL
   NULL = NULL 的结果= None （NULL→Python None；用 IS NULL 判定= 1 ）
   NOT IN 含 NULL 的结果数= 0
   NOT EXISTS 对照/安全替代写法结果数= 1
   COUNT(*) vs COUNT(amount)= (6, 5)
⑥ JOIN 类型与补 NULL
   INNER 行数= 5
   LEFT 行数= 6
   LEFT 含补 NULL 行= True
   CROSS 行数=笛卡尔积= 24 = 4*6
   MySQL 无 FULL OUTER JOIN（SQLite 3.39+ 支持，方言差异）
⑦ DISTINCT / ORDER BY / LIMIT 的位置
   DISTINCT 后 ORDER BY 再 LIMIT= [(99,), (3,)]
   ORDER BY 后 LIMIT= [(3,), (99,)]
   与无 ORDER BY 的 LIMIT 结果不同= True
⑧ 外连接补 NULL 与 WHERE 的组合反直觉
   用 WHERE IS NULL 找「没有订单的客户」= [(4,)]
   加 o.amount > 0 后剩余行数= 4 / 补 NULL 行全被丢掉= True
⑨ 子查询 IN / EXISTS 与 NULL 传导
   IN 结果= [(1,), (2,), (3,)]
   本表 orders.cust_id 无 NULL= True （NOT IN 陷阱由 ⑤ 段构造的含 NULL 集合复现）
   EXISTS 结果= [(1,), (2,), (3,)]
   集合无 NULL 时 IN 与 EXISTS 一致= True
⑩ GROUP BY 与聚合折叠
   分组行数= 4
   无 GROUP BY 时整表是一组= (6, 830)
⑪ 逻辑顺序 ≠ 物理执行计划（口径台账，非运行证据）
   优化器可把 WHERE 条件下推到 JOIN 前、把投影裁剪掉；逻辑顺序只定义「语义等价的求值次序」
   HAVING 官方口径：applied nearly last, just before items are sent to the client, with no optimization；LIMIT 在 HAVING 后
⑫ 方言与版本边界台账
   MySQL 5.7.5 起 ONLY_FULL_GROUP_BY 默认启用（含函数依赖检测）
   MySQL 允许 HAVING 引用 SELECT 列表列（SQL 标准的扩展）；WHERE 引用 SELECT 别名不允许
   SQLite 允许 WHERE 引用 SELECT 别名、支持 RIGHT/FULL OUTER JOIN，均为方言差异，不作 MySQL 结论
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 14 题逐段归因覆盖全链路。⑤ 段 `NOT IN` 与 `NOT EXISTS` 是**对照而非等价**（0 vs 1），第 11 题的 antijoin 边界正是从这里推出；示例刻意不打印平台/编码相关值、不比较耗时、不依赖调度时机；所有方言差异与静态台账都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**16. 版本演进线：哪些版本点会改写本份的结论？【P7】**
- 高分回答：**结论**：三个关键节点——5.7.5（`ONLY_FULL_GROUP_BY` 默认启用 + 函数依赖检测 + `ANY_VALUE()`）、8.0（窗口函数 / CTE / `WINDOW` 子句）、8.0.18（`EXPLAIN ANALYZE`，归 #31 口径）。**原理**：因为默认 sql_mode 变化会直接让升级后 SQL 从"能跑"变"报错"，而窗口/CTE 在逻辑顺序里插入了新层级，属于语义层面的版本差异，不是性能优化。**证据**：⑫ 段版本台账；5.7.5 起默认 `sql_mode` 含 `ONLY_FULL_GROUP_BY`，且 5.7.5 Release Notes 原文 "A new function, ANY_VALUE(), is available" 与 `ANY_VALUE()` 同版引入（Bug #74094 引 5.7.5 news-5-7-5.html 可反查）；第 9 题的「`ANY_VALUE()`（5.7 起）」与此一致；官方 SELECT 语法里 `WINDOW` 位于 `HAVING` 与 `ORDER BY` 之间；`EXPLAIN ANALYZE` 为 8.0.18（《MySQL》#31）。**边界**：Hash Join 是 8.0.18 的**物理算法**版本点，归《MySQL面试大知识点全表》#4，不属于本份逻辑顺序的版本线；`ORDER BY`/`DISTINCT` 的 8.0 放宽要点带版本限定；`SQL_CALC_FOUND_ROWS` 在 8.0.17 起废弃，属语法层演进。反直觉点：把 Hash Join 的 8.0.18 挂到"逻辑执行顺序变了"是典型错配——算法版本点与语义版本点要分开记。
- 评分：❌ "8.0 才支持 JOIN" 3 / ⭕ 5.7.5 / 8.0 / 8.0.18 三节点 6 / ✅ 加 ⑫ 段台账、5.7.5 的 ANY_VALUE 官方坐标、WINDOW 子句位置、8.0.17 废弃点与"算法≠语义版本点"划界 10

**17. 体系联动：本份与《MySQL》全表及 Java SE 侧怎么接？【P7】**
- 高分回答：**结论**：本份管"声明式语义与逻辑顺序"，算法归 #4、优化器与计划归 #30/#31、NULL/字符集归 #7、子查询改写归 #6、索引失效归 #14、深分页归 #34。**原理**：因为同一条慢 SQL 的诊断链是"语义对不对 → 计划对不对 → 索引对不对 → 分页/数据量对不对"，每层都有专责条目，混讲就会把语义错误当成调优问题。**证据**：③⑧ 段 ON/WHERE 与反连接（#3/#6）、⑪ 段逻辑≠物理（#30）、⑫ 段 ONLY_FULL_GROUP_BY（#7/#5 聚合）、⑦ 段 LIMIT（#34）；与 Java SE 侧《集合框架接口体系与工具类》《Lambda 与 Stream》的"惰性/短路与声明式"是同构思维，但**不是同一套执行引擎**。**边界**：不把 JDBC / 连接池（#43）或事务隔离（#20）拉进语义题；跨方向引用按《MySQL面试大知识点全表》#N 坐标，不与《Redis》《PostgreSQL》《GaussDB》的独立编号空间混用。反直觉点：SQL 的"声明式"与 Stream 的"惰性"看着像，前者由优化器重排关系算子、后者由库内部融合中间操作，判据完全不同。
- 评分：❌ "SQL 优化就是加索引" 3 / ⭕ 语义/计划/索引三层划界 6 / ✅ 加 #3/#4/#6/#7/#14/#30/#31/#34 坐标、Java SE 同构对照与编号空间纪律 10

**18. 团队规约与判据：怎么把逻辑顺序变成可检查的约定？【P7】**
- 高分回答：**结论**：五条可检查约定——右表过滤条件一律放 ON（除非刻意做反连接）、WHERE 不引用 SELECT 别名、非聚合列必须进 GROUP BY 或用 `ANY_VALUE()`、禁止不带 ORDER BY 的 LIMIT 分页、凡是 `NOT IN` 子查询必须声明集合是否可空。**原理**：因为每条都对应一个已被实测证伪的高频翻车点，写成规约比靠 code review 时的记忆可靠。**证据**：③④⑤⑥⑦⑫ 段；`ONLY_FULL_GROUP_BY` 报错 1055 / `ER_WRONG_FIELD_WITH_GROUP`；聚合进 WHERE 的 MySQL 8.0 错误码 1111 / `ER_INVALID_USE_OF_GROUP`；官方 15.2.13 的 HAVING 扩展原话。**边界**：规约是团队一致性约定，不是"MySQL 内核缺陷"；`STRAIGHT_JOIN`、hint、`FORCE INDEX` 属调优手段，需 EXPLAIN 证据与灰度，不写进语义规约；跨库/跨版本上线前须按目标 sql_mode 与版本做回归（第 16 题）。反直觉点：把"右表条件放 ON"写成规约，能一次性消灭退化 INNER JOIN、补 NULL 误伤、反连接写错三类问题。
- 评分：❌ "靠 reviewer 盯" 3 / ⭕ 五条可检查约定 + 对应证据 6 / ✅ 加 ③④⑤⑥⑦⑫ 段、1055/1111 错误码、hint 归调优与版本回归边界 10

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

**节选 1 · MySQL 8.0 官方手册 15.2.13 SELECT Statement（口径节选，非沙盒运行输出）**

```text
In general, clauses used must be given in exactly the order shown in the syntax
description. For example, a HAVING clause must come after any GROUP BY clause and
before any ORDER BY clause.

The HAVING clause, like the WHERE clause, specifies selection conditions. The
WHERE clause specifies conditions on columns in the select list, but cannot refer
to aggregate functions. The HAVING clause specifies conditions on groups,
typically formed by the GROUP BY clause. ...
The HAVING clause is applied nearly last, just before items are sent to the
client, with no optimization. (LIMIT is applied after HAVING.)

The SQL standard requires that HAVING must reference only columns in the GROUP BY
clause or columns used in aggregate functions. However, MySQL supports an
extension to this behavior, and permits HAVING to refer to columns in the SELECT
list and columns in outer subqueries as well.
```
> 来源：dev.mysql.com/doc/en/select.html（15.2.13 SELECT Statement，MySQL 8.0 手册）。子句书写顺序、`HAVING` 的"nearly last / with no optimization"、`LIMIT` 在其后、以及 HAVING 的 MySQL 扩展，四处口径均可反查；本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（③⑤⑦ 段，`SqlLogicalOrderProbe.py`，Python 3.12 + SQLite 3.50.4）**

```text
③ ON 与 WHERE 对 LEFT JOIN 的差别（本探针核心）
   ON 带 status 条件行数= 5 / 仍保留无匹配客户= True
   WHERE 直接过滤行数= 4 / 无匹配客户被丢掉= True
   ON 条件改变匹配行数= 6 → 5 / 但驱动表 4 行全保留= True
⑤ 三值逻辑与 NULL
   NULL = NULL 的结果= None （NULL→Python None；用 IS NULL 判定= 1 ）
   NOT IN 含 NULL 的结果数= 0
   NOT EXISTS 对照/安全替代写法结果数= 1
   COUNT(*) vs COUNT(amount)= (6, 5)
⑦ DISTINCT / ORDER BY / LIMIT 的位置
   DISTINCT 后 ORDER BY 再 LIMIT= [(99,), (3,)]
   ORDER BY 后 LIMIT= [(3,), (99,)]
   与无 ORDER BY 的 LIMIT 结果不同= True
```
> 三段输出从文档代码块重新抽取后连跑 3 次逐字一致；均为关系代数跨方言稳定语义，方言差异另见 ②⑫ 段标注，不把 SQLite 输出当 MySQL 实测。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| SQL 按 SELECT 书写顺序执行 | ❌ 逻辑顺序 FROM/JOIN→ON→WHERE→GROUP BY→HAVING→SELECT→DISTINCT→ORDER BY→LIMIT；官方 15.2.13 要求子句按语法顺序书写 |
| 逻辑顺序就是物理执行计划 | ❌ 逻辑顺序只定义语义等价次序；优化器可下推/裁剪/改写子查询，HAVING 官方口径 applied nearly last, with no optimization |
| ON 与 WHERE 只是写法不同 | ❌ ON 决定匹配与补 NULL，WHERE 事后过滤；③ 段 ON 版 5 行保留无匹配客户、WHERE 版 4 行丢掉 |
| ON 条件完全不减行数 | ❌ ③ 段实测 6 → 5，改变匹配行数但驱动表 4 行全保留；不丢驱动表行才是 ON 的承诺 |
| LEFT JOIN 里 WHERE 右表列=值是安全的 | ❌ 补 NULL 行求值为 UNKNOWN 被丢，退化 INNER；要保留就放 ON，要反连接用 WHERE 右表主键 IS NULL |
| MySQL 有 FULL OUTER JOIN | ❌ MySQL 没有；SQLite 3.39+ 支持属方言差异，需 LEFT UNION RIGHT 模拟 |
| CROSS JOIN 会按 ON 过滤 | ❌ 不带 ON、直接笛卡尔积；⑥ 段 4*6=24 |
| SELECT 别名在 WHERE 可用 | ❌ WHERE 在 SELECT 之前求值；MySQL 8.0 不允许，SQLite 允许是方言扩展（② 段标注） |
| HAVING 只能引用 GROUP BY 列 | ❌ SQL 标准如此，但 MySQL 扩展到 SELECT 列表列与外层子查询列（官方 15.2.13） |
| 聚合函数能放 WHERE | ❌ WHERE 在分组前；MySQL 8.0 报 1111 / ER_INVALID_USE_OF_GROUP |
| COUNT(*)、COUNT(col) 一样 | ❌ COUNT(col) 跳过 NULL；⑤ 段 (6, 5) |
| NULL = NULL 为 true | ❌ 结果是 UNKNOWN（探针显示 Python None）；判定用 IS NULL，MySQL 另有 <=> NULL-safe 等值 |
| NOT IN 与 NOT EXISTS 总等价 | ❌ 子查询集合含 NULL 时 NOT IN 恒空集；⑤ 段 0 vs 1，集合无 NULL 时才一致 |
| ORDER BY 能影响每组的取值 | ❌ 官方：Result set sorting occurs after values have been chosen；5.7.5 起 ONLY_FULL_GROUP_BY 默认挡住不确定值 |
| 5.7 之前 ONLY_FULL_GROUP_BY 就默认开启 | ❌ 5.7.5 起默认启用并加入函数依赖检测；ANY_VALUE() 是显式接受不确定值的出口 |
| LIMIT 在 ORDER BY 之前 | ❌ LIMIT 在最后；⑦ 段 ORDER BY 后 LIMIT 与无 ORDER BY 的 LIMIT 结果不同 |
| 不带 ORDER BY 的 LIMIT 按主键顺序 | ❌ 行序未定义，分页必须有稳定排序键（深分页代价归 #34） |
| 窗口函数能写进 WHERE | ❌ 窗口在 HAVING 之后、ORDER BY 之前计算；WINDOW 子句是 MySQL 8.0 起 |
| Hash Join 8.0.18 改变了逻辑执行顺序 | ❌ 那是物理算法版本点，归《MySQL面试大知识点全表》#4；语义版本点是 5.7.5 / 8.0 |
| 探针输出就是 MySQL 实测 | ❌ 基线 Python 3.12 + SQLite 3.50.4；只验跨方言稳定语义，3 条方言差异逐条标注 |
| SQLite WHERE 引用 SELECT 别名是标准行为 | ❌ 方言扩展；MySQL 8.0 不允许，⑫ 段与 ② 段均已标注 |
| 示例首版标签可以直接当结论 | ❌ ③ 段首版"ON 条件不减行数"被实测 6→5 证伪、⑧ 段标签与值不符；标签必须跟着实测走 |
| 本份该考 EXPLAIN 字段逐行 | ❌ 语义归本份，type/rows/filtered/Extra 全判读归《MySQL》#31，索引失效归 #14 |

---

> 考察逻辑：这是"声明式语言按什么次序求值、外连接补 NULL 如何改变一切"的题，**第一原理**是 SQL 逻辑执行顺序由子句决定而与书写顺序不同、JOIN 语义核心是"先 ON 生成虚表、再补 NULL、最后 WHERE 过滤"；这条决定了别名可见性、ON/WHERE、三值逻辑与 HAVING 的全部答案。
> 逻辑顺序 → 四类 JOIN 与补 NULL → 别名可见性 → ON vs WHERE → WHERE/HAVING 分层 → 三值逻辑 → DISTINCT/ORDER BY/LIMIT → 逻辑≠物理 → ONLY_FULL_GROUP_BY → 标准演进与扩展 → NULL 传导 → 线上排查 → 分页计数 → 综合探针逐段归因 → 六问设计 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"ON 条件改变匹配行数但驱动表行全保留"、"NOT IN 含 NULL 得空集而 NOT EXISTS 得 1 行"、"HAVING 官方口径 applied nearly last / with no optimization"、"LIMIT 在 ORDER BY 之后而非之前"、"5.7.5 起 ONLY_FULL_GROUP_BY 默认启用"——讲通就是 P6+；再能讲清"逻辑顺序 ≠ 物理执行计划"与"官方 HAVING 扩展 ≠ 标准保证"的体系划界，就是 P7+ 架构视角。