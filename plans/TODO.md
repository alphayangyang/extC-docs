# 待做（唯一清单）

> 状态：**待做清单** —— 全仓库唯一的待做入口。最后核对 2026-11-23。

挂着没定的决定与已知风险在 [PENDING](PENDING.md)：那页只写要你定什么，不排期；定了搬回本页或直接做掉。

**规则**：条目做完就搬进 `guide/` 或 `reference/` 的对应页（或者舍弃）；砍掉就**直接删掉**，不留"已取消"。
**本页不留"已解决"** —— 做完的条目要么搬进 `guide/` 或 `reference/`，要么删掉；本页只写还没做的事。

写条目时讲清**要什么行为**，不要写"改哪个文件"——文件名会变。机制细节只在
[`RECLAMATION.md`](../design/RECLAMATION.md)。

## 计数层（推迟，用户决定 2026-11-05）

删掉计数档会影响事件档（`EXTC_RC_SWEEPFREE=1`）与"编译器自判无环 ⇒ 开计数 + 不扫"两条路径，以及
`tests/reclaim-acyclic` 与论文 acyclic 叙述。删法与验证判据见 `TRIM.md` 的"计数层"一节；净删
103 行，生成 C 逐字节不变。

## 已排定顺序

- **值级 comptime**：设计见 [COMPTIME.md](../design/COMPTIME.md)；A3 常量求值器与 C1–C4（标注与边界、构建期求值、
  常量回填、结果缓存、大块数据侧文件、构建期 I/O 记账与运行期守卫、发布目录 `--bundle`、手册章节与判据闸门）已完成。
  未覆盖：判据 2 的 `f(match …)` 与判据 7 的写构建目录内部不可达。类型级 comptime 单独立项（v0.5）。
- **语法糖**（用户指定先做，并行往后放）：`f"…"` 的格式说明符、`if let` / `while let`、
  `?` 覆盖语句值位置、相邻循环融合都已搬进 `guide/` 或 `reference/`；下一批候选见 `CONCISENESS.md`（第 1 层 A/B
  残项、第 2 层跨 `par` 融合与 `ndview` 归约）。
- **`view<T>` 改名**：把 `slice<T>` 改名成 `view<T>`，"slice" 留给切片操作。纯机械改动，单独一次做完。
- **checked 原语 + trap 统计**：先给切片索引、整数窄化、除法、移位补上"可检查"的版本（纯标准库新增，
  不动语言），再把"有多少 trap 是输入相关、本来可以恢复的"变成一个数字 —— 那个数字决定隐式传播要覆盖什么。
- **`mut` 权限挂根的判据**：方向已定（权限挂在根上，就地写 `mut`，由编译器查根是否可变），
  但**先要判据**：造一批"把只读根洗白成可写视图"的攻击形状（经过字段、局部拷贝、结构体字面量、
  deref 拷贝、函数返回、容器、协程），能红才实现。**没有红判据不实现。**
- **堆的逐对象回收**：`std::heap` 的板现在只能整体归还。原型里已经验过"一次保留、按需提交、按尺寸类回收"
  的形态，把那部分搬进来（或做成第三种容器基座）。
- **区域回收**（机制见 [`RECLAMATION.md`](../design/RECLAMATION.md)）。
  目标：不可达但仍占着存储的对象要有界，且**界与循环轮数无关**；停顿只与被扫区域有关、与整个堆无关。
  四层机制（本地整片释放、提权、计数归零、区域清扫）在默认路径上。
  机制层的待做项、优先级与出处只在 [`RECLAMATION.md`](../design/RECLAMATION.md) 的「五、要做的」一节；
  真实业务形状（会话表、路由表、日志缓冲）的现状与复现见 [`bench/app/STALL.md`](../../extC_Compiler/bench/app/STALL.md)。
  本条目**只留行为目标**，不复制那份清单，免得两处各自漂。
