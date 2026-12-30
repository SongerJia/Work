# JOIN 三种算法与驱动表选择面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**机制型**（《MySQL面试大知识点全表》#4 归型，主导档 P7）——按机制型考到成本公式、join buffer 状态机与优化器开关，但不要求背优化器全量源码行号；B 类节选给出官方手册口径、状态机坐标与探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`JoinAlgoProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针只验证关系代数里跨方言稳定的语义 / 用确定性公式做概念判定模拟；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以8.0 官方手册 10.2.1.4 / 10.9.2 / 10.2.1.12 与 8.0.18 / 8.0.19 / 8.0.20 版本说明 为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**NLJ/BNL 在「驱动表行数 × 被驱动表查找成本」上取舍，Hash Join 换成「小表建哈希表(build) + 大表探测(probe)」的另一套成本模型；两者都由优化器按成本选路**——因为 JOIN 本质是"对一侧每行去另一侧找匹配"，索引、缓冲与哈希表分别把内层查找成本压成点查、批比对与 O(1) 探测，代价框架统一决定用哪种。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清三种算法、驱动表/被驱动表术语、被驱动表连接列为何要有索引、NLJ 流程与 M+m×N |
| **P6（中级）** | 讲清 BNL/join buffer、BKA 与 MRR 三开关、build/probe 两侧、内存不足分片、驱动顺序由成本估算定 |
| **P7+（高级/架构）** | 打通成本模型选路、EXPLAIN 的 Extra/type 两维判据、8.0.18/8.0.19/8.0.20 三节点、BUFFER_FULL 状态机坐标、与 PG/GaussDB 的划界 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（说不出三算法与 M+m×N）
- 第二层 5 题平均 < 7 分 → 会写 JOIN、判不了驱动顺序与 build/probe
- 第三层 4 题偏低 → 不会按官方口径与 EXPLAIN 归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 4 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | JOIN 算法基础薄弱 |
| 62~100 | 背得出三算法、说不清代价与驱动顺序，初级 |
| 101~140 | 代价公式/build-probe/EXPLAIN/版本线扎实，P6 水平 |
| 141+ | 成本模型与状态机归因 + 跨方向划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. MySQL 有哪三种 JOIN 算法，驱动表/被驱动表怎么定义？【P5】**
- 高分回答：**结论**：NLJ（Nested-Loop Join）、BNL（Block Nested-Loop，8.0.20 起移除由 hash join 取代）、Hash Join（8.0.18 起）；外层循环的表叫驱动表/外表，内层被反复查找的叫被驱动表/内表。**原理**：因为 JOIN 本质是"对一侧的每行去另一侧找匹配行"，嵌套循环是最直接的实现，BNL 用缓冲把多次内表扫描合并，Hash Join 换成"建哈希表 + 探测"的另一套成本模型。**证据**：① 段概念判定表；官方 10.2.1.4 *"Beginning with MySQL 8.0.18, MySQL employs a hash join for any query for which each join has an equi-join condition, and in which there are no indexes that can be applied to any join conditions"*；⑧ 段版本台账。**边界**：BKA（Batched Key Access）是 NLJ 的批处理增强、不算第四种独立算法；MySQL 无 sort-merge join 的常规路径（PG/GaussDB 方向另有划界）；`STRAIGHT_JOIN` 控制驱动顺序而非算法。反直觉点：8.0.20 之后"BNL 还在不在"是版本题——**官方明确移除**，只是 `block_nested_loop` 开关名保留下来控制 hash join。
- 评分：❌ "JOIN 只有嵌套循环" 3 / ⭕ 三算法 + 术语 6 / ✅ 加 ①⑧ 段、官方 10.2.1.4 原话、BKA 归属与 8.0.20 移除点 10

**2. 为什么被驱动表连接列要有索引？【P5】**
- 高分回答：**结论**：NLJ 对内表做"每行一次查找"，有索引时是点查，无索引时是每行一次全表扫描，代价从 `M + m×2` 退化到 `M + m×N`。**原理**：因为驱动表行数 m 是外层循环次数，内层查找成本被乘上 m 倍；索引把 N 页的全扫描压成约 2~4 次页访问（B+ 树高 + 叶子）。**证据**：② 段 `M + m×N = 4 + 8×10 = 84`、④ 段 `M + m×2 = 20 / 相对无索引 NLJ 少= 64`；⑩ 段 `出现 SEARCH/USING INDEX 关键词= True` 与 `两份计划不同= True`（SQLite 计划形态类比）；官方 10.2.1.4 说 hash join 用于 *"no indexes that can be applied to any join conditions"* 的场景，正好反证有索引时走 NLJ。**边界**：索引失效场景（隐式转换/函数/字符集不一致）归《MySQL》#14；`join_buffer_size` 是会话级缓冲，乘连接数才是真实内存（#36）；SQLite 的 `AUTOMATIC COVERING INDEX` 是**类比**，不映射 MySQL 的 `type/Extra`。反直觉点：给驱动表连接列建索引通常不解决 NLJ 的痛点，关键在**被驱动表**那一侧。
- 评分：❌ "两边都该建索引" 3 / ⭕ 外层 m 次 × 内层查找成本 6 / ✅ 加 ②④⑩ 段实测、官方 10.2.1.4 反证、索引失效与 join_buffer_size 边界 10

**3. NLJ 的完整执行流程与代价公式？【P5】**
- 高分回答：**结论**：逐行读驱动表，对每行用连接条件去被驱动表查找匹配行并输出；页访问代价 `M + m×N`（外表 M 页 m 行、内表 N 页 n 行）。**原理**：因为是双重循环，内表页数 N 被驱动表行数 m 重复放大；当内表连接列有索引，N 被替换成常数级索引查找，公式变成 `M + m×2`。**证据**：② 段 `M + m×N = 4 + 8×10 = 84 次页访问`、`外表 8 行驱动内表 10 页 = 80 次内表页访问，外层自身 4 页`；④ 段 `M + m×2 = 20`；官方/实现分析给出的 NLJ IO 代价同为 `M+(m*N)`。**边界**：这是**页访问次数**的概念模型，不含 CPU、缓存命中、行大小与回表；真实优化器按成本估算与统计信息决定（#30）；`n`（内表行数）不直接进公式，因为扫描的是页不是行，但会影响每页匹配数。反直觉点：驱动表只占 4 页，代价却是 84 次页访问——大头永远是"被驱动表被扫了多少遍"。
- 评分：❌ "两层 for 循环扫行数相乘" 3 / ⭕ 流程 + M+m×N 6 / ✅ 加 ②④ 段公式、页访问口径、"页而非行"与成本模型边界 10

### 第二层：核心机制【区分中级水平】

