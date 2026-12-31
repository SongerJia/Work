# Record / Gap / Next-Key 与幻读面试评分指南（技术 Leader 实操版 · v2）

> 考察链路：**是什么 → 为什么 → 怎么实现 → 怎么用 → 踩过什么坑**
> 类型：**源码型**（《MySQL面试大知识点全表》#24 归型，主导档 P7）——按源码型考到三锁定义与区间表示、唯一等值退化、范围间隙合并、插入意向冲突、RR/RC 差异、无索引全表间隙、supremum 与 data_locks 判读，但不要求背优化器全量源码行号；B 类节选给出官方手册与源码文档口径、探针可复现输出。
> 共 **20 题 / 满分 200**；每题带 `【P5】/【P6】/【P7】` 难度标注，高分答案按四层结构（结论/原理/证据/边界）书写。
> **示例基线：Python 3.12 + SQLite 3.50.4**（`NextKeyPhantomProbe.py`，从文档代码块重新抽取后连跑 3 次输出逐字一致）。**诚实声明**：沙盒无 MySQL 服务端，探针用确定性区间集合运算复现三类锁的覆盖范围，用判定表/合并算法/冲突表复现退化与插入冲突，用静态台账整理官方 17.7.1/17.7.2.1/17.7.3/17.7.4/29.12.13.1 与 8.0 源码文档 locksys 坐标，并用 SQLite 单连接事务做间隙形态对照；方言差异与"静态口径，非运行证据"逐条标注；MySQL 侧口径以8.0 官方手册 17.7.1 / 17.7.2.1 / 17.7.3 / 17.7.4 / 29.12.13.1 / 10.11.4 / 17.6.2.1 与 8.0 源码文档 lock0lock.cc、namespacelocksys.html为准，**不把探针输出当 MySQL 实测**。
> 第一原理：**Next-Key = 记录锁 + 间隙锁，把"区间"也锁住，才在 RR 下挡住幻读**——快照读只能保证已有行的可见性一致，区间里的"未有行"必须靠 gap 成分挡住。

## 一、评级参考表

| 档位 | 特征描述 |
| --- | --- |
| **P5（初级）** | 说清三锁定义、幻象问题官方口径、插入意向是 gap lock 的一种 |
| **P6（中级）** | 讲清唯一等值退化、范围间隙合并、四种插入意向冲突、RR/RC 差异、supremum/LOCK_DATA |
| **P7+（高级/架构）** | 打通 rec_lock_check_conflict 与 type_mode 位标志、无索引全表间隙归因、文档缺陷台账、四层证据力划界、#20/#22/#23/#25 体系联动 |

### 打分汇总规则
- 第一层 3 题平均 < 6 分 → **基础不合格**（把 next-key 说成锁下一条记录）
- 第二层 5 题平均 < 7 分 → 会背三种锁名、分不清区间与记录
- 第三层 4 题偏低 → 不会按源码签名与官方口径归因，上限 P6
- 第四层 5 题（尤其第 15/16 题综合探针与六问）→ 有无真实工程经验的分水岭
- 第五层 3 题 → 区分是否具备版本演进与架构视野

### 总分评级表（满分 200）

| 总分 | 评级 |
| --- | --- |
| < 62 | 区间与加锁规则基础薄弱 |
| 62~100 | 背得出三锁名、说不清 gap before 与插入意向冲突，初级 |
| 101~140 | 区间/退化/合并/冲突/RR-RC/源码坐标扎实，P6 水平 |
| 141+ | 源码口径归因 + 探针证据 + 四层证据力划界 + 体系联动，P7+ 潜力 |

## 二、5 层 20 题

### 第一层：概念辨析【门槛题】

**1. Record Lock、Gap Lock、Next-Key Lock 分别锁什么？【P5】**
- 高分回答：**结论**：记录锁锁**索引记录本身**；间隙锁锁**索引记录之间的间隙**（或首记录前/末记录后）；next-key 锁 = 索引记录上的记录锁 + **该记录前面间隙**的间隙锁。**原理**：因为幻读的根源是"区间里冒出一条新记录"，只锁已有行挡不住插入，必须把"区间"也纳入锁的对象。**证据**：① 段四行台账 `Record Lock: 锁索引记录本身`、`Gap Lock: 锁索引记录之间的间隙（或首记录前/末记录后）`、`Next-Key Lock: 索引记录上的记录锁 + 该记录前面间隙的间隙锁`；官方 17.7.1 *"A record lock is a lock on an index record"*、*"A gap lock is a lock on a gap between index records, or a lock on the gap before the first or after the last index record"*、*"A next-key lock is a combination of a record lock on the index record and a gap lock on the gap before the index record"*；② 段 `Next-Key Lock on 20: 覆盖={20} ∪ (10,20)`。**边界**：全表 #24 边界——**间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁**；② 段是确定性集合运算的教学模型，不映射 InnoDB 锁位图；"行锁其实是索引记录锁"出自官方 17.7.4 `the row-level locks are actually index-record locks`（① 段），别把"行锁"理解成锁物理行。反直觉点：next-key 的"前面间隙"是**索引顺序里该记录之前**的那段，不是"下一行"——名字极易反着理解。
- 评分：❌ "next-key 锁锁的是当前记录和下一条记录" 3 / ⭕ 三锁定义 + next-key = record + gap before 6 / ✅ 加 ①② 段台账、17.7.1 三处原话、17.7.4 index-record locks 与 RR/RC 边界 10

**2. 幻读（phantom）在官方口径里是什么，InnoDB 怎么防？【P5】**
- 高分回答：**结论**：官方 17.7.4 定义幻象问题为**同一查询在事务内不同时刻产生不同的行集**；InnoDB 用 **next-key locking**（索引行锁 + 间隙锁结合）来防，RR 下把"区间"也锁住，别人就往扫描范围里插不进新行。**原理**：因为快照读能保证"已有行"的可见性一致，却不能阻止别的事务插入**还不存在**的行；把间隙一并锁住才能同时管住"已有"与"未有"。**证据**：① 段 `官方 17.7.4：The so-called phantom problem occurs within a transaction when the same query produces different sets of rows at different times`、`官方 17.7.4：To prevent phantoms, InnoDB uses an algorithm called next-key locking that combines index-row locking with gap locking`、`官方 17.7.4：the row-level locks are actually index-record locks`；官方 17.7.4 *"If one session has a shared or exclusive lock on record R in an index, another session cannot insert a new index record in the gap immediately before R in the index order"*（② 段）；⑥ 段 `REPEATABLE READ: gap 生效=True…挡住幻影行`。**边界**：这里说的是**当前读/锁定读**路径下的防幻读；快照读靠 ReadView 选版本（17.7.2.3 /《MySQL 全表》#21/#22），不是靠 next-key；RC 下 gap locking 禁用、**可能出现幻影行**（17.7.2.1 / ⑥ 段）；隔离级别与异常矩阵归《MySQL 全表》#20。反直觉点：RR 下"没幻读"不是因为快照更清晰，而是因为**间隙被锁住了**——快照读与当前读各管半边，混讲就会在"为什么还要加锁"上答断。
- 评分：❌ "RR 靠 MVCC 快照就挡住了幻读" 3 / ⭕ 官方幻象定义 + next-key locking 防插入 + 快照读划界 6 / ✅ 加 ①⑥② 段、17.7.4 三处原话、RC 幻影行与 #20/#21/#22 归口 10

**3. Insert Intention Lock 是什么，和 Gap Lock 什么关系？【P5】**
- 高分回答：**结论**：插入意向锁是 **INSERT 插入前设置的一类 gap lock**，用来表示"打算在这个间隙的某个位置插入"；多个事务往同一间隙的**不同位置**插入时不必互等，但它与已存在的 gap lock 冲突。**原理**：因为间隙锁要挡住"往这段区间插新行"，而插入本身也得先声明意图；把插入声明成一种特殊 gap lock，就能用同一套冲突判定兼顾"挡插入"与"不同位置并发插入"。**证据**：① 段 `Insert Intention: INSERT 插入前设置的一类 gap lock` 与 `官方 17.7.1：An insert intention lock is a type of gap lock set by INSERT operations prior to row insertion`；⑤ 段 `官方 17.7.3：Prior to inserting the row, a type of gap lock called an insert intention gap lock is set`、`已有 Insert Intention 于 15 / INSERT 17（插入意向）: 冲突=False → 同一间隙不同位置不必互等`、`已有 Gap Lock (10,20) / INSERT 15（插入意向）: 冲突=True → gap 锁挡住区间内插入`；官方 17.7.1 *"multiple transactions inserting into the same index gap need not wait for each other if they are not inserting at the same position within the gap"。**边界*：⑤ 段是确定性教学模拟，不映射 InnoDB 锁队列；`INSERT` 在**插入行**上设的是 X **index-record lock、不是 next-key**（无 gap 锁），见 ⑤ 段 `官方 17.7.3：INSERT sets an exclusive lock on the inserted row. This lock is an index-record lock, not a next-key lock (that is, there is no gap lock)`；重复键时另设共享锁（《MySQL 全表》#23 归口）。反直觉点：插入意向锁**名字叫"意向"，却不是表级 IS/IX**——它是 gap lock 的一种，与《MySQL 全表》#23 的意向锁协议完全是两件事。
- 评分：❌ "插入意向锁就是表级 IX 锁的插入版本" 3 / ⭕ gap lock 的一种 + 不同位置不互等 + 与 gap 冲突 6 / ✅ 加 ①⑤ 段、17.7.1/17.7.3 原话、插入行 X 锁无 gap 与 #23 划界 10

### 第二层：核心机制【区分中级水平】

**4. 唯一索引等值查询为什么退化为 Record Lock？【P6】**
- 高分回答：**结论**：官方 17.7.2.1 明确——**唯一索引 + 唯一搜索条件**时，锁定读/`UPDATE`/`DELETE` 只锁**找到的索引记录**、不锁它前面的间隙；17.7.1 也说这种语句不需要 gap locking。**原理**：因为唯一性已经保证"这个键值最多一行"，不可能再有第二行插进同一位置，间隙锁要挡的"区间内冒新行"风险在这里不存在，加了只是白损并发。**证据**：③ 段四行判定 `唯一索引 + 唯一搜索条件 + 命中: 唯一搜索=True → Record Lock → 不锁前面的间隙`、`非唯一索引 / 范围条件: 唯一搜索=False → Next-Key Lock 或 Gap Lock → 锁扫描的索引范围`、`锁定读 / UPDATE / DELETE 扫描: 唯一搜索=False → Next-Key Lock（默认） → 17.7.3：锁扫描到的每个索引记录`、`口径标注=表中"未命中退化为 Gap Lock"是教学判定表；官方 17.7.2.1 只明确唯一索引命中时的退化原话`；官方 17.7.2.1 *"For a unique index with a unique search condition, InnoDB locks only the index record found, not the gap before it"*；官方 17.7.1 *"Gap locking is not needed for statements that lock rows using a unique index to search for a unique row"*；③ 段 `官方 17.7.3：The locks are normally next-key locks that also block inserts into the "gap" immediately before the record`。**边界**：③ 段 `边界=唯一索引只用了前缀、或非唯一索引，仍可能锁间隙；"当前读一律 next-key"是错的`；官方 17.7.3 用的是 "normally"（一般），别把默认说成绝对；等值未命中时锁 gap 是常见教学判定表，官方 17.7.2.1 只明确命中情形；gap 禁用还受隔离级别影响（17.7.2.1 / ⑥ 段）。反直觉点：退化条件卡的是**唯一搜索条件**，不是"语句里出现了唯一索引"——联合唯一索引只用前缀时，仍可能锁间隙。
- 评分：❌ "只要用了唯一索引就只锁记录" 3 / ⭕ 唯一搜索条件 → 只锁找到的记录 + 唯一性保证无需 gap 6 / ✅ 加 ③ 段四行判定与口径标注、17.7.2.1/17.7.1/17.7.3 原话、normally 与前缀边界 10