- **真实业务形状上的单位成本**：`bench/app/` 三个场景的现状见
  [`bench/app/STALL.md`](../../extC_Compiler/bench/app/STALL.md)，成绩单 [`RESULTS.md`](../../extC_Compiler/bench/app/RESULTS.md)
  （2026-12-01 重出，`RUNS=15`，best of 15）。三个形状都**不执行任何回收指令**，生成的 C 里
  `extc_place_` / `extc_zone` / `extc_rc_` 计数都是 0 ⇒ 回收运行期不是它们的成本来源。三格现状：
  - 日志缓冲**已追平**：逐字节 `push` 走了 `@unchecked` 快路径（边界、空视图、`u8` 转换三项 per-byte 检查
    签掉，范围不变式写进 `stdlib/std/text/string.extc` 的注释），200k / 2M / 20M 三档对 C++ 0.96× / 1.02× / 1.06×、
    对 Go 0.91× / 1.00× / 1.02×；200k ops 的指令账从 176.6M 降到 119.6M（对 C++ 1.076×）。
  - 路由表**口径要重定义**：对 C++ 快 1.41× / 2.63× / 3.13×（B+ 树叶链 vs 红黑树指针追逐，这是同构对比）；
    对 Go 慢 1.77× / 2.22× / 2.42×，但 Go 用的不是同一棵树（hash map + 排序切片 + 二分），这一格不能当
    「同算法」读。要回答「路由表慢不慢」，先把 Go 侧换成有序结构、用同一把尺。
  - 会话表**剩一个待办**：小活跃集差 1.62× / 1.74×，1M 差 5.75×。差距一半是基准白送 C++ 的 locality
    （键连续 + identity hash；把访问序打乱后 C++ 慢 1.9×、extC 只动 4%），另一半在容器本体（`hashMap`
    三列 SoA，一次 `get` 触三条 cache line；指令 135 vs 79 每 op）。
  ⇒ 下一步的取舍：改 `hashMap` 的布局/探测（收益上限在会话表 1M 那一格），还是先把 `bench/app` 的路由口径补公平。

## 语言设计：还没定

- **大对象的值 / 句柄语义**（搁置中）：`string` 要不要改成不可变值语义加显式 `StringBuilder`；
  可变容器（`vector` / `hashMap`）要不要"共享必须显式"（`.clone()` / `.share()`）。
  这是当前**唯一**没定的设计母题。
- **免写 `std` 前缀**（搁置中）：要的行为是"标准库模块的限定名不用 `use` 也能写"
  （`io::cout`、`json::json`、`net::conn` 这类），只对 `std` 命名空间生效、`std::sys` 不参与，
  并留一个开关回到现状。现状是仓库里有 **1,421 行 `use std::…`（其中 `use std::io` 占 899）**
  （2026-11-13 实测：`grep -rh "^use std" --include=*.extc .`）；
  已有的替代：选择性导入（`use std::io::{cout, cerr, eprintln}`）、通配（`use std::io::*`）、
  模块别名、以及 `print`/`println` 本来就是编译器内建。判据要先立住三条：隐式与显式同时出现不冲突；
  开关关掉后行为逐字节回到现状；`std::sys` 的名字不会被隐式拉进作用域。用户 2026-11-28 决定先不做。
- **变参**（后推）：要的行为是"库函数也能像 `print` 那样收任意多个、类型各异的实参" ——
  `print`/`println` 是编译器内建（按名字识别、没有 `FuncDef`），库写不出同样的形状。
  四条路线：**同构变参** `fn sum(xs: i64...)`（调用点打包临时数组 + 视图，零运行时开销，约 250–400 行）；
  内核 bundle（`{tag, i64/f64/ptr}`，~2 ns/参）；`dyn Any` 打包（~28 ns/参）；编译期参数包单态化
  （零成本但需要类型级列表，工程量最大）。**先要定的不是机制而是用途**：编译期检查的格式串
  （`fmt("x={} y={}", a+b, c)`，槽数与类型编译期核对、标量零装箱）可能比通用异构变参更实用，
  也补上 f-string 槽只接受标识符的缺口。用户 2026-11-28「往后推不急」；更早的归档文档把 `...T` 判死
  （`va_list` 是运行期参数元数据），那条结论已经过时，不要它当依据。

## 缺陷与已知洞