**4. BNL 与 join buffer 怎么把多次内表扫描合并？【P6】**
- 高分回答：**结论**：BNL 把驱动表的一批行缓存进 join buffer，一次扫描内表就与整批行比对，内表扫描次数从 m 降到 `ceil(m/b)`。**原理**：因为"驱动表每行触发一次内表全扫"太浪费，缓冲把外层循环按批折叠，代价 `M + ceil(m/b)×N`，代价节约随 b 增大。**证据**：③ 段 `内表扫描次数=ceil(m/b)= 2`、`M + ceil(m/b)×N = 4 + 2×10 = 24 次页访问；比 NLJ 少= 60`；官方 10.2.1.12 的 BNL/BKA 口径：`EXPLAIN` 中 `Extra` 含 `Using join buffer (Block Nested Loop)` 且 `type` 为 `ALL`/`index`/`range` 表示用了 BNL。**边界**：`join_buffer_size` 只缓存需要的列，且是会话级；8.0.20 起 **BNL 被移除**，服务器在原本会用 BNL 的地方改用 hash join（官方 10.2.1.4）；`block_nested_loop=on` 默认开启，8.0.20 后只控制 hash join（官方 10.9.2）。反直觉点：开关叫 `block_nested_loop`，但 8.0.20 之后它管的已经**不是** BNL。
- 评分：❌ "join buffer 缓存内表数据" 3 / ⭕ 批量比对 + ceil(m/b) 6 / ✅ 加 ③ 段公式、官方 10.2.1.12 / 10.9.2 口径、8.0.20 移除与开关语义漂移 10

**5. BKA 与 MRR 的关系是什么？【P6】**
- 高分回答：**结论**：BKA 是 NLJ 的批处理增强——把 join buffer 里攒出的键批量交给 MRR 做顺序化索引访问，仍属 NLJ 家族而非独立算法。**原理**：因为逐行随机索引查找在机械盘/大表上很贵，批量键 + MRR 排序能把随机 IO 收敛得更顺序；BKA 依赖 MRR，因此三个开关必须同时打开。**证据**：③ 段台账 `BKA 需 mrr=on、mrr_cost_based=off、batched_key_access=on（官方 10.9.2 / 10.2.1.12）`；官方给出的启用语句 *`SET optimizer_switch='mrr=on,mrr_cost_based=off,batched_key_access=on';`*；`EXPLAIN` 中 `Extra` 含 `Using join buffer (Batched Key Access)` 且 `type` 为 `ref`/`eq_ref` 表示 BKA；`join_buffer_size` 定义每批 key 的大小。**边界**：官方明说 *"the cost estimation for MRR is too pessimistic"*，所以必须关掉 `mrr_cost_based`；`batched_key_access` 默认 `off`；BKA 与 BNL 的 EXPLAIN 判据在 `type` 与 `Extra` 两维都不同（⑨ 段）。反直觉点：明明是"优化"，却要**关掉**一个成本估算开关（`mrr_cost_based=off`）才能启用。
- 评分：❌ "BKA 是第四种算法" 3 / ⭕ 批量键 + MRR + 三开关 6 / ✅ 加 ③⑨ 段、官方 SET 语句与 too pessimistic 原话、type/Extra 两维判据 10

**6. Hash Join 的 build / probe 两侧怎么定，和"小表驱动"是一回事吗？【P6】**
- 高分回答：**结论**：Hash Join 选较小的（过滤后）结果集作 **build 侧**建内存哈希表，较大的作 **probe 侧**逐行探测；与 NLJ 的"小表驱动、被驱动表走索引"**不是同一套机制**。**原理**：因为哈希表把"对另一侧每行做查找"变成 O(1) 探测，代价模型从 `m×N` 换成"各扫一次 + 哈希查找"；NLJ 的小表驱动是为了减少外层循环次数，两者都由优化器按成本决定但判据不同。**证据**：⑤ 段 `小表 S=8 行作 build 侧…/ 大表 L=50 行作 probe 侧…= True`、`build/probe 与 NLJ 的"小表驱动、被驱动表走索引"不是同一套机制`；⑦ 段 `Hash Join(内存足够) = 14` 为四个候选中最小；官方 10.2.1.4 `EXPLAIN FORMAT=TREE` 示例：`Inner hash join (t3.c1 = t1.c1)` → `Table scan on t3` / `Hash` → `Table scan on t1`，树形里 build 在 `Hash` 之下。**边界**：8.0.18/19 只支持每对表至少一个 equi-join 且无可用索引；内连接里额外的非等值条件作为 **join 执行后的 filter**，而外连接/半连接/反连接把它们打印为 join 的一部分（官方 10.2.1.4）；不能把 build 侧直接叫"驱动表"。反直觉点：`EXPLAIN FORMAT=TREE` 里 `Hash` 节点下面那侧才是 build 侧，跟 SQL 书写顺序没有对应关系。
- 评分：❌ "build 侧就是驱动表" 3 / ⭕ build/probe 成本模型 + 划界 6 / ✅ 加 ⑤⑦ 段、官方 FORMAT=TREE 树形、非等值条件 filter 口径与术语边界 10

**7. build 侧装不下内存时怎么办？【P6】**
- 高分回答：**结论**：`join_buffer_size` 不够时 MySQL 走 on-disk / 分片 hash join：build 侧切成若干能装进内存的片，每片 probe 侧全量扫一遍。**原理**：因为内存放不下整张哈希表，只能以"多趟扫描内表"换内存可控；若 build 侧分 k 片，内表被扫 k 次，代价约 `3×M + k×N`。**证据**：⑥ 段 `join_buffer_size 只够 4 行，build 侧 8 行 → 分片数 k= 2`、`代价≈3×M + k×N = 3×4 + 2×10 = 32`、`分片键 hash & (chunks->size()-1)，源码级坐标：HashJoinIterator / hash_join_buffer::StoreRow 的 BUFFER_FULL`；实现分析里 `StoreRowResult::ROW_STORED` / `BUFFER_FULL`、`InitializeChunkFiles()`、`MY_XXH64`、`chunk_index = join_key_hash & (chunks->size() - 1)` 均为可核坐标。**边界**：这是**概念判定模拟器**的公式，不是 MySQL 运行耗时（⑫ 段）；极端数据倾斜时单片仍可能超内存，MySQL 参考 on-disk 方式分批继续（Grace Hash Join 的差别在分片后是否递归切分）；有 `LIMIT` 时第一片就可能产出所需行，多趟未必更慢。反直觉点：内存不够时**内表被重复扫 k 次**，所以 hash join 不一定比有索引的 NLJ 快。
- 评分：❌ "装不下就报错" 3 / ⭕ 分片 + 多趟 probe + 代价公式 6 / ✅ 加 ⑥ 段公式与源码坐标、ROW_STORED/BUFFER_FULL、Grace 差异与 LIMIT 边界 10