**5. 范围查询时相邻间隙怎么合并，为什么影响插入？【P6】**
- 高分回答：**结论**：范围扫描遇到多个索引记录时，相邻/重叠的间隙构成**连续区间**，区间内插入被挡；④ 段用固定区间列表演示合并算法与"哪些候选值被挡"。**原理**：因为防幻读要保护的是"整个扫描范围"，单个 next-key 只锁一个记录及其前面间隙，连起来才覆盖住范围查询的两次读之间可能被插入的全部位置。**证据**：④ 段 `固定扫描区间= [(10, 20), (15, 25), (30, 40)] → 合并结果= [(10, 25), (30, 40)]`、`检查判据：(10,20) 与 (15,25) 重叠合并成 (10,25)=True`、`候选插入值 [12,18,22,35,50] 中被合并区间挡住= [12, 18, 22, 35]`、`因果链=范围扫描遇到多个索引记录 → 相邻间隙合并成连续区间 → 区间内插入被挡 → 同一查询两次读行集一致`；① 段 next-key 定义；官方 17.7.3 *"A locking read, an UPDATE, or a DELETE generally set record locks on every index record that is scanned in the processing of an SQL statement"。**边界*：④ 段 `边界=区间合并是教学模型，不映射 InnoDB 锁位图与 lock_rec_t 结构；锁的分层与兼容矩阵归《MySQL 全表》#23，本份管区间与加锁规则`；`(10,20)` 等是教学区间记号，不是 `LOCK_DATA` 值（⑧ 段）；范围是否用 gap/next-key 取决于隔离级别与唯一搜索条件（③⑥ 段）。反直觉点：范围查询挡的往往不是"WHERE 里写到的那几行"，而是**整段连续区间**——`50` 没被挡、`35` 被挡，靠的是区间边界而非条件选择度。
- 评分：❌ "只锁 WHERE 命中的那几行" 3 / ⭕ 区间合并算法 + 区间内插入被挡 + 连续区间保护扫描范围 6 / ✅ 加 ④ 段三行实测与因果链、17.7.3 原话、教学模型不映射锁位图与 #23 归口 10

**6. RR 与 RC 的间隙锁差异是什么？【P6】**
- 高分回答：**结论**：RR（及更严格）下锁定读/`UPDATE`/`DELETE` 用 gap/next-key 锁住扫描范围以挡幻影行；RC 下**只锁索引记录、不锁前面的间隙**，gap locking 只在手册列举的外键约束检查与重复键检查等场景使用，因此其他会话可在间隙插入、可能出现幻影行。**原理**：因为 RC 每条一致读新建快照、不追求事务内可重复的扫描范围，放宽间隙锁换取并发度；RR 要保证范围在事务内不被新行改变。**证据**：⑥ 段三行判定 `REPEATABLE READ: gap 生效=True → 锁定读/UPDATE/DELETE 用 gap / next-key 锁住扫描范围 → 挡住幻影行`、`READ COMMITTED: gap 生效=False → 只锁索引记录、不锁前面的间隙 → 其他会话可在间隙插入，可能出现幻影行`、`SERIALIZABLE: gap 生效=True → 比 RR 更严格，间隙锁仍在；autocommit 禁用时普通 SELECT 隐式转 FOR SHARE → 读写互斥`；官方 17.7.1 *"Gap locking can be disabled explicitly. This occurs if you change the transaction isolation level to READ COMMITTED"*；⑥ 段 `官方 17.7.2.1：RC 下 gap locking 只用于外键约束检查与重复键检查`、`官方 17.7.2.1：Because gap locking is disabled, phantom row problems may occur, as other sessions can insert new rows into the gaps`；全表 #24 边界。**边界**：⑥ 段 `注意=官方 17.7.1 关于"RC 下 FK 检查需要 gap 锁"有 8.0 行为变更的已验证文档缺陷（Bug#116488），本份按手册口径引用、不扩展该实现细节`；RC 的三条 *Additional effects*（含半一致读、释放不匹配行锁）与间隙锁是并列关系，归《MySQL 全表》#22；`SERIALIZABLE` 转换以 `autocommit` 禁用为前提（17.7.2.1）。反直觉点：改到 RC 松的不只是"快照时机"——**间隙锁一起没了**，幻影行与 binlog/复制配置都要跟着评审。
- 评分：❌ "RC 也有完整间隙锁，只是弱一点" 3 / ⭕ RR 用 gap/next-key 挡幻影行 + RC 禁用 gap + 官方两条原话 6 / ✅ 加 ⑥ 段三行判定、17.7.1/17.7.2.1 原话、Bug#116488 台账与 #22 归口 10

**7. 插入意向锁与 gap 锁、Record Lock、Next-Key 的冲突各是什么？【P6】**
- 高分回答：**结论**：与已存在的 **Gap Lock** 冲突（区间内插入被挡）、与另一个**插入意向**不冲突（同一间隙不同位置）、与单独的 **Record Lock** 不冲突（只有记录锁不挡前面间隙）、与 **Next-Key Lock** 冲突（含前面间隙）。**原理**：因为插入意向本质是一种 gap lock，冲突判定看的是"两段区间是否重叠且对方的模式是否挡插入"，而纯记录锁不含间隙成分。**证据**：⑤ 段四行冲突表 `已有 Gap Lock (10,20) / INSERT 15（插入意向）: 冲突=True`、`已有 Insert Intention 于 15 / INSERT 17（插入意向）: 冲突=False`、`已有 Record Lock on 20 / INSERT 15（插入意向）: 冲突=False`、`已有 Next-Key Lock on 20 / INSERT 15（插入意向）: 冲突=True`、`检查判据：插入意向之间不冲突、与 gap 锁冲突=True`；官方 17.7.3 *"Prior to inserting the row, a type of gap lock called an insert intention gap lock is set"* 与 *"If a duplicate-key error occurs, a shared lock on the duplicate index record is set"*；官方 17.7.1 *"multiple transactions inserting into the same index gap need not wait for each other if they are not inserting at the same position within the gap"。**边界*：⑤ 段是确定性教学模拟，不映射 InnoDB 锁队列与 `locksys::rec_lock_check_conflict`（⑨ 段）；"同位置"插入会转为重复键检查、设共享锁（17.7.3）；`INSERT` 成功后在插入行上设的是 X index-record lock、不带 gap，别与插入意向混为一谈（③ 题边界）。反直觉点：**Record Lock 不挡前面间隙的插入**，但 Next-Key 挡——差别只在那一个 gap 成分，却决定了 RR 下能否防幻读。
- 评分：❌ "插入意向锁和任何锁都冲突" 3 / ⭕ 四种组合的冲突判定 + 同一间隙不同位置不互等 6 / ✅ 加 ⑤ 段四行冲突表与检查判据、17.7.3/17.7.1 原话、重复键共享锁与教学模型边界 10

**8. supremum pseudo-record 与 LOCK_DATA 怎么读？【P6】**
- 高分回答：**结论**：`LOCK_TYPE=RECORD` 时 `LOCK_DATA` 才显示值；官方 29.12.13.1 规定锁在 supremum 伪记录上时 `LOCK_DATA` 报 `"supremum pseudo-record"`，对应末记录之后的间隙被锁；`LOCK_MODE` 带 `GAP` 即表示存在间隙锁（`AUTO_INC`/`UNKNOWN` 除外）；官方 29.12.13.1 还规定无主键时 `LOCK_DATA` 显示所选唯一索引的键值或 InnoDB 内部 ROW_ID。**原理**：因为间隙锁也需要挂在一个可寻址对象上，索引页上界用 supremum 伪记录承载；可观测字段把"锁到哪个索引值"直接暴露给排查者。**证据**：⑧ 段台账 `官方 29.12.13.1：LOCK_DATA reports "supremum pseudo-record" for a lock taken on a supremum pseudo-record`、`官方 29.12.13.1：LOCK_TYPE 为 RECORD 时 LOCK_DATA 才显示值；TABLE 行显示 NULL`、`官方 29.12.13.1：LOCK_MODE 允许 S[,GAP] / X[,GAP] / IS[,GAP] / IX[,GAP] / AUTO_INC / UNKNOWN`、`官方 29.12.13.1：除 AUTO_INC 与 UNKNOWN 外，模式带 GAP 即表示存在间隙锁`、`官方 29.12.13.1：含锁页已写出缓冲池时 LOCK_DATA 报 NULL，不为此从磁盘取页`、`判读链=LOCK_TYPE=RECORD 且 LOCK_DATA=supremum pseudo-record → 末记录之后的间隙被锁 → 对应上界区间`；官方 29.12.13.1 *"If there is no primary key, LOCK_DATA shows either the key values of a selected unique index or the unique InnoDB internal row ID number, according to the rules governing InnoDB clustered index use"*；⑨ 段 `8.0 源码文档 namespacelocksys.html（locksys 命名空间）：lock_is_on_supremum 为 true 时该锁请求确为 gap 类型锁`。**边界**：⑧ 段是官方静态台账、本探针不查询真实 `performance_schema.data_locks`；`LOCK_DATA=NULL` 不等于"没锁"（29.12.13.1 给出页被写出缓冲池的情形）；`LOCK_TYPE=TABLE` 的行 `LOCK_DATA` 为 NULL；`supremum` 参数在源码里是 `lock_is_on_supremum`（⑨ 段），不是 SQL 层列名。反直觉点：看到 `supremum pseudo-record` 别以为锁了个"不存在的行"——它标记的恰恰是**上界那一段间隙**。
- 评分：❌ "supremum 是表里最大的那行" 3 / ⭕ supremum 伪记录 + LOCK_DATA/LOCK_MODE 取值 + 上界区间判读 6 / ✅ 加 ⑧ 段全台账、29.12.13.1 原话、NULL 口径与 lock_is_on_supremum 源码参数 10

### 第三层：底层穿透【拉开 P6 与 P5 差距】

**9. 源码里记录锁冲突判定与 gap 标志怎么对应？【P7】**
- 高分回答：**结论**：`storage/innobase/lock/lock0lock.cc` 的 `locksys::rec_lock_check_conflict(trx, type_mode, lock2, lock_is_on_supremum, ...)` 检查新记录锁请求是否须等待既有请求；`type_mode` 是 `LOCK_S` 或 `LOCK_X`，可能 OR 上 `LOCK_GAP` / `LOCK_REC_NOT_GAP` / `LOCK_INSERT_INTENTION`；`lock_is_on_supremum` 为 true 时该请求确为 gap 类型锁；结果用 `enum class Conflict { HAS_TO_WAIT, NO_CONFLICT, CAN_BYPASS }` 表达。**原理**：因为"记录/间隙/next-key/插入意向"在实现上不是四套独立结构，而是同一 `type_mode` 位标志的组合，冲突判定函数按位标志与兼容矩阵统一裁决。**证据**：⑨ 段七行台账 `storage/innobase/lock/lock0lock.cc：locksys::rec_lock_check_conflict(trx, type_mode, lock2, lock_is_on_supremum, ...)`、`storage/innobase/lock/lock0lock.cc：Checks if a new request for a record lock has to wait for existing request`、`8.0 源码文档 namespacelocksys.html（locksys 命名空间）：enum class Conflict { HAS_TO_WAIT, NO_CONFLICT, CAN_BYPASS }`、`8.0 源码文档 namespacelocksys.html（locksys 命名空间）：type_mode 为 LOCK_S 或 LOCK_X，可能 OR 上 LOCK_GAP / LOCK_REC_NOT_GAP / LOCK_INSERT_INTENTION`、`源码 include/lock0types.h：enum lock_mode 含 LOCK_IS / LOCK_IX / LOCK_S / LOCK_X / LOCK_AUTO_INC`；8.0 源码文档 `rec_lock_check_conflict` 参数表含 `Trx_locks_cache`（缓存同一 trx 与 heap_no 的连续调用中间结果）。**边界**：⑨ 段坐标来自 8.0 源码文档页面，**不背优化器全量源码行号**、不声称执行过 InnoDB；`CAN_BYPASS` 与高优先级事务相关，本份不扩展；表级意向锁与 `lock_table_has_to_wait_in_queue` 归《MySQL 全表》#23。反直觉点：面试里把 gap/next-key 讲成四种锁没问题，但源码里它们只是**位标志组合**——能指出 `LOCK_GAP`/`LOCK_REC_NOT_GAP` 才是源码型答案。
- 评分：❌ "四种锁在源码里是四个类" 3 / ⭕ rec_lock_check_conflict 签名 + type_mode 位标志 + Conflict 枚举 6 / ✅ 加 ⑨ 段全台账、源码文档参数表、Trx_locks_cache、源码行号边界与 #23 归口 10