- **打开计数比清扫贵一个数量级（计数路线的真正门槛）**：清扫侧只占总指令的 0–22%，而打开计数的代价是
  +100%~+455% —— 钱花在"地址→槽查表 + 旁路元数据读改写"。发射层特化救不了：把查找整段减掉后，
  计数价仍是清扫侧的 2.5–17 倍。⇒ 计数路线要成立，前提是**槽布局改动（计数进对象头）**，让单价降到
  个位条指令；即便到了那一步，也只有"清扫真的在跑"的形状会赢。先决定是否继续；证据、上界与逐形状数字见
  [`tests/reclaim-perf/TAXMAP.md`](../../extC_Compiler/tests/reclaim-perf/TAXMAP.md) 第 9 节。
- **AST 冻结施工单还剩 68 条**（`tools/ast-freeze-known-bad.txt` 的棘轮基线，只许变短）：解析器之外的
  代码仍在写 AST。

## 回收：量具与停顿

口径的**单一真源**是 [`RECLAMATION.md`](../design/RECLAMATION.md) 的「四.一」：`[step]` 桶的实际阈值、
低阈值诊断开关的可用区间、"p99"指哪一种。本节只留"要做什么"，不复制口径。

- **标记遍历的访存局部性**：`markStep` 的**指令占比很小，却占 L1 数据读缺失的将近一半**；同一个步预算下
  **每对象成本随堆增大数倍**。出处：[`archive/2026-10-15-locality.md`](../archive/2026-10-15-locality.md)
  （那份数字在预取之前）。**已经落地**：压栈与批量弹出的 `__builtin_prefetch`、攒批弹出。
  **还差**：按 slab 局部性排序遍历、把每对象要碰的几样（slab 头 / `occ` 位图 / 对象头 / 子字段）靠近或合并、
  **清扫预算按槽而不是按字**（现在一次清扫仍按 8 词批量，最小步可能 60–170 µs）。
  重新开工时先按现状重量，不要拿归档数字当基线。判据口径见 `RECLAMATION.md`「四.一」。
- **切片延迟的尾部：只剩 pacing 这一块。** 续扫路径已经有段墙钟预算（`EXTC_RC_SEG_DEADLINE_US`，
  每 512 词查一次，超了就把游标存进帧里、下一步接着扫），回收配额另有 `EXTC_RC_QUOTA_DEADLINE_US`
  ⇒ 大对象的续扫不再"一步扫完"。尾部归因也已做过（`../devlog/analysis/P1-STEP-TAIL.md`）：长尾主要是宿主
  机抢占与冷页缺页，不是回收工作量。**仍搁置**的是把标记弹出 / 清扫字循环的预算**全部**换成墙钟：
  起轮信用、窗口加力与阈值重算都按 `allocBytes` 记账，换时间预算会把 pacing 一起牵动。

- **真实 T2 应用仍是空白，分组证书按证据不启动**。实验目录 `experiments/t2-group/` 给了两条数与一条判断：
  手工建证一次、之后每检查点只读根槽与组边界，177 个检查点上的模型读是精确追踪的不到 2%，每组证摊到 59 个检查点后
  每点 139 读；但每个检查点重验一次就与精确追踪持平或更差，收益的前提是“一次建证、多次信任”。语料里 277 个 T2 程序
  几乎都是测试微形状，唯一的应用形程序（gomoku 4,460 行）落在 T0。⇒ 先找一个真的跑收集器的应用、量清它的组结构与
  组寿命；在那之前不做骨架冻结分析与自动分组。事件流只是应用语义图，栈本地与临时引用不在其中，结论范围也写在那里。
  分组证书的复用账后来补齐：同一张手工证书在真实轮里被标记 3–31 轮，按读模型全部回本，但这些组占对象级标记工作的九成九；
  证书仍是手写、组仍是规整形状，真实应用与编译器端推断都还没动。
  三档原型把这笔账算到墙钟上：接入组表与查找让总时间变成基线的 2.3–2.6 倍，跳过组内扫描只赚回 3–4%，
  四个配置全是亏的；标记弹栈从数万次降到个位数，但逐成员置位与被省掉的扫描同量级、逐对象查表更贵。
  ⇒ 继续推证书或自动推断没有意义，下一步是组级标记（一轮一个标志）或 slab 上“含组成员”位，把逐对象查表降掉；
  在那之前，真实 T2 应用与骨架冻结分析继续挂起。