**8. 驱动表选择由谁决定，书写顺序算不算约定？【P6】**
- 高分回答：**结论**：由优化器按成本估算决定，书写顺序不构成约定；`STRAIGHT_JOIN` 可强制按书写顺序驱动，但属绕过估算的诊断/兜底手段。**原理**：因为成本模型用统计信息估算各表过滤后行数与访问代价，选使总代价最小的连接顺序；书写顺序只是语法呈现，与驱动顺序无关（#30）。**证据**：⑦ 段四个候选代价与 `最小代价候选= Hash Join(内存足够)`、⑪ 段台账 `优化器按成本估算决定驱动顺序，书写顺序不构成约定；STRAIGHT_JOIN 是绕过估算的手段而非常规解`；`EXPLAIN` 的输出行顺序才是实际驱动顺序的可观测面（#31）。**边界**：统计信息过期会让估算失准（#30 的 ANALYZE/直方图）；`STRAIGHT_JOIN` 只固定顺序、不指定算法；hint 与 `FORCE INDEX` 需 EXPLAIN 证据与灰度，不写进常规规约（第 20 题）。反直觉点：`FROM a JOIN b` 里 a 未必是驱动表——`EXPLAIN` 第一行才是。
- 评分：❌ "FROM 里写前面的就是驱动表" 3 / ⭕ 成本估算 + STRAIGHT_JOIN 6 / ✅ 加 ⑦⑪ 段、EXPLAIN 行序、统计信息过期与 hint 灰度边界 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 优化器成本模型怎么在四种候选里选路？【P7】**
- 高分回答：**结论**：把每种算法的估算代价摆在一起取最小，而不是按算法名挑；估算准不准取决于统计信息。**原理**：因为优化器是"估算成本 + 选计划"的机器（#30），连接顺序、访问方式、是否用 hash join 都在同一套代价框架里竞争。**证据**：⑦ 段 `NLJ(无索引) = 84 / BNL(8.0.20 前) = 24 / NLJ(被驱动表有索引) = 20 / Hash Join(内存足够) = 14` 与 `最小代价候选= Hash Join(内存足够)`；⑧ 段版本台账；官方 10.9.2 `optimizer_switch` 的 flag 列表（`index_merge=on,…,block_nested_loop=on,batched_key_access=off,…,hash_join=on,…`）。**边界**：`rows` 是估算值不是真实行数（#31）；`hash_join` flag **仅在 8.0.18 有效**，8.0.19 起改用 `block_nested_loop`（官方 10.9.2）；代价常数（如 `random_page_cost` 类概念）与硬件/缓冲池命中率相关，跨环境不能套同一组数字。反直觉点：④ 段 `NLJ(被驱动表有索引)=20` 比 ③ 段 `BNL=24` 还低，说明"BNL/hash join 一定更快"是错的：有索引的 NLJ=20 优于 BNL=24，但未必优于内存足够的 hash join（14）。
- 评分：❌ "优化器固定优先用 hash join" 3 / ⭕ 四候选取最小 + 统计信息 6 / ✅ 加 ⑦⑨ 段、官方 flag 列表、hash_join flag 仅 8.0.18 与代价常数边界 10

**10. EXPLAIN 怎么区分 BNL / BKA / Hash Join？【P7】**
- 高分回答：**结论**：看 `Extra` 的 `Using join buffer (…)` 括号内容与 `type` 两维；hash join 在 8.0.20 前需 `EXPLAIN FORMAT=TREE`。**原理**：因为三种算法在物理计划里落到不同的迭代器与缓冲策略，EXPLAIN 把它们暴露成不同的 Extra 文本与树形节点。**证据**：⑨ 段四条口径——`Extra: Using where; Using join buffer (hash join) 表示 hash join`、`8.0.20 前需 EXPLAIN FORMAT=TREE 才看得到；8.0.20 起常规 EXPLAIN 可见`、`BNL: Using join buffer (Block Nested Loop) + type ALL/index/range；BKA: Using join buffer (Batched Key Access) + type ref/eq_ref`、`EXPLAIN FORMAT=TREE 形态：Inner hash join (t3.c1 = t1.c1) → Table scan on t3 / Hash → Table scan on t1`；官方 10.2.1.4 的 EXPLAIN 示例 `Extra: Using where; Using join buffer (hash join)` 与 `rows: 1`、`filtered: 100.00`。**边界**：`EXPLAIN ANALYZE`（8.0.18）才给真实行数与时间，普通 EXPLAIN 是估算；`type` 从 `system` 到 `ALL` 的完整判读属《MySQL》#31；SQLite 的 `EXPLAIN QUERY PLAN`（⑩ 段）只是"索引改变访问方式"的类比，**不映射** MySQL 的 `type/Extra`。反直觉点：`Using join buffer` 这个短语在 8.0.20 之后仍在，但里面写的是 `hash join`，不是 `Block Nested Loop`。
- 评分：❌ "看 Extra 有没有 Using join buffer 就行" 3 / ⭕ Extra + type 两维 + FORMAT=TREE 6 / ✅ 加 ⑨ 段四条口径、官方 EXPLAIN 示例、ANALYZE 与 SQLite 类比边界 10

**11. 8.0.18 / 8.0.19 / 8.0.20 三个版本点分别改了什么？【P7】**
- 高分回答：**结论**：8.0.18 引入 hash join（此时要求 equi-join 且无可用索引，有 `hash_join` flag 与 `HASH_JOIN`/`NO_HASH_JOIN` 提示）；8.0.19 起这些 flag/hint 失效，改用 `block_nested_loop`；8.0.20 移除 BNL 并放宽 equi-join 要求，覆盖非等值内连接、外连接、半连接、反连接。**原理**：因为 hash join 是逐步替换 BNL 的演进线，先后经历"先支持等值"→"统一开关"→"完全取代"，每一步的开关语义都不同，不带版本限定就会答错。**证据**：⑧ 段四行台账；官方 10.2.1.4 *"Beginning with MySQL 8.0.20, support for block nested loop is removed, and the server employs a hash join wherever a block nested loop would have been used previously"*、*"In MySQL 8.0.20 and later, it is no longer necessary for the join to contain at least one equi-join condition"*；官方 10.9.2 *"hash_join (default on) Controls hash joins in MySQL 8.0.18 only, and has no effect in any subsequent version"*；官方 10.2.1.4 *"Prior to MySQL 8.0.20, a hash join could not be used if any pair of joined tables did not have at least one equi-join condition, and the slower block nested loop algorithm was employed"*——这正是 ⑦ 段候选名写 `BNL(8.0.20 前)` 而非 `8.0.18 前` 的依据。**边界**：`BNL`/`NO_BNL` optimizer hints 在 8.0.18+ 也控制 hash join，名字同样滞后于语义；8.0.20 前若任一对表没有 equi-join 条件，会用较慢的 BNL；Hash Join 版本限定不能套到 5.7 及更早（⑫ 段）。反直觉点：`hash_join=on` 这个开关**只在 8.0.18 有效**，8.0.19 之后设它完全没有效果。
- 评分：❌ "8.0 全系都有 hash join" 3 / ⭕ 三节点 + 开关语义漂移 6 / ✅ 加 ⑧ 段、官方三处原话、BNL/NO_BNL hint 滞后与 5.7 边界 10

