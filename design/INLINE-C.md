# 内联 C：标准库的叶子函数体

> 状态：**已实现 · v1**（P0、P1、P2、P3、P4 完整）。

一句话：签名、类型、effects、调用约定全由 extC 侧写，C 只填函数体；C 体只许出现在标准库里。

## 为什么

运行期里有几段 C 是拼进产物里的字符串：线程入口、通道、快照、eventfd、终端与 ioctl 垫片。这些字符串
编译器看不见——类型检查、`-Wextra`、TSan 的源码级报告都到不了，审查要逐行读 `bufPuts`。内联 C 把同一
段 C 变成"extC 函数 + C 体"：调用点仍是普通 extC 调用（类型、effects、逃逸、`@drop` 全在 extC 侧），
函数体是可读的 C，能被闸门统一检查。收益不是行数，是每一段 C 都有一个 reason 与一个 test：P2 之后
通道与快照的全部运行期（队列、条件变量、eventfd、引用计数、注册表）都住在一个普通的 `.extc` 文件里。

## 形态

两个位置，记号是 `inline_c { ... }`（"这是 C"必须一眼看出来；单字母 `c` 太容易与标识符混）：

1. **函数体**：整个体就是这一个块，且必须自己 `return`。
2. **文件级前言**：顶层一个块，只发在生成 C 的顶部（include、宏、静态 helper 的声明与定义）。

v1 不允许块里嵌 extC，也不允许一个函数体里块与 extC 语句混排；块内不能再嵌 `inline_c`。

```text
fn clampByte(x: i64) -> u8 {
    inline_c {
        return (uint8_t)(x < 0 ? 0 : x > 255 ? 255 : x);
    }
}
```

文件级前言给 include 与静态 helper：

```text
inline_c {
    #include <sys/eventfd.h>
    static int extc_c_chanWait(int fd, int64_t ms) { ... }
}
```

## 约束

检查器新文件 `src/check/check_cbody.c`，按序拒绝：

- 只在标准库文件里允许；用户代码报 `a C body is only allowed in the standard library`。
  构建入口用 `-fallow-c` 只对夹具打开。
- 不能是方法：`a C body cannot be a method`（C 名是 `extc_` 加函数名，没有接收者）。
- 不能是泛型：`a C body cannot be generic`。
- 不能是协程：`a C body cannot be a coroutine`。
- 不能 `@export`：`a C body cannot be @exported`（导出面由 extC 签名决定）。
- 不能使用调用者 arena：`a C body cannot use the caller arena`（C 体拿不到 `__extc_home`，也不该拿）。

### 类型映射

签名里的类型必须能一对一映射到 C；表钉在 `ttCBodySigType`：

- `i8`–`i64` / `u8`–`u64` → `int8_t`–`int64_t` / `uint8_t`–`uint64_t`；`bool` → `bool`；
  `f32` / `f64` → `float` / `double`。
- `ref T` → `T *`。`ref u8` 只是地址，长度必须另给一个参数。
- 运行期句柄：`chan<T>` → `ExtcChan *`、`shared<T>` → `ExtcCell *`、`snapshot<T>` → `ExtcSnap *`，
  `ref snapshot<T>` → `ExtcSnap * *`；元素类型只决定分配时的大小，不参与签名。这些结构体由 `rt.extc`
  的文件级前言自己 `typedef`（C11 允许同名同类型的重复 typedef），运行期文本不再自带一份。
- `-> void` 可以写在签名里；C 体发 `static inline void`。
- `slice<T>` → 两个参数 `T *<名字>_data, int64_t <名字>_len`，不是按值结构体：C 体命名不了生成的
  `slice_<T>`。`buf<T>` 在 v1 不进签名（它的存储语义要先定）。
- struct 按值暂不支持：C 体段落发在类型定义之前，原型里还写不出生成的结构体名。带
  `@drop` / `@value` / `@noCopy` 的类型无论参数还是返回都不进签名。

## 运行期模块按需装入

运行期文本按单元需求发射（有用到通道才发通道那张表），但 C 体属于一个模块，模块在加载期就要定。
两者对不上时，总是装会让每个单线程程序的生成 C 都带上并发运行期，按需装又得先知道程序用了什么。
v1 的折中：加载器在 token 流里找并发词汇——`chan` 与 `shared` 不能重定义，裸词命中就是真用过；
`snapshot` 也是 `string` / `vector` 的方法名，所以只认紧跟着 `<` 的那种写法。字符串与注释不是标识符，
触发不了。只有命中才装 `std::sys::rt`。于是：

- 单线程程序，以及只 `spawn` 不用通道与快照的程序：生成 C 与搬之前逐字节相同。
- 用通道或快照的程序：C 体段落里有整个运行期（队列、条件变量、引用计数、注册表），调用点调
  `extc_chanSend` / `extc_cellPublish` 这样的普通 C 函数。