## 回收：横评开放项

出处：[`bench/gc/v2/SPEC.md`](../../extC_Compiler/bench/gc/v2/SPEC.md)（形状规格与判据）、
[`bench/gc/v2/REPORT.md`](../../extC_Compiler/bench/gc/v2/REPORT.md)、停顿分布 [`bench/gc/v2/PAUSE.md`](../../extC_Compiler/bench/gc/v2/PAUSE.md)，
原始数据 `bench/gc/v2/matrix.tsv` 与 `bench/gc/v2/pause_v2.tsv`；数字与结论只在开发历史 [`README.md`](../devlog/changelog/README.md)。
本节只留待查项。

- **停顿分布有三格还没有统计意义**：四语言 × 四形状的直方与分位已在 `bench/gc/v2/PAUSE.md`
  （口径与 runner：`bench/gc/v2/pause/README.md`、`SPEC.md` 第 7 节），但这三格要放大规模或换数据源才有数：
  Go 的 `chase` 只留了个位数 STW 事件、Java 的 `cycleratio` 一次 GC 都没有（0 事件）、
  Node 的 `--trace-gc-nvp` 只有 100 µs 分辨率。
- **Java 的停顿形状只测了 SerialGC**：单核 ergonomics 落到 SerialGC，与生产上的 G1/ZGC 不是一回事；
  要另开一臂（`-XX:+UseG1GC` / `-XX:+UseZGC`，配 `-Xmx` 对齐内存预算）并把并发阶段与暂停分开报。

## 语言功能（已定案、未实现）

- **`slice` 收成纯借用（两阶段迁移）**：第一阶段已可用开关打开 —— `-Wowned-view` 在
  `var s: slice<u8> = new u8[64]` 处提示改用 `buf<T>` + `.view()`（默认关，语料有数百处）；
  第二阶段把整个语料的这个写法迁完、然后让它在没有 `buf<T>` 时变成错误，同时 `new T[n]` 在
  `slice` 注解下不再算拥有者。规模实测（`(let|var) x: [mut ]slice<…> = new …`，2026-11-13）：**345 处 / 149 个文件**
  （tests 188、bench 82、third_party 36、examples 20、stdlib 15、tools 3、根 1）；stdlib 那 15 处是 `io`/`fs`/
  `net` 的内部缓冲，先改成 `buf<T>` 风险最低的一批。
- **`array<T, N>` / `buf<T>` 与 const 泛型**（类型模型已定案，见 [`TYPE-MODEL.md`](../design/TYPE-MODEL.md) 「长度：两个世界（array<T, N> 与 buf<T>）」、「const 泛型（最小范围）」）：
  把"拥有存储的数组"从 `slice` 里分出来。要的行为：`[N]T` 归一成 `array<T, N>`（内联、静态长度），
  `new T[n]` 返回 `buf<T>`（拥有、运行时长度、`@noCopy` + 移动），`slice<T>` 只借；两者方法同名，
  转换只有 `arr[..]` / `b.view()` 与 `snapshot()` 两条显式通道。顺序：先 const 泛型
  （`<const N: i64>`、放开 `[N]T` 的元素类型必须是具体类型），再开 `impl array<T, N>`，
  最后才做 `new` 的返回值迁移（2026-11-13 实测：`(let|var) x: [mut ]slice<…>` 644 处、
  `slice<` 拼写 2,212 处，要逐个消费）。
  现状：`<const N: i64>` 与签名里的 `[N]T` 已落地（`N` 由调用点的数组长度推出、可在体内当整数用，
  判据 `tests/constgen`：`dot(v3, v2)` 报 `argument expects `[3]f64`, found `[2]f64``）；仍未做的是
  显式写成 `<3>`（今天只能靠推断，`3` 不是类型）、`N` 出现在 `struct` 字段或 `impl` 里、以及下面这些：
  `s = s + t` 走移动不再留旧存储。

