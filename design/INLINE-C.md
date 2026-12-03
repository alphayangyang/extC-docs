# 内联 C：标准库的叶子函数体

> 状态：**设计稿 v1** —— 未实现。实现前先定下"选型"一节的五条。

一句话：签名、类型、effects、调用约定全由 extC 侧写，C 只填函数体；C 体只许出现在标准库里。

## 为什么

运行期里有几段 C 是拼进产物里的字符串：线程入口、通道、快照、eventfd、终端与 ioctl 垫片。这些字符串
编译器看不见——类型检查、`-Wextra`、TSan 的源码级报告都到不了，审查要逐行读 `bufPuts`。内联 C 把同一
段 C 变成"extC 函数 + C 体"：调用点仍是普通 extC 调用（类型、effects、逃逸、`@drop` 全在 extC 侧），
函数体是可读的 C，能被闸门统一检查。收益不是行数，是每一段 C 都有一个 reason 与一个 test。

## 形态

两个位置：

1. **函数体**：整个体就是一个 `c { ... }` 块，且必须 `return`。
2. **文件级前言**：一个 `c { ... }` 块，只发在生成 C 的顶部（include、宏、静态 helper 的声明与定义）。

v1 不允许 `c` 块里嵌 extC，也不允许一个函数体里 `c` 块与 extC 语句混排。

```text
fn clampByte(x: i64) -> u8 {
    c {
        return (uint8_t)(x < 0 ? 0 : x > 255 ? 255 : x);
    }
}
```

文件级前言给 include 与静态 helper：

```text
c {
    #include <sys/eventfd.h>
    static int extc_c_chanWait(int fd, int64_t ms) { ... }
}
```

## 约束

检查器新文件 `src/check/check_cbody.c`，四条拒绝：

- 只在标准库文件里允许；用户代码报 `a C body is only allowed in the standard library`。构建入口用
  `-fallow-c` 只对 stdlib 打开。
- 不能是泛型：`cannot be generic`。
- 不能是协程：`cannot be a coroutine`。
- 不能使用调用者 arena：`cannot use the caller arena`（C 体没有 extC 的作用域语义，拿不到 `__extc_home`）。

### 类型映射

签名里的类型必须能一对一映射到 C；实现时钉成一张表：

- `i8`–`i64` / `u8`–`u64` → `int8_t`–`int64_t` / `uint8_t`–`uint64_t`；`bool` → `bool`；
  `f32` / `f64` → `float` / `double`。
- `ref T` / `ptr T` → `T *`。`ref u8` 只是地址，长度必须另给一个参数。
- `buf<T>` / `slice<T>` → 两个参数（`T *data, int64_t len`），不是按值结构体：C 体不必包含运行期头文件。
- struct 按值：只允许字段全是 C 可映射形状的 plain struct；带 `@drop` / `@value` / `@noCopy` 的不进签名。

## effects

复用 `extern!` 的缺省：没写字就按最坏集合算（可能分配、可能不返回、可能写参数），要精确就写
`effects trusted` 一族。不新增 `@trusted` 属性——属性目前只按文本比较，不携带参数。

## 命名与 trap

- 生成的 C 符号是 `extc_` + extC 名；文件级前言里的静态 helper 用 `__extc_c_` 前缀，避免与 glibc 撞名。
- C 体里只许用 `EXTC_C_TRAP("...")` 报错；它走到与 `extc_die` 相同的路径，文件与行号由调用点补。不许
  直接 `abort` / `exit` / `longjmp`。
- C 体里不直接调 `malloc` / `free`；要存储就用参数传进来的 arena 句柄或调用方给的缓冲。

## 闸门

`tools/check_inline_c.py`（目标 1 秒内，进提交档）：

- 标准库里每个 `c` 块必须在清单 `stdlib/inline-c.tsv` 里有一行：文件、函数名、reason、test。
- `extc --dump-c-bodies` 的输出与清单双向一一对应：清单多一行、少一行都红。
- 文本预算：每个 C 体不超过 200 行，全库 C 体合计不超过 1500 行；超了先删一个答案，不加预算。
- 每个 C 体抽成独立 TU，`gcc -std=c11 -Wall -Wextra -Werror -fsyntax-only` 与 `clang` 同一份必须过。
- 注入反证：加一个未登记的 `c` 块、把清单的 reason 清空、写一个触发 `-Werror` 的 C 体，闸门都必须红。

## 施工顺序