**12. join_buffer_size 与分片键的源码级坐标是什么？【P7】**
- 高分回答：**结论**：`join_buffer_size` 决定 hash 表可用内存与 BKA 每批 key 大小；内存不足时 `HashJoinIterator` / `hash_join_buffer::StoreRow` 返回 `BUFFER_FULL`，触发 `InitializeChunkFiles()` 按 `chunk_index = join_key_hash & (chunks->size()-1)` 落盘分片。**原理**：因为哈希连接要把 build 侧整表放进内存，必须有一个明确的"满了怎么办"的状态机：逐行 `StoreRow` → `ROW_STORED` 继续 / `BUFFER_FULL` 切到落盘或开始 probe。**证据**：⑥ 段 `分片键 hash & (chunks->size()-1)，源码级坐标：HashJoinIterator / hash_join_buffer::StoreRow 的 BUFFER_FULL`；实现分析中的 `m_row_buffer.StoreRow()`、`WriteRowsToChunks()`、`MY_XXH64(join_key_and_row_buffer->ptr(), …, xxhash_seed)`、`ChunkPair` 的 `build_chunk`/`probe_chunk`；官方 10.2.1.12 说明 BKA 下 `join_buffer_size` 定义每次请求中 key 批次的大小。**边界**：本份是**机制型**，考到状态机/字段名/分支名，但不要求背优化器全量源码行号；`chunks->size()-1` 的位与形式与 chunk 文件数取值有关，属实现细节；⑫ 段声明代价数字为公式模拟，不是运行耗时。反直觉点：`ROW_STORED` / `BUFFER_FULL` 两个枚举值就把"内存够不够"这个架构问题压缩成一次 `switch`。
- 评分：❌ "就是个缓存大小参数" 3 / ⭕ BUFFER_FULL 状态机 + 分片键公式 6 / ✅ 加 ⑥ 段坐标、StoreRow/InitializeChunkFiles/MY_XXH64、官方 BKA 口径与机制型边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 线上排查：一条 JOIN 慢 SQL 的完整诊断链？【P6】**
- 高分回答：**结论**：先看 `EXPLAIN` 的驱动顺序、`type`、`key`、`Extra`，判算法；再看被驱动表连接列是否有索引与是否失效；再看统计信息；最后才考虑 hint / 改写 / 分片。**原理**：因为 JOIN 代价的大头是"被驱动表被访问多少次 × 每次访问成本"，诊断必须沿这条乘法链逐项排除。**证据**：②③④ 段代价公式、⑨⑩ 段 EXPLAIN 口径、⑩ 段 `两份计划不同= True`（索引改变访问方式的类比）；`EXPLAIN ANALYZE`（8.0.18）与慢日志/performance_schema 属《MySQL》#31/#32 工具链。**边界**：别一上来 `STRAIGHT_JOIN` 或 `FORCE INDEX`（第 8、20 题）；索引失效（隐式转换/字符集不一致）归 #14；`join_buffer_size` 调大要评估会话级内存乘连接数（#36）。反直觉点：加索引后优化器**反而**改走 hash join 的情况并不罕见，因为代价框架里两种算法一起竞标，不是"有索引就永远 NLJ"。
- 评分：❌ "先调 join_buffer_size" 3 / ⭕ EXPLAIN → 索引 → 统计 → hint 四步 6 / ✅ 加 ②③④⑨⑩ 段、ANALYZE 工具链、索引失效与会话内存边界 10

**14. 索引设计：连接列、覆盖索引与驱动表怎么配合？【P6】**
- 高分回答：**结论**：被驱动表连接列建索引是 NLJ 的前提；联合索引按等值/范围顺序排；覆盖索引免回表；驱动表侧的过滤列索引用来缩小 m。**原理**：因为代价公式里 m（驱动行数）与每次查找成本相乘，两侧优化分别打在"减少外层次数"和"降低内层代价"上（《MySQL》#11/#12/#35）。**证据**：④ 段 `M + m×2 = 20 / 相对无索引 NLJ 少= 64`；③ 段 `比 NLJ 少= 60`；⑩ 段 `建索引后计划= SCAN a | SEARCH b USING INDEX idx_b_k (k=?)`（SQLite 类比）、`出现 SEARCH/USING INDEX 关键词= True`。**边界**：索引不是越多越好（写放大、优化器选择变多）；`FORCE INDEX` 需灰度；hash join 场景（无可用索引）里加索引反而可能改变算法选择（#30）。反直觉点：给驱动表连接列建索引往往收效甚微，因为 NLJ 对驱动表本来就是**顺序扫描**。
- 评分：❌ "两表连接列都建索引" 3 / ⭕ m 与每次查找成本两侧拆分 6 / ✅ 加 ④③⑩ 段、覆盖索引/联合索引联动、写放大与 hash join 选路边界 10

**15. 完整探针逐段归因：12 段输出各自证明了什么？【P7】**
- 高分回答：**结论**：`JoinAlgoProbe` 的 12 段输出把"术语 → 代价公式 → build/probe → 版本 → EXPLAIN → 边界"串成一条证据链，且**连跑 3 次逐字一致**。**原理**：因为代价数字来自确定性公式模拟、计划形态来自固定内存库，不依赖调度/时间/机器核数，才能逐段复核。**证据**：① 术语分类；② NLJ `84`；③ BNL `24` 与 `比 NLJ 少= 60`；④ 有索引 `20`；⑤ build/probe 判定；⑥ 分片 `k= 2` 与 `3×M + k×N = 32`；⑦ 四候选取最小 `Hash Join(内存足够)`；⑧ 版本台账；⑨ EXPLAIN 四条口径；⑩ SQLite 计划形态类比 `两份计划不同= True`；⑪ 驱动表判据台账；⑫ 边界台账。**边界**：**探针基线是 Python 3.12 + SQLite 3.50.4**（沙盒无 MySQL 服务端）；代价数字是**概念判定模拟器**、不是 MySQL 运行耗时；⑩ 段 `SCAN a | BLOOM FILTER ON b (k=?) | SEARCH b USING AUTOMATIC COVERING INDEX (k=?)` 是 SQLite 自动索引的类比，不映射 MySQL `type/Extra`；MySQL 侧口径以官方 10.2.1.4 / 10.9.2 / 10.2.1.12 与 8.0.18/8.0.20 版本说明为准。反直觉点：一个"没跑过 MySQL"的探针，靠公式模拟 + 官方坐标 + 类比标注，仍能撑起 20 题的证据层。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 6 / ✅ 加全链路坐标、诚实基线/模拟器声明、SQLite 自动索引类比与官方坐标 10