- `owned`：让 `extern!` 能声明"返回的内存归调用者"。
- `@main` 注解（不再硬编码 `main`）。
- 通用并发（任务并行）：把 [`THREADS.md`](../design/THREADS.md) 的设计稿变成代码。
  用户模型一句话 —— **可变数据有唯一主人，能共享的只有只读**。用户写并发时不该出现
  「线程 / 锁 / 共享 / 原子」这些词。范围与判据在该页；施工顺序：
  · v1 词汇：`nursery`、`spawn`（表达式，类型 `task<T>`）、`task<T>::join`、`chan<T>`
    的 `withCap`/`send`/`recv`/`tryRecv`/`close`/`fd`、只读外借、每任务一个
    `coro::loop`、子任务 trap 传播；
  · v2 词汇：`shared<T>` 快照发布（写者发布、读者取快照）、`partitionedMap<K, V>` 分片容器
    （8 片 + `partOf` 路由，一片可以整张搬给任务）；
  · 先做的判据：R0–R8 九条负例、借用期安全、trap 传播、10,000 次 spawn/join 无泄漏、
    TSan 零报告、spawn+join < 100 µs、4 线程消息吞吐 > 1 M/s；
  · 不做：锁、原子、内存序、并行哈希表、工作窃取、任务池化、设备后端。
  · 进度：M1（语法 + 检查器）、M2（运行时地基：每任务一条 pthread、任务 arena 在 join 时并入
    父 home arena、trap 经 `extc_die` 钩子捕获）、M3（只读外借冻结记在实参的根绑定上、嵌套用栈
    恢复；地方表 / `dyn` 槽表 / 协程表按线程分开，任务里可以有自己的 `coro::loop`）、M4（通道
    运行期：互斥量 + 两个条件变量 + 环形队列 + eventfd，消息按值拷贝、接收即归还；六个通道方法
    都能发射）与 M5（`spawn { … }` 块形态：块收成私有顶层函数、捕获按值成为它的参数，因此九条
    规则原样复用；嵌套 nursery；trap 之后不取消，其余任务跑完再汇总）与 M6（并发门禁：
    `tests/threads` 进提交档与 CI；`gate-tsan` 把可运行线程用例（M8 后 21 个）放进 ThreadSanitizer
    构建要求零报告，并自带注入自测）完成。`nursery`/`spawn`/块形态/`join`/通道都能编译并真跑。
    M7（只读快照发布：`shared<T>` 写者发布整份 `slice<T>`、`snapshot<T>` 读者句柄带显式 `release`、
    元素守 R7；7 条用例，套件 41 项、TSan 18 例）与 M8（分片容器 `partitionedMap<K, V>`：8 片
    定长数组 + `partOf` 路由 + `takeShard`/`putShard` 搬家，在外借的片不在容器里；`@owning`
    让自包含值可以跨线程，通道 `send` 对拥有元素是移动、对 `@value` 元素是克隆；8 个 handler
    分工的并发用例把「通道 + 多 handler + 快照发布」补齐；套件 45 项、TSan 21 例）完成。
    判据里的两条性能下限与泄漏/确定性由 `bench/threads` 守着（不绑核跑会飘，所以不进提交档）：
    本机 1 个空任务的往返约 14 µs、4 个生产者各 25 万条的通道约 220 ms（4.6 M/s），两处都留着
    4 倍以上的余量；10,000 次 spawn/join 与 1,000,000 条消息之后 LSan 干净（峰值 RSS 约 5.9 MB）、
    20 次 stdout 逐字节相同。接着是 M9 收尾（文档、示例与 changelog 的总检查）。
    里程碑表在该页「落地进度」。
  已有的「切块算 + 归约」不动（`par i in 0..n`、二维折叠、仿射证明、`seq` 的
  `sum`/`count`/`max`/`min`，见 [`PARALLEL.md`](../design/PARALLEL.md)）。
- 失败处理的后续：`?` 已覆盖任意语句值位置（见 [`language.md`](../reference/language.md) 的「option / result 与 ?」；短路右值与循环条件仍拒绝）。
  剩下的是 **`?` 允许错误转换** 与 **隐式传播**：错误载体是纯值（码、文件、行），能不能失败由编译器推断。
- 范围类型（让索引可证明，从而免掉检查）。
- 元素引用：让容器把元素借出去而不是拷一份。三步走（稳定存储上的元素引用 → 可增长容器的
  借用区间 → 世代校验的长寿命引用），设计与失效规则见 [`ELEMENT-REFS.md`](ELEMENT-REFS.md)。