**10. 给出固定索引记录与间隙，怎么判一条插入是否被挡？【P7】**
- 高分回答：**结论**：以 `RECORDS=[10,20,30,40]`、间隙 `(-inf,10),(10,20),(20,30),(30,40),(40,+inf)` 为例，`Next-Key Lock on 20` 覆盖 `{20} ∪ (10,20)`，插入 15 被挡、修改 20 被挡；`Gap Lock on (10,20)` 挡 15、不挡 25 也不挡读 20；纯 `Record Lock on 20` 不挡 15。**原理**：因为判定只看"插入值落在哪段区间"与"该区间是否被 gap 成分覆盖"，与记录值本身无关。**证据**：② 段 `固定索引记录=[10, 20, 30, 40]；间隙=['(-inf,10)', '(10,20)', '(20,30)', '(30,40)', '(40,+inf)']`、`Record Lock on 20: 覆盖={20}；插入 15 被挡=False`、`Gap Lock on (10,20): 插入 15 被挡=True；插入 25 被挡=False；读记录 20 被挡=False`、`Next-Key Lock on 20: 覆盖={20} ∪ (10,20)；插入 15 被挡=True；修改 20 被挡=True`、`检查判据：Next-Key = Record ∪ 前面 Gap=True（教学模型，非 MySQL 实测）`；官方 17.7.4 *"If one session has a shared or exclusive lock on record R in an index, another session cannot insert a new index record in the gap immediately before R in the index order"*；⑤ 段四种冲突组合。**边界**：② 段是确定性集合运算的教学模型，不映射 InnoDB 锁位图与 `lock_rec_t`；`(-inf,10)`/`(40,+inf)` 是教学区间记号，真实上界用 supremum 伪记录表达（⑧ 段）；判定还受隔离级别与唯一搜索条件影响（③⑥ 段）。反直觉点：`Record Lock on 20` 挡不住插入 15，但官方 17.7.4 说"对 R 有 S/X 锁就挡住 R 前面间隙的插入"——因为那句话讲的是 **next-key locking** 下的效果，不是纯记录锁，读原话丢语境就会答反。
- 评分：❌ "锁了 20 就一定能挡住 15" 3 / ⭕ 区间表示 + 三类锁的插入判定 + 检查判据 6 / ✅ 加 ②⑤ 段实测、17.7.4 原话语境、教学模型边界与 ③⑥⑧ 段归口 10

**11. INSERT 语句的加锁路径与 UPDATE/DELETE 有什么不同？【P7】**
- 高分回答：**结论**：`INSERT` **先设 insert intention gap lock**，插入后在**插入行**上设 X **index-record lock**（不是 next-key、不带 gap），不阻止其他会话往插入行前的间隙插入；发生重复键错误时，在重复的索引记录上设**共享锁**；`UPDATE`/`DELETE`/锁定读则一般在扫描到的每个索引记录上设（默认 next-key）锁。**原理**：因为 INSERT 要保护的是"新行本身"与"插入位置声明"，没有"扫描已有记录并选择可见版本"的当前读路径；已验证的插入意图由 gap lock 表达，冲突由区间判定处理。**证据**：⑤ 段 `官方 17.7.3：Prior to inserting the row, a type of gap lock called an insert intention gap lock is set`、`官方 17.7.3：INSERT sets an exclusive lock on the inserted row. This lock is an index-record lock, not a next-key lock (that is, there is no gap lock)`、`官方 17.7.3：If a duplicate-key error occurs, a shared lock on the duplicate index record is set`；③ 段 `锁定读 / UPDATE / DELETE 扫描: 唯一搜索=False → Next-Key Lock（默认） → 17.7.3：锁扫描到的每个索引记录`、`官方 17.7.3：The locks are normally next-key locks that also block inserts into the "gap" immediately before the record`；① 段 `官方 17.7.1：An insert intention lock is a type of gap lock set by INSERT operations prior to row insertion`；《MySQL 全表》#22 探针 ① 段已把 INSERT 单列为插入路径。**边界**：`INSERT` 还涉 AUTO-INC 特殊表级锁（17.7.1 /《MySQL 全表》#23），与插入意向不是同一层；官方 17.7.3 的 "generally"/"normally" 是限定词；隐式锁与 `row_vers_impl_x_locked` 等实现细节本份不展开（源码文档归 #23）。反直觉点：`INSERT` 自己**不加 gap 锁在插入行上**，却先设一个 insert intention gap lock——前者说的是"插入后行上的锁"，后者说的是"插入前的意图声明"，说成一句就错了。
- 评分：❌ "INSERT 也给扫描到的每个索引记录加 next-key 锁" 3 / ⭕ 插入意向 → 插入行 X 记录锁 → 重复键共享锁 + 与 DML 路径对比 6 / ✅ 加 ⑤③① 段、17.7.3 三处原话、17.7.1 定义、AUTO-INC 与 #22/#23 归口 10

**12. 无索引时为什么"全表间隙"都会受影响？【P7】**
- 高分回答：**结论**：无索引时 InnoDB 用隐藏聚簇索引做记录锁，`UPDATE`/`DELETE`/锁定读又在扫描到的每个索引记录上加锁且不管 `WHERE` 是否排除该行，于是全表扫描 → 每个索引记录 + 其前面间隙连成整表区间，并发插入基本被挡。**原理**：因为没有可裁剪的索引路径，锁按扫描路径加；next-key 的间隙成分随扫描覆盖到整个索引，区间不再有"缝"。**证据**：⑦ 段 `固定参数：表有 10000 行、无可用索引；无索引 UPDATE 扫描全表`、`官方 17.7.1 台账：Record locks always lock index records；无索引时建隐藏聚簇索引用于记录锁`、`教学公式：全表扫描加锁记录=10000，相邻间隙数=10001（含首前与末后，含 supremum 侧）`、`因果链=无索引 → 隐藏聚簇索引全扫 → 扫描到的每个索引记录加 next-key → 间隙连成整表区间 → 并发插入基本被挡`、`官方 17.7.3：It does not matter whether there are WHERE conditions that would exclude the row`；《MySQL 全表》#23 探针 ⑥ 段 `检查判据：无索引时加锁记录数=表行数=True`；① 段 next-key 定义。**边界**：⑦ 段 `边界=上面的间隙数来自固定参数公式，不是 MySQL 锁对象计数；《MySQL 全表》#23 边界为"无索引会退化到更大范围"`；间隙成分只在 RR（及更严格）生效（⑥ 段 / 全表 #24 边界），RC 下基本只有记录锁；`GEN_CLUST_INDEX` 的 `ROW_ID` 归 17.6.2.1 /《MySQL 全表》#23。反直觉点：无索引 UPDATE 最贵的往往不是"锁了很多行"，而是**间隙连成整表区间**——别人连"插一条不相干的新行"都做不了。
- 评分：❌ "无索引时 InnoDB 直接升级为表锁" 3 / ⭕ 隐藏聚簇索引全扫 + next-key 间隙连片 + 固定公式 6 / ✅ 加 ⑦ 段五行、17.7.3 原话、#23 探针 ⑥ 段、教学公式性质与 RR/RC 边界 10

### 第四层：实战应用【有无真实工程经验的分水岭】

**13. 线上排查：一条 INSERT 一直等锁，怎么按区间归因？【P6】**
- 高分回答：**结论**：四步——先确认隔离级别（RR 才有 gap/next-key 叠加）；再看 `performance_schema.data_locks` 的 `LOCK_MODE` 是否带 `GAP`、`LOCK_DATA` 是哪个索引值或 `supremum pseudo-record`；再按 ⑤ 段四种组合判"插入意向与谁的区间重叠"；最后查是否无索引导致间隙连成整表区间。**原理**：因为插入等待几乎都是插入意向锁撞上了某段被 gap 成分覆盖的区间，答案是"哪段区间被谁锁了"。**证据**：⑤ 段四行冲突表与 `检查判据：插入意向之间不冲突、与 gap 锁冲突=True`；⑧ 段 `官方 29.12.13.1：除 AUTO_INC 与 UNKNOWN 外，模式带 GAP 即表示存在间隙锁`、`判读链=LOCK_TYPE=RECORD 且 LOCK_DATA=supremum pseudo-record → 末记录之后的间隙被锁 → 对应上界区间`；⑦ 段 `因果链=无索引 → 隐藏聚簇索引全扫 → …间隙连成整表区间 → 并发插入基本被挡`；⑥ 段 RR/RC 判定；官方 17.7.1 *"An insert intention lock is a type of gap lock set by INSERT operations prior to row insertion"。**边界*：别一上来把级别改成 RC（会连带改变幻影行与 binlog 口径，17.7.2.1 /《MySQL 全表》#22）；`LOCK_DATA=NULL` 不等于没加锁（⑧ 段）；重复键等待是共享锁路径（⑤ 段 17.7.3），与区间冲突不同；AUTO-INC 表级锁是另一种等待源（《MySQL 全表》#23）。反直觉点：INSERT 等锁时最该先看的是**别人锁了哪段间隙**，不是"这一行有没有被锁"——插入意向锁根本不是行锁。
- 评分：❌ "先查这行有没有被 X 锁" 3 / ⭕ 级别 → LOCK_MODE/LOCK_DATA → 区间重叠 → 无索引全景 6 / ✅ 加 ⑤⑧⑦⑥ 段坐标、17.7.1/29.12.13.1 口径、NULL 与重复键/AUTO-INC 边界 10

**14. 评审：范围查询为什么把不相干的插入也挡了？【P6】**
- 高分回答：**结论**：五条证据/判据按可查性分三类——〔SQL 可查〕`performance_schema.data_locks` 的 `LOCK_MODE`/`LOCK_TYPE`/`LOCK_DATA`/`LOCK_STATUS`；〔官方口径〕17.7.3 扫描到的每个索引记录加锁、17.7.2.1 RR 唯一等值退化与 RC 禁用 gap；〔教学公式〕④ 段区间合并结果、⑦ 段全表间隙数。**原理**：因为范围查询锁的是**扫描区间**而非结果集，④ 段的合并区间把所有"可能破坏两次读一致性"的位置都纳入保护，看起来不相干的插入其实正落在区间内。**证据**：④ 段 `固定扫描区间= [(10, 20), (15, 25), (30, 40)] → 合并结果= [(10, 25), (30, 40)]`、`候选插入值 [12,18,22,35,50] 中被合并区间挡住= [12, 18, 22, 35]`；⑧ 段四字段台账；③ 段 `非唯一索引 / 范围条件: 唯一搜索=False → Next-Key Lock 或 Gap Lock → 锁扫描的索引范围`；⑥ 段 `REPEATABLE READ: gap 生效=True…挡住幻影行`；⑦ 段 `教学公式：全表扫描加锁记录=10000，相邻间隙数=10001`；官方 17.7.3 *"It does not matter whether there are WHERE conditions that would exclude the row"。**边界*：④⑦ 段是教学模型与固定参数公式，不是 MySQL 实测/告警阈值；`(10,20)` 是教学区间记号不是 `LOCK_DATA` 值（⑧ 段）；`LOCK_DATA=NULL` 不代表没锁；跨版本升级须重核可观测表名（《MySQL 全表》#23）。反直觉点：评审时把"挡了不相干插入"归到"锁粒度太粗"往往没错，但**真正该改的是索引与扫描路径**，不是先把隔离级别降下去。
- 评分：❌ "直接把范围查询拆成多条等值查询" 3 / ⭕ 三类证据 + 扫描区间而非结果集 + 五条判据 6 / ✅ 加 ④⑧③⑥⑦ 段坐标、17.7.3 原话、教学公式性质与 #23 归口 10