**16. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用公式模拟而不是跑 MySQL ② ②~④ 段为什么共用一组 M/m/N/b ③ ⑤/⑥ 段为什么把 build/probe 与分片拆开 ④ ⑦ 段为什么要并列四个候选 ⑤ ⑩ 段为什么用 SQLite 的 EXPLAIN QUERY PLAN ⑥ ⑪⑫ 段为什么是静态台账。**原理**：因为机制型考察的是"成本模型与状态机"，确定性公式比一次机器相关的耗时更有证据价值；凡类比、静态口径、伪证据必须显式标注。**证据**：① 基线声明；② `M=4,m=8,N=10,n=50,b=4` 贯穿 ②③④⑥⑦，使 `84 / 24 / 20 / 14 / 32` 可交叉验算；③ ⑤ 段 `小表 S=8 行作 build 侧…= True` 与 ⑥ 段 `分片数 k= 2` 分别对应"内存够"与"内存不够"两种形态；④ ⑦ 段四候选并列才能得出 `最小代价候选= Hash Join(内存足够)`；⑤ ⑩ 段 `无索引时计划=…` 与 `建索引后计划=…` 让"索引改变访问方式"成为可复现类比，且明确「不映射 MySQL 的 type/Extra」；⑥ ⑪⑫ 段标注"静态口径，非运行证据"。**边界**：示例不比较耗时、不打印平台/编码相关值；SQLite 版本固定 3.50.4；本份考到状态机/字段名但不背全量源码行号。反直觉点：⑩ 段里 SQLite 自己建了 `AUTOMATIC COVERING INDEX`，正好把"没索引时数据库会想办法"演示出来，但结论只能停在类比层。
- 评分：❌ "必须跑 MySQL 才算数" 3 / ⭕ 六问 + 类比边界 6 / ✅ 加六问逐条坐标、共用参数验算链、内存够/不够两形态与 SQLite 自动索引观察 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`JoinAlgoProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
# JoinAlgoProbe：JOIN 三种算法与驱动表选择的「概念判定模拟器 + 计划形态类比」探针
# 基线：Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）
# 诚实约定：代价数字来自公式模拟，不是 MySQL 运行耗时；EXPLAIN QUERY PLAN 为 SQLite 计划形态类比；
#           MySQL 侧算法口径以 8.0 官方手册 10.2.1.4 / 10.9.2 与 8.0.18/8.0.20 Release Notes 为准。
import math
import sqlite3

# ---------- 代价模型（概念判定，非运行证据） ----------
M, m = 4, 8          # 外表(驱动表) 页数 / 行数
N, n = 10, 50        # 内表(被驱动表) 页数 / 行数
b = 4                # join buffer 一次能缓存的驱动表行数

nlj = M + m * N
bnl = M + math.ceil(m / b) * N
idx = M + m * 2      # 被驱动表连接列有索引：每行一次索引点查（简化按 2 次页访问计）

print('① 术语与三算法分类（概念判定表）')
print('   驱动表=外表/outer table；被驱动表=内表/inner table；三种算法=NLJ / BNL / Hash Join')
print('   NLJ/BNL 判据=驱动表行数 × 被驱动表查找成本；Hash Join 判据=build 侧入内存 + probe 侧探测')

print('② NLJ 代价模拟：M=4 页 / m=8 行，N=10 页 / n=50 行')
print('   M + m×N =', f'4 + 8×10 = {nlj}', '次页访问；被驱动表每行都要重新扫一遍')
print('   外表 8 行驱动内表 10 页 = 80 次内表页访问，外层自身 4 页')

print('③ BNL / join buffer 代价模拟（buffer 一次装 4 行驱动表）')
print('   内表扫描次数=ceil(m/b)=', math.ceil(m / b))
print('   M + ceil(m/b)×N =', f'4 + 2×10 = {bnl}', '次页访问；比 NLJ 少=', nlj - bnl)
print('   BKA 需 mrr=on、mrr_cost_based=off、batched_key_access=on（官方 10.9.2 / 10.2.1.12）')

print('④ 被驱动表连接列有索引时 NLJ 退化')
print('   M + m×2 =', idx, '次页访问；相对无索引 NLJ 少=', nlj - idx)
print('   结论=被驱动表连接列建索引，是 NLJ 能否可用的前提，不是优化项')

print('⑤ Hash Join 的 build / probe 侧判定')
S, L = 8, 50
print('   小表 S=8 行作 build 侧（建哈希表）/ 大表 L=50 行作 probe 侧（逐行探测）=', S < L)
print('   一次扫描两侧 + 哈希查找；非等值条件在内连接里作为 join 执行后的 filter（8.0.18 EXPLAIN FORMAT=TREE 口径）')
print('   build/probe 与 NLJ 的"小表驱动、被驱动表走索引"不是同一套机制')

print('⑥ build 侧装不下：分片与 on-disk Hash Join')
k = math.ceil(S / b)
print('   join_buffer_size 只够 4 行，build 侧 8 行 → 分片数 k=', k)
print('   代价≈3×M + k×N =', f'3×4 + {k}×10 = {3*M + k*N}', '（外表分 k 片，内表被扫 k 次）')
print('   分片键 hash & (chunks->size()-1)，源码级坐标：HashJoinIterator / hash_join_buffer::StoreRow 的 BUFFER_FULL')

print('⑦ 优化器按成本选路（概念判定）')
cands = {'NLJ(无索引)': nlj, 'BNL(8.0.20 前)': bnl, 'NLJ(被驱动表有索引)': idx, 'Hash Join(内存足够)': M + N}
for name, c in cands.items():
    print(f'   {name} = {c}')
best = min(cands, key=cands.get)
print('   最小代价候选=', best, '（真实优化器按统计信息估算成本，不是按算法名挑）')

print('⑧ 版本形态台账（MySQL 8.0 官方手册 10.2.1.4 / 10.9.2）')
print('   8.0.18 起默认尽可能用 hash join；当时要求每对表至少一个 equi-join 且无可用索引')
print('   8.0.18 的 hash_join 开关与 HASH_JOIN/NO_HASH_JOIN 提示在 8.0.19 起失效')
print('   8.0.20 起移除 block nested loop，hash join 覆盖非等值/外连接/半连接/反连接')
print('   block_nested_loop 默认 on；8.0.18+ 兼控 hash join，8.0.20+ 只控 hash join')

print('⑨ EXPLAIN 证据口径（MySQL 8.0 官方手册示例）')
print('   Extra: Using where; Using join buffer (hash join) 表示 hash join')
print('   8.0.20 前需 EXPLAIN FORMAT=TREE 才看得到；8.0.20 起常规 EXPLAIN 可见')
print('   BNL: Using join buffer (Block Nested Loop) + type ALL/index/range；BKA: Using join buffer (Batched Key Access) + type ref/eq_ref')
print('   EXPLAIN FORMAT=TREE 形态：Inner hash join (t3.c1 = t1.c1) → Table scan on t3 / Hash → Table scan on t1')

print('⑩ 计划形态类比（SQLite EXPLAIN QUERY PLAN，非 MySQL 实测）')
con = sqlite3.connect(':memory:')
con.execute('CREATE TABLE a (k INTEGER, v TEXT)')
con.execute('CREATE TABLE b (k INTEGER, w TEXT)')
con.executemany('INSERT INTO a VALUES (?,?)', [(i, 'a%d' % i) for i in range(1, 9)])
con.executemany('INSERT INTO b VALUES (?,?)', [(i % 8 + 1, 'b%d' % i) for i in range(50)])
pno = [r[3] for r in con.execute('EXPLAIN QUERY PLAN SELECT * FROM a JOIN b ON a.k = b.k')]
print('   无索引时计划=', ' | '.join(pno))
con.execute('CREATE INDEX idx_b_k ON b(k)')
pyes = [r[3] for r in con.execute('EXPLAIN QUERY PLAN SELECT * FROM a JOIN b ON a.k = b.k')]
print('   建索引后计划=', ' | '.join(pyes))
print('   出现 SEARCH/USING INDEX 关键词=', any('SEARCH' in x and 'INDEX' in x for x in pyes))
print('   两份计划不同=', pno != pyes, '（仅作"索引改变访问方式"的类比，不映射 MySQL 的 type/Extra）')

print('⑪ 驱动表选择判据台账（静态口径，非运行证据）')
print('   经验上过滤后更小的表常被选作驱动表、被驱动表连接列有索引时倾向 NLJ，但最终由成本估算决定；STRAIGHT_JOIN 可强制书写顺序')
print('   优化器按成本估算决定驱动顺序，书写顺序不构成约定；STRAIGHT_JOIN 是绕过估算的手段而非常规解')

print('⑫ 边界台账')
print('   Hash Join 有版本限定（8.0.18 起；8.0.20 起 BNL 被移除），5.7 及更早不能默认套用')
print('   代价数字均为公式模拟，不含真实 IO/CPU/缓存命中；EXPLAIN QUERY PLAN 是 SQLite 类比')
print('   build/probe 与 NLJ 的小表驱动不是同一套机制；都由优化器按成本决定')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 术语与三算法分类（概念判定表）
   驱动表=外表/outer table；被驱动表=内表/inner table；三种算法=NLJ / BNL / Hash Join
   NLJ/BNL 判据=驱动表行数 × 被驱动表查找成本；Hash Join 判据=build 侧入内存 + probe 侧探测
② NLJ 代价模拟：M=4 页 / m=8 行，N=10 页 / n=50 行
   M + m×N = 4 + 8×10 = 84 次页访问；被驱动表每行都要重新扫一遍
   外表 8 行驱动内表 10 页 = 80 次内表页访问，外层自身 4 页
③ BNL / join buffer 代价模拟（buffer 一次装 4 行驱动表）
   内表扫描次数=ceil(m/b)= 2
   M + ceil(m/b)×N = 4 + 2×10 = 24 次页访问；比 NLJ 少= 60
   BKA 需 mrr=on、mrr_cost_based=off、batched_key_access=on（官方 10.9.2 / 10.2.1.12）
④ 被驱动表连接列有索引时 NLJ 退化
   M + m×2 = 20 次页访问；相对无索引 NLJ 少= 64
   结论=被驱动表连接列建索引，是 NLJ 能否可用的前提，不是优化项
⑤ Hash Join 的 build / probe 侧判定
   小表 S=8 行作 build 侧（建哈希表）/ 大表 L=50 行作 probe 侧（逐行探测）= True
   一次扫描两侧 + 哈希查找；非等值条件在内连接里作为 join 执行后的 filter（8.0.18 EXPLAIN FORMAT=TREE 口径）
   build/probe 与 NLJ 的"小表驱动、被驱动表走索引"不是同一套机制
⑥ build 侧装不下：分片与 on-disk Hash Join
   join_buffer_size 只够 4 行，build 侧 8 行 → 分片数 k= 2
   代价≈3×M + k×N = 3×4 + 2×10 = 32 （外表分 k 片，内表被扫 k 次）
   分片键 hash & (chunks->size()-1)，源码级坐标：HashJoinIterator / hash_join_buffer::StoreRow 的 BUFFER_FULL
⑦ 优化器按成本选路（概念判定）
   NLJ(无索引) = 84
   BNL(8.0.20 前) = 24
   NLJ(被驱动表有索引) = 20
   Hash Join(内存足够) = 14
   最小代价候选= Hash Join(内存足够) （真实优化器按统计信息估算成本，不是按算法名挑）
⑧ 版本形态台账（MySQL 8.0 官方手册 10.2.1.4 / 10.9.2）
   8.0.18 起默认尽可能用 hash join；当时要求每对表至少一个 equi-join 且无可用索引
   8.0.18 的 hash_join 开关与 HASH_JOIN/NO_HASH_JOIN 提示在 8.0.19 起失效
   8.0.20 起移除 block nested loop，hash join 覆盖非等值/外连接/半连接/反连接
   block_nested_loop 默认 on；8.0.18+ 兼控 hash join，8.0.20+ 只控 hash join
⑨ EXPLAIN 证据口径（MySQL 8.0 官方手册示例）
   Extra: Using where; Using join buffer (hash join) 表示 hash join
   8.0.20 前需 EXPLAIN FORMAT=TREE 才看得到；8.0.20 起常规 EXPLAIN 可见
   BNL: Using join buffer (Block Nested Loop) + type ALL/index/range；BKA: Using join buffer (Batched Key Access) + type ref/eq_ref
   EXPLAIN FORMAT=TREE 形态：Inner hash join (t3.c1 = t1.c1) → Table scan on t3 / Hash → Table scan on t1
⑩ 计划形态类比（SQLite EXPLAIN QUERY PLAN，非 MySQL 实测）
   无索引时计划= SCAN a | BLOOM FILTER ON b (k=?) | SEARCH b USING AUTOMATIC COVERING INDEX (k=?)
   建索引后计划= SCAN a | SEARCH b USING INDEX idx_b_k (k=?)
   出现 SEARCH/USING INDEX 关键词= True
   两份计划不同= True （仅作"索引改变访问方式"的类比，不映射 MySQL 的 type/Extra）
⑪ 驱动表选择判据台账（静态口径，非运行证据）
   经验上过滤后更小的表常被选作驱动表、被驱动表连接列有索引时倾向 NLJ，但最终由成本估算决定；STRAIGHT_JOIN 可强制书写顺序
   优化器按成本估算决定驱动顺序，书写顺序不构成约定；STRAIGHT_JOIN 是绕过估算的手段而非常规解
⑫ 边界台账
   Hash Join 有版本限定（8.0.18 起；8.0.20 起 BNL 被移除），5.7 及更早不能默认套用
   代价数字均为公式模拟，不含真实 IO/CPU/缓存命中；EXPLAIN QUERY PLAN 是 SQLite 类比
   build/probe 与 NLJ 的小表驱动不是同一套机制；都由优化器按成本决定
```