- 入口文件由驱动解析、不走加载器，所以它的 token 流被单独扫一遍（诊断丢弃，文件已经报过）。
- 线程运行期的 C 体住在 `std::sys::thr`，触发词是 `spawn` 与 `nursery`。这两个是软关键字（从标识符的位置
  认出来），所以扫的是后一个 token：`spawn` 后面跟函数名或 `{`、`nursery` 后面跟 `{` 才算。于是
  `child::spawn(...)`（后面是 `(`）不会把线程运行期拖进一个只起进程的程序。
- 发射器还有一道自检：`exChanCall` / `exCellCall` 发现模块里没有对应的 C 体时，报
  `the channel runtime module was not loaded; this is an extc bug, please report`，而不是悄悄生成
  一个调用不到的函数。

## effects


复用 `extern!` 的缺省：没写字就按最坏集合算（可能分配、可能不返回、可能写参数），要精确就写
`effects Ret=… Thread=…`（有体函数只接受这两项）。新增 `effects noeffects`：整条子句就是
"每一项都是零"，等价于 `Addr=0 Cont=0 Ret=1 Thread=0`，纯函数最常见的形状；它后面不能再跟别的键。
不新增 `@trusted` 属性——属性目前只按文本比较，不携带参数。

## 命名、发射与 trap

- 生成的 C 符号是 `extc_` 加 extC 名（去掉模块前缀），参数名不 mangle；文件级前言里的静态 helper
  用 `__extc_c_` 前缀，避免与 glibc 撞名。
- C 体一律发成 `static inline`：没被引用时零成本，也不触发 `-Wunused-function`。原型统一发在正文之前，
  于是 C 体之间可以互调，运行期文本也可以调 C 体。参数带 `__extc_c_unused`——签名由 extC 侧定，
  C 体允许忽略某个参数，`-Wextra` 不再报。
- 定义前发 `#line`，于是 `EXTC_C_TRAP("...")` 的 `__FILE__` / `__LINE__` 指向 .extC 源文件的行；
  它走与 `extc_die` 相同的路径。
- `#define EXTC_C_TRAP` 只在真的有 C 体提到它时才发：宏文本会点名 `extc_trapMsg`，无条件的 `#define`
  会把整条 trap 路径拉进从不 trap 的程序。
- C 体可以自己 `malloc` / `free`：运行期对象（队列槽位、快照的数组）的存储不属于 extC 的 arena，
  它们的生命周期由引用计数与注册表管，`@drop` 管不到。禁止的仍是绕过 trap 的退出路径（`abort` /
  `exit` / `longjmp`）。

## 闸门

`tools/check_inline_c.py`（0.1 秒级，进提交档）：

- 标准库里每个 `inline_c` 块必须在清单 `stdlib/inline-c.tsv` 里有一行：文件、种类、函数名、reason、test。
- `extc --dump-c-bodies` 的输出与清单双向一一对应：清单多一行、少一行都红。记录用"头行 + 精确字节数"
  的形状（`##### body <路径>:<行> <function|prologue> <名字> <签名字节> <正文字节>`），于是正文里出现
  换行、花括号、甚至另一个头行都不影响解析。
- 文本预算：每个 C 体不超过 200 行，全库合计不超过 1500 行；超了先删一个答案，不加预算。
- 同一个文件的全部正文合成一个 TU（文件级前言 + 所有签名当原型 + 逐段定义），`gcc` 与 `clang` 各一遍
  `-std=c11 -Wall -Wextra -Werror -fsyntax-only` 必须过。同文件一次编译是因为正文之间会互调（通道的
  发送路径要调扩容与"内存没了"）；TU 末尾发一个点到每段函数的 `__extc_gate_touch`，免得 clang 的
  `-Wunused-function` 替兄弟关系背锅。
- 注入反证：加一个未登记的块、把清单的 reason 清空、写一个触发 `-Werror` 的体，闸门都必须红。

## 平台缝台账


发射的 C 只要碰非 ISO 的 API，就必须落在且只落在两处之一：

- **C 体**（台账 `kind=body`）：`stdlib/std/sys/rt.extc`（pthread 与 eventfd）、
  `stdlib/std/sys/thr.extc`（pthread 栈查询）、`stdlib/std/tui.extc`（ioctl）。它们每次构建都被 C 编译器
  按 `-Wall -Wextra -Werror` 编一遍，也被 TSan 与 ASan 的源码级报告指到。
- **发射字符串**（`kind=text`）：`bufrt.c` 的 `mmap` 与 `madvise`、`coroutine.c` 的 socket 与
  epoll 后端、并行池、OS 垫片、回收运行期的 `madvise` 与 `clock_gettime`，以及 `threads.c` 的
  `pthread_create` 与 `pthread_join`（跳转形状与 arena 拼接还表达不成 C 体签名）。这些行必须写清
  "为什么还在这里"，并指向一个覆盖它的夹具。