## 标准库

- 补齐字符串与序列操作：替换、拉链、带下标遍历；容器之间的通用适配（现在是各拿各的 `view`）。
- 容器缺的成员：动态数组的**中间插入与删除**（`pop` 已有：去尾不成问题）。
- `std::nd` 的 15 个内核（`filled/addInto/subInto/mulInto/scaleInto/axpyInto/sumv/swapDims/sub/at2/set2/at3/set3/slice2/sameShapeAdd`）应该变成 `ndview<T>` 的方法（现在是 `nd::NAME(recv, …)`）。试过并回滚：改成方法后要同步三处糖（`src/check/check_stmt.c` 的 `arrayNdKernelStmt`、`src/front/parser.c` 的 `v[i,j]` 读糖与 `v[i,j] = x` 写糖），并且 `ndarray<T>`（拥有者）要转一层；回滚时卡在 `grid[0..1, 0..3] ?? grid.view().sumv() ?? 0.0` 的类型与 `grid[0,0] = x` 的 place 判定上。
- 一次读满整块（读满给定缓冲的语义）；格式化输入（现在只有 `nextInt` 这类逐项读）。
- HTTP 客户端：分块编码、头部折叠、TLS、代理、cookie（`std::http` 的文件头有完整记账）。

## C ABI / 打包通道（Python 先做）

- **已经能**：`@export` 的 extC 函数 → `PyArg_ParseTuple` 包装 → `import`；`--scaffold` 出
  `pip install .` 的项目（见 changelog 2026-11-16 与 `tests/python-ext/`）。
- **`extpkg add` 已落（2026-11-17）**：`extpkg add <pkg-config 名> --all` 之后**直接 `use`** —— 生成绑定 +
  `.link` + `packages.toml` 的系统依赖条目 + `extpkg.toml` 的"签字待证伪"台账。判据
  `tests/extpkg-system/`（真跑 zlib 往返）。两类来源：系统库（pkg-config，无索引、无需托管）与
  上游源码（`url` + `sha256` + `build`，仍写在项目自己的 `packages.toml`，不需要中央仓库）。
  待做：`--from git+…`（tarball/git + 常见构建系统自动探 cmake/meson/make/configure，探不到就把
  建议的 `build`/`lib`/`include` 参数打出来）。
- **绑定生成**：`tools/cbindgen.py --extern --effects trusted --link …` 已经能把"手写 extern + 逐条签
  effects"压成一条命令（2026-11-17）；C 字符串形参自动配 `cstr`/`cstrAt` 薄 helper、`T **` 出参自动配一层
  C shim 变成返回值（2026-11-18，判据 `tests/extbind/` 7/0）。还没做：`@frozen` 结构体镜像的生成
  （现在碰到按值结构体只报出来）、多库合并成一个包（把生成物 + `.link` + 声明台账放进 `vendor/<pkg>/`）。
- **调用开销（实测，2026-11-17）**：`extern!` 调用是**直接的 C 调用**（生成的 C 里就是
  `acc = cadd(acc, i);`，没有表、没有 thunk、没有 dlopen）；20M 次循环测下来比"同 TU 内联"多
  **0.34 ns/次**（0.34 vs 0，就是一条 `call`+`ret`）。跨 TU 想消掉这条 call 需要 `-flto` 且库也带
  LTO 信息。⇒ C ABI 的定位就按这两条钉住：**快 + 方便**，安全做到"防错不防敌"就够
  （`plate` 的守卫页/末端对齐方案记在这里，但**不做**：它挡的是"正常库写越界"，而那属于库自己的
  错，且每缓冲一页的代价与"高效"冲突；真需要时用独立进程隔离）。
- **还没做**：关键字参数与默认值（Python 侧 `f(a, b=1)`）；异常（`result`/`trap` → `PyErr` 而不是
  `SystemExit`）；返回字符串/字节（现在只有标量与 `bool` 出得去，`bytes` 只能进）；numpy 数组
  通道（`PyArray` 的指针 + 形状 → `ndview<T>`，需要 `mem::plate::viewAt` 那种区间检查门）；
  `extpkg` 与 `pip` 的分工（我们的包管理器管 extC 依赖，pip 只管最终那个 wheel）。