**逐问归因**：第 15 题六问已逐条落到 12 段；第 14 题逐段归因覆盖全链路。⑤ 段 `NOT IN` 与 `NOT EXISTS` 是**对照而非等价**（0 vs 1），第 11 题的 antijoin 边界正是从这里推出；示例刻意不打印平台/编码相关值、不比较耗时、不依赖调度时机；所有方言差异与静态台账都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**17. 与 PostgreSQL / GaussDB 的 JOIN 实现怎么划界？【P7】**
- 高分回答：**结论**：MySQL 的三种算法与 8.0.18/8.0.20 版本线只在 MySQL 方向成立；PG 有 nested loop / hash join / merge join 与 `enable_*` 开关，GaussDB 分布式形态还要考虑 CN 下推与数据重分布。**原理**：因为不同内核的成本模型、执行器与分布层不同，"hash join 从哪版开始""有没有 BNL"不能跨方向套用。**证据**：⑧⑫ 段版本与边界台账；《PostgreSQL面试大知识点全表》#23（EXPLAIN 与成本模型）、《GaussDB面试大知识点全表》#14（分布式执行计划与下推）、#13（分布列）；官方 10.2.1.4 的 MySQL 限定口径。**边界**：跨方向引用一律用书名号 + 各自独立 `#N` 坐标；不在本份断言 PG 的 join 算法细节或 GaussDB 的参数名（以后者官方文档为准）；MySQL 的 `STRAIGHT_JOIN` 与 PG 的 `join_collapse_limit` 不是同类开关。反直觉点："hash join" 三个字在四个方向里都出现，但版本点、开关名、是否跨节点重分布完全不同。
- 评分：❌ "各数据库 hash join 都一样" 3 / ⭕ 版本线/成本模型/分布层三维划界 6 / ✅ 加 ⑧⑫ 段、PG #23 / GaussDB #13/#14 坐标、书名号编号纪律与开关不同类 10