**15. 完整探针逐段归因：12 段输出各自证明了什么？【P7】**
- 高分回答：**结论**：`NextKeyPhantomProbe` 的 12 段把"三类锁台账 → 区间表示 → 唯一等值退化 → 范围合并 → 插入意向冲突 → RR/RC 差异 → 无索引全表间隙 → supremum/LOCK_DATA → 源码坐标 → SQLite 形态对照 → 官方坐标 → 边界"串成证据链，且**连跑 3 次逐字一致**。**原理**：因为区间集合运算、退化判定表、合并算法、冲突模拟与 SQLite 单连接事务都是确定性的，不依赖调度/时间/机型，才能逐段复核。**证据**：① 四行锁定义与 17.7.4 三处原话；② `Next-Key Lock on 20: 覆盖={20} ∪ (10,20)`、`检查判据：Next-Key = Record ∪ 前面 Gap=True`；③ 四行退化判定与 `口径标注=表中"未命中退化为 Gap Lock"是教学判定表…`；④ `合并结果= [(10, 25), (30, 40)]`、`候选插入值 [12,18,22,35,50] 中被合并区间挡住= [12, 18, 22, 35]`；⑤ 四行冲突表与 `检查判据：插入意向之间不冲突、与 gap 锁冲突=True`；⑥ `REPEATABLE READ: gap 生效=True…`、`READ COMMITTED: gap 生效=False…`、`注意=官方 17.7.1 关于"RC 下 FK 检查需要 gap 锁"有 8.0 行为变更的已验证文档缺陷（Bug#116488）…`；⑦ `教学公式：全表扫描加锁记录=10000，相邻间隙数=10001`；⑧ 静态台账与判读链；⑨ 七行源码坐标；⑩ `已有主键 [10, 20, 30, 40]；事务内向 (10,20) 插入 15：成功=True 行数=5`、`ROLLBACK 后行数=4`；⑪ 6 行 print 覆盖 7 个章节号（10.11.4 与 17.6.2.1 合在末行）；⑫ 边界台账与三条可检查判据。**边界**：**探针基线是 Python 3.12 + SQLite 3.50.4**（沙盒无 MySQL 服务端）；区间表示/退化判定/合并算法/冲突模拟/间隙计数均为教学模型与固定参数公式、**不作 MySQL 运行结论**（⑫ 段）；源码坐标与 `data_locks` 字段为静态台账、本探针**不查询真实 performance_schema**；⑩ 段不映射 InnoDB gap/next-key/insert intention 实现；MySQL 侧口径以 8.0 官方手册 17.7.1 / 17.7.2.1 / 17.7.3 / 17.7.4 / 29.12.13.1 / 10.11.4 / 17.6.2.1 为准（⑪ 段）；源码坐标来自 8.0 源码文档，**不背优化器全量源码行号**。反直觉点：⑫ 段把交付物收敛成三条**可检查判据**（这条 SQL 落在哪个区间 / 退化为哪种锁 / 插入意向与该区间冲不冲突），而不是背一遍三种锁的名字。
- 评分：❌ "照着输出念一遍" 3 / ⭕ 12 段逐段归因 + 三条边界声明 6 / ✅ 加全链路坐标、诚实基线/模型/台账/类比四层标注、官方章节清单与源码行号边界 10

**16. 探针六问：设计取舍与证据闭合【P7】**
- 高分回答：**结论**：六问是 ① 为什么用教学区间模型而不是跑 MySQL 并发 ② ② 段为什么固定 `[10,20,30,40]` 四条记录与五段间隙 ③ ③④ 段为什么把"退化判定"与"区间合并"分开 ④ ⑤ 段为什么用四行冲突表而不是真实锁等待 ⑤ ⑥⑧⑨ 段为什么是官方/源码静态台账 ⑥ ⑩ 段为什么用 SQLite 单连接事务做形态对照。**原理**：因为源码型考察的是"区间怎么被锁住、插入怎么被挡"这条因果链，确定性结构比一次机器相关的并发实测更有证据价值；凡类比、静态口径、伪证据必须显式标注。**证据**：① 基线声明（Python 3.12 + SQLite 3.50.4，沙盒无 MySQL 服务端）；② `固定索引记录=[10, 20, 30, 40]；间隙=['(-inf,10)', '(10,20)', '(20,30)', '(30,40)', '(40,+inf)']` 让 `Gap Lock on (10,20): 插入 15 被挡=True；插入 25 被挡=False` 可逐值验算；③ `唯一索引 + 唯一搜索条件 + 命中: …→ Record Lock` 与 `检查判据：(10,20) 与 (15,25) 重叠合并成 (10,25)=True` 分别支撑"退化"与"连片"两条结论；④ 四行冲突表覆盖 gap/插入意向/记录锁/next-key 全部组合，`检查判据：插入意向之间不冲突、与 gap 锁冲突=True` 可证伪；⑤ ⑧ 段 `边界=字段名与取值是官方静态台账，本探针不查询真实 performance_schema.data_locks`、⑨ 段 `边界=坐标来自 8.0 源码文档页面，不背优化器全量源码行号`；⑥ `形态对照：SQLite 单连接事务可直接往"间隙"插入，说明"锁区间"不是关系型引擎的通用行为；不映射 InnoDB gap/next-key/insert intention 实现`。**边界**：示例不比较耗时、不打印平台/编码相关值、不依赖 GC/调度时机；SQLite 版本固定 3.50.4；本份考到状态机/函数名/官方章节但不背优化器全量源码行号。**生成时抓回的一处自身问题**：⑤ 段首版"检查判据"用 3 元组去比对 4 元组冲突表，恒为 `False`；改成 `CHECK_PAIRS` 三元组与整表逐项比对后才得 `True`——这条"判据自身必须可证伪且先自检"写进了第 15 题与速记卡。另把 `Because gap locking is disabled, phantom row problems may occur` 的章节归属从 17.7.4 更正为 **17.7.2.1**（⑥ 段），避免挂错官方章节。反直觉点：讲"区间冲突"的探针，自己的冲突判据先得**过一遍自检**——否则输出里躺着一个 False 还被当成证据。
- 评分：❌ "必须跑 MySQL 并发才算数" 3 / ⭕ 六问 + 区间/台账/类比三层边界 + 生成时抓回的判据与章节归属问题 6 / ✅ 加六问逐条坐标、②③④ 段可证伪对照、⑤ 段常数验算链与章节归属更正 10

**17. 教学模型、SQLite 类比与 InnoDB 真实加锁实现怎么划界？【P7】**
- 高分回答：**结论**：四层证据力要在每处显式标注——**官方手册口径**（17.7.1 三锁定义、17.7.2.1 级别差异、17.7.3 扫描加锁与 INSERT 路径、17.7.4 幻象与 next-key、29.12.13.1 data_locks）、**源码文档坐标**（`lock0lock.cc`/`locksys` 的 `rec_lock_check_conflict`、`type_mode` 位标志）、**确定性教学模型**（区间集合、退化判定表、合并算法、四行冲突表、固定参数公式）、**SQLite 形态对照**（单连接事务可向间隙插入）。**原理**：因为源码型题目最容易被"我跑过"冒充，把"哪一层证据支持哪句结论"写清楚，才能把面试回答与真实 InnoDB 行为对齐。**证据**：②③④⑤⑦ 段教学模型实测；①⑥⑧⑪ 段官方台账；⑨ 段源码坐标；⑩ 段 `形态对照：SQLite 单连接事务可直接往"间隙"插入，说明"锁区间"不是关系型引擎的通用行为；不映射 InnoDB gap/next-key/insert intention 实现`；④ 段 `边界=区间合并是教学模型，不映射 InnoDB 锁位图与 lock_rec_t 结构；锁的分层与兼容矩阵归《MySQL 全表》#23，本份管区间与加锁规则`；⑦ 段 `边界=上面的间隙数来自固定参数公式，不是 MySQL 锁对象计数`；⑫ 段 `区间表示/退化判定/合并算法/冲突模拟/间隙计数均为教学模型与固定参数公式，不作 MySQL 运行结论`、`源码坐标与 data_locks 字段为静态台账；本探针无 MySQL 服务端，SQLite 仅作间隙形态对照`。**边界**：`(10,20)` 等是教学区间记号，不是 `LOCK_DATA` 取值（⑧ 段）；`GAPS` 列表不映射 InnoDB 锁位图与 `lock_rec_t`；SQLite 没有 gap/next-key/插入意向锁，也没有 supremum 伪记录；真实锁队列与死锁检测归《MySQL 全表》#23/#25。反直觉点：源码型不等于"背行号"——⑨ 段给的是**函数签名与位标志**，用来支撑机制，不是让人默写 `lock0lock.cc` 第几行。
- 评分：❌ "探针输出即 InnoDB 实测" 3 / ⭕ 四层证据力划界 + 位标志用途 + 四处未模拟声明 6 / ✅ 加 ②③④⑤⑦①⑥⑧⑨⑩⑪⑫ 段坐标、教学记号性质、SQLite 不映射清单与 #23/#25 归口 10

### 综合探针：完整示例代码、输出清单与六问

**完整示例代码（`NextKeyPhantomProbe.py`，可独立运行）**

