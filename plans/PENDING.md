# 待拍板：挂着没定的决定

> 状态：**计划** —— 每条写清现象、证据、选项与建议；定了就搬进 [TODO](TODO.md) 或直接做掉，本页随即删掉那条。

本页收"有证据、有方案、但需要作者拍板"的事。仓库的待做在 [TODO](TODO.md)；本页不排期，只负责把决定摆在桌面上，免得同一个判断反复从对话里重建。

## 一、并发正确性与所有权

### 1.1 通道与快照的已知缺陷

证据都在 `../extC_Compiler/`：

1. **eventfd 丢唤醒。** `extc_chan_send` 在锁内判定 `wasEmpty` 再加计数，`extc_chan_take` 在队空时却在锁外 drain。交错时后者清掉前者刚写的计数，fd 不再可读，等 fd 的循环不醒。见 [channels.c](../extC_Compiler/src/back/channels.c)。
2. **exit 挂死。** `atexit` 注册的清理对仍有等待者的条件变量调用 `pthread_cond_destroy`。同文件。
3. **快照句柄没有所有权协议。** `extc_snap_release` 不防重入、不防复制；prelude 的 `snapshot<T>` 没有 `@noCopy` / `@drop`。复制句柄就是双 release，忘记 release 就是泄漏。见 [shared.c](../extC_Compiler/src/back/shared.c) 与 [prelude.extc](../extC_Compiler/stdlib/prelude.extc)。
4. **关闭后的 send 静默丢值。** `extc_chan_send` 在 `closed` 时直接返回 0，被 move 的值没有去处，调用方拿不到信号。这违反 [CORE](../design/CORE.md) 第 6 条"绝不静默错误"。
5. **`--check-only` 与发射期口径可能不一致**（回收层与 `spawn` 门禁只在 codegen 判定）。这条先复核：找到两处判定，再决定补检查器还是改文档。

选项与建议：最小修补是 ④ 改 trap 或让 `send` 返回 `bool`、① 把计数维护与 drain 收进同一把锁、② 退出路径不清理仍有等待者的通道、③ 先靠文档约束。建议按风险拆两步——先 ④①②（约两天），再 1.2 与 ③（三到五天），把 snapshot 做成 Arc 协议（`clone` = retain、`@drop` = release、按值消耗即消费）。

### 1.2 `@noCopy` 不沿组合传播

现象：`ckOwningArgMoveOnly` 只看目标类型自己的 `noCopy` 位，含 `@noCopy` 字段的结构体本身仍可拷贝，于是被静默位拷贝；嵌套容器的复现形状是两份元数据分叉（外层长度与内层长度对不上）。见 [check_expr.c](../extC_Compiler/src/check/check_expr.c)。

选项：A 拷贝性传染推导——含 `@drop` 或含不可拷贝字段即自动不可拷贝，`@noCopy` 只留给"无 `@drop` 但有身份"的类型，配 `clone` / drop 钩子后快照发布可以写成标准库里的 Arc；B 维持现状，只在手册写明"组合不传播"。

建议 A。代价是迁移一批标准库标注与语料（三到五天），收益是关掉一类静默内存错误，并给 1.1 的 ③ 提供地基。

### 1.3 `@inline` 的可达性判断在 DAG 上爆炸

现象：`funcReachesItself` 没有 visited 集，按路径数递归；`depth > 64` 直接答"能"。深度 36 / 40 / 44 / 48 的 `@inline` 链探针读数约 0.2 / 1.5 / 10 / 超 30 秒（未入库的探针，只作量级参考），80 层无环链被假拒。见 [check_top.c](../extC_Compiler/src/check/check_top.c)。

选项：A DFS 三色或 Tarjan SCC 加记忆化，去掉深度截断；B 保留截断但只在 `@inline` 请求上报错。建议 A，约半天，无迁移风险。

## 二、口径与平台方向

### 2.1 CORE 预算表与现状脱节

[CORE](../design/CORE.md) 的预算表写模块 30、公开成员 664、编译器 C 代码 79,129 行，上限 20 / 300 / 55,000。现状：`python3 tools/manual_surface.py` 给出 1003 个成员（公开 809）；`stdlib/` 有 35 个 `.extc`（按同一文件口径扣掉 prelude 与 `sys` 内部模块是 32）；`src/` 的 C 与 `.inc` 合计 90,034 行。模块上限 20 来自"同一件事只留一个答案"做的去重，不是按域做的覆盖度分析；按 [TRIM](TRIM.md) 的合并原则落到现库大概只能到 26–27（估算，要复核）。