**18. 版本演进线：5.6 / 5.7 / 8.0.18 / 8.0.19 / 8.0.20 各挂什么？【P7】**
- 高分回答：**结论**：5.6 起 BNL/BKA 与 `optimizer_switch` 体系可考（`batched_key_access` 默认 off）；5.7 沿用 NLJ/BNL；8.0.18 引入 hash join（仅 equi-join、无可用索引）；8.0.19 起 `hash_join` flag 与 `HASH_JOIN`/`NO_HASH_JOIN` 提示失效；8.0.20 移除 BNL、放宽 equi-join 要求并覆盖外连接/半连接/反连接。**原理**：因为 hash join 是对 BNL 的渐进替换，每个版本的开关语义、可用算法集合都不同，不带版本限定讲实现细节就是硬错。**证据**：⑧ 段四行台账；官方 10.2.1.4 / 10.9.2 原话（第 11 题）；官方 10.2.1.12 的 BKA 启用语句；`EXPLAIN ANALYZE` 为 8.0.18（#31）。**边界**：`EXPLAIN FORMAT=TREE` 在 8.0.20 前是看 hash join 的必要手段，8.0.20 起常规 EXPLAIN 的 Extra 就够；5.7 及更早不能默认套用 hash join（⑫ 段）；`SQL_CALC_FOUND_ROWS` 8.0.17 起废弃与本份无关。反直觉点：同一个 `block_nested_loop=on`，在 8.0.18、8.0.20 之后分别意味着"BNL + hash join 的开关"和"只管 hash join"。
- 评分：❌ "8.0 才有 join buffer" 3 / ⭕ 五节点 + 开关语义漂移 6 / ✅ 加 ⑧ 段、官方 10.2.1.4/10.9.2/10.2.1.12 坐标（含 Prior to 8.0.20 的 BNL 兜底原话）、FORMAT=TREE 必要性与 5.7 边界 10

**19. 体系联动：本份与《MySQL》全表及 Java SE 侧怎么接？【P7】**
- 高分回答：**结论**：本份管"物理算法与驱动表选择"，语义层归《SQL 逻辑执行顺序与 JOIN 语义》（#3）、优化器成本/统计归 #30、EXPLAIN 字段全判读归 #31、索引设计归 #11/#12/#35、Buffer Pool 与 join_buffer 内存账归 #16/#36、深分页归 #34、分布式跨节点 JOIN 归 #46。**原理**：因为"SQL 结果不对"（语义）、"SQL 结果对但慢"（算法/计划/索引）、"跨节点结果组装"（分布式）是三条独立诊断链，混讲会把语义 bug 当调优。**证据**：①~⑫ 段；官方 10.2.1.4 的 EXPLAIN 示例与 #31 的 `type/rows/filtered/Extra` 判读同源；与 Java SE 侧《HashMap》的哈希桶、《JMM》/《CAS 与原子类》无直接对应，但《线程池》《并发协作工具族》的"会话级缓冲 × 并发数"是同型容量账。**边界**：不把 JDBC/连接池（#43）或事务隔离（#20）拉进算法题；跨方向编号按《MySQL面试大知识点全表》独立空间，不与 Redis/PG/GaussDB 混用。反直觉点：`join_buffer_size` 与 `innodb_buffer_pool_size` 名字像，一个会话级、一个实例级，容量账完全两码事。
- 评分：❌ "JOIN 慢就加索引" 3 / ⭕ 语义/计划/内存/分布式四层划界 6 / ✅ 加 #3/#11/#12/#16/#30/#31/#34/#35/#36/#46 坐标、会话级 vs 实例级与编号纪律 10

**20. 团队规约与判据：怎么把算法选择变成可检查的约定？【P7】**
- 高分回答：**结论**：五条可检查约定——被驱动表连接列必须有可用索引、上线前 `EXPLAIN` 留档并看 `Extra` 括号内容、不带版本限定不谈 hash join/BNL、`STRAIGHT_JOIN`/hint/`FORCE INDEX` 需证据与灰度、`join_buffer_size` 调整按会话级内存乘连接数评估。**原理**：因为每条都对应一个已被公式或官方口径证伪的高频翻车点，写成规约比靠记忆可靠。**证据**：②④⑩ 段（索引与代价）、⑨⑩ 段（EXPLAIN）、⑧⑫ 段（版本）、⑪⑬ 段（hint 与诊断链）、③ 段（join_buffer）；官方 10.9.2 的 flag 列表与 10.2.1.12 的 BKA 启用语句。**边界**：规约是团队一致性约定，不是"内核缺陷"；`EXPLAIN` 的 `rows` 是估算（#31）；跨版本升级须按目标版本重新核算法与开关（第 18 题）；本份不写"必须关掉 hash join"这类无证据的全局禁令。反直觉点：把"不带版本限定不谈算法"写成规约，能一次性消灭 8.0.18/8.0.20 开关语义、BNL 是否还存在、FORMAT=TREE 是否必要三类错配。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据 6 / ✅ 加 ②④⑧⑨⑩⑪⑫⑬ 段坐标、官方 flag 列表、rows 估算与版本回归边界 10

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

**节选 1 · MySQL 8.0 官方手册 10.2.1.4 / 10.9.2 / 10.2.1.12（口径节选，非沙盒运行输出）**

```text
By default, MySQL (8.0.18 and later) employs hash joins whenever possible.
Beginning with MySQL 8.0.20, support for block nested loop is removed, and the
server employs a hash join wherever a block nested loop would have been used
previously.
MySQL 8.0.18 supported setting a hash_join flag in optimizer_switch ... In MySQL
8.0.19 and later, none of these have any effect any longer.
Extra: Using where; Using join buffer (hash join)
block_nested_loop (default on) ... In MySQL 8.0.20 and later, block nested loop
support is removed ... this flag controls the use of hash joins only.
hash_join (default on) Controls hash joins in MySQL 8.0.18 only, and has no
effect in any subsequent version.
SET optimizer_switch='mrr=on,mrr_cost_based=off,batched_key_access=on';
```
> 来源：dev.mysql.com/doc/refman/8.0/en/hash-joins.html（10.2.1.4）、dev.mysql.com/doc/refman/8.0/en/switchable-optimizations.html（10.9.2）、dev.mysql.com/doc/refman/8.0/en/bnl-bka-optimization.html（10.2.1.12），按控制流精简摘录、非逐字照抄；`hash_join` 仅 8.0.18 有效、8.0.20 移除 BNL、BKA 三开关三处口径均可反查。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②④⑤⑥⑦⑩ 段，`JoinAlgoProbe.py`，概念判定模拟器 + SQLite 计划形态类比）**

