# 待拍板：挂着没定的决定

> 状态：**计划** —— 每条写清现象、证据、选项与建议；定了就搬进 [TODO](TODO.md) 或直接做掉，本页随即删掉那条。

本页收"有证据、有方案、但需要作者拍板"的事。仓库的待做在 [TODO](TODO.md)；本页不排期，只负责把决定摆在桌面上，免得同一个判断反复从对话里重建。

## 一、口径与平台方向

### 1.1 多 OS 与平台缝

现状：五个验收目标（22.04 / 24.04 / clang / musl / arm64-qemu）全是 Linux ABI，没有第二个 OS。
平台调用已经有台账：`stdlib/platform-seam.tsv` 与闸门 `tools/check_platform_seam.py`（见
[INLINE-C](../design/INLINE-C.md)），13 行里 3 行是标准库 C 体、10 行还在发射字符串里。跨 OS 剩下的是搬那
10 行、给入口一条 `extc_program_main` 缝，以及把矩阵扩成第二套 runner。制约集中在发射字符串一侧：
回收运行期的 `mmap` 与 `madvise`、协程的 socket 与 epoll 后端、并行池、以及线程运行期的跳转入口。
矩阵本身见 [tools/platform/README.md](../extC_Compiler/tools/platform/README.md)。

选项：A macOS 先做（POSIX 近，`eventfd` 换成 pipe 或 kqueue，正好检验并发运行时的可移植性）；
B Windows 先做（LLP64、ioctl、路径语义都要另写一层）；C 维持 Linux-only 一段时间。建议 A，约一到两周含 CI runner。

## 二、文档与发布

### 2.1 论文出口：会议还是期刊

现状：编译器仓 `paper/` 是首版（SIGPLAN 版、acmsmall 期刊版、具名版三个入口，
[SUBMISSION.md](../extC_Compiler/paper/SUBMISSION.md) 有页数账与 12 页裁剪方案）；`paper/v2/` 是重写稿，
按“编译期回答内存、停顿、线程归属三个问题”统一叙事，新增并发与构建期求值两章，期刊版 53 页、SIGPLAN 版 36 页、
artifact 附录 3 页，四个 PDF 都是 0 warning。首版的页数账对着首版的章节；重写稿要投会议仍需从 36 页裁到 12 页，
裁剪对象换成新两章的实验节。匿名仓与 DOI 还没挂。

选项：A 投会议：拿重写稿做裁剪 + 匿名仓 + artifact 附录；B 投期刊或 arXiv：重写稿的期刊版就是自然形态；
C 先挂 arXiv 占位，再决定。建议 B 或 C——重写稿按期刊长文组织，砍到 12 页会丢掉两组新实验。
### 2.2 comptime 的尾巴

[TODO](TODO.md) 已记：判据 2 的 `f(match …)`、判据 7 的写构建目录内部不可达；`--comptime-allow=`、`--comptime-cache=`、`EXTC_COMPTIME_*` 三套命名要不要收敛成一族选项。都不阻塞任何事，等下次动 comptime 时一起做。