- **P0 地基**：语法（两个位置）、检查器、发射、闸门，外加一个薄叶子站点跑通全链。
- **P1 eventfd**：`extc_chan_evAdd` / `evDrain` 搬成 C 体；队列与条件变量仍在字符串里。
- **P2 通道与快照**：`channels.c` / `shared.c` 的队列、条件变量、引用计数搬成 C 体；搬完直接进 TSan 与
  ASan 的覆盖面。
- **P3 线程（有条件）**：`threads.c` 的 `setjmp` / `longjmp` 入口与 arena 拼接受跳转形状限制；能搬的搬，
  不能搬的留字符串，并在清单里记 reason 与 test。
- **P4 平台缝**：把 OS 差异（eventfd、`pthread_getattr_np`、ioctl）收进 C 体站点，为第二个 OS 铺路。

## 行数账

搬 `channels` / `shared` / 一部分 `threads` 的 C 文本约 590 行；换成 extC 侧签名与调用点约增 560 行，净额
接近打平。换到的是可检查性：`-Wextra -Werror`、TSan/ASan 的源码级报告、每站点一个 reason 与 test；生成物
里未搬站点逐字节不变（`tools/emitted_identity.py --check`）。

## 选型（待拍板）

1. **拼写**：`c { ... }` 还是 `@c` 属性？建议 `c { ... }`——属性只按文本比较、不带参数，而"证明不了的
   东西"应当在语法上显眼。
2. **清单格式**：一行一站的 TSV（`stdlib/inline-c.tsv`），还是每个 `c` 块上方写注释块？建议 TSV：闸门能
   机械核对，也不让说明文字与代码挤在一起。
3. **P3 停点**：`threads.c` 的跳转入口与 arena 拼接也搬，还是留字符串？建议先留，按 P4 平台缝时一起重写。
4. **C 层归属**：C 体跟随它所在的 stdlib 模块（`sys/term`、`std/sys/io` 等），还是集中到 `stdlib/c/`？
   建议跟随模块：签名与体同源，拆开就会漂。
5. **`@export`**：C 体能否标 `@export`？建议不能——C 体的边界在标准库内部，导出面由 extC 签名决定。

## 非目标

- 用户代码（含测试与示例）写 C 体。
- 沙箱：C 体只在标准库内使用，威胁模型与 `extern!` 一致（防错不防敌）。
- 替代 `extern!`：外部库仍走 `extern!` 加 effects。
- 用 C 体重写整个运行期：P3 的停点是明确留的。
- 归档里的语句位 `inline C!`（带签字与沙箱）不进入本稿：本稿只有标准库内的函数体。

## 判据

1. 未搬迁站点的生成 C 逐字节不变（`tools/emitted_identity.py --check`）。
2. 每个 C 体单独过 `gcc` 与 `clang` 的 `-Wall -Wextra -Werror -fsyntax-only`。
3. 标准库里没有清单外的 `c` 块；清单没有孤儿行；`--dump-c-bodies` 与清单一一对应。
4. 提交档墙钟增量不超过 2 秒。
5. 搬完 `channels` / `shared` 后 `tests/threads` 与 TSan 闸门全绿。
6. C 体总行数不超过 1500，每站点不超过 200。

## 实现清单

1. parser：`c {` 的记号、两个位置的解析、文件级前言的存放位置。
2. ast：`FuncDef.cBody` 与 `Module.cPrologue` 两个字段及释放路径。
3. 检查器：`check_cbody.c` 的四条拒绝、签名字形检查与诊断文案。
4. 类型映射：整数 / 浮点 / 指针 / 引用 / `buf` / `slice` / plain struct 的 C 拼写表。
5. 发射：C 体原样缩进发出；函数名与参数名不 mangle；文件级前言有站点时只发一次。
6. effects：接上 `extern!` 的缺省最坏集合与 `effects trusted` 出口。
7. trap：生成 `EXTC_C_TRAP` 宏，接 `extc_die` 与源位置。
8. 命名：`extc_` 与 `__extc_c_` 两个前缀，撞名检查。
9. 闸门：`tools/check_inline_c.py`、`stdlib/inline-c.tsv` 与三种注入反证。
10. 生成物：`--dump-c-bodies` 与 `tools/emitted_identity.py --check` 的接入。
11. 文档：`reference/stdlib.md` 加一句实现形态；清单里每个站点的 reason 与 test 进仓。

## 与并发的交汇

P2 搬完以后，通道与快照的每个站点都能被 TSan 的源码级报告指到具体函数，[PENDING](../plans/PENDING.md) 里
1.1 的四个缺陷可以在搬的过程中一并修掉，而不是在字符串里改 C。