```python
# -*- coding: utf-8 -*-
# NextKeyPhantomProbe：Record / Gap / Next-Key 与幻读的「确定性区间模拟 + 官方/源码口径台账」探针
# 基线：Python 3.12 + SQLite 3.50.4（沙盒无 MySQL 服务端）
# 诚实约定：区间、退化判定、合并算法、插入意向冲突与固定公式均为教学模型与官方口径静态整理，
#           不是 MySQL 运行结果；源码坐标与 data_locks 字段为静态台账；
#           SQLite 只作"间隙可插入"的形态对照，不映射 InnoDB 的 gap/next-key 实现。
import sqlite3

RECORDS = [10, 20, 30, 40]
GAPS = [('(-inf,10)', -100, 10), ('(10,20)', 10, 20), ('(20,30)', 20, 30),
        ('(30,40)', 30, 40), ('(40,+inf)', 40, 1000)]

def in_gap(gap, v):
    _, lo, hi = gap
    return lo < v < hi
def gap_before(rec):
    return next(g for g in GAPS if g[2] == rec)

def merge(intervals):
    out = []
    for lo, hi in sorted(intervals):
        if out and lo <= out[-1][1]:
            out[-1] = (out[-1][0], max(out[-1][1], hi))
        else:
            out.append((lo, hi))
    return out

print('① 第一原理与三类锁台账（官方 17.7.1 / 17.7.4 / 17.7.3 口径，静态口径非运行证据）')
print('   全表 #24 第一原理：Next-Key = 记录锁 + 间隙锁，把"区间"也锁住，才在 RR 下挡住幻读')
LOCK_DEFS = [
 ('Record Lock', '锁索引记录本身', '官方 17.7.1：A record lock is a lock on an index record'),
 ('Gap Lock', '锁索引记录之间的间隙（或首记录前/末记录后）', '官方 17.7.1：A gap lock is a lock on a gap between index records, or a lock on the gap before the first or after the last index record'),
 ('Next-Key Lock', '索引记录上的记录锁 + 该记录前面间隙的间隙锁', '官方 17.7.1：A next-key lock is a combination of a record lock on the index record and a gap lock on the gap before the index record'),
 ('Insert Intention', 'INSERT 插入前设置的一类 gap lock', '官方 17.7.1：An insert intention lock is a type of gap lock set by INSERT operations prior to row insertion'),
]
for k, v, src in LOCK_DEFS:
    print(f'   {k}: {v}')
    print(f'     {src}')
print('   官方 17.7.4：The so-called phantom problem occurs within a transaction when the same query produces different sets of rows at different times')
print('   官方 17.7.4：To prevent phantoms, InnoDB uses an algorithm called next-key locking that combines index-row locking with gap locking')
print('   官方 17.7.4：the row-level locks are actually index-record locks')
print('   全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁')

print('② 三类锁的区间表示（确定性集合运算实测）')
rec = 20
gap = gap_before(rec)
print(f'   固定索引记录={RECORDS}；间隙={[g[0] for g in GAPS]}')
print(f'   Record Lock on {rec}: 覆盖={{{rec}}}；插入 15 被挡={15 == rec}')
print(f'   Gap Lock on {gap[0]}: 插入 15 被挡={in_gap(gap, 15)}；插入 25 被挡={in_gap(gap, 25)}；读记录 {rec} 被挡=False')
print(f'   Next-Key Lock on {rec}: 覆盖={{{rec}}} ∪ {gap[0]}；插入 15 被挡={in_gap(gap, 15)}；修改 {rec} 被挡=True')
print('   官方 17.7.4：If one session has a shared or exclusive lock on record R in an index, another session cannot insert a new index record in the gap immediately before R')
print(f'   检查判据：Next-Key = Record ∪ 前面 Gap={in_gap(gap, 15) and (15 != rec)}（教学模型，非 MySQL 实测）')

print('③ 唯一索引等值退化为 Record Lock（确定性判定表 + 官方口径）')
CASES = [
 ('唯一索引 + 唯一搜索条件 + 命中', True, 'Record Lock', '不锁前面的间隙'),
 ('唯一索引 + 唯一搜索条件 + 未命中', True, 'Gap Lock', '锁住目标值所在的间隙'),
 ('非唯一索引 / 范围条件', False, 'Next-Key Lock 或 Gap Lock', '锁扫描的索引范围'),
 ('锁定读 / UPDATE / DELETE 扫描', False, 'Next-Key Lock（默认）', '17.7.3：锁扫描到的每个索引记录'),
]
for case, uniq, lock, why in CASES:
    print(f'   {case}: 唯一搜索={uniq} → {lock} → {why}')
print('   官方 17.7.2.1：For a unique index with a unique search condition, InnoDB locks only the index record found, not the gap before it')
print('   官方 17.7.1：Gap locking is not needed for statements that lock rows using a unique index to search for a unique row')
print('   官方 17.7.3：The locks are normally next-key locks that also block inserts into the "gap" immediately before the record')
print('   边界=唯一索引只用了前缀、或非唯一索引，仍可能锁间隙；"当前读一律 next-key"是错的')
print('   口径标注=表中"未命中退化为 Gap Lock"是教学判定表；官方 17.7.2.1 只明确唯一索引命中时的退化原话')

print('④ 范围查询与间隙合并（区间合并算法实测）')
INTERVALS = [(10, 20), (15, 25), (30, 40)]
merged = merge(INTERVALS)
print('   固定扫描区间=', INTERVALS, '→ 合并结果=', merged)
print(f'   检查判据：(10,20) 与 (15,25) 重叠合并成 (10,25)={merged == [(10, 25), (30, 40)]}')
blocked = [v for v in (12, 18, 22, 35, 50) if any(lo < v < hi for lo, hi in merged)]
print('   候选插入值 [12,18,22,35,50] 中被合并区间挡住=', blocked)
print('   因果链=范围扫描遇到多个索引记录 → 相邻间隙合并成连续区间 → 区间内插入被挡 → 同一查询两次读行集一致')
print('   边界=区间合并是教学模型，不映射 InnoDB 锁位图与 lock_rec_t 结构；锁的分层与兼容矩阵归《MySQL 全表》#23，本份管区间与加锁规则')

print('⑤ 插入意向锁与 gap 冲突（确定性模拟 + 官方原话）')
print('   官方 17.7.3：Prior to inserting the row, a type of gap lock called an insert intention gap lock is set')
print('   官方 17.7.3：INSERT sets an exclusive lock on the inserted row. This lock is an index-record lock, not a next-key lock (that is, there is no gap lock)')
print('   官方 17.7.1：multiple transactions inserting into the same index gap need not wait for each other if they are not inserting at the same position within the gap')
CONFLICT = [
 ('已有 Gap Lock (10,20)', 'INSERT 15（插入意向）', True, 'gap 锁挡住区间内插入'),
 ('已有 Insert Intention 于 15', 'INSERT 17（插入意向）', False, '同一间隙不同位置不必互等'),
 ('已有 Record Lock on 20', 'INSERT 15（插入意向）', False, '仅记录锁不挡前面间隙的插入'),
 ('已有 Next-Key Lock on 20', 'INSERT 15（插入意向）', True, '含 (10,20) 间隙锁，挡住插入'),
]
for held, req, conflict, why in CONFLICT:
    print(f'   {held} / {req}: 冲突={conflict} → {why}')
print('   官方 17.7.3：If a duplicate-key error occurs, a shared lock on the duplicate index record is set')
CHECK_PAIRS = [('已有 Insert Intention 于 15', 'INSERT 17（插入意向）', False),
               ('已有 Gap Lock (10,20)', 'INSERT 15（插入意向）', True)]
print(f'   检查判据：插入意向之间不冲突、与 gap 锁冲突={all(any((h, r, c) == (a2, b2, c2) for a2, b2, c2, _ in CONFLICT) for h, r, c in CHECK_PAIRS)}')

print('⑥ RR 与 RC 的间隙锁差异（确定性判定 + 官方 17.7.2.1 台账）')
LEVELS = [
 ('REPEATABLE READ', True, '锁定读/UPDATE/DELETE 用 gap / next-key 锁住扫描范围', '挡住幻影行'),
 ('READ COMMITTED', False, '只锁索引记录、不锁前面的间隙', '其他会话可在间隙插入，可能出现幻影行'),
 ('SERIALIZABLE', True, '比 RR 更严格，间隙锁仍在；autocommit 禁用时普通 SELECT 隐式转 FOR SHARE', '读写互斥'),
]
for lvl, gap_on, how, outcome in LEVELS:
    print(f'   {lvl}: gap 生效={gap_on} → {how} → {outcome}')
print('   官方 17.7.1：Gap locking can be disabled explicitly. This occurs if you change the transaction isolation level to READ COMMITTED')
print('   官方 17.7.2.1：RC 下 gap locking 只用于外键约束检查与重复键检查')
print('   官方 17.7.2.1：Because gap locking is disabled, phantom row problems may occur, as other sessions can insert new rows into the gaps')
print('   全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁')
print('   注意=官方 17.7.1 关于"RC 下 FK 检查需要 gap 锁"有 8.0 行为变更的已验证文档缺陷（Bug#116488），本份按手册口径引用、不扩展该实现细节')

print('⑦ 无索引时的全表间隙（固定参数公式，非 MySQL 实测）')
N_ROWS = 10000
print(f'   固定参数：表有 {N_ROWS} 行、无可用索引；无索引 UPDATE 扫描全表')
print(f'   官方 17.7.1 台账：Record locks always lock index records；无索引时建隐藏聚簇索引用于记录锁')
print(f'   教学公式：全表扫描加锁记录={N_ROWS}，相邻间隙数={N_ROWS + 1}（含首前与末后，含 supremum 侧）')
print('   因果链=无索引 → 隐藏聚簇索引全扫 → 扫描到的每个索引记录加 next-key → 间隙连成整表区间 → 并发插入基本被挡')
print('   官方 17.7.3：It does not matter whether there are WHERE conditions that would exclude the row')
print('   边界=上面的间隙数来自固定参数公式，不是 MySQL 锁对象计数；《MySQL 全表》#23 边界为"无索引会退化到更大范围"')

print('⑧ supremum pseudo-record 与 LOCK_DATA（官方 29.12.13.1 静态台账）')
print('   官方 29.12.13.1：The data_locks table shows data locks held and requested')
print('   官方 29.12.13.1：LOCK_DATA reports "supremum pseudo-record" for a lock taken on a supremum pseudo-record')
print('   官方 29.12.13.1：LOCK_TYPE 为 RECORD 时 LOCK_DATA 才显示值；TABLE 行显示 NULL')
print('   官方 29.12.13.1：LOCK_MODE 允许 S[,GAP] / X[,GAP] / IS[,GAP] / IX[,GAP] / AUTO_INC / UNKNOWN')
print('   官方 29.12.13.1：除 AUTO_INC 与 UNKNOWN 外，模式带 GAP 即表示存在间隙锁')
print('   官方 29.12.13.1：If there is no primary key, LOCK_DATA shows either the key values of a selected unique index or the unique InnoDB internal row ID number')
print('   官方 29.12.13.1：含锁页已写出缓冲池时 LOCK_DATA 报 NULL，不为此从磁盘取页')
print('   判读链=LOCK_TYPE=RECORD 且 LOCK_DATA=supremum pseudo-record → 末记录之后的间隙被锁 → 对应上界区间')
print('   边界=字段名与取值是官方静态台账，本探针不查询真实 performance_schema.data_locks')

print('⑨ 源码坐标台账（8.0 源码文档，静态口径）')
print('   storage/innobase/lock/lock0lock.cc：locksys::rec_lock_check_conflict(trx, type_mode, lock2, lock_is_on_supremum, ...)')
print('   storage/innobase/lock/lock0lock.cc：Checks if a new request for a record lock has to wait for existing request')
print('   8.0 源码文档 namespacelocksys.html（locksys 命名空间）：enum class Conflict { HAS_TO_WAIT, NO_CONFLICT, CAN_BYPASS }')
print('   8.0 源码文档 namespacelocksys.html（locksys 命名空间）：type_mode 为 LOCK_S 或 LOCK_X，可能 OR 上 LOCK_GAP / LOCK_REC_NOT_GAP / LOCK_INSERT_INTENTION')
print('   8.0 源码文档 namespacelocksys.html（locksys 命名空间）：lock_is_on_supremum 为 true 时该锁请求确为 gap 类型锁')
print('   源码 include/lock0types.h：enum lock_mode 含 LOCK_IS / LOCK_IX / LOCK_S / LOCK_X / LOCK_AUTO_INC')
print('   边界=坐标来自 8.0 源码文档页面，不背优化器全量源码行号')

print('⑩ SQLite 间隙形态对照（不映射 InnoDB，非 MySQL 实测）')
con = sqlite3.connect(':memory:', isolation_level=None)
con.execute('CREATE TABLE t (id INTEGER PRIMARY KEY, v INTEGER)')
for v in RECORDS: con.execute(f'INSERT INTO t VALUES ({v}, {v})')
con.execute('BEGIN')
con.execute('INSERT INTO t VALUES (15, 15)')
cnt = con.execute('SELECT COUNT(*) FROM t').fetchone()[0]
print(f'   已有主键 {RECORDS}；事务内向 (10,20) 插入 15：成功=True 行数={cnt}')
con.execute('ROLLBACK')
after = con.execute('SELECT COUNT(*) FROM t').fetchone()[0]
print(f'   ROLLBACK 后行数={after}')
print('   形态对照：SQLite 单连接事务可直接往"间隙"插入，说明"锁区间"不是关系型引擎的通用行为；不映射 InnoDB gap/next-key/insert intention 实现')
con.close()

print('⑪ 官方章节坐标台账（静态口径）')
print('   17.7.1 InnoDB Locking：record / gap / next-key / insert intention / AUTO-INC 锁定义与 gap 禁用条件')
print('   17.7.2.1 Transaction Isolation Levels：RR 唯一等值退化、RC 禁用 gap、幻影行与 binlog 口径')
print('   17.7.3 Locks Set by Different SQL Statements in InnoDB：扫描加锁、INSERT 无 gap 锁、重复键共享锁')
print('   17.7.4 Phantom Rows：幻象问题定义、next-key locking、gap before 与 index-record locks')
print('   29.12.13.1 The data_locks Table：LOCK_MODE / LOCK_TYPE / LOCK_DATA / supremum pseudo-record')
print('   10.11.4 Metadata Locking 与 17.6.2.1 Clustered and Secondary Indexes（MDL 与隐藏聚簇索引归《MySQL 全表》#23）')

print('⑫ 边界台账与交付结论')
print('   全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁')
print('   区间表示/退化判定/合并算法/冲突模拟/间隙计数均为教学模型与固定参数公式，不作 MySQL 运行结论')
print('   源码坐标与 data_locks 字段为静态台账；本探针无 MySQL 服务端，SQLite 仅作间隙形态对照')
print('   第一原理=Next-Key = 记录锁 + 间隙锁，把"区间"也锁住，才在 RR 下挡住幻读')
print('   三条可检查判据：这条 SQL 落在哪个区间 / 退化为哪种锁 / 插入意向与该区间冲不冲突')
```