```text
② NLJ 代价模拟：M=4 页 / m=8 行，N=10 页 / n=50 行
   M + m×N = 4 + 8×10 = 84 次页访问；被驱动表每行都要重新扫一遍
④ 被驱动表连接列有索引时 NLJ 退化
   M + m×2 = 20 次页访问；相对无索引 NLJ 少= 64
⑤ Hash Join 的 build / probe 侧判定
   小表 S=8 行作 build 侧（建哈希表）/ 大表 L=50 行作 probe 侧（逐行探测）= True
⑥ build 侧装不下：分片与 on-disk Hash Join
   join_buffer_size 只够 4 行，build 侧 8 行 → 分片数 k= 2
   代价≈3×M + k×N = 3×4 + 2×10 = 32 （外表分 k 片，内表被扫 k 次）
⑦ 优化器按成本选路（概念判定）
   NLJ(无索引) = 84
   BNL(8.0.20 前) = 24
   NLJ(被驱动表有索引) = 20
   Hash Join(内存足够) = 14
   最小代价候选= Hash Join(内存足够) （真实优化器按统计信息估算成本，不是按算法名挑）
⑩ 计划形态类比（SQLite EXPLAIN QUERY PLAN，非 MySQL 实测）
   建索引后计划= SCAN a | SEARCH b USING INDEX idx_b_k (k=?)
   两份计划不同= True （仅作"索引改变访问方式"的类比，不映射 MySQL 的 type/Extra）
```
> 代价数字均为公式模拟、非 MySQL 运行耗时；⑩ 段为 SQLite 3.50.4 的 `EXPLAIN QUERY PLAN` 类比，不映射 MySQL `type/Extra`。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| MySQL JOIN 只有嵌套循环 | ❌ NLJ / BNL（8.0.20 起移除）/ Hash Join（8.0.18 起）三种；BKA 是 NLJ 批处理增强 |
| FROM 里写前面的表就是驱动表 | ❌ 优化器按成本估算定驱动顺序；EXPLAIN 第一行才是，STRAIGHT_JOIN 可强制书写顺序 |
| 两张表连接列都该建索引 | ❌ 关键在被驱动表；NLJ 对驱动表本来就是顺序扫描（②④⑩ 段） |
| NLJ 代价是行数相乘 | ❌ 页访问代价 M + m×N；内表被扫 m 遍，② 段 4+8×10=84 |
| BNL 缓存内表数据 | ❌ 缓存驱动表一批行进 join buffer，内表扫描降到 ceil(m/b) 次；③ 段 24 |
| BNL 在 MySQL 8.0 一直存在 | ❌ 官方 10.2.1.4：8.0.20 起 block nested loop 支持移除，原 BNL 处改用 hash join |
| block_nested_loop=on 就是启用 BNL | ❌ 8.0.18+ 兼控 hash join，8.0.20+ 只控 hash join；开关名滞后于语义 |
| hash_join=on 在 8.0 全系都有效 | ❌ 官方 10.9.2：仅在 8.0.18 有效，8.0.19 起改用 block_nested_loop |
| HASH_JOIN / NO_HASH_JOIN 提示一直可用 | ❌ 8.0.19 起失效；BNL / NO_BNL hints 在 8.0.18+ 控制 hash join |
| Hash Join 必须有 equi-join | ❌ 8.0.18/19 要求每对表至少一个 equi-join 且无可用索引；8.0.20 起放宽，覆盖非等值/外连接/半连接/反连接 |
| build 侧就是驱动表 | ❌ build/probe 是哈希表的建表/探测侧，与 NLJ 的小表驱动不是同一套机制（⑤⑫ 段） |
| 非等值条件在内连接里算进 hash join | ❌ 官方 10.2.1.4：内连接里作为 join 执行后的 filter；外连接/半连接/反连接才打印为 join 的一部分 |
| hash 表装不下就报错 | ❌ 分片 on-disk：build 侧切 k 片、内表被扫 k 次；⑥ 段 3×M + k×N = 32 |
| 分片后内表只扫一次 | ❌ 每片 probe 侧全量扫一遍；k=2 时内表被扫 2 次，有 LIMIT 时第一片可能就够 |
| hash join 一定比 NLJ 快 | ❌ ⑦ 段 NLJ(有索引)=20 优于 BNL=24；内存不足分片时更慢，由成本模型竞标 |
| BKA 是第四种独立算法 | ❌ NLJ 的批处理增强，依赖 MRR；EXPLAIN 为 Using join buffer (Batched Key Access) + type ref/eq_ref |
| BKA 只需 batched_key_access=on | ❌ 官方 SET：mrr=on、mrr_cost_based=off、batched_key_access=on，因 MRR 成本估算过于悲观 |
| Using join buffer 就说明是 BNL | ❌ 看括号：Block Nested Loop / Batched Key Access / hash join 三种，并配合 type 两维判据（⑨⑩ 段） |
| 8.0 全系 EXPLAIN 都能看到 hash join | ❌ 8.0.20 前需 EXPLAIN FORMAT=TREE；8.0.20 起常规 EXPLAIN 的 Extra 才显示 Using join buffer (hash join) |
| EXPLAIN 的 rows 是真实行数 | ❌ 估算值；EXPLAIN ANALYZE（8.0.18）才给真实行数与时间 |
| join_buffer_size 与 innodb_buffer_pool_size 是同类参数 | ❌ 前者会话级（乘连接数才是真实占用，#36），后者实例级（#16） |
| SQLite 的 SEARCH/USING INDEX 就是 MySQL 的 type=ref | ❌ ⑩ 段只是"索引改变访问方式"的类比，不映射 MySQL type/Extra |
| 代价数字是 MySQL 实测耗时 | ❌ 概念判定模拟器，M=4/m=8/N=10/n=50/b=4 的公式结果；⑫ 段声明不含真实 IO/CPU/缓存命中 |
| 各数据库 hash join 都一样 | ❌ PG 有 merge join 与 enable_* 开关，GaussDB 分布式还要考虑下推与重分布；版本点/开关名不可跨方向套用 |
| 优化器固定优先用 hash join | ❌ 四种候选按估算代价取最小（⑦ 段 14 最小）；统计信息过期会让估算失准（#30） |
| STRAIGHT_JOIN / FORCE INDEX 是常规修复 | ❌ 绕过成本估算的诊断/兜底手段，需 EXPLAIN 证据与灰度（第 8/13/20 题） |

---

> 考察逻辑：这是"JOIN 的物理算法如何按成本选路"的题，**第一原理**是 NLJ/BNL 在"驱动表行数 × 被驱动表查找成本"上取舍、Hash Join 换成 "build+probe" 另一套成本模型且都由优化器按成本决定；这条决定了索引、join buffer、分片与驱动顺序的全部答案。
> 三算法与术语 → 被驱动表索引 → NLJ 代价 → BNL/join buffer → BKA/MRR → build/probe → 内存分片 → 驱动顺序 → 成本模型选路 → EXPLAIN 两维判据 → 8.0.18/19/20 三节点 → BUFFER_FULL 状态机 → 线上排查 → 索引设计 → 综合探针逐段归因 → 六问设计 → PG/GaussDB 划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"build/probe 与 NLJ 的小表驱动不是同一套机制"、"8.0.20 起 BNL 被移除但 block_nested_loop 开关名保留"、"hash_join flag 仅在 8.0.18 有效"、"有索引的 NLJ=20 比 BNL=24 更优"、"8.0.20 前需 EXPLAIN FORMAT=TREE 才看得到 hash join"——讲通就是 P6+；再能讲清"BUFFER_FULL 状态机与分片键公式"、"跨方向版本点/开关名/重分布不可套用"的体系划界，就是 P7+ 架构视角。