判据是集合相等：闸门从 `--dump-c-bodies` 拿标准库一侧，从 `src/back` 的字符串字面量拿编译器一侧，
两边都剥注释、按词边界认符号，算出来的文件集合必须与台账完全一致。第二个 OS 的移植范围就从
这份台账读出来：先改 C 体，再逐行消化 text 行，每消化一行删一行。
## 施工顺序

- **P0 地基（完成）**：语法（两个位置）、`noeffects`、检查器、发射、`--dump-c-bodies`、
  `-fallow-c`、闸门与清单、夹具，外加第一个真实站点——`stdlib/std/tui.extc` 的
  `ioctlRaw`（glibc 的 `ioctl` 是变参的，extC 声明不了，只能让 C 说；请求号仍是
  `std::sys::term` 的常量）。原先在 `src/back/os.c` 里的那段发射文本随之删除。
- **P1 eventfd（完成）**：`extc_chan_evAdd` / `evDrain` 搬成 `stdlib/std/sys/rt.extc` 的
  `eventfdRaise` / `eventfdDrain`（`effects noeffects`，`<sys/eventfd.h>` 是那个模块的文件级
  前言）；队列与条件变量仍在字符串里。搬完多出一件事：C 体要在 `m->funcs` 里，所以那个模块
  必须在加载期就装入——见下节"运行期模块按需装入"。
- **P2 通道与快照（完成）**：`src/back/channels.c` 与 `src/back/shared.c` 整份搬进 `stdlib/std/sys/rt.extc`
  ——队列、条件变量、eventfd 的抬起与落下、引用计数、注册表、越界与"读已归还的快照"两条 trap，
  一共 29 个 C 体。发射器一方只留调用点（`extc_chanSend` / `extc_chanTake` / `extc_cellPublish` /
  `extc_snapReleaseEx` 等 camelCase 名字）与一条"运行期没装"的自检；两个 `.c` 文件与它们的头文件删除，
  生成 C 里不再有那两段字符串。闸门为此从"每段正文一个 TU"改成"一个文件一个 TU"，因为正文之间会
  互调。搬完直接进 TSan 与 ASan 的覆盖面：`tests/threads` 56 项、TSan 29 例、带 C 体的生成 C 过
  `-Wall -Wextra -Werror`、32 个不碰并发的样例生成 C 与搬之前逐字节相同。
- **P3 线程（完成）**：新模块 `stdlib/std/sys/thr.extc`（66 行）收四个叶子函数——`thrDieTask`（陷阱钩子
  从这里 `longjmp` 回任务入口）、`thrLiveEnter` / `thrLiveLeave`（活任务计数的原子加与减，超限走
  `EXTC_C_TRAP`）、`thrStackFloor`（`pthread_getattr_np` 取栈底再加余量）。前两个参数改成显式的
  `floorOut: ref u64` 与 `margin: i64`，正文就只依赖 `pthread.h`：闸门把前言当独立 TU 编时不必看见
  `extc_arena` 与 `ExtcThread`。留下的仍是字符串：任务入口（`setjmp` / `longjmp` 的形状）、
  `extc_thr_spawn`（`pthread_create` 收函数指针）、`extc_thr_join`、三个 `extc_nursery_` 函数与
  `extc_thrArenaMerge`（参数是 `ExtcThread *`、`ExtcNursery *`、`extc_arena *`，C 体签名还表达不了）。
  `threads.c` 从 253 行变 252 行：搬走了 4 个函数的定义，留下的是类型、入口与队列管理。
- **P4 平台缝（完成）**：`eventfd`（P1）、ioctl（P0）与 `pthread_getattr_np`（P3）已经住进 C 体；
  P4 把这条界线固定成台账 `stdlib/platform-seam.tsv` 与闸门 `tools/check_platform_seam.py`，
  13 行（3 行 C 体、10 行仍在发射字符串里），每行一个理由与一个真实夹具。闸门两边都算非 ISO 的
  头与符号，再双向对账：文件多了没登记红、台账多了陈旧行也红，理由为空或测试不存在同样红。
  成本 0.11 秒，接入四档；没有搬动运行期代码，换到的是"第二个 OS 要改哪里"从口头清单变成可对账的文件。

## 行数账

P2 实测：删掉 `channels.c`（176 行）、`shared.c`（219 行）与两个头（50 行），`rt.extc` 长出约 450 行
（签名、注释、理由都在里面）；整轮改动 +644 / −527，净额接近打平。换到的是可检查性：`-Wextra -Werror`、
TSan/ASan 的源码级报告、每站点一个 reason 与 test。