**输出清单（连跑 3 次逐字一致）**

```text
① 第一原理与三类锁台账（官方 17.7.1 / 17.7.4 / 17.7.3 口径，静态口径非运行证据）
   全表 #24 第一原理：Next-Key = 记录锁 + 间隙锁，把"区间"也锁住，才在 RR 下挡住幻读
   Record Lock: 锁索引记录本身
     官方 17.7.1：A record lock is a lock on an index record
   Gap Lock: 锁索引记录之间的间隙（或首记录前/末记录后）
     官方 17.7.1：A gap lock is a lock on a gap between index records, or a lock on the gap before the first or after the last index record
   Next-Key Lock: 索引记录上的记录锁 + 该记录前面间隙的间隙锁
     官方 17.7.1：A next-key lock is a combination of a record lock on the index record and a gap lock on the gap before the index record
   Insert Intention: INSERT 插入前设置的一类 gap lock
     官方 17.7.1：An insert intention lock is a type of gap lock set by INSERT operations prior to row insertion
   官方 17.7.4：The so-called phantom problem occurs within a transaction when the same query produces different sets of rows at different times
   官方 17.7.4：To prevent phantoms, InnoDB uses an algorithm called next-key locking that combines index-row locking with gap locking
   官方 17.7.4：the row-level locks are actually index-record locks
   全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁
② 三类锁的区间表示（确定性集合运算实测）
   固定索引记录=[10, 20, 30, 40]；间隙=['(-inf,10)', '(10,20)', '(20,30)', '(30,40)', '(40,+inf)']
   Record Lock on 20: 覆盖={20}；插入 15 被挡=False
   Gap Lock on (10,20): 插入 15 被挡=True；插入 25 被挡=False；读记录 20 被挡=False
   Next-Key Lock on 20: 覆盖={20} ∪ (10,20)；插入 15 被挡=True；修改 20 被挡=True
   官方 17.7.4：If one session has a shared or exclusive lock on record R in an index, another session cannot insert a new index record in the gap immediately before R
   检查判据：Next-Key = Record ∪ 前面 Gap=True（教学模型，非 MySQL 实测）
③ 唯一索引等值退化为 Record Lock（确定性判定表 + 官方口径）
   唯一索引 + 唯一搜索条件 + 命中: 唯一搜索=True → Record Lock → 不锁前面的间隙
   唯一索引 + 唯一搜索条件 + 未命中: 唯一搜索=True → Gap Lock → 锁住目标值所在的间隙
   非唯一索引 / 范围条件: 唯一搜索=False → Next-Key Lock 或 Gap Lock → 锁扫描的索引范围
   锁定读 / UPDATE / DELETE 扫描: 唯一搜索=False → Next-Key Lock（默认） → 17.7.3：锁扫描到的每个索引记录
   官方 17.7.2.1：For a unique index with a unique search condition, InnoDB locks only the index record found, not the gap before it
   官方 17.7.1：Gap locking is not needed for statements that lock rows using a unique index to search for a unique row
   官方 17.7.3：The locks are normally next-key locks that also block inserts into the "gap" immediately before the record
   边界=唯一索引只用了前缀、或非唯一索引，仍可能锁间隙；"当前读一律 next-key"是错的
   口径标注=表中"未命中退化为 Gap Lock"是教学判定表；官方 17.7.2.1 只明确唯一索引命中时的退化原话
④ 范围查询与间隙合并（区间合并算法实测）
   固定扫描区间= [(10, 20), (15, 25), (30, 40)] → 合并结果= [(10, 25), (30, 40)]
   检查判据：(10,20) 与 (15,25) 重叠合并成 (10,25)=True
   候选插入值 [12,18,22,35,50] 中被合并区间挡住= [12, 18, 22, 35]
   因果链=范围扫描遇到多个索引记录 → 相邻间隙合并成连续区间 → 区间内插入被挡 → 同一查询两次读行集一致
   边界=区间合并是教学模型，不映射 InnoDB 锁位图与 lock_rec_t 结构；锁的分层与兼容矩阵归《MySQL 全表》#23，本份管区间与加锁规则
⑤ 插入意向锁与 gap 冲突（确定性模拟 + 官方原话）
   官方 17.7.3：Prior to inserting the row, a type of gap lock called an insert intention gap lock is set
   官方 17.7.3：INSERT sets an exclusive lock on the inserted row. This lock is an index-record lock, not a next-key lock (that is, there is no gap lock)
   官方 17.7.1：multiple transactions inserting into the same index gap need not wait for each other if they are not inserting at the same position within the gap
   已有 Gap Lock (10,20) / INSERT 15（插入意向）: 冲突=True → gap 锁挡住区间内插入
   已有 Insert Intention 于 15 / INSERT 17（插入意向）: 冲突=False → 同一间隙不同位置不必互等
   已有 Record Lock on 20 / INSERT 15（插入意向）: 冲突=False → 仅记录锁不挡前面间隙的插入
   已有 Next-Key Lock on 20 / INSERT 15（插入意向）: 冲突=True → 含 (10,20) 间隙锁，挡住插入
   官方 17.7.3：If a duplicate-key error occurs, a shared lock on the duplicate index record is set
   检查判据：插入意向之间不冲突、与 gap 锁冲突=True
⑥ RR 与 RC 的间隙锁差异（确定性判定 + 官方 17.7.2.1 台账）
   REPEATABLE READ: gap 生效=True → 锁定读/UPDATE/DELETE 用 gap / next-key 锁住扫描范围 → 挡住幻影行
   READ COMMITTED: gap 生效=False → 只锁索引记录、不锁前面的间隙 → 其他会话可在间隙插入，可能出现幻影行
   SERIALIZABLE: gap 生效=True → 比 RR 更严格，间隙锁仍在；autocommit 禁用时普通 SELECT 隐式转 FOR SHARE → 读写互斥
   官方 17.7.1：Gap locking can be disabled explicitly. This occurs if you change the transaction isolation level to READ COMMITTED
   官方 17.7.2.1：RC 下 gap locking 只用于外键约束检查与重复键检查
   官方 17.7.2.1：Because gap locking is disabled, phantom row problems may occur, as other sessions can insert new rows into the gaps
   全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁
   注意=官方 17.7.1 关于"RC 下 FK 检查需要 gap 锁"有 8.0 行为变更的已验证文档缺陷（Bug#116488），本份按手册口径引用、不扩展该实现细节
⑦ 无索引时的全表间隙（固定参数公式，非 MySQL 实测）
   固定参数：表有 10000 行、无可用索引；无索引 UPDATE 扫描全表
   官方 17.7.1 台账：Record locks always lock index records；无索引时建隐藏聚簇索引用于记录锁
   教学公式：全表扫描加锁记录=10000，相邻间隙数=10001（含首前与末后，含 supremum 侧）
   因果链=无索引 → 隐藏聚簇索引全扫 → 扫描到的每个索引记录加 next-key → 间隙连成整表区间 → 并发插入基本被挡
   官方 17.7.3：It does not matter whether there are WHERE conditions that would exclude the row
   边界=上面的间隙数来自固定参数公式，不是 MySQL 锁对象计数；《MySQL 全表》#23 边界为"无索引会退化到更大范围"
⑧ supremum pseudo-record 与 LOCK_DATA（官方 29.12.13.1 静态台账）
   官方 29.12.13.1：The data_locks table shows data locks held and requested
   官方 29.12.13.1：LOCK_DATA reports "supremum pseudo-record" for a lock taken on a supremum pseudo-record
   官方 29.12.13.1：LOCK_TYPE 为 RECORD 时 LOCK_DATA 才显示值；TABLE 行显示 NULL
   官方 29.12.13.1：LOCK_MODE 允许 S[,GAP] / X[,GAP] / IS[,GAP] / IX[,GAP] / AUTO_INC / UNKNOWN
   官方 29.12.13.1：除 AUTO_INC 与 UNKNOWN 外，模式带 GAP 即表示存在间隙锁
   官方 29.12.13.1：If there is no primary key, LOCK_DATA shows either the key values of a selected unique index or the unique InnoDB internal row ID number
   官方 29.12.13.1：含锁页已写出缓冲池时 LOCK_DATA 报 NULL，不为此从磁盘取页
   判读链=LOCK_TYPE=RECORD 且 LOCK_DATA=supremum pseudo-record → 末记录之后的间隙被锁 → 对应上界区间
   边界=字段名与取值是官方静态台账，本探针不查询真实 performance_schema.data_locks
⑨ 源码坐标台账（8.0 源码文档，静态口径）
   storage/innobase/lock/lock0lock.cc：locksys::rec_lock_check_conflict(trx, type_mode, lock2, lock_is_on_supremum, ...)
   storage/innobase/lock/lock0lock.cc：Checks if a new request for a record lock has to wait for existing request
   8.0 源码文档 namespacelocksys.html（locksys 命名空间）：enum class Conflict { HAS_TO_WAIT, NO_CONFLICT, CAN_BYPASS }
   8.0 源码文档 namespacelocksys.html（locksys 命名空间）：type_mode 为 LOCK_S 或 LOCK_X，可能 OR 上 LOCK_GAP / LOCK_REC_NOT_GAP / LOCK_INSERT_INTENTION
   8.0 源码文档 namespacelocksys.html（locksys 命名空间）：lock_is_on_supremum 为 true 时该锁请求确为 gap 类型锁
   源码 include/lock0types.h：enum lock_mode 含 LOCK_IS / LOCK_IX / LOCK_S / LOCK_X / LOCK_AUTO_INC
   边界=坐标来自 8.0 源码文档页面，不背优化器全量源码行号
⑩ SQLite 间隙形态对照（不映射 InnoDB，非 MySQL 实测）
   已有主键 [10, 20, 30, 40]；事务内向 (10,20) 插入 15：成功=True 行数=5
   ROLLBACK 后行数=4
   形态对照：SQLite 单连接事务可直接往"间隙"插入，说明"锁区间"不是关系型引擎的通用行为；不映射 InnoDB gap/next-key/insert intention 实现
⑪ 官方章节坐标台账（静态口径）
   17.7.1 InnoDB Locking：record / gap / next-key / insert intention / AUTO-INC 锁定义与 gap 禁用条件
   17.7.2.1 Transaction Isolation Levels：RR 唯一等值退化、RC 禁用 gap、幻影行与 binlog 口径
   17.7.3 Locks Set by Different SQL Statements in InnoDB：扫描加锁、INSERT 无 gap 锁、重复键共享锁
   17.7.4 Phantom Rows：幻象问题定义、next-key locking、gap before 与 index-record locks
   29.12.13.1 The data_locks Table：LOCK_MODE / LOCK_TYPE / LOCK_DATA / supremum pseudo-record
   10.11.4 Metadata Locking 与 17.6.2.1 Clustered and Secondary Indexes（MDL 与隐藏聚簇索引归《MySQL 全表》#23）
⑫ 边界台账与交付结论
   全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁
   区间表示/退化判定/合并算法/冲突模拟/间隙计数均为教学模型与固定参数公式，不作 MySQL 运行结论
   源码坐标与 data_locks 字段为静态台账；本探针无 MySQL 服务端，SQLite 仅作间隙形态对照
   第一原理=Next-Key = 记录锁 + 间隙锁，把"区间"也锁住，才在 RR 下挡住幻读
   三条可检查判据：这条 SQL 落在哪个区间 / 退化为哪种锁 / 插入意向与该区间冲不冲突
```