选项：A 三轴改法——"每需求一个答案"保持硬不变式；模块数改成"20 个能力域 + 每域 checklist"；取消公开成员的全局硬上限，改成按域配额 + 净额加一删一。B 让现实向表靠拢——先冻结新增，按预算表删到 20 模块 / 300 成员。

建议 A。约一天文档工作，但它决定后续所有"该不该加"的判断基准，拖越久越难改。

### 2.2 多 OS 与平台缝

现状：五个验收目标（22.04 / 24.04 / clang / musl / arm64-qemu）全是 Linux ABI，没有第二个 OS。跨 OS 需要一条 `extc_os_*` 缝、一个 `extc_program_main` 入口，以及一个核对缝是否被绕过的闸门（`tools/check_platform_seam.py`）。制约在运行期：通道用 eventfd，线程栈顶探测用 `pthread_getattr_np`，终端用 ioctl。矩阵本身见 [tools/platform/README.md](../extC_Compiler/tools/platform/README.md)。

选项：A macOS 先做（POSIX 近，eventfd 换成 pipe 或 kqueue，正好检验并发运行时的可移植性）；B Windows 先做（LLP64、ioctl、路径语义都要另写一层）；C 维持 Linux-only 到 0.0.2 之后。建议 A，约一到两周含 CI runner。

### 2.3 标准库的内联 C

形态、约束、闸门与五条待选型见设计稿 [INLINE-C](../design/INLINE-C.md)。要拍板的是那五条选型，拍完按 P0–P4 施工。

## 三、文档与发布

### 3.1 devlog 的日期口径

现象：`devlog/analysis/` 与少数活文档的状态块里有晚于两仓最后 commit（2026-12-03）的日期，按"日期晚于最后 commit"统计共 16 处 / 4 个文件：`reference/features.md` 的状态块、`design/BOUNDS-CHECK-HOISTING.md` 的状态块、`devlog/analysis/GC-ROOFLINE.md` 九处、`devlog/analysis/MEMORY-MODEL-CURRENT.md` 五处。

内容不一定假：`MEMORY-MODEL-CURRENT.md` 的 v41 条目声称 hashMap 561 行、摘要 `0042290b`，该 blob 真在 commit `5cb70172`（2026-11-19）里，条目却标"当前工作树，2026-12-07"——日期被写晚了，内容对应另一次真实工作。

选项：A 按内容找 commit、把日期改成 commit 日（changelog 重锚用过同一套方法）；B 给 analysis 页统一加"日期不可作 commit 依据"的说明，不改具体日期。建议 A 处理两篇 analysis 与两个活文档状态块，其余在 analysis 的 README 写清口径。约半天。

### 3.2 changelog 的六天缺口

现象：2026-09-27 至 10-02 的活（约 415 个 commit，含 HTTP 服务器与 numpy ABI）没有条目，[changelog 的 README](../devlog/changelog/README.md) 已如实记着。

选项：A 按 commit 补写六天汇总（一到两天）；B 宣布这是永久缺口，只留现状说明。建议 A 的缩水版：补一个"六天"汇总条目，不逐条重建。

### 3.3 论文出口：会议还是期刊

现状：`../extC_Compiler/paper/` 有三入口——SIGPLAN 12 页会议版、acmsmall 期刊版（38 页）、具名版；[SUBMISSION.md](../extC_Compiler/paper/SUBMISSION.md) 有页数账与 12 页裁剪方案（实现章约 −2.5 页、证明进附录 −2、roofline 推导 −1、四张表进附录 −2、设计章 −1.5、相关工作 −1）。匿名仓与 DOI 还没挂。

选项：A 投会议：执行裁剪 + 匿名仓 + artifact 附录；B 投期刊或 arXiv：期刊版就是自然形态；C 先挂 arXiv 占位，再决定。建议有明确会期选 A，否则 C。裁剪约两到三天。

### 3.4 0.0.2-alpha 的发布时机

现状：`VERSION` 是 `0.0.1-alpha`；[RELEASE.md](../extC_Compiler/RELEASE.md) 的硬判据（clean build、CI 绿）都满足；能力面已远超 0.0.1。发布动作：打 tag、changelog 汇总、更新平台表，约半天。另一个副作用：`GATE-BUDGET` 的冻结期是"到下个 minor"，发版才解锁新闸门。

选项：A 先清 1.1 的 ④①② 与 1.3，再发 0.0.2-alpha；B 现在就发，并发缺陷留到 0.0.3；C 全清（含 1.2）再发。建议 A。

### 3.5 comptime 的两条尾巴

[TODO](TODO.md) 已记：判据 12 的 `--bundle` 发布形态推迟；`--comptime-allow=`、`--no-comptime-cache`、`EXTC_COMPTIME_*` 三套命名要不要收敛成一族选项。两条都不阻塞任何事，等下次动 comptime 时一起做。
