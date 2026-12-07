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
矩阵本身见 [tools/platform/README.md](../../extC_Compiler/tools/platform/README.md)。

选项：A macOS 先做（POSIX 近，`eventfd` 换成 pipe 或 kqueue，正好检验并发运行时的可移植性）；
B Windows 先做（LLP64、ioctl、路径语义都要另写一层）；C 维持 Linux-only 一段时间。建议 A，约一到两周含 CI runner。

## 二、文档与发布

### 2.1 论文出口：会议还是期刊

现状：编译器仓 `paper/` 是首版（SIGPLAN 版、acmsmall 期刊版、具名版三个入口，
[SUBMISSION.md](../../extC_Compiler/paper/SUBMISSION.md) 有页数账）；`paper/v2/` 是重写稿，现在只讲一件事——编译期回答
“内存能用多少、停顿能多长”，所有权与构建期求值退成同一套纪律在并发与 C 边界上的两个端点，构建期求值章移进附录。
期刊版 56 页、SIGPLAN 版 38 页、artifact 附录 3 页，四个 PDF 都是 0 warning；12 页会议版已经做出
（`paper/v2/conf/` 九段浓缩正文，`main-conf.pdf` 正文 12 页、参考文献起第 13 页，同样 0 warning）。评测有一个语料之外的真实应用
（gomoku 引擎，9 个模块 4,460 行，落在零回收运行期的 T0），但真正需要收集器的真实应用仍然缺；普查的 72.4% 是自家
测试集上的比例，不是对用户代码的估计，两点都写进了局限章。首版的页数账对着首版章节；会议版的裁剪已经完成，代价是构建期求值与并发
两组评测只剩一句概括，roofline 只留定律与角点、推导在完整稿里。匿名仓与 DOI 还没挂。

选项：A 投会议：会议版已就绪，剩下匿名仓与 artifact 附录两件事；B 投期刊或 arXiv：重写稿的期刊版就是自然形态；
C 先挂 arXiv 占位，再决定。推荐 A 或 C——会议版已经把两组实验的细节让给完整稿，投会议时这两组要靠 artifact 附录承担。
### 2.2 comptime 的尾巴

[TODO](TODO.md) 已记：判据 2 的 `f(match …)`、判据 7 的写构建目录内部不可达；`--comptime-allow=`、`--comptime-cache=`、`EXTC_COMPTIME_*` 三套命名要不要收敛成一族选项。都不阻塞任何事，等下次动 comptime 时一起做。