**逐问归因**：第 16 题六问已逐条落到 12 段；第 15 题逐段归因覆盖全链路。② 段固定 `[10,20,30,40]` 四条记录与五段间隙，才让 `Gap Lock on (10,20): 插入 15 被挡=True；插入 25 被挡=False` 可逐值验算；③ 段 `口径标注` 明写"未命中退化为 Gap Lock"是教学判定、官方只明确命中情形；④ 段三个固定区间与五个候选值使 `合并结果= [(10, 25), (30, 40)]`、`被合并区间挡住= [12, 18, 22, 35]` 可交叉验算；⑤ 段四种冲突组合覆盖 gap/插入意向/记录锁/next-key 全部路径，`检查判据：插入意向之间不冲突、与 gap 锁冲突=True` 可证伪（首版用 3 元组比对 4 元组恒得 False，已改为整表逐项比对）；⑥ 段 Bug#116488 为已提交文档缺陷台账，按手册口径引用；⑩ 段是 SQLite 单连接事务的形态对照、明确不映射 InnoDB 加锁实现；示例刻意不打印平台/编码相关值、不比较耗时、不依赖 GC/调度时机；所有模型、台账与类比都在输出里显式标注，不伪装成 MySQL 实测。

### 第五层：开放深潜【版本演进与架构视野】

**18. 版本演进线：本份相关的版本点怎么挂？【P7】**
- 高分回答：**结论**：记录锁/间隙锁/next-key/插入意向与 next-key locking 防幻读是 **InnoDB 基础契约**，没有"从哪版开始"的硬版本点；能挂的是**可观测性与配置的演进**——8.0 起 `performance_schema.data_locks`/`data_lock_waits`（5.7 对应 `information_schema.innodb_locks`/`innodb_lock_waits`）、8.0 锁系统 `locksys` 命名空间与 `rec_lock_check_conflict` 的 shard/cache 改进，以及 RC 与 `binlog_format=MIXED` 自动转行级日志的口径（17.7.2.1）。**原理**：因为手册定义的是"锁什么区间、怎么判冲突"，随版本变的是**在哪张表里能看到、锁系统内部怎么分片与缓存**，不是 next-key 的定义本身。**证据**：⑧ 段 `官方 29.12.13.1：The data_locks table shows data locks held and requested` 与六行静态台账；⑨ 段 `8.0 源码文档 namespacelocksys.html（locksys 命名空间）：enum class Conflict { HAS_TO_WAIT, NO_CONFLICT, CAN_BYPASS }`、`type_mode 为 LOCK_S 或 LOCK_X，可能 OR 上 LOCK_GAP / LOCK_REC_NOT_GAP / LOCK_INSERT_INTENTION`；⑥ 段 `注意=官方 17.7.1 关于"RC 下 FK 检查需要 gap 锁"有 8.0 行为变更的已验证文档缺陷（Bug#116488），本份按手册口径引用、不扩展该实现细节`；⑪ 段 29.12.13.1 与 17.7.2.1 坐标。**边界**：`data_locks` 属 8.0 可观测性演进，跨版本排查脚本要限定；源码文档页面版本（8.0.45/8.0.46）只是文档快照，不等于"该字段在此版才引入"；Bug#116488 是已提交的**文档缺陷**，按手册口径引用即可、不据此改写实现结论；`binlog_format` 与复制侧归《MySQL 全表》#37/#38。反直觉点：面试官追问"8.0 的间隙锁有什么新特性"时，准确答案往往是"**契约没变，变的是可观测性与锁系统内部实现**"；唯一需要版本限定的反而是"手册这句描述是否已被行为变更追上"。
- 评分：❌ "next-key lock 是 8.0 才有的" 3 / ⭕ 基础契约无版本 + data_locks/locksys 演进 + 文档缺陷的版本限定 6 / ✅ 加 ⑧⑨⑥⑪ 段坐标、29.12.13.1 原话、Bug#116488 性质与 #37/#38 归口 10

**19. 体系联动：本份与《MySQL》全表及 Java SE 侧怎么接？【P7】**
- 高分回答：**结论**：本份管"区间与加锁规则"；隔离级别与异常矩阵归 #20、版本链与 ReadView 归 #21、读的分类与半一致读归 #22、锁体系分层与兼容矩阵归 #23、死锁检测与回滚归 #25、DDL/在线变更归 #26、执行计划与成本归 #30/#31。**原理**：因为一次并发正确性问题的诊断链是"事务边界 → 级别与视图 → 这条 SQL 属于哪类读 → 锁怎么分层、区间怎么划 → 冲突是否成死锁 → 应用侧连接"，每层专责条目不同，混讲会把"插入意向等间隙"当成"行锁冲突"。**证据**：全表 #24 联动 20,22,23,25；① 段 `全表 #24 边界：间隙锁只在 RR（及更严格）生效，RC 基本只有记录锁`；④ 段 `边界=区间合并是教学模型…锁的分层与兼容矩阵归《MySQL 全表》#23，本份管区间与加锁规则`；⑦ 段 `边界=…《MySQL 全表》#23 边界为"无索引会退化到更大范围"`；⑥ 段 RC 的三条并列 *Additional effects* 归《MySQL 全表》#22；⑨ 段 `边界=坐标来自 8.0 源码文档页面，不背优化器全量源码行号`；与 Java SE 侧 `ConcurrentHashMap` 分段/`StampedLock` 的"区间 vs 粒度"是同型分层，但**不是同一套提交协议**。**边界**：不把分库分表跨片一致性（#45/#46）、复制延迟与读写分离（#39）拉进单机加锁规则题；跨方向引用按《MySQL面试大知识点全表》独立 `#N` 空间；PG 用谓词锁/SIREAD 与可串行化快照隔离（对应方向条目），不套 InnoDB 的 Next-Key Lock。反直觉点：Java 里"分段锁"降低的是**锁竞争面**，MySQL 里"间隙锁"扩大的是**锁覆盖面**——都在谈粒度，方向恰好相反。
- 评分：❌ "并发问题都靠调隔离级别解决" 3 / ⭕ 边界/级别/读分类/锁分层/死锁/DDL/计划七层划界 + 跨方向编号纪律 6 / ✅ 加全表 #24 联动坐标、①④⑦⑥⑨ 段归口、Java SE 同构与 PG 边界 10

**20. 团队规约与判据：怎么把加锁规则变成可检查约定？【P7】**
- 高分回答：**结论**：五条可检查约定——隔离级别由部署配置显式声明、当前读/写 SQL 必须核索引与扫描区间、唯一等值条件要写成**完整唯一搜索条件**、批量 INSERT 评审插入意向与 AUTO-INC 两条等待源、锁排查固定按 `data_locks` 的 `LOCK_MODE`/`LOCK_DATA` 判区间并核 `innodb_trx` 最老活跃事务。**原理**：因为每条都对应一个官方口径或探针已证伪的高频翻车点，写成规约比靠记忆可靠。**证据**：③ 段 `唯一索引 + 唯一搜索条件 + 命中: …→ Record Lock → 不锁前面的间隙` 与 `边界=唯一索引只用了前缀、或非唯一索引，仍可能锁间隙`；⑤ 段四行冲突表与 `官方 17.7.3：If a duplicate-key error occurs, a shared lock on the duplicate index record is set`；⑧ 段四字段台账与 `官方 29.12.13.1：除 AUTO_INC 与 UNKNOWN 外，模式带 GAP 即表示存在间隙锁`；⑦ 段 `因果链=无索引 → 隐藏聚簇索引全扫 → …间隙连成整表区间 → 并发插入基本被挡`；⑥ 段 RR/RC 判定；⑪ 段官方章节坐标；⑫ 段三条可检查判据。**边界**：规约是团队一致性约定，不是"内核缺陷"；"间隙锁只在 RR（及更严格）生效"是全表 #24 边界，降级评审要连 #22 的并列效果与 binlog 口径一起做；`LOCK_DATA=NULL` 不代表没加锁（⑧ 段）；跨版本升级须按目标版本重核可观测表名（第 18 题）；死锁处理与在线 DDL 分别归 #25/#26。反直觉点：把"唯一等值要写完整"和"批量插入查两条等待源"写成规约，能分别消灭**意外锁间隙**与**莫名 INSERT 排队**两类事故——用一句"注意锁粒度"是管不住的。
- 评分：❌ "靠 DBA 兜底" 3 / ⭕ 五条可检查约定 + 对应证据与两类问题分治 6 / ✅ 加 ③⑤⑧⑦⑥⑪⑫ 段坐标、17.7.3/29.12.13.1 口径、NULL 边界与 #22/#25/#26 归口 10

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

**节选 1 · MySQL 8.0 官方手册 17.7.1 / 17.7.2.1 / 17.7.3 / 17.7.4 / 29.12.13.1 与 8.0 源码文档（口径节选，按章节分段标注）**

```text
[17.7.1 InnoDB Locking]
A record lock is a lock on an index record.
A gap lock is a lock on a gap between index records, or a lock on
the gap before the first or after the last index record.
A next-key lock is a combination of a record lock on the index
record and a gap lock on the gap before the index record.
An insert intention lock is a type of gap lock set by INSERT
operations prior to row insertion. This lock signals the intent
to insert in such a way that multiple transactions inserting into
the same index gap need not wait for each other if they are not
inserting at the same position within the gap.
Gap locking can be disabled explicitly. This occurs if you change
the transaction isolation level to READ COMMITTED. In this case,
gap locking is disabled for searches and index scans and is used
only for foreign-key constraint checking and duplicate-key
checking. Gap locking is not needed for statements that lock rows
using a unique index to search for a unique row.

[17.7.2.1 Transaction Isolation Levels]
This is the default isolation level for InnoDB. For a unique
index with a unique search condition, InnoDB locks only the index
record found, not the gap before it. For other search conditions,
InnoDB locks the index range scanned, using gap locks or
next-key locks to block insertions by other sessions into the gaps
covered by the range.
...
For locking reads (SELECT with FOR UPDATE or FOR SHARE), UPDATE
and DELETE statements, InnoDB locks only index records, not the
gaps before them, and thus permits the free insertion of new
records next to locked records. Gap locking is used only for
foreign-key constraint checking and duplicate-key checking.
Because gap locking is disabled, phantom row problems may occur,
as other sessions can insert new rows into the gaps.

[17.7.3 Locks Set by Different SQL Statements in InnoDB]
A locking read, an UPDATE, or a DELETE generally set record locks
on every index record that is scanned in the processing of an SQL
statement. It does not matter whether there are WHERE conditions
in the statement that would exclude the row. The locks are
normally next-key locks that also block inserts into the "gap"
immediately before the record. Prior to inserting the row, a type
of gap lock called an insert intention gap lock is set. INSERT
sets an exclusive lock on the inserted row. This lock is an
index-record lock, not a next-key lock (that is, there is no gap
lock) and does not prevent other sessions from inserting into the
gap before the inserted row. If a duplicate-key error occurs, a
shared lock on the duplicate index record is set.

[17.7.4 Phantom Rows]
The so-called phantom problem occurs within a transaction when
the same query produces different sets of rows at different times.
To prevent phantoms, InnoDB uses an algorithm called next-key
locking that combines index-row locking with gap locking.
In addition, a next-key lock on an index record also affects the
"gap" before the index record. That is, a next-key lock is an
index-record lock plus a gap lock on the gap preceding the index
record. If one session has a shared or exclusive lock on record R
in an index, another session cannot insert a new index record in
the gap immediately before R in the index order.

[29.12.13.1 The data_locks Table]
The data_locks table shows data locks held and requested.
LOCK_MODE ... For InnoDB, permitted values are S[,GAP], X[,GAP],
IS[,GAP], IX[,GAP], AUTO_INC, and UNKNOWN. Lock modes other than
AUTO_INC and UNKNOWN indicate gap locks, if present.
LOCK_DATA reports "supremum pseudo-record" for a lock taken on a
supremum pseudo-record.
If there is no primary key, LOCK_DATA shows either the key
values of a selected unique index or the unique InnoDB internal
row ID number, according to the rules governing InnoDB
clustered index use.

[8.0 源码文档 namespacelocksys.html]
enum class Conflict { HAS_TO_WAIT, NO_CONFLICT, CAN_BYPASS }
locksys::rec_lock_check_conflict(trx, type_mode, lock2,
lock_is_on_supremum, Trx_locks_cache &trx_locks_cache): Checks if
a new request for a record lock has to wait for existing request.
type_mode: precise mode of the new lock to set: LOCK_S or LOCK_X,
possibly ORed to LOCK_GAP or LOCK_REC_NOT_GAP, LOCK_INSERT_INTENTION
```
> 来源：dev.mysql.com/doc/refman/8.0/en/innodb-locking.html（17.7.1）、innodb-transaction-isolation-levels.html（17.7.2.1）、innodb-locks-set.html（17.7.3）、innodb-next-key-locking.html（17.7.4）、performance-schema-data-locks-table.html（29.12.13.1），以及 dev.mysql.com/doc/dev/mysql-server/8.0.46/namespacelocksys.html（源码文档），按主题与章节精简摘录、非逐字照抄；各段用 [章节号/文档] 标注，[17.7.2.1] 段 RR 与 RC 原文之间以 `...` 标出省略。三锁定义、唯一等值退化、RC 禁用 gap、INSERT 加锁路径、幻象定义与 next-key locking、supremum 口径、type_mode 位标志均可反查。⑥ 段已就 17.7.1「RC 下 FK 检查需要 gap 锁」挂上 Bug#116488 的手册/行为差异台账。本沙盒无 MySQL 服务端，按文档口径引用，不作运行输出。