- **归档里还能用的**：`../archive/topics/C-ABI.md` 的 「第 1 步落地实录（2026-09-29，全部判据已过）」到「第 5 步 ⑥：绑定生成器（tools/cbindgen.py）」（`@export`、`@frozen`、
  板/表、`cbindgen.py`、攻击测试）；「攻击测试：写一批不规范的 .so 打主程序（威胁模型）」 那张攻击表说明这套东西**防错不防敌**。

## 编译器内部（可整体搁置）

- **`ndview` 接进 `par`**：现在 `par` 的输出是 `slice<T>`（含二维折叠的扁平下标）；`ndview<T>` 上的
  数据并行要的是"每维下标即该维循环变量"的结构性不相交，以及归约（`nd::sumv` 一类）的融合识别。
  语义契约与分阶段见 [`ARRAY.md`](../design/ARRAY.md)。
## 文档工程

- 公开面收口：`manual_surface.py --worklist` 为 0（19 个内部助手标了 `@private`，6 个手册逐项写过的保持公开）。
  新增成员时以 `--worklist` 与 `--check` 为准；域清单见 [SURFACE](../design/SURFACE.md)。
- **另一批欠账不能靠标 `@private` 解决**：`std::http` 的 `findSub` / `putBytes` / `lower`
  被 `tests/http/*` 直接引用（它们事实上是**被测试的使用面**）。要么写进文档，
  要么把测试改成只走公开入口 —— 在此之前不要标私有。
- **给公开 API 继续补 `@code` 使用例**（现有 13 个模块；`std::io` 的重载细节、`hmac`、
  `std::net` / `ws` 等还没有）。
- 语言页还缺最小例子：协程（`coroutine<A,B>` / `yield`）与域（`ext`），
  以及 `--dump-effects` / `--dump-tokens` 的输出格式说明。

## 池层级：不动点替换的最后一步（待决 A/B）

池层级那套"一个站点一个 plan 位"的判定，有一个只算不算数的旁观者
（`src/check/check_lvl.c`，`EXTC_DBG_LVL` 门控）。旁观的结论已经和检查器**零差异**
（`tools/check_lvl_witness.py`，全仓 1,500 个 `.extc`，差异棘轮 0）。剩的一步是让旁观者转正：
`promoteInto2`/`lowerPoolSite` 改问它，而不是各写一遍 `switch (kind)`。

**已交付、有判据的部分**（不需要再动）：

- 规则 R/S 与四种存储写法给同一个答案，三种写法都钉了反例：`tests/zone/neg_shapes_parity.extx`；
- G1（循环内局部池读出的值存进外层池）编译期拒绝、G2（按值读回）不再误拒；
- 整池粒度回收：`syspool::collect()`，逃逸句柄 `after=1 → 0`；
- 见证闸门 `lvl-witness`（差异只许为 0）。

**卡点**：转正需要对检查器动结构（先扫一遍算函数形状与层级，再进检查器）。三条更便宜的路线
都用证据否掉了，逐条是：

1. 见证扩到赋值边（三次尝试）：剩下的差异不是"算错"，而是 `movable` 这个位表达不了
   "把借来的载体本身降下去"这类接受；
2. 数值 oracle（不动点 vs plan 位对拍）：有些站点的 plan 位根本不被读，比它没有意义；
3. 直接切换：预扫描阶段 `calleeMakesPool` 尚未定，判定拿不到输入。

**待决**（A/B 二选一）：

- **A 收工**：行为已一致、判据齐全；把"不动点替换"记为设计债，两套逻辑并存，改这块时要同时
  改两处（`promoteInto2` 的手写枚举 + `check_lvl.c` 的模型）。
- **B 动工**：把检查拆成"形状预扫描 + 检查器"两遍，让不动点接管判定。几百行、动核心结构，
  分步做、每步闸门绿、每步都可以单独停下。

动 B 时的第一步（最小可验证切片）：让 `lvlAnalyze` 能在**没有检查器结论**的前提下算出一组
函数形状（只依赖语法与已解析的签名），先在一份语料上与现有 plan 位对拍"站点清单是否一致"，
再谈接管降层判定。