P3 实测：`thr.extc` 66 行、`threads.c` 253 → 252 行。线程运行期的净额几乎打平，收益仍是那四条：
被 `-Werror` 编过、被 TSan 指到源码行、每个站点有 reason 与 test、以及"活任务上限"这类策略从字符串
里的 `fprintf` 变成能被夹具 exact 匹配的 `EXTC_C_TRAP`。

P4 实测：新增台账 13 行与闸门约 380 行；没有搬动运行期代码，换到的是移植范围可对账。

## 选型（已定）

1. **拼写**：`inline_c { ... }`，不是 `c { ... }`——单字母太容易与标识符混。
2. **清单格式**：一行一站的 TSV（`stdlib/inline-c.tsv`），闸门机械核对。
3. **P3 停点**：`threads.c` 的跳转入口、`pthread_create` 的调用点、arena 拼接留字符串；策略与 OS 取数搬 C 体。
4. **C 层归属**：C 体跟随它所在的 stdlib 模块（`sys/term`、`std/sys/io` 等），签名与体同源。
5. **`@export`**：不能——C 体的边界在标准库内部。

## 非目标

- 用户代码（含测试与示例）写 C 体：`-fallow-c` 只给夹具。
- 沙箱：C 体只在标准库内使用，威胁模型与 `extern!` 一致（防错不防敌）。
- 替代 `extern!`：外部库仍走 `extern!` 加 effects。
- 用 C 体重写整个运行期：P3 的停点是明确留的。
- 归档里的语句位 `inline C!`（带签字与沙箱）不进入本稿：本稿只有标准库内的函数体。

## 判据

1. 未搬迁站点的生成 C 逐字节不变：P0 只改了 `std::sys::term` 一个站点，P1 起运行期模块按词表装入，
   P3 又加了 `spawn` / `nursery` 两个词；其余单元的发射路径没有分支（32 个样例在 P1、P2、P3 各比过一次，
   全部逐字节相同）。
2. 每个 C 体单独过 `gcc` 与 `clang` 的 `-Wall -Wextra -Werror -fsyntax-only`（闸门对每段正文都跑）。
3. 标准库里没有清单外的块；清单没有孤儿行；`--dump-c-bodies` 与清单一一对应。
4. 提交档墙钟增量不超过 2 秒（闸门 0.08 秒、夹具套件 5 秒）。
5. 搬完 `channels` / `shared` 后 `tests/threads` 与 TSan 闸门全绿（P2 的门）。
6. C 体总行数不超过 1500，每站点不超过 200。
7. 平台缝台账双向对账（3 行 C 体、10 行发射字符串），每行理由非空且测试存在；
   `--selftest` 五例注入（未登记的体、陈旧行、空理由、测试不存在、干净台账）。

## 实现清单

1. parser：`inline_c` 关键字、`TK_CBODY` 原始捕获（花括号配对、跳过 C 字符串与注释、去公共缩进）、两个位置。
2. ast：`FuncDef.cBody` 与 `Module.cprologues`；C 体函数保持 `body == NULL`，所有"没有 extC 体"的
   判断对 C 体正好成立。
3. 检查器：`check_cbody.c` 的六条拒绝、签名字形、跨文件诊断切 `Ctx`、`extc_` 名撞车检查。
4. 类型映射：`ttCBodySigType` 与生成侧的 `cBodyParamList` 共用同一张表（slice 拆两个参数）。
5. 发射：`207-inline-c.inc`——文件级前言原文照发、原型先发、定义带 `#line` 与 `static inline`。
6. effects：`collectEffects` 的 `extern!` 分支同时覆盖 C 体；`noeffects` 在 parser 里整条消费。
7. trap：`EXTC_C_TRAP` 按需发，接 `extc_trapMsg` 与源位置。
8. 命名：`extc_` 与 `__extc_c_` 两个前缀。
9. 闸门：`tools/check_inline_c.py`、`stdlib/inline-c.tsv` 与三种注入反证。
10. 生成物：`--dump-c-bodies` 由发射器实现（只有它知道类型的 C 拼写）。
11. 文档：手册"内联 C"章、特性总表一行、本稿。
12. 加载器：`std::sys::rt` 与 `std::sys::thr` 的按需装入（token 词表、入口文件单独扫、诊断丢弃）。
13. 台账：`stdlib/platform-seam.tsv` 与 `tools/check_platform_seam.py`（双向对账、剥注释、五例自证）。

## 与并发的交汇

P2 与 P3 搬完以后，通道、快照与线程运行期的策略点都能被 TSan 的源码级报告指到具体函数，并发
运行期的缺陷可以直接在可读的 C 里改，而不用在 `bufPuts` 的字符串字面量里改。留下的字符串都是
跳转形状与类型搬运，改它们的动机是布局不是策略。