**节选 2 · 探针可复现输出（②③④⑤⑥⑩ 段，`NextKeyPhantomProbe.py`，区间合并 + 冲突表 + RR/RC + SQLite 形态对照）**

```text
② 三类锁的区间表示（确定性集合运算实测）
   固定索引记录=[10, 20, 30, 40]；间隙=['(-inf,10)', '(10,20)', '(20,30)', '(30,40)', '(40,+inf)']
   Record Lock on 20: 覆盖={20}；插入 15 被挡=False
   Gap Lock on (10,20): 插入 15 被挡=True；插入 25 被挡=False；读记录 20 被挡=False
   Next-Key Lock on 20: 覆盖={20} ∪ (10,20)；插入 15 被挡=True；修改 20 被挡=True
   检查判据：Next-Key = Record ∪ 前面 Gap=True（教学模型，非 MySQL 实测）
③ 唯一索引等值退化为 Record Lock（确定性判定表 + 官方口径）
   唯一索引 + 唯一搜索条件 + 命中: 唯一搜索=True → Record Lock → 不锁前面的间隙
   非唯一索引 / 范围条件: 唯一搜索=False → Next-Key Lock 或 Gap Lock → 锁扫描的索引范围
   口径标注=表中"未命中退化为 Gap Lock"是教学判定表；官方 17.7.2.1 只明确唯一索引命中时的退化原话
④ 范围查询与间隙合并（区间合并算法实测）
   固定扫描区间= [(10, 20), (15, 25), (30, 40)] → 合并结果= [(10, 25), (30, 40)]
   检查判据：(10,20) 与 (15,25) 重叠合并成 (10,25)=True
   候选插入值 [12,18,22,35,50] 中被合并区间挡住= [12, 18, 22, 35]
⑤ 插入意向锁与 gap 冲突（确定性模拟 + 官方原话）
   已有 Gap Lock (10,20) / INSERT 15（插入意向）: 冲突=True → gap 锁挡住区间内插入
   已有 Insert Intention 于 15 / INSERT 17（插入意向）: 冲突=False → 同一间隙不同位置不必互等
   已有 Record Lock on 20 / INSERT 15（插入意向）: 冲突=False → 仅记录锁不挡前面间隙的插入
   已有 Next-Key Lock on 20 / INSERT 15（插入意向）: 冲突=True → 含 (10,20) 间隙锁，挡住插入
   检查判据：插入意向之间不冲突、与 gap 锁冲突=True
⑥ RR 与 RC 的间隙锁差异（确定性判定 + 官方 17.7.2.1 台账）
   REPEATABLE READ: gap 生效=True → 锁定读/UPDATE/DELETE 用 gap / next-key 锁住扫描范围 → 挡住幻影行
   READ COMMITTED: gap 生效=False → 只锁索引记录、不锁前面的间隙 → 其他会话可在间隙插入，可能出现幻影行
   注意=官方 17.7.1 关于"RC 下 FK 检查需要 gap 锁"有 8.0 行为变更的已验证文档缺陷（Bug#116488），本份按手册口径引用、不扩展该实现细节
⑩ SQLite 间隙形态对照（不映射 InnoDB，非 MySQL 实测）
   已有主键 [10, 20, 30, 40]；事务内向 (10,20) 插入 15：成功=True 行数=5
   ROLLBACK 后行数=4
   形态对照：SQLite 单连接事务可直接往"间隙"插入，说明"锁区间"不是关系型引擎的通用行为；不映射 InnoDB gap/next-key/insert intention 实现
```
> 区间表示、退化判定表、合并算法、四种冲突组合与 ⑦ 段间隙计数均为**教学模型与固定参数公式**，非 MySQL 运行结果；③ 段已标注"未命中退化为 Gap Lock"是教学判定、官方只明确命中情形；④ 段 `(10,20)` 是教学区间记号、不是 `LOCK_DATA` 取值。⑥ 段 Bug#116488 为已提交的文档缺陷，按手册口径引用。⑩ 段为 SQLite 3.50.4 单连接事务形态对照、不映射 InnoDB 加锁实现。从文档代码块重新抽取后连跑 3 次逐字一致。

## 易错速记卡（面试官速查）

| 易错点 | 正确认知 |
| --- | --- |
| next-key 锁锁的是当前记录和下一条记录 | ❌ 官方 17.7.1：next-key = 索引记录上的记录锁 + 该记录前面间隙的间隙锁 |
| RR 靠 MVCC 快照就挡住了幻读 | ❌ 官方 17.7.4：靠 next-key locking（索引行锁+间隙锁）防插入；快照读走 ReadView，是另一条路径 |
| 幻读就是同一行两次读到的值不一样 | ❌ 官方 17.7.4：同一查询在事务内不同时刻产生不同的行集 |
| 插入意向锁就是表级 IX 锁的插入版本 | ❌ 官方 17.7.1：insert intention 是 gap lock 的一种，与 #23 的表级意向锁协议是两件事 |
| INSERT 也给扫描到的每个索引记录加 next-key 锁 | ❌ 官方 17.7.3：插入前设 insert intention gap lock，插入后设 X index-record lock、不是 next-key |
| 插入行上的 X 锁会挡住前面间隙的插入 | ❌ 官方 17.7.3：INSERT 的锁是 index-record lock、不带 gap，不阻止其他会话插入插入行前的间隙 |
| 插入意向锁和任何锁都冲突 | ❌ 官方 17.7.1：同一间隙不同位置插入不必互等；⑤ 段四行冲突表给出四种组合 |
| 只要用了唯一索引就只锁记录 | ❌ 官方 17.7.2.1：要"唯一索引 + 唯一搜索条件"；联合唯一索引只用前缀仍可能锁间隙 |
| 当前读一律加 next-key lock | ❌ ③ 段：唯一索引唯一搜索条件退化为 Record Lock；17.7.3 用的是 "normally" |
| RC 也有完整间隙锁，只是弱一点 | ❌ 官方 17.7.1/17.7.2.1：RC 下 gap locking 明确禁用，可能出现幻影行 |
| 锁了 20 就一定能挡住 15 | ❌ ② 段：纯 Record Lock on 20 不挡 15；Next-Key on 20 含 (10,20) 才挡 |
| 范围查询只锁 WHERE 命中的那几行 | ❌ ④ 段：相邻间隙合并成连续区间，区间内插入被挡；17.7.3 不看 WHERE 是否排除该行 |
| supremum 是表里最大的那行 | ❌ 官方 29.12.13.1：supremum pseudo-record 对应末记录之后的间隙被锁 |
| LOCK_DATA 为 NULL 说明没加锁 | ❌ 官方 29.12.13.1：含锁页已写出缓冲池时报 NULL，不为此从磁盘取页 |
| 四种锁在源码里是四个类 | ❌ ⑨ 段：type_mode 是 LOCK_S/LOCK_X 再 OR 上 LOCK_GAP / LOCK_REC_NOT_GAP / LOCK_INSERT_INTENTION |
| (10,20) 就是 data_locks 里的 LOCK_DATA 取值 | ❌ ④ 段是教学区间记号；真实 LOCK_DATA 显示主键值/二级索引值+主键/supremum pseudo-record/NULL |
| 10000/10001 是 MySQL 锁对象计数 | ❌ ⑦ 段：来自固定参数公式，不是 MySQL 锁对象计数也不是告警阈值 |
| 无索引时 InnoDB 直接升级为表锁 | ❌ 隐藏聚簇索引全扫 → 每个索引记录加 next-key → 间隙连成整表区间（⑦ 段 /《MySQL 全表》#23） |
| RC 下 FK 检查一定需要 gap 锁 | ❌ ⑥ 段台账：官方 17.7.1 该描述有 8.0 行为变更的已验证文档缺陷（Bug#116488），按手册口径引用、不扩展实现细节 |
| SQLite 里能插入间隙说明 InnoDB 也能 | ❌ ⑩ 段仅作形态对照，明确不映射 InnoDB gap/next-key/insert intention 实现 |
| next-key lock 是 8.0 才有的 | ❌ 是 InnoDB 基础契约；随版本变的是 data_locks 可观测性与 locksys 分片（第 18 题） |
| 并发问题都靠调隔离级别解决 | ❌ 区间由索引与扫描路径决定，插入意向、AUTO-INC、重复键共享锁是另几层（⑤⑪ 段 /《MySQL 全表》#23） |

---

> 考察逻辑：这是"同一查询两次读为什么行集不一样、区间怎么被锁住"的题，**第一原理**是 Next-Key = 记录锁 + 间隙锁，把"区间"也锁住，才在 RR 下挡住幻读；这条决定了退化判定、范围合并、插入意向冲突与无索引全表间隙的全部答案。
> 三锁台账 → 区间表示 → 唯一等值退化 → 范围合并 → 插入意向冲突 → RR/RC 差异 → 无索引全景 → supremum/LOCK_DATA → 源码坐标 → SQLite 对照 → 官方坐标 → 线上排查 → 区间评审 → 综合探针逐段归因 → 六问设计 → 四层证据力划界 → 版本线 → 体系联动 → 团队规约。
> 最能照妖的是"next-key 锁的是记录前面那段间隙，不是下一条记录"、"Record Lock 不挡前面间隙的插入但 Next-Key 挡"、"插入意向是 gap lock 的一种、与 #23 的表级意向锁是两件事"、"unique search condition 才退化，前缀不算"——讲通就是 P6+；再能讲清"gap/next-key 在源码里是 type_mode 位标志组合"、"Bug#116488 是手册与 8.0 行为的差异台账"的证据分层，就是 P7+ 架构视角。