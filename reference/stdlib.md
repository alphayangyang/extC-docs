# 标准库现状

> 状态：**当前口径** · 对应 extC 0.0.1-alpha · 最后核对 2026-11-23
本文只写**现在有什么 / 怎么用**：每一句都能指到**源码位置**或**一条能跑的判据**。
待做不在这里（见 [`../TODO.md`](../plans/TODO.md)），历史不在这里（见开发历史 [`README.md`](../devlog/changelog/README.md)）。

## 目录（导入路径）

| 你写 | 得到什么 |
|---|---|
| `use std::io` | 控制台与文件 I/O（**门面**：实现分在 `std/io.extc`、`std/io/fmt.extc`、`std/io/err.extc`） |
| `use std::data::map` | 有序映射容器 |
| `use std::data::partitioned` | 分片哈希表：8 份 `hashMap` + 按 key 路由，一片可以整张搬给任务 |
| `use std::hash::digest` | SHA-256 |
| `use std::coro::scheduler` | 协程调度器 |
| `use std::tui` | 终端屏幕对象与按键解码（raw 模式 + ANSI） |
| `use std::env` | 环境变量（只读：`getenv`） |
| `use std::proc` | 进程：`fork` / `wait` / 绑核，以及 `child`（起子进程、双向说话） |

`use a::b` 找的就是文件 `a/b.extc`；搜索顺序是**入口文件所在目录 → 每个 `-I <dir>` → 标准库目录**
（标准库目录 = `$EXTC_STD`，没设就是 `extc` 可执行文件旁边的 `../stdlib`）。
出错时编译器把这些候选原样列出来。

**一个文件一个模块**：文件名默认就是模块名，文件第一行可以写 `module a::b` 改它的
**身份**（生成 C 的前缀随之变），路径仍只负责找文件。目录本身不是模块：

```text
$ extc --build -o /dev/null std-d-e6.extc        # 文件里写 `use alpha2`，磁盘上只有 alpha2/inner.extc
error: cannot find module `alpha2` (imported by std-d-e6.extc)
note:  `use a::b` looks for a file `a/b.extc`. Searched:
        ./alpha2.extc
        <仓库>/stdlib/alpha2.extc
```

## 1. prelude：不用 `use` 就能用

prelude 是编译器在每个编译单元前先过一遍的一段 extC 源码。
下面这些名字**不写任何 `use`** 就能用：

| 名字 | 是什么 |
|---|---|
| `unit` | 空载荷：`result<unit, E>` 的"成功但没有值"那一格 |
| `option<T>` | `\| none \| some(T)`；零值 = `none`；取值的路只有 `match` 与 `?` |
| `result<T, E>` | `\| failure(E) \| success(T)`；零值 = `failure(E 的零值)` |
| `slice<T>` | `{ data: ref T, len: i64 }`；`s[i]` 是语言语法，越界带位置 trap；`hasAt(i)` 只问边界、不取值 |

| `pcg32` | 显式状态的随机数引擎：`pcg32::seeded(42)` · `pcg32::withStream(seed, stream)` · `next()` · `nextBounded(bound)`（0 到 bound−1，用拒绝采样避开取模偏置）|
| `nextFloat()` / `shuffle(a)` | 0.0–1.0 的浮点、i32 视图原地洗牌（都是生成器的方法：`r.nextFloat()`）|
| `coroutine<A, B>` | 协程的**接口标记**（帧由编译器按协程函数合成，不要拿它当变量类型） |
| `domain` | 域的**接口标记**，方法由编译器合成，库侧在 `std::sys::domain` |

`print(x)` / `println(x)` 是内建，可以随便用：任何可打印值都行（`string` 按字节写出），
与 `io::cout` 共用同一个输出缓冲，混写顺序与源码一致。要"带条件的流"（`cerr`、`stringio`、
自定义 `ostream`）时用 `io::cout` 那一套。
`io::print(x)` / `io::println(x)` 是**同一个打印器**的模块拼写：`io::println(42)`、`io::println(true)`、
`io::println(f"n = {n}")` 都行，不必先转成字节视图。

| 名字 | 是什么 |
|---|---|
| `assert(cond)` / `assertMsg(cond, msg)` | 条件不成立就 `trap`（报文带文件与行号）；`@inline`，`-O2` 下没有调用 |
| `unreachable()` | 等价于 `trap("unreachable code was reached")`，给"这里到不了"用 |
| 数字方法 | `n.abs()` · `n.min(o)` · `n.max(o)` · `n.clamp(lo, hi)`（`i64`/`i32`/`f64`） |
| `u64` 的位操作 | `x.popcount()`（置位数）· `x.clz()` / `x.ctz()`（前导 / 尾部零位数；`x == 0` 时都返回 `64`）· `x.min(o)` / `x.max(o)`；纯位运算实现，不需要额外运行期 |
| 数字转换 | `i64::toF64` · `i64::toI32` · `i32::toI64`（显式转换仍是 `f64(n)` 那种写法） |

文本方法挂在**字节视图**上，所以字符串字面量直接能点出来（不用先 `string::from`）：
`"  x  ".trim()` / `.trimStart()` / `.trimEnd()` / `.split(",")` / `.find(s)` / `.contains(s)` /
`.startsWith(s)` / `.endsWith(s)` / `.toI64()` / `.toF64()` / `.len()` / `.isEmpty()`；
`string` 上同名方法走同一份实现。视图的 `data`/`len` 由编译器构造，**不能赋值**（`mut slice` 也不行）。


## 2. `stl::*`：容器

容器的**存储字段**大多标了 `@private`（`map` 的七块平坦列、`hashMap` 的三列块、`string` 的缓冲句柄）；
需要按位置读写的子系统走容器自己暴露的方法（`map.keyAt` / `hashMap.liveAt` / `string.view` 一类）。
这些字段**不是 API**：宽度、布局、语义都可能随实现变化，用户代码按容器的方法写。

导入名就是 `stl::<文件名>`：`use std::data::vector`、`use std::data::hashMap`、`use std::text::string`……

这一族现在分两代存储：

- **`vector<T>`、`buf<T>`、`string`**：存储由**缓冲区基质**发给值本身（[BUF-INVARIANT](../design/BUF-INVARIANT.md)
  「基质本身的账：回收量子、span 快路、要不要带锁」到「string 用基质，但不持有 buf 字段」）—— 小载荷走 16 B…64 KiB 的密排槽，大载荷走 2 MiB 量子的地址预留，值自己被 `@drop` 时
  把整片还回去。`vector<T>` / `buf<T>` 是 `@noCopy`：`var b = a` 是**转移**，要独立副本写 `clone()`。
  `string` 是 `@value`：拷贝即深拷贝（`clone()` 与按值传递都建新值），所以两份永远不共享。
- **`hashMap` / `hashSet`**：三列平坦存储（键列、值列、控制字节列，都是 `block<T>`），是一个值自己的
  存储，`@noCopy`：`var b = a` 是**转移**，要独立副本写 `clone()`。元素所有权接上（元素进容器是移动，
  `clear`/`compact`/`release`/`remove` 逐元素跑钩子），所以 `hashMap<string, i32>` 这类拥有元素的容器可用。
- **`map` / `set` 系列**：B+ 树的七块平坦列（键、值、子、节点标量）全部是 `block<T>`，同样 `@noCopy`、
  元素所有权已接；`release()` 整批归还，`shrinkToFit()` 缩高水位。
- **`partitionedMap<K, V>`**：不引入新存储 —— 定长数组里的 8 份 `hashMap<K, V>`（每片仍是自己的
  三列块），加一格「这片在外借」的簿记。`@noCopy` + `@owning`：没有片在外借时整表可以整体搬到
  另一个任务，读写的仍然是普通哈希表。

这些容器的存储是它们**自己的**，不是帧里的一段：换缓冲时旧片当场归还，所以"反复建、反复丢"是
稳态内存。三种存储（帧、缓冲区基质、对象表）各自适合什么、以及选错的代价，见[内存模型](../design/MEMORY-MODEL.md)。

### `vector<T>`：动态数组

`vector<T>`（`std::data::vector`）是通用动态数组，存储是内部持有的 `buf<T>`。

| 项 | 语义 |
|---|---|
| 存储来源 | 一片地址预留（`buf<T>`，[BUF-INVARIANT](../design/BUF-INVARIANT.md)） |
| 所有权 | `noCopy`：`var b = a` 是转移，同时只有一个名字 |
| 容量怎么涨 | **1.5 倍、原地长**（撞到预留上限才搬一次家，`relocations()` 数次数） |
| 能不能装引用 | 能：写元素时经运行期的**外部边表**登记（键 = 槽地址），结构动作按区间撤销 |
| 取内容 | `view()` 借出 `[0, len)` 的只读视图、`viewMut()` 借出可写视图；要独立拷贝用 `snapshot()` |
| 深拷贝 | `clone()`；按内容比较直接写 `v == w`（`==` 的两个形参都是 `ref`，不复制），`v.view() == w.view()` 也行 |
| 收尾 | `shrinkToFit()`（尾部页还给系统）/ `release()`（整片预留还回，`drop` 也走这里） |
| 迭代顺序 | 插入序（dense 连续） |

`vector` 的方法：`withCap` · `new` · `len` · `capacity` · `maxCapacity` · `relocations` ·
`isEmpty` · `get`（给 `option<T>`） · `set`（越界返回 `false`，不 trap） · `[]` / `[]=`（越界 trap） ·
`push` · `insert(i, v)` · `removeAt(i)` · `truncate(k)` · `pop` · `reserve(more)` ·
`view`（只读视图） · `viewMut`（可写视图） · `snapshot`（拷贝） · `clone`（深拷贝） · `shrink` ·
`clear` · `release` · `borrow` · `contains(v)` · `indexOf(v)`（给 `option<i64>`） · `sort`（升序） · `reverse` · `fill(v)` · `==`（按内容比较，不复制）。`vector::from(xs)` 从一段视图拷出一个容器。

结构动作的越界口径：`insert` 合法范围是 `[0, len]`，越界给 `false`；`removeAt` 越界给 `none`，
否则返回被移出的元素；`truncate(k)` 把长度收到 `k`（被丢的元素跑 `drop`，容量不动）。

所有权是**转移**语义：`var b = a` 之后 `a` 不能再读（编译错），要两份独立存储写
`var b = a.clone()`。`tests/stl/clone.extc` ④ 就是这一条。

```extc
use std::io
use std::data::vector
fn main() -> i32 {
    var v: vector<i64> = vector<i64>::new()
    v.push(i64(3))  v.push(i64(1))  v.push(i64(2))
    let s = v.snapshot()
    io::cout << "vector n=" << v.len() << " cap=" << v.capacity() << " sum=" << (s[0] + s[1] + s[2]) << "\n"
    return 0
}
```
实测：`vector n=3 cap=4 sum=6`。
```extc
use std::io
use std::data::vector
fn show(v: ref vector<i64>) {
    var i: i64 = 0
    while i < v.len() {
        io::cout << v[i]
        if i + 1 < v.len() { io::cout << "," }
        i = i + 1
    }
}
fn main() -> i32 {
    var v: vector<i64> = vector<i64>::new()
    v.push(i64(3))  v.push(i64(1))  v.push(i64(2))
    io::cout << v.contains(i64(3)) << " " << v.contains(i64(9)) << "\n"
    match v.indexOf(i64(2)) { some(i) => { io::cout << "first 2 at " << i << "\n" } none => { io::cout << "absent\n" } }
    v.sort()
    show(ref v)  io::cout << "\n"
    v.reverse()
    show(ref v)  io::cout << "\n"
    var w: vector<i64> = v.clone()
    io::cout << (v == w) << " " << (v != w) << "\n"
    v.fill(i64(7))
    show(ref v)  io::cout << "\n"
    return 0
}
```
实测：第一行 `true false`、命中的下标 `2`、排序后 `1,2,3`、反转后 `3,2,1`、
`v == w` 为 `true`（比较不复制）、`fill` 之后 `7,7,7`。

排序的口径：`sort` 是 `seq::sort` 的包装，要求元素类型定义了 `<`；
元素没有 `<` 时**编译期**就报错（不是运行期什么都不做）：先给元素类型写 `fn <`，再调 `sort`。


### `buf<T>`：**拥有**一片地址预留的可增长缓冲区

`buf<T>`（`std::data::buf`）把自己的存储做成一片**地址预留**，不是一块板块：每个 `buf` 恰好持有一片预留，
元素 `i` 的地址恒为 `base + i*sizeof(T)`。

- 预留是**地址空间，不是内存**：没写过的页不驻留。
- 在预留内增长（`push` 推进长度、`reserve` 推高容量）**不拷贝**，地址不动；页由第一次写提交。
- 长度撞到预留上限 `maxCapacity()` 时才**搬一次家**：新预留按 16 倍长，拷 `len` 个元素，旧的当场还；
  `relocations()` 数搬家的次数。
- `shrink(k)` 把 `[k, cap)` 的页还给操作系统（地址不变，再写会重新提交）；`clear()` 只把长度归零。
- `@drop` 把整片预留还掉；`release()` 是同一个动作的公开入口（第二次调用是空操作）。

| | `vector<T>` | `buf<T>` |
|---|---|---|
| 存储来源 | 一片地址预留（内部持有一个 `buf<T>`） | 自己的一片地址预留 |
| 所有权 | `@noCopy`：值位置出现即**转移**，同时只有一个名字 | `@noCopy`：同上 |
| 增长 | 预留内**只推长度**；撞到预留上限才搬一次家 | 预留内**只推长度**；撞到预留上限才搬一次家 |
| 额外语义 | 下标形状、`get`/`set`（越界不 trap）、`shrink` 下限 4 | 只有长度；越界由调用者负责 |
| 离开作用域 | `@drop` 自动交还（经 `buf`） | `@drop` 自动交还 |

方法（都是成员函数，`self` 是被调的那个缓冲区）：

| 方法 | 语义 |
|---|---|
| `withCap(c)` | 建一个长度 0、容量 `c` 的 `buf`（`new T[n]` 是它的另一种写法） |
| `len()` / `capacity()` / `maxCapacity()` | 长度 / 容量 / 这片预留最多能装多少元素 |
| `push(v)` | 末尾追加一个；容量不够就先在预留内推容量 |
| `pop()` | 弹掉末尾一个，返回 `?T`（空时 `null`） |
| `view()` / `viewMut()` | 借出 `slice<T>` / `mut slice<T>`，看到的正好是 `[0, len)` |
| `reserve(n)` | 保证容量至少 `n`；在预留内不动地址，超出预留就搬家（逐段拷、拷完一段丢源一段，峰值 = 一份 + 一块） |
| `shrink(k)` | 容量收到 `k`（`k` 夹到 `[len, cap]`），丢页但地址不变 |
| `clear()` | 长度归零，容量与地址都不动 |
| `relocations()` / `reservedBytes()` | 搬家次数 / 这片预留的字节数（按分配到的块算） |
| `release()` | 把整片预留还回去；`@drop` 会再调一次，第二次是空操作 |
| `borrow()` | 冻结位：借出期间搬家会在运行期 `trap`（`buf_frozen.extc`） |
| `clone()` | 复制一份独立存储 |
| `buf::bufLive()` | 模块函数：本进程所有 `buf` 当前握着的预留总字节数（账本，用来查泄漏） |

视图的有效性只有一条：**搬家让旧视图失效**。同一块内“借出后改变存储身份”在编译期就被拒；
跨函数的情形由 `borrow()` 的运行期守卫兜住。完整的语义与不变量见 `../design/BUF-INVARIANT.md`。
**元素含引用时**（例如 `buf<mut ref node>`）：存储仍不是回收器的槽，元素里的引用登记在一张
「槽地址键」的外部边表里（一条槽一条，24 B）；`shrink` / `clear` / `release` / 搬家会**撤销**
被丢元素占的那一段边，所以反复 `withCap`+`release` 的循环不会让表随轮数增长。
`pop()` 不撤边（取出的元素由调用方持有，那条登记在该槽下一次被写时改正）。
元素不含引用的 `buf<i64>` 一条都不进表；不带回收运行期的程序，这条桥编成空操作。
判据：`tests/gc-p0` 的 G21（50k 与 800k 轮 RSS 持平）与 `tests/reclaim` 的 `t_pinRange`。

<!-- fragment -->
```extc
use std::data::buf

var b: buf<i64> = buf<i64>::withCap(4)
var i: i64 = 0
while i < 100000 { b.push(i)  i = i + 1 }
println("len=", b.len(), " cap=", b.capacity(), " max=", b.maxCapacity(),
        " moves=", b.relocations(), " reservedKiB=", i64(b.reservedBytes()) / 1024,
        " liveKiB=", buf::bufLive() / 1024)
```

实测：`len=100000 cap=138255 max=262144 moves=0 reservedKiB=2048 liveKiB=2048` —— 10 万次 push 一次都没搬家
（容量在预留内推着走），而 RSS 只有 2.6 MB：2 MiB 的预留里只碰过几页。

判据在 `tests/stl/buf.extc`（增长与视图）、`buf_new.extc`（`new T[n]` 构造）、`buf_adv.extc`（跨函数借用）、
`buf_struct.extc`（结构体元素）、`buf_frozen.extc`（借出期间搬家会 trap）、`buf_churn_a/b.extc`（账本回零）、
`buf_fuzz.extc`（随机顺序释放 + 账本恒等）、`buf_huge.extc`（1 GiB 预留只驻留碰过的页）；
与 C++ 的对照见 `bench/buf/RESULTS.md`。
### 编辑字符串：`replace` / `erase` / `insert` / `findFrom` / `rfind` / `count` / `toUpper`

`string` 是**拥有**的字节串，下面这些方法都在原地改自己（`self: mut ref string`），不造新串：

| 方法 | 语义 | 返回值 |
|---|---|---|
| `erase(lo, hi)` | 删掉 `[lo, hi)`，后面往前挪 | 删掉的字节数 |
| `insert(at, s)` | 在 `at` 处插入一段字节（夹到 `[0, n]`） | — |
| `replace(needle, with)` | 把所有出现处换掉（**等长原地改写，变长重建**） | 替换次数 |
| `replaceFirst(needle, with)` | 只换第一处 | `bool` |
| `findFrom(start, needle)` | 从 `start` 往后找 | `?i64` |
| `rfind(needle)` | 最后一次出现 | `?i64` |
| `count(needle)` | 不重叠出现次数 | `i64` |
| `toUpper()` / `toLower()` | ASCII 折叠（非 ASCII 字节原样） | — |
| `setAt(i, b)` | 写下标一个字节 | `bool`（越界 `false`） |

<!-- fragment -->
```extc
var s: string = string::from("Hello, World! Hello there.")
let n = s.replace("Hello", "Bye")       /* 2，等长 ⇒ 原地 */
s.erase(0, 5)                           /* 删掉 "Bye, " 这一段 */
s.insert(0, "[")
s.toUpper()
```

判据在 `tests/stl/stringEdit.extc`（单行输出逐字段对齐），ASan 也扫这一份。

### 从 `slice` 迁到 `buf<T>`：三步

`slice<T>` 是借用，`buf<T>` 是拥有。把"本块自己 `new` 出来的缓冲区"改写成 `buf` 只要三步：

<!-- fragment -->
```extc
use std::data::buf

/* 之前：所有权说不出来 —— `buf` 这个名字看着像借来的，其实是唯一一份 */
var v: mut slice<u8> = new u8[64]

/* 之后：先建拥有者，再在需要视图的地方借出来 */
var v2: buf<u8> = new u8[64]
let w: mut slice<u8> = v2.viewMut()
```

编译器可以用 `-Wowned-view` 帮你找出现场：它对"把 `new T[n]` 直接存进 `slice` 变量"逐个报一句，
提示改成 `buf<T>`。默认关着，因为语料里这种写法还很多，开关只在一个文件正在改写时有用。

判据在 `tests/warnings/flag/owned_view.extc`：不开开关不响、开了必须响、`-w` 能关掉。

### 自己写一个容器：持有 `buf<T>` 或 `dense::block<T>`

`vector`、`string`、`hashMap` / `hashSet`、`map` / `set`、`linMap` / `linSet` 的存储都在缓冲区基质上（各自的类型化块或地址预留，见 [BUF-INVARIANT](../design/BUF-INVARIANT.md) 与 [HASHMAP](../design/HASHMAP.md)）。要写一个新的可增长容器，持有 `buf<T>`：预留内 0 拷贝增长、撞上限搬一次家、结构动作按区间撤边；平坦列式结构用 `dense::block<T>`：容量固定、整块归还、`growTo` 搬家不拷贝。存储跟着值走（`noCopy` + `drop`），不依赖作用域尾部的任何登记。

### `string` + `stringio`：连续字节串与流式读写

`string` 是 **SSO 字节串**：内联 16 字节，写满第 17 个字节才向缓冲区基质要存储（≤ 64 KiB 拿一个
密排槽，更大拿 2 MiB 量子的地址预留）；`cap == 0` 就是"还在内联"。零值合法且零分配，`release()`
把整片还回去。

两个容量数要分清：`capacity()` 报的是**答应给调用者的字节数**，基质实际给的片可能更大（尺寸类或
量子），所以 `grow()` 只要新容量还在同一片里就只抬这个数、不搬字节；`shrinkToFit()` 只在片比需要的容量
大一倍以上时才搬一次家。`clone()` 一次要到刚好装下的容量，不走 1.5 倍逐级扩容。

| 方法 | 签名 |
|---|---|
| 构造 | `string::withCapacity(c)` · 模块级 `string::withCap(c)` / `new()` / `empty()` / `from(b)` / `fromI64(n)` / `fromU64(n)` |
| 读数 | `len` · `capacity` · `isEmpty` · `at(i) -> ?u8` |
| 取内容 | `snapshot() -> slice<u8>`（**拷一份**）、`subView(lo, hi) -> slice<u8>`、`sub(lo, hi)` |
| 拷贝 | `clone()`（内联态出来的仍是内联串） |
| 比较 | `==` / `<`，右边可以是 `string` 也可以是 `slice<u8>`（所以 `s == "abc"` 成立）；**两边都借**（`ref string` / 视图），不拷贝 |
| 拼接 | `concat(slice<u8>) -> string`（传 `string` 会自动借出字节视图，不拷贝）、就地 `append(slice<u8>)`、`push(u8)`、`appendByte` |
| 运算符 | `a + b`：返回**新值**的拼接。右操作数可以是 `slice<u8>`、`string`（按引用借，不拷贝）、整数（按十进制）、`f64`/`f32`（6 位小数，`stringio` 里）或 `bool`；要求 `a` 是 `string`。分配落在调用点的 arena 上，可以在函数里拼完返回 |
| 追加数字 | `appendI64(v)` · `appendU64(v)`；`appendF64(x, prec)`（在 `stringio` 里，定点 `prec` 位小数，上限 20）。拼一行报表少一次临时 `string` |
| 借出视图 | `view()`：只读字节视图，**不拷贝**；收 `slice<u8>` 的形参因此可以直接传 `string`（自动借出）。要独立拷贝仍写 `snapshot()` |
| 直接打印 | `io::cout << s`（`string` 的 `<<` 重载在 `std::text::string` 里且收 `ref string`，`use std::text::string` 就够，不用写 `s.snapshot()`，也不复制） |
| 查找 | `find(needle) -> ?i64`（无匹配 `none`）、`contains`、`startsWith`、`endsWith`、`hash()` |
| 容量 | `grow()`（1.5 倍）、`shrinkToFit()`、`clear()`、`release()`、`removeFront(n)` |
| 解析 | `string::toI64(b) -> ?i64`；`string::toF64(b) -> ?f64`（整数/小数/指数写法，至少一位数字；不接受 `.5`、`inf`、`nan`、十六进制） |
| 切分 | `string::split(s: slice<u8>, sep: slice<u8>) -> vector<slice<u8>>`（每段是 `s` 的零拷贝视图；空 `sep` 返回空数组；末尾空段也入列 ⇒ 段数 = 出现次数 + 1；先 `use std::data::vector`）|
| 拼接 | `string::join(parts: slice<slice<u8>>, sep: slice<u8>) -> string`（空数组给空串；`sep` 可以是空视图；一次按总长分配）|
| 裁剪 | `string::trim(s)` / `trimStart(s)` / `trimEnd(s)`：去掉两端 ASCII 空白（空格、`\t`、`\n`、`\r`、`\v`、`\f`），返回**原缓冲视图**（零拷贝）|
| 比两段字节 | `bytesEq(a, b)` / `bytesLt(a, b)`（模块级关联函数，直接比两段 `slice<u8>`）|

**拿到内容只有 `snapshot()` 一条路（拷贝）**：池里不放视图出去。
`string` 的 `hash()` + `==` 齐了，所以它能直接当 `hashMap` 的键。

`std::text::stringio` 用 `impl` 块把流式读写挂到 `string` 与 `io::istream` / `fs::ifstream` 上
（`io::cout << s` 的重载挂在 `std::text::string` 自己身上，所以打印只需要 `use std::text::string`，
这里列的是读与格式化）：

| 名字 | 签名 |
|---|---|
| `string::readLineFrom` | `fn readLineFrom(self: mut ref string, r: mut ref io::reader) -> result<i64, io::ioError>` |
| `string::readAllFrom` | `fn readAllFrom(self: mut ref string, r: mut ref io::reader) -> result<i64, io::ioError>` |
| `string::writeTo` / `writeLineTo` | `fn writeTo(self: ref string, w: mut ref io::writer) -> result<i64, io::ioError>` |
| `io::istream >> string` / `fs::ifstream >> string` | 读一行（`\n` 与 CRLF 的 `\r` 都不算内容），**目标被替换** |
| `string::readLine()` | `fn readLine() -> ?string`：从控制台读一行（自带 `io::inSync()` 的取还，读完调 `r.save()` 把控制台保存点挪到读到的位置；行尾 CRLF 不算内容；空行是 `some("")`，**EOF 才给 `none`**）|
| `string::readAll()` | `fn readAll() -> ?string`：把控制台剩下的输入一次读完（错误给 `none`）|
| `string::fromF64` | `fn fromF64(x: f64, prec: i64) -> string`：定点格式化成字符串（`prec` 位小数、四舍五入；`prec` 上限 20）|
| `string::padText` | `fn padText(v: slice<u8>, width: i64, fill: u8, align: i64) -> string`：按字节宽度排版（`align` 用 `io::LEFT`/`io::RIGHT`/`io::CENTER`；宽度不够不截断）—— 值 f-string 的 `{s:>8}` 走它 |
| `string::padI64` | `fn padI64(v: i64, width: i64, fill: u8, align: i64) -> string`：整数排版；`0` 填充时符号在前（`-5` 宽 4 ⇒ `-005`）—— 值 f-string 的 `{n:>4}` / `{n:03}` 走它 |
| `string::padU64` | `fn padU64(v: u64, width: i64, fill: u8, align: i64) -> string`：无符号版本的整数排版（没有符号位，零填充就是纯前导 0）—— 值 f-string 的 `{u:>4}` / `{u:03}` 走它 |
| `string::padF64` | `fn padF64(x: f64, width: i64, prec: i64, fill: u8, align: i64) -> string`：定点 + 排版（`prec` 上限 20）—— 值 f-string 的 `{x:8.2f}` 走它 |

<!-- no-run: 需要当前目录的 std-e-in.txt 夹具 -->
```extc
use std::io
use std::fs
use std::text::string

fn main() -> i32 {
    var r: fs::ifstream = fs::openRead("std-e-in.txt")?     // 内容 "alpha\nbeta\n"
    var s: string
    let n1 = s.readLineFrom(r.reader())?
    let n2 = s.readAllFrom(r.reader())?
    r.close()?
    io::cout << "n1=" << n1 << " n2=" << n2 << " s=" << s.snapshot() << "\n"
    return 0
}
```
实测：`n1=5 n2=5 s=alphabeta`（第一行不含换行）。

> 实测的坑：同一个程序里 `use std::data::map` + `use std::text::string`，并且真的实例化
> `linMap<i64, slice<u8>>`（`slice<u8>` 做值）时，生成的 C 里 `option_slice_u8` 会**重复定义**，
> C 编译失败。最小复现见本页末尾"今天会咬人的组合"第 3 条。

### `map` / `set`：**有序**（B+ 树）

裸名给**有序**实现：`map` / `set` 有序，`hashMap` / `hashSet` 哈希。

`map<K, V>` 是 ORDER（16 键/节点）的 B+ 树，叶子按 `next` 串成链，所以
**按序遍历就是扫连续内存**；`cnt` 让 `keyAt` / `valAt` / `lowerBound` 变成 O(log n) 的排名查询。**有序性来自键类型的 `<`**，`==` 由 `!(a<b) && !(b<a)` 派生。

| 方法 | 签名 |
|---|---|
| `withCap` / `new` | `fn withCap(want: i64) -> map<K, V>` / `fn new() -> map<K, V>` |
| `len` / `capacity` 之类 | `len` · `nodeCount` · `capacity` · `height` |
| `contains` / `get` / `[]` | `fn get(...) -> ?V`；缺键给 `none`（**不插入默认值**） |
| `put` / `[]=` | `fn put(self: mut ref map<K, V>, k: K, v: V) -> bool`；**true = 键本来就在**（覆盖） |
| `remove` | 返回是否删掉了；会借/并再平衡 |
| 排名 | `lowerBound(k)`（严格小于 k 的个数）· `keyAt(i)` / `valAt(i)`（第 i 小） · `rankAt(i)` |
| 两端 | `firstKey()` / `lastKey() -> ?K` |
| `clone` / `clear` / `shrink` / `release` | 深拷贝、清空、缩高水位、整批还池 |

`set<T>` 就是"值丢掉"的 `map<T, u8>`：**一个实现，不会漂**。`withCap` · `new` · `len` · `contains` · `put`（**true = 新元素**） ·
`remove` · `lowerBound` · `first` / `last` · `at(i)`（第 i 小） · `clone` · `clear`。

```extc
use std::io
use std::data::map
fn main() -> i32 {
    var m: map<i64, i64> = map<i64, i64>::new()
    m.put(i64(2), i64(20))  m.put(i64(1), i64(10))
    io::cout << "map len=" << m.len() << " first=" << (m.firstKey() ?? -1) << " at0=" << m.keyAt(i64(0)) << "\n"
    return 0
}
```
实测：`map len=2 first=1 at0=1`。

```extc
use std::io
use std::data::map
fn main() -> i32 {
    var s: map<i64, bool> = map<i64, bool>::withCap(i64(4))
    s.put(i64(4), true)
    s.put(i64(2), true)
    io::cout << "lb3=" << s.lowerBound(i64(3)) << " has2=" << s.contains(i64(2)) << "\n"
    return 0
}
```
实测：`lb3=1 has2=true`。

### `hashMap` / `hashSet`：哈希

`hashMap<K, V>` 的键是**任何有 `hash()` 与 `==` 的类型**（`i64`、`string`、自己写了 `fn hash` 的 struct 都行）；
`K = i64` 时有薄包装 `hashMapI64<V>`，模块级 `hashI64(k)` 就是它的哈希。

形态（设计见 [HASHMAP](../design/HASHMAP.md)）：**三列同长的平坦存储** —— `keys: block<K>`、
`vals: block<V>`、`tag: block<u8>`。一个桶 `1 + sizeof(K) + sizeof(V)` 字节；没有值列、没有反向列、
没有槽元数据、没有句柄、没有世代。`tag[i] == 0` 是空桶，非零是该键哈希的 7 位片段（h2）加一 ——
探测先比 `tag`，只有对上才碰键列。容量**不是 2 的幂**：桶号是「乘取高位」
`((h >> 32) * cap) >> 32`，装载率 `17/20`；删除走 Knuth 回移（**没有墓碑**，也没有清墓碑的重建）；
增长是**全量重哈希**（与 C++ `unordered_map`、Rust `std::HashMap` 同一档，摊还 O(1)；要避开就在
`withCap` 一次给够）。

| 方法 | 签名 |
|---|---|
| `withCap` | `fn withCap(want: i64) -> hashMap<K, V>` |
| `len` / `capacity` / `bytesOf` | 活元素数、桶数、三列字节 |
| `contains` / `get` / `[]` | `fn get(...) -> ?V` |
| `put` / `[]=` | `fn put(k, v) -> bool`；**true = 键本来就在**（值被移动进桶）|
| `remove` / `take` | `fn remove(k) -> bool` / `fn take(k) -> ?V`（搬出去，不是拷）|
| `clear` / `compact` / `release` | 清（容量留着）、按活元素重排到刚好够的容量、整批还回去 |
| 按桶位扫 | `keyAt(i)` / `valAt(i)` / `liveAt(i)`，`i` 走 `[0, capacity())`（**不是插入序**；桶位随重哈希变）|
| 遍历 | `iterKeys()` / `iterValues()` 给遍历器（`iter`/`next`/`value` 三方法，见手册的迭代协议）：`for k in m.iterKeys()`，或 `while it.next() { it.value() }` |
| `clone` | 深拷贝 |

遍历器的名字**不是** `keys` / `values`（那是存储字段名，字段与方法不能同名），也**没有** `iter`：
`for k in m` 会把 `@noCopy` 的表移进隐藏绑定，所以遍历要显式写 `m.iterKeys()`。遍历只读，不改变表，
遍历完表照常可读。`hashMapI64<V>` 有同款 `iterKeys()` / `iterValues()`，键直接是 `i64`。

**没有** `entry` / 按句柄读写 / 稠密值列：不承诺元素地址，要跨结构修改持有引用用 `std::weak`。

<!-- fragment -->
```extc
use std::io
use std::data::hashMap
fn bump(m: mut ref hashMapI64<i64>, k: i64) -> i64 {
    let v: i64 = m.get(k) ?? i64(0)
    let _had: bool = m.put(k, v + i64(1))
    return v + i64(1)
}
```

`hashSetI64` 是"没有值的 map"（值是一格 `u8`），面与 `hashMap` 对齐，
**唯一差别**：`put` 返回 true 表示**新元素**。`withCap` · `len` ·
`contains` · `put` · `remove` · `clear` · `release` · `keyAt` · `liveAt` · `capacity` · `clone`。

```extc
use std::io
use std::data::hashMap
fn main() -> i32 {
    var m: hashMapI64<i64> = hashMapI64<i64>::withCap(i64(4))
    let had0 = m.put(i64(9), i64(90))
    let had1 = m.put(i64(9), i64(91))
    let v = m.get(i64(9)) ?? -1
    io::cout << "had0=" << had0 << " had1=" << had1 << " v=" << v << "\n"
    return 0
}
```
实测：`had0=false had1=true v=91`。

遍历表（元素按桶位顺序，**不是插入序**）：

```extc
use std::data::hashMap

fn main() -> i32 {
    var m: hashMap<i64Key, i64> = hashMap<i64Key, i64>::withCap(i64(8))
    let _a = m.put(i64Key { v: 1 }, i64(10))
    let _b = m.put(i64Key { v: 2 }, i64(20))
    var sum: i64 = 0
    for k in m.iterKeys() { sum += k.v }
    for v in m.iterValues() { sum += v }
    var it = m.iterKeys()
    var n: i64 = 0
    while it.next() { n += 1 }
    println(f"{sum} {n}")
    return 0
}
```
实测：`33 2`。

```extc
use std::io
use std::data::hashMap
fn main() -> i32 {
    var s: hashSetI64 = hashSetI64::withCap(i64(4))
    let a = s.put(i64(5))
    let b = s.put(i64(5))
    io::cout << "new=" << a << " again=" << b << " len=" << s.len() << "\n"
    return 0
}
```
实测：`new=true again=false len=1`。

### `partitionedMap<K, V>`：分片哈希表

`partitionedMap<K, V>`（`std::data::partitioned`）是**8 片 `hashMap<K, V>` 加一次路由**：键落到
哪一片只由 `k.hash()` 决定（`partOf`），片内的表就是普通哈希表 —— 分片不改变任何单表语义。

| 项 | 语义 |
|---|---|
| 形状 | 定长数组 `[8]hashMap<K, V>`，加每片一格「在外借」簿记 |
| 片数 | 8，写在字段类型里（元素引用只给定长数组，数组长度是类型的一部分；`const` 泛型参数只给函数）|
| 路由 | `partOf(k)` = `(k.hash() & HASH_MASK) % 8`，`hash()` 的负数先清符号位 |
| 所有权 | `noCopy` + `owning`：没有片在外借时整表可以整体搬到另一个任务 |
| 线程安全 | **不**：它给的是按片的所有权形状，一片同一时刻只有一个主人 |
| 搬家 | `takeShard(i)` 把一片整张搬出来（容器里那一格变空槽、`onLoan(i)` 为 true），`putShard(i, m)` 装回空槽 |
| 在家 / 外借 | `len` / `capacity` / `bytesOf` / `clear` 只算在家的片；对借走的片调 `shard` / `shardMut` 会 trap |
| 收尾 | `release()` 逐片交还；有片在外借时 trap（那片会被漏掉）|

方法：`withCap(shardCap)`（八片各预留 `shardCap` 个桶）· `parts` · `partOf` ·
`put` / `[]=` · `get` / `[]` · `contains` · `remove` · `take` · `len` · `capacity` ·
`bytesOf` · `clear` · `shard`（只读引用）· `shardMut`（可写引用）· `onLoan` ·
`takeShard` · `putShard` · `release`。

```extc
use std::io
use std::data::hashMap
use std::data::partitioned

fn main() -> i32 {
    var m: partitionedMap<i64, i64> = partitionedMap<i64, i64>::withCap(i64(4))
    var i: i64 = 0
    while i < 40 {
        let _new: bool = m.put(i, i * i64(10))
        i += 1
    }
    let k: i64 = 7
    println("parts=", m.parts(), " part7=", m.partOf(ref k), " len=", m.len(), " get7=", m.get(i64(7)) ?? i64(-1))
    println("shard0=", m.shard(i64(0)).len())
    var taken: hashMap<i64, i64> = m.takeShard(i64(0))
    println("loan=", m.onLoan(i64(0)), " lent=", m.len(), " taken=", taken.len())
    let _back: bool = m.putShard(i64(0), taken)
    println("loan2=", m.onLoan(i64(0)), " len2=", m.len())
    m.release()
    return 0
}
```
实测：`parts=8 part7=0 len=40 get7=70 / shard0=6 / loan=true lent=34 taken=6 / loan2=false len2=40`。

跨任务用法是**按片搬家**，不是共享同一张表：

<!-- fragment -->
```extc
// 主线程：第 i 片整张搬出来，容器里那一格变空槽
var shard: hashMap<i64, i64> = m.takeShard(i)
// 任务：收下这张表，随便读写，再把所有权交回
let back: bool = m.putShard(i, shard)
```

要点：

- 一片同一时刻只有一个主人：`takeShard` 之后容器里那一格是空槽、`onLoan` 为 true，这时
  `len` / `capacity` / `bytesOf` / `clear` 都跳过它，`shard` 会在它上面 trap —— 「一片两个主人」
  在第一时间变成一条能读的诊断，而不是事后的一条数据竞争；
- 交回的路只有 `putShard`：它只填空槽，槽里已经有表就 trap（装进去会丢掉那张表）；
- 跨任务的形状：8 个 handler 各领一片，任务里填表、`join` 交回、主线程装回；条数走通道、
  每片大小走 `shared<T>` 快照发布（`tests/threads/run_partitioned.extc` 是这条判据）；
  `@owning` 让整表在「没有片在外借」时也能直接搬给一个任务；
- 线程模型与所有权规则见 [THREADS](../design/THREADS.md)，单表语义见上面 `hashMap` 一节。
### `linMap` / `linSet`：线性（只要求键上的 `==`）

键不是整数、表又小的时候用它：查找是 O(n) 次 `==`，**不需要 hash**（类型参数上的 `==` 支持，
`hash` 不支持）。存储 **dense 且是插入序**；`remove` 是
**swap-remove**（最后一个填洞）⇒ 删过之后顺序不再保持。

存储是值自己的：两列各是一块 `block<K>` / `block<V>`（见 `std::data::dense`），`var b = a` 是**转移**
（`@noCopy`，要独立副本写 `clone()`）。增长换一块更大的存储、把活前缀搬进去、旧块当场还 —— 表里
不会同时存在两代；`release` 把两块都还回去（之后再调是空操作）。

| 方法 | 签名 |
|---|---|
| `withCap` | `fn withCap(want: i64) -> linMap<K, V>` |
| `len` / `capacity` | `fn len(...) -> i64` / `-> i64` |
| `contains` | `fn contains(...) -> bool`（键在不在；按桶位查找是内部 `findSlot`） |
| `get` / `[]` | `fn get(...) -> ?V` |
| `put` / `[]=` | 插入或覆盖；返回 true = 键本来就在 |
| `remove` | swap-remove；返回是否删掉 |
| `keyAt(i)` / `valAt(i)` | 第 i 个 entry（插入序） |
| `clone` / `clear` / `grow` / `release` | |

`linSet<T>` 是 `linMap<T, unit>` 的薄包装：`withCap` · `add`（返回是否**新加**） ·
`contains` · `remove` · `len` · `clone` · `clear` · `release` · `at(i)`。

```extc
use std::io
use std::data::map
fn main() -> i32 {
    var m: linMap<i64, i64> = linMap<i64, i64>::withCap(i64(4))
    m.put(i64(2), i64(20))
    m.put(i64(1), i64(10))
    io::cout << "n=" << m.len() << " k0=" << m.keyAt(i64(0)) << " v0=" << m.valAt(i64(0)) << " has2=" << m.contains(i64(2)) << "\n"
    return 0
}
```
实测：`n=2 k0=2 v0=20 has2=true`（插入序）。

```extc
use std::io
use std::data::map
fn main() -> i32 {
    var s: linSet<i64> = linSet<i64>::withCap(i64(4))
    s.add(i64(7))
    io::cout << "has=" << s.contains(i64(7)) << " dup=" << s.add(i64(7)) << " len=" << s.len() << " at0=" << s.at(i64(0)) << "\n"
    return 0
}
```
实测：`has=true dup=false len=1 at0=7`。

### `std::data::dense`：块存储（库的地基）

`dense` 是**库内部的地基**，不是给普通程序用的容器：`map` / `set` / `linMap` / `hashMap` 的平坦列建在它上面
（[BUF-INVARIANT](../design/BUF-INVARIANT.md) 「去池化的地基：block<T>」）。它只导出一样东西：`block<T>`。

| 类型 | 一句话 |
|---|---|
| `block<T>` | 一块**拥有的**类型化存储：容量固定、整块归还、`[0, used)` 是元素 |

`block<T>` 的接线面（容器层用；普通程序用上面的容器就够）：

| 名字 | 语义 |
|---|---|
| `withCap(want)` | `fn withCap(want: i64) -> block<T>`：一块至少装 `want` 个元素的存储 |
| `capacity()` / `len()` / `setLen(u)` | 容量 / 现在装着几个元素 / 把 `u` 个槽认作元素（容器自己记账） |
| `bytesOf()` | 这块存储实际握着多少字节（账本口径） |
| `[]` / `[]=` | 读；写一个**空槽**（`elemPut`，不碰旧字节；覆盖活元素先 `dropAt(i)`） |
| `view(from,to)` / `viewMut(from,to)` | 只读 / 可写的元素视图 |
| `take(i)` / `dropAt(i)` | 把元素搬出去 / 就地跑 `@drop` 钩子 |
| `growTo(want)` | 换一块更大的、活前缀逐个**搬**进去、旧块当场还（不拷贝，不出现两个主人） |
| `adopt(ref other)` | 接管另一块的整块内容：旧块当场还、对方变成空块（重建路径用；`@noCopy` 不能按值赋） |
| `release()` | 整块交还（`@drop`；第二次调用是空操作） |

块内存在这里是复用的**脏**内存：只有 `[0, used)` 被认作元素，钩子与撤边只走这一段。写一个**空槽**用
`block::[]=`（内部是 `elemPut` 原语：不碰槽里原来的字节）；覆盖一个**活**元素先 `dropAt(i)` 再写 ——
普通赋值的「先 drop 旧内容」会在脏字节上跑钩子。

判据：`tests/dense/run.sh`（写空槽不碰旧字节、增长搬而不拷、清空还载荷、POD 移出不清零）。

### `sort`：原地比较排序

| 名字 | 签名 |
|---|---|
| `sort<T>` | `fn sort<T>(a: mut slice<T>)` |
| `isSorted<T>` | `fn isSorted<T>(a: slice<T>) -> bool` |

语义：introsort（median-of-three + 深度上限后退到 heapsort），**原地、零分配**，栈是 64 项定长数组；
小区间（≤ 12）走插入排序；**不承诺稳定**；比较用键上的 `<`。
调用点写 `seq::sort(v)`，**不要**写 `seq::sort<i64>(v)`（那会被读成"类型当值"，报
`` `i64` is a type, not a value -- did you mean `i64(x)`? ``）。

```extc
use std::io
use std::data::seq
fn main() -> i32 {
    var a: [5]i64 = [3, 1, 4, 1, 5]
    var v: mut slice<i64> = a[..]
    seq::sort(v)
    io::cout << a[0] << a[1] << a[2] << a[3] << a[4] << " sorted=" << seq::isSorted(v) << "\n"
    return 0
}
```
实测：`11345 sorted=true`。

### `seq`：序列归约

| 名字 | 签名 |
|---|---|
| `sum<T>` | `fn sum<T>(a: slice<T>) -> ?T` |
| `max<T>` | `fn max<T>(a: slice<T>) -> ?T` |
| `min<T>` | `fn min<T>(a: slice<T>) -> ?T` |
| `count<T>` | `fn count<T>(a: slice<T>, v: T) -> i64` |
| `sumBlocksI64` | `fn sumBlocksI64(a: slice<i64>, parts: mut slice<i64>) -> ?i64` |
| `maxBlocksF64` | `fn maxBlocksF64(a: slice<f64>, parts: mut slice<f64>) -> ?f64` |
| `minBlocksF64` | `fn minBlocksF64(a: slice<f64>, parts: mut slice<f64>) -> ?f64` |

语义：只读、**零分配**、顺序就是视图顺序（`sum` 的浮点累加也按从左到右，结果可复现）；
空视图返回 `none`（`count` 返回 0）—— 库不替你决定"空的时候算多少"，用 `??` 或 `match` 接。
`max` / `min` 用 `<` / `>`，相等时保留靠前的那个；`count` 用 `==`。
这些函数只碰 `Thread=0` 的数据，可以原样放进 `parallel::run` 的 worker 里。

`*Blocks*` 三兄弟是**固定分块的并行归约**：`a` 均分成 `parts.len` 段，`par` 让每段在自己的
worker 上算局部结果写进 `parts[b]`，再按段序串行合并。前置条件 `parts.len <= a.len`（每段至少
一个元素），不满足时返回 `none`。只有"结合后与串行逐位相同"的归约才在此列：整数加法（模算术）、
`f64` 的 `max`/`min`（取极值）。**浮点 `sum` 不在**——分块改变加法结合顺序，浮点加法不结合，
结果不能同时保证逐位相同；浮点求和仍用串行 `sum` 或"先算进数组再 `sum`"。典型用法：

```extc
use std::io
use std::data::seq

fn main() -> i32 {
    var a: mut slice<i64> = new i64[i64(4096)]
    var parts: mut slice<i64> = new i64[i64(8)]
    for i in 0..i64(4096) { a[i] = i }
    let s = seq::sumBlocksI64(a, parts) ?? i64(0)
    io::cout << f"s={s}\n"
    return 0
}
```

```extc
use std::io
use std::data::seq

fn main() -> i32 {
    var xs: [4]f64 = [1.0, 2.0, 3.0, 4.5]
    let v: slice<f64> = xs[..]
    let s = seq::sum(v) ?? f64(0.0)
    let mx = seq::max(v) ?? f64(0.0)
    let mn = seq::min(v) ?? f64(0.0)
    io::cout << "sum=" << i64(s * 1000000.0) << " max=" << i64(mx * 1000000.0) << " min=" << i64(mn * 1000000.0) << " c=" << seq::count(v, f64(3.0)) << "\n"
    return 0
}
```
实测：`sum=10500000 max=4500000 min=1000000 c=1`。

### `tensor`：二维 strided 视图（张量的最小一等公民）

| 名字 | 签名 |
|---|---|
| `tensor2<T>` | 结构体：`data: mut slice<T>`、`off`、`rows`、`cols`、`rs`、`cs`（步长以元素为单位） |
| `fromFlat<T>` | `fn fromFlat<T>(data: mut slice<T>, rows: i64, cols: i64) -> ?tensor2<T>` |
| `fromStrided<T>` | `fn fromStrided<T>(data: mut slice<T>, off: i64, rows: i64, cols: i64, rs: i64, cs: i64) -> ?tensor2<T>` |
| `empty<T>` | `fn empty<T>(data: mut slice<T>) -> tensor2<T>` |
| `nRows` / `nCols` / `rowStride` / `colStride` | `fn …(self: ref tensor2<T>) -> i64` |
| `get` / `set` | `fn get(self: ref tensor2<T>, r: i64, c: i64) -> ?T` · `fn set(self: mut ref tensor2<T>, r: i64, c: i64, v: T) -> bool` |
| `fill` | `fn fill(self: mut ref tensor2<T>, v: T)` |
| `sum` | `fn sum(self: ref tensor2<T>) -> ?T`（行主序：r 递增再 c 递增） |
| `transpose` | `fn transpose(self: mut ref tensor2<T>) -> tensor2<T>`（零拷贝：换形状与步长） |
| `subview` | `fn subview(self: mut ref tensor2<T>, r0: i64, c0: i64, rn: i64, cn: i64) -> ?tensor2<T>`（零拷贝：挪起点） |
| `copyFrom` / `addScaled` | `fn copyFrom(self: mut ref tensor2<T>, src: tensor2<T>) -> bool` · `fn addScaled(self: mut ref tensor2<T>, x: tensor2<T>, k: T) -> bool` |

**它是视图，不是容器**：一个 `tensor2<T>` 只有「底层存储 + 起点 + 形状 + 两个步长」，拷贝张量拷贝的是
这几个数（视图按设计共享存储）。元素下标是 `off + r*rs + c*cs`，所以连续矩阵、转置、子矩阵、步长视图
是同一个类型、都不复制数据。构造失败（形状为负、装不下、步长为负、最远元素越界）返回 `none` —— 库不 trap；
`empty` 是给 `??` 用的空视图兜底值。读在 `ref` 上、写在 `mut ref` 上；`fromFlat`/`fromStrided` 收
`mut slice<T>`（要写的张量必须从可写视图建）。表达式位置要写**不带模块前缀**的类型名
（`use std::nd::tensor` 之后 `tensor2<i64>::fromFlat(...)`），这是当前解析器的形状。

```extc
use std::io
use std::nd

fn main() -> i32 {
    var buf: mut slice<i64> = new i64[i64(12)]
    for i in 0..i64(12) { buf[i] = i }
    var m = tensor2<i64>::fromFlat(buf, i64(3), i64(4)) ?? tensor2<i64>::empty(buf)
    let g = m.get(i64(1), i64(2)) ?? i64(-1)
    m.set(i64(1), i64(2), i64(99))
    let s = m.sum() ?? i64(-1)
    var tr = m.transpose()
    let ts = tr.sum() ?? i64(-1)
    var sub = m.subview(i64(1), i64(1), i64(2), i64(3)) ?? tensor2<i64>::empty(buf)
    let ss = sub.sum() ?? i64(-1)
    io::cout << "g=" << g << " s=" << s << " ts=" << ts << " ss=" << ss << "\n"
    return 0
}
```

实测：`g=6 s=159 ts=159 ss=141`。细节见 `stdlib/stl/tensor.extc` 与 `tests/stl/tensor.extc`。

### `nd`：N 维 strided 视图（一个 buffer + 每维步长）

| 名字 | 签名 |
|---|---|
| `ndview<T>` | 结构体：`data: mut slice<T>`、`off`、`rank`、`shape: [8]i64`、`strides: [8]i64`（元素为单位） |
| `ndarray<T>` | 拥有存储的结构体：`data: mut slice<T>`、`rank`、`shape: [8]i64`；`zeros1/zeros2/zeros3/zeros4`、`allocate(rank, shape)`、`empty()` 造它 |
| `view` / `viewMut` | `fn view(self: ref ndarray<T>) -> ndview<T>` · `fn viewMut(self: mut ref ndarray<T>) -> ndview<T>`（零拷贝） |
| `rowMajor<T>` | `fn rowMajor<T>(data: mut slice<T>, rank: i64, shape: [8]i64) -> ndview<T>` |
| `strided<T>` | `fn strided<T>(data: mut slice<T>, off: i64, rank: i64, shape: [8]i64, strides: [8]i64) -> ?ndview<T>` |
| `count` / `isContig` | `fn count(self: ref ndview<T>) -> i64` · `fn isContig(self: ref ndview<T>) -> bool` |
| 逐元素 | `fn filled<T>(v, x)` · `addInto<T>(dst, a, b)` · `subInto<T>` · `mulInto<T>` · `scaleInto<T>(dst, a, k)` · `axpyInto<T>(dst, a, b, k)`（`dst = a + k*b`，全部写到目标、形状不一致返回 `false`） |
| `sumv<T>` | `fn sumv<T>(v: ndview<T>) -> ?T`（行主序：idx[0] 变化最慢；空视图 `none`） |
| `swapDims<T>` / `sub<T>` | `fn swapDims<T>(v, i, j) -> ?ndview<T>`（换维，零拷贝）· `fn sub<T>(v, i) -> ?ndview<T>`（取第 0 维的第 i 片，降一维） |
| `at2<T>` / `set2<T>` / `slice2<T>` | `fn at2<T>(v, i, j) -> T`（读一个元素；维度不足/越界 trap）· `fn set2<T>(v, i, j, x: T)`（写一个元素）· `fn slice2<T>(v, r0, r1, c0, c1) -> ?ndview<T>`（二维子矩形，零拷贝；越界或空区间 `none`）。**下标糖** `v[i, j]` / `v[r0..r1, c0..c1]` 就直译到这两个函数 |

| `at3<T>` / `set3<T>` | `fn at3<T>(v, i, j, k) -> T`（读三维视图一个元素；rank 不足或越界 trap）· `fn set3<T>(v, i, j, k, x: T)`（写一个元素）。**三下标糖** `v[i, j, k]` / `v[i, j, k] = x` / `v[i, j, k] += x` 直译到它们 |

**两下标糖**：`v[i, j]` 读一个元素（等价于 `nd::at2(v, i, j)`，越界 trap），
`v[i, j] = x` 写一个元素（等价于 `nd::set2(v, i, j, x)`；`v[i, j] += x` 一类复合赋值等价于
`nd::set2(v, i, j, nd::at2(v, i, j) + x)`），
`v[r0..r1, c0..c1]` 取一个二维子视图（等价于 `nd::slice2(...)`，越界给 `none`）。
糖只是把这三种写法直译成库函数调用 —— 没有新的语法节点，也没有新的运行期形状，所以转置、步长视图
（`nd::swapDims` 的结果）上同样能用。两下标要求"两个下标"或"两个区间"，一标一区间在编译期就报错。

**三下标糖**：`v[i, j, k]` 读、`v[i, j, k] = x` 写、`v[i, j, k] += x` 复合写都直译成 `nd::at3` /
`nd::set3`（规则与两下标完全相同，只是多一维）。超过三个下标仍报错（先切一个子视图再来）。

**直接写在 `ndarray` 上**：两/三下标糖的接收者可以是 `ndarray<T>` 本身，不必先
`var g: ndview<T> = grid.viewMut()` —— 编译器按需借出视图（读借 `view()`、写借 `viewMut()`），
可写性仍由借用检查把关（`let` 的 `ndarray` 写会报 `cannot assign to …`）。区间形式要兜底时
仍用视图：`nd::sumv(grid[0..1, 0..3] ?? grid.view())`。

**为什么不是 `slice<slice<T>>`**：嵌套切片每层是另一块 buffer 或指向别处的描述符，遍历时每行跳一次地址，
预取器跟不住。这里是一块 buffer + 每维步长，行主序时最内层步长为 1，N 维遍历在内存里仍是一条流；
`swapDims`、`sub`、切片都只改描述符。`rank` 是描述符里的运行期值（上限 8），所以三维、四维不需要整数泛型；
代价是跨函数边界后下标个数由运行期检查。库不 trap：rank 越界、形状为负、装不下返回 `none`。

```extc
use std::io
use std::nd

fn main() -> i32 {
    var a: ndarray<f64> = ndarray<f64>::zeros3(i64(2), i64(3), i64(4)) ?? ndarray<f64>::empty()
    var v: ndview<f64> = a.viewMut()
    nd::filled(v, f64(1.5))
    var b: ndarray<f64> = ndarray<f64>::zeros3(i64(2), i64(3), i64(4)) ?? ndarray<f64>::empty()
    nd::scaleInto(b.viewMut(), a.view(), f64(2.0))
    let s = nd::sumv(a.view()) ?? f64(0.0)
    let t = nd::sumv(b.view()) ?? f64(0.0)
    let tr = nd::sumv(nd::swapDims(a.view(), i64(0), i64(2)) ?? a.view()) ?? f64(0.0)
    io::cout << f"n={v.count()} s={i64(s)} t={i64(t)} tr={i64(tr)}\n"
    return 0
}
```

实测：`n=24 s=36 t=72 tr=36`。细节见 `stdlib/stl/nd.extc` 与 `tests/stl/nd.extc`。

二维视图上可以直接写下标糖（`use std::nd` 之后）：

```extc
// 结果：one=12 sub=66
use std::io
use std::nd

fn main() -> i32 {
    var a: ndarray<f64> = ndarray<f64>::zeros2(3, 4) ?? ndarray<f64>::empty()
    var v: ndview<f64> = a.viewMut()
    for r in 0..3 {
        for c in 0..4 {
            v.data[r * 4 + c] = f64(r * 10 + c)
        }
    }
    let sub: ndview<f64> = v[1..3, 1..3] ?? v
    let s: f64 = nd::sumv(sub) ?? f64(0.0)
    io::cout << f"one={v[1, 2]} sub={s}\n"
    return 0
}
```

## 3. `std::*`：模块

### `std::io`：控制台与缓冲的读写

| 名字 | 签名（节选） |
|---|---|
| `ioError` | `\| readFailed(i32) \| lineTooLong(i64) \| writeFailed(i32) \| notATerminal(i32) \| closed(i32) \| destFull(i64) \| atEof \| notANumber \| outOfRange(i64)` |
| `cout` / `cerr` / `cin` | `ostream { fd: 1 }` / `errStream { }` / `istream { fd: 0 }` |
| `endl` | `let endl: slice<u8> = "\n"` |
| `ostream <<` | `i64` / `i32` / `i16` / `i8` / `u32` / `u16` / `u8` / `f64` / `f32` / `bool` / `slice<u8>` / `mut slice<u8>` |
| `padText` / `padInt` / `padUInt` / `padF` | 宽度 + 填充字节 + `LEFT`/`RIGHT`/`CENTER`（`padUInt` = 无符号整数的流上版本） | ；常量 |
| `writer` | `struct writer { fd, buf, len }`（`@noCopy`）；`write` / `flush` / `cap` |
| `writerOf(fd)` | 造一个带 64 KiB 缓冲的 writer |
| `reader` | `avail` / `buffered` / `fill` / `nextByte` / `eof` / `nextLine` / `nextLineRaw` / `skipSpace` / `nextToken` / `nextInt` |
| `readerOf(fd)` | 造一个带 64 KiB 缓冲的 reader |
| `waitReadable(fd, timeoutMs)` | `fn waitReadable(fd: i32, timeoutMs: i32) -> bool`：`poll(2)` 问「可读了吗」——`0` 只看一眼、负数一直等到可读；EOF 与错误也算可读（真读到什么由 `readSome` 说） |
| `istream >>` | `mut ref i64` / `mut slice<u8>` / `mut ref u8`；`bad()` / `clear()` |
| `flushOut` / `writeBytes` / `writeBytesRaw` | 冲 stdio 侧 / 进 cout 缓冲 / 直写 fd 1 |
| `print` / `println` | `fn print(s: slice<u8>)` / `fn println(s: slice<u8>)`（不用链式写法的一行输出，走 cout 同一缓冲；数字仍用 `io::cout`）|
| `eprint` / `eprintln` | `fn eprint(s: slice<u8>)` / `fn eprintln(s: slice<u8>)`（诊断通道，写 stderr；与 stdout 两条通道分开，`cerr` 是流式写法）|

**程序级单例**：`io::cout`、`io::cerr`、`io::writer` 的缓冲、`fs::fout`/`fs::fin` 以及
`io::fmt` 的格式化暂存（`FMTSTATE`，含 `FMTSTATE.text` 与 `FMTSTATE.pairs`）都是**整个程序一份**的状态，不是线程局部的；
`fs` 的两块缓冲与它们的 fd/位置也收在两个对象里（`fs::OUT`、`fs::IN`）。这不构成隐藏炸弹，
因为语言把它们挡在了唯一能并行的位置之外：`par` 的工作体**不允许调用任何函数**（编译期拒绝，
`tests/errors/` 有负例），所以工作线程碰不到这些缓冲；协程是协作式的，一次 `<<` 是"格式化 + 拷进缓冲"
的连续动作、只在 `yield` 处换人 ⇒ 一行不会被切开（`tests/io/concurrent-write.extc` 钉住这一点）。

低层格式化（`std::io::fmt` 的公开面，`std::io` 与 `std::fs` 共用；名字不带 `p` 前缀，但它们
**没有兼容性承诺**，热路径要用就直接调）：

| 名字 | 一句话 |
|---|---|
| `fmt::padText` / `fmt::fillBytes` | 把 `slice<u8>` 按宽度/填充字节/对齐写进 `FMT` 缓冲；`ostream.padText` 是它的糖 |
| `fmt::fmtF` | 定点格式化一个 `f64`（`|v| >= 1e15` trap）：`f` 说明符与 `padF` 的落点 |
| `fmt::flushCout` | 把 `cout` 缓冲冲给 stdio；`io::flushOut` 就是它 |
| `fmt::pairsReady` | 惰性建好格式化说明符查表（`FMT` 的懒初始化），`print`/`println` 先调它 |

关键语义：

- **EOF 是 `success(0)`，不是错误**；`readFailed` / `lineTooLong` / `writeFailed` / `closed` / `destFull` /
  `notATerminal` 是分开的失败格。
- `io::writer` 有**自己的** 64 KiB 缓冲：不 `flush()` 就退出，里面没冲的字节**丢**
  。
- `nextInt` 会**跳过非数字往前找**（`hello world 99` 读出 99）。
- `cin >> line` / `fin >> line` **不跳过空白**、**不返回长度**。
- 读全是阻塞式 `read(2)`：没有超时、没有非阻塞、没有 select/poll。
- `ostream` 收所有比 `i64` 窄的整数（`i8`/`i16`/`u8`/`u16`/`u32`）与 `f32`：窄位宽无损加宽到
  `i64`/`f64` 再打，调用点不用写 cast。`u64` 走自己的无符号格式化路径（`fmtU64Fast`，不经过
  `i64`，所以 `2^64-1` 打得出来）。`cerr` 与 `cout` 收同一套窄整数（`i8`/`i16`/`i32`/`u8`/`u16`/
  `u32`/`u64`），但**没有 `f64`/`f32`**（stderr 上没有浮点格式化路径）；`cerr`/`cout` 都没有
  `seek` / `tell` / `peek` / `unget`（`grep` 整个 `io.extc` 无这些名字）。

```extc
use std::io
fn main() -> i32 {
    var w: io::writer = io::writerOf(io::STDOUT_FD)
    w.write("writer-line\n")?
    w.flush()?
    io::cout << "cout=" << 42 << " " << 1.5 << " " << true << "\n"
    io::cout.padInt(i64(7), i64(4), u8(48), io::RIGHT) << "|\n"
    io::flushOut()
    io::cerr << "cerr-line\n"
    return 0
}
```
实测 stdout：`writer-line` / `cout=42 1.5 true` / `0007|`；stderr：`cerr-line`。

**控制台对象**：`stdin` / `stdout` / `stderr` 是三个零字段全局对象，方法形态与 `cin` / `cout` / `cerr` **并存**，
而且是同一份缓冲、同一个读位置：一条程序里两种写法可以混着用（`tests/io/console_objects.extc` 钉住顺序）。

| 对象 | 方法 |
|---|---|
| `stdin` | `nextByte` · `nextInt` · `nextI64` · `nextI32` · `nextLine` · `nextLineRaw` · `nextToken` · `skipSpace` · `eof` · `readSome` · `avail` · `buffered` · `bad` · `clear`；`std::text::string` 再给它 `readLine` · `readAll` · `readToken`（三个都返回 `?string`） |
| `stdout` | `print` · `println` · `newline` · `flush` |
| `stderr` | `print` · `println` · `newline` |

读侧的口径：`readLine` / `readAll` / `readToken` 在字符串模块里（`io` 不能反向 `use` 字符串模块）；
`nextInt` 读之前先看下一个非空白字节 —— 输入结束了是 `atEof`，不是数字开头是 `notANumber`，
两者在调用点处理完全不同（一个收工、一个报坏数据）；`nextI32` 超出 `i32` 范围是 `outOfRange(v)`
（**不截断**，`!` 不会把一个错值变成一个合法数）。`nextInt` 会吃掉数字后面的那个换行。

```extc
use std::io
use std::text::string
fn main() -> i32 {
    io::stdout.println("对象形态")
    io::stdout.print("两段")
    io::stdout.newline()
    io::stderr.println("诊断走 stderr")
    io::stdout.flush()
    io::cout << "链式写法照旧" << io::endl
    return 0
}
```
实测 stdout：`对象形态` / `两段` / `链式写法照旧`；stderr：`诊断走 stderr`。

### `std::fs`：打开文件的三个名字

名字里必须能看出**读还是写、原内容还在不在**：

| 做什么 | 名字 | 返回 | 已有内容 |
|---|---|---|---|
| 读 | `fs::openRead(p)` | `fs::ifstream` | 不动 |
| 写（**截断**） | `fs::openWrite(p)` | `fs::ofstream` | 清掉 |
| 写（**追加**） | `fs::openAppend(p)` | `fs::ofstream` | 保留，写在后面 |
| 读全部 | `readAll(f, dest)` | `result<i64, ioError>` | 调用者给地方 |

**两个类型分开**：`fs::ifstream`（读型）· `fs::ofstream`（写型）。
读型上没有 `put`、写型上没有 `readSome` ⇒ **误用编不过**。

用户层代码里**不该出现** `O_*` 平台常量（它们只在 `std::sys::io` 定义）。

补充现状：

| 名字 | 一句话 |
|---|---|
| `ifstream::new` / `readSome` / `readAll` / `reader` / `bad` / `clear` / `close` | 读句柄；`close` 幂等；用到已关句柄是 `closed(fd)` 值，不是 trap |
| `ifstream >> i64 / slice<u8> / u8` | 与 `cin >>` 同一套语义；失败置 `bad()`，目标保持原值 |
| `ofstream::new` / `append` / `put` / `close` | `put` 直接 `write(2)`（**不缓冲**）；`close` 是提交点 |
| `openRead` / `openWrite` / `openAppend` | `openWrite` 带 `O_TRUNC`，`openAppend` 带 `O_APPEND` |
| `fs::fout` / `openOut` / `flushOut` / `closeOut` | **程序级**输出流，带缓冲（`<<` 接受 `slice<u8>` / `mut slice<u8>` / `i64` / `bool`） |
| `fs::fin` / `openIn` / `closeIn` | 程序级输入流 |
| `fs::fout.open` / `flush` / `close` | 程序级输出流的**对象口**（与 `openOut` / `flushOut` / `closeOut` 是同一份状态，混着用也行） |
| `fs::fin.open` / `close` | 程序级输入流的**对象口**（与 `openIn` / `closeIn` 是同一份状态；关过之后可以重开） |
| `outStream::failed` / `inStream::bad` | 失败标志 |

```extc
use std::io
use std::fs
fn main() -> i32 {
    var w: fs::ofstream = fs::openWrite("std-a-fs1.txt")?
    w.put("hello\n")?
    w.close()?
    var a: fs::ofstream = fs::openAppend("std-a-fs1.txt")?
    a.put("again\n")?
    a.close()?
    var r: fs::ifstream = fs::openRead("std-a-fs1.txt")?
    var buf: [64]u8
    let n: i64 = r.readAll(buf[..])?
    r.close()?
    io::cout << "read " << n << " bytes: " << buf[0..n]
    return 0
}
```
实测：`read 12 bytes: hello` ⏎ `again`（截断再追加，两段都在）。
 另有一条闸门：断言 `openRead` / `openAppend` / `ifstream` / `ofstream` 这几个词
留在本文件里。

### `std::term`：终端 raw 模式

| 名字 | 签名 |
|---|---|
| `terminal` | `struct terminal { fd, saved[128], rawbuf[128], on }`（两个缓冲是不透明的 `struct termios`） |
| `terminal::raw` / `restore` / `close` | 都返回 `result<unit, io::ioError>`；`close` 就是 `restore`，幂等 |
| `rawTerminal(fd)` | `fn rawTerminal(fd: i32) -> result<terminal, io::ioError>` |

语义：声明了 `close` ⇒ 它是**资源**，"开了没关"编译器会提醒；
不是终端时给 `failure(notATerminal(fd))`（不是 trap）；trap 路径会经运行期钩子把终端还原
（判据：`tests/io/run.sh` 的 `raw-trap` 一节）。

| 名字 | 签名 |
|---|---|
| `extc_os_ioctl` / `TIOCGWINSZ` / `FIONBIO` | 屏幕尺寸与非阻塞开关的原语；`struct winsize` 的布局留在 C 侧，extC 只看见字节。真正的 `ioctl` 调用在运行期 `os.c` 垫片里（glibc 在 `<sys/ioctl.h>` 里把它声明成变参，而 `std::loop` 的运行期文本带 `<sys/epoll.h>`，定长原型会在同时用两个模块的程序里冲突） |

原语层只到这里：**没有** color / 光标 / 清屏 / 按键解码。把它们包成对象的是下一节 `std::tui`。

```extc
use std::io
fn main() -> i32 {
    match io::rawTerminal(io::STDIN_FD) {
        failure(e) => { match e { notATerminal(fd) => { io::cout << "not-a-tty fd=" << fd << "\n" }
                                 readFailed(fd) => { io::cout << "readFailed\n" }
                                 lineTooLong(n) => { io::cout << "lineTooLong\n" }
                                 writeFailed(fd) => { io::cout << "writeFailed\n" }
                                 closed(fd) => { io::cout << "closed\n" }
                                 destFull(n) => { io::cout << "destFull\n" }
                                 atEof => { io::cout << "atEof\n" }
                                 notANumber => { io::cout << "notANumber\n" }
                                 outOfRange(n) => { io::cout << "outOfRange\n" } } }
        success(t) => { var tt: io::terminal = t
                        tt.restore()?
                        tt.close()?
                        io::cout << "raw-ok\n" } }
    return 0
}
```
实测（stdin 不是终端，`</dev/null`）：`not-a-tty fd=0`。

### `std::tui`：屏幕与按键

对象层：`std::term` 只给原语（raw 开关、尺寸、非阻塞），这一层把 ANSI 转义与按键解码包成对象。

| 名字 | 签名 |
|---|---|
| `dims` | `struct dims { cols: i64, rows: i64 }` |
| `termSize(fd)` | `fn termSize(fd: i32) -> dims`；拿不到尺寸（fd 不是终端）就回 `80x24` |
| `color` | 17 个变体：`defaultColor`、8 个基本色、8 个高亮色 |
| `fgColor(c)` / `bgColor(c)` | 返回对应的 ANSI 序列（`slice<u8>`）；写不写屏由调用者决定 |
| `key` | `rune(u8)` / `ctrl(u8)` / `up` / `down` / `left` / `right` / `home` / `end` / `pageUp` / `pageDown` / `insert` / `delete` / `enter` / `tab` / `backspace` / `esc` / `none` |
| `readKey(fd)` | 读一键并解码成上面 `key` 的一个变体 |
| `screen::open(fd)` | `-> result<screen, io::ioError>`；切 raw、进备用屏、藏光标、清屏 |
| `screen::isOpen` / `screen::size` | 还开着吗 / 当前尺寸（`dims`） |
| `screen::clear` | 清屏并把光标移到左上角 |
| `screen::goto(x,y)` / `screen::put(s)` / `screen::draw(x,y,s)` | 绝对定位与写字节；坐标 0 起 |
| `screen::fg(c)` / `screen::bg(c)` / `screen::bold` / `screen::resetStyle` | 前景色、背景色、粗体、复位 |
| `screen::hideCursor` / `screen::showCursor` | 光标开关 |
| `screen::flush` | 提交一帧（与 `io::cout` 同一个缓冲） |
| `pollKey(fd, timeoutMs)` | 在 `timeoutMs` 毫秒内等一键：等到给 `some(key)`，没等到 `none`；**不改 fd 模式** |
| `screen::nextKey` | 等价于 `readKey(self.fd)` |
| `screen::pollKey(timeoutMs)` | 等价于 `pollKey(self.fd, timeoutMs)` |
| `screen::close` | `@drop` 钩子，也是普通方法：退出备用屏、显示光标、flush、恢复终端；幂等 |

`pollKey` 是唯一一种「等按键但不设截止时间到程序结束」的写法：它用 `poll(2)` 问「可读了吗」，
可读才走同一条解码路径，所以**不会把调用方的 fd 切成非阻塞再切回来**。`readKey` 仍是阻塞的那一个；
一帧里「该画的画完，剩下的时间等一个键」用 `screen::pollKey(16)`，别用阻塞的 `nextKey`。

语义：`screen::open` 失败给 `failure(...)`（fd 不是终端就是 `notATerminal(fd)`），不 trap——
要求"必须有终端"就写 `!`。打开后没显式 `close` 也没关系：`@drop` 在离开作用域时按相反顺序复原，
**trap 路径同样复原**（走 `std::io` 的同一套运行期钩子）。`close` 之后 `isOpen()` 是 `false`，再调 `close()` 什么也不做。

`readKey` 的 ESC 歧义：单按 ESC 与方向键（`ESC [ A`）开头相同。这里先把 fd 切成非阻塞再读后续字节，
短暂等待（每个窗口 1 ms，最多 3 次）没有后续字节就当它是 `esc`；有就按 CSI/SS3 解码成方向键、
Home/End/PageUp/PageDown、Insert/Delete。Ctrl+字母给 `ctrl(n)`（`n` 是 1..26）。

<!-- fragment -->
```extc
use std::io
use std::tui
fn main() -> i32 {
    var s = tui::screen::open(io::STDIN_FD)!
    s.clear()
    s.fg(tui::color.cyan)
    s.draw(2, 1, "hello")
    s.resetStyle()
    s.flush()
    return 0
}
```
（上面这段要真终端，所以标成片段；完整判据在 `tests/tui/pty_run.py`：真的开 PTY、喂方向键、比对 ANSI 序列与 termios 复原。）

不碰屏幕的部分在管道里也能跑：

```extc
use std::io
use std::tui
fn main() -> i32 {
    let d = tui::termSize(io::STDOUT_FD)
    io::cout << "screen " << d.cols << "x" << d.rows << "\n"
    io::cout << tui::fgColor(tui::color.cyan) << "cyan"
    io::cout << tui::fgColor(tui::color.defaultColor) << "\n"
    return 0
}
```
实测（stdout 是管道）：`screen 80x24`，接着 `\x1b[36mcyan` 与 `\x1b[39m`。

### `std::loop`：两个钟、秒表与定时表

| 名字 | 签名 |
|---|---|
| `now()` | 单调钟，纳秒；**不会倒退**，测时长用它 |
| `real()` | 墙钟，纳秒（Unix epoch 起算）；会跳（NTP/时区/改表） |
| `sleepNs` / `sleepUs` / `sleepMs` | 阻塞当前线程 |
| `timer` + `start()` | `elapsedNs` / `elapsedUs` / `elapsedMs` / `elapsedSecs`；`t0` 是 `@private` |

`loop` 里没有收回调的计时器：把行为当参数有两种写法 —— 不捕获的 lambda 直接当 `fn(...)` 传（[可调用的值](language.md#35-可调用的值fn-与闭包)），带状态的闭包交给泛型参数并在体内调 `call`。

```extc
use std::io
use std::loop
fn main() -> i32 {
    let a = loop::now()
    loop::sleepMs(i64(2))
    var t = loop::start()
    loop::sleepUs(i64(1000))
    io::cout << "mono-advances=" << (loop::now() > a) << " elapsedUs-positive=" << (t.elapsedUs() > i64(0)) << " real-positive=" << (loop::real() > i64(0)) << "\n"
    return 0
}
```
实测：`mono-advances=true elapsedUs-positive=true real-positive=true`。

### 运行期类型读取：`json::json` / `json::typeName`

`any` 里装的类型只有运行期知道，所以"读它"必须走编译器发射的类型描述符。这一层是描述符的
只读访问器：不分配、不在用户代码里递归。（`std::reflect` 是计划里的模块名，当前没有这个模块；这两个函数在 `std::json` 里。）

| 函数 | 说明 |
|---|---|
| `json::json(ref v, out: mut slice<u8>) -> i64` | 按字段/变体表编码成 JSON 写进 `out`，返回**需要**的字节数（可超过 `out.len`） |
| `json::typeName(ref v, out: mut slice<u8>) -> i64` | 拷出运行期类型名（`i64`、`point`、空槽 `<none>`） |

`ref`/`?ref` 字段编码成 `null`（不跟进去）；枚举编码成变体名；`slice<u8>` 当文本转义；深度上限 32。

### `std::json`：零拷贝解析 + 零分配写入

| 名字 | 签名 |
|---|---|
| 节点种类 | `OBJ=1` `ARR=2` `STR=3` `NUM=4` `BOOL=5` `NUL=6`；`MAXDEPTH=64` |
| `node` / `parsed` | 带载荷枚举 `\| obj \| arr \| text \| number \| flag \| nul` / `\| ok(i64) \| err(i64)` |
| `parse(text, nodes)` | 节点池**由调用方给**；池满报错，不静默截断 |
| `isOk` / `rootOf` / `errAt` | 投影（也可以直接 `match`） |
| 访问器 | `kindOf` · `countOf` · `rawOf`（原文视图） · `escOf` · `unescape(text, nodes, idx, out)` · `strOf(..., scratch)` |
| 结构访问 | `member` · `keyAt` · `valueAt` · `elem` · `find(text, nodes, root, "a.b.0")` |
| 取值 | `numOf -> f64` · `intOf -> i64`（只在 ≤18 位十进制时给值，否则 0） · `boolOf` |
| `builder` | `builder::open(buf) -> ?builder`（含引用，**没有零值**）；`ok` `len` `beginObj` `endObj` `beginArr` `endArr` `key` `str` `int` `boolean` `nul` `raw` `flt` |

语义：**解析不分配**（节点池是调用方的）、**字符串零拷贝**（`str` 是指向输入的视图，`esc` 标志说
要不要先解码）、**写入不分配**（直接拼进调用方缓冲）、**递归深度上限 64**。
越界 / 类型不符的访问器一律给"没有"。

```extc
use std::io
use std::json

fn main() -> i32 {
    var pool: [64]json::node
    let body: slice<u8> = "{\"a\":[1,2,3],\"b\":true,\"c\":\"x\\ny\"}"
    let p = json::parse(body, pool[..])
    if !json::isOk(p) { io::cout << "parse-fail at " << json::errAt(p) << "\n"  return 1 }
    let root = json::rootOf(p)
    io::cout << "kind=" << i64(json::kindOf(pool[..], root)) << " n=" << json::countOf(pool[..], root)
    let e1 = json::elem(pool[..], json::find(body, pool[..], root, "a"), i64(1))
    io::cout << " a1=" << json::intOf(body, pool[..], e1)
    let cb = json::find(body, pool[..], root, "c")
    var scratch: [64]u8
    let cn = json::unescape(body, pool[..], cb, scratch[..])
    io::cout << " c=" << scratch[0..cn] << "\n"

    var buf: [128]u8
    var w: json::builder = json::builder::open(buf[..])!
    w.beginObj()
    w.key("k"); w.str("v")
    w.key("n"); w.int(i64(7))
    w.endObj()
    io::cout << "built=" << buf[0..w.len()] << " ok=" << w.ok() << "\n"

    let bad = json::parse("[1,", pool[..])
    io::cout << "bad-ok=" << json::isOk(bad) << " at=" << json::errAt(bad) << "\n"
    return 0
}
```
实测：`kind=1 n=3 a1=2 c=x`（换行）`y` / `built={"k":"v","n":7} ok=true` / `bad-ok=false at=3`。
**对象层**（`json::doc` + `json::value`）：把 `(text, nodes, idx)` 三片参数绑成两个视图值 —— 拷贝没有成本、也不分配：

| 名字 | 一句话 |
|---|---|
| `doc::of(text, nodes, st)` | 先 `parse` 再 `of`：把解析结果与两片缓冲绑成一个值（两步分开，借用检查才说得清） |
| `doc` | `ok` · `errAt` · `root` · `get("a.b.0")` · `member` · `at` · `count` |
| `value` | `ok` · `kind` · `isObject` `isArray` `isString` `isNumber` `isBool` `isNull` · `count` · `member` · `at` · `nth` · `keyAt` · `find` · `raw` · `str(scratch)` · `int` · `num` · `truth` |

`str` 无转义时零拷贝、有转义时解码进调用者的 `scratch`；`raw` 永远是原文视图。缺字段、越界、
类型不符一律给 `none`；坏 JSON 由 `ok` / `errAt` 分开报。自由函数全部保留：要自己走链、自己 `match`
节点时它们是唯一的路。

```extc
use std::io
use std::json
fn main() -> i32 {
    var pool: [32]json::node
    let text: slice<u8> = "{\"user\":{\"age\":42},\"xs\":[7,8]}"
    let d: json::doc = json::doc::of(text, pool[..], json::parse(text, pool[..]))
    if !d.ok() { io::cout << "parse-fail at " << d.errAt() << "\n"  return 1 }
    var scratch: [32]u8
    io::cout << "age=" << d.get("user.age")!.int()
    io::cout << " x0=" << d.get("xs")!.at(0)!.int()
    io::cout << " n=" << d.get("xs")!.count() << "\n"
    return 0
}
```
实测：`age=42 x0=7 n=2`。

### `std::text::string`：Base64（`b64Name` 之外的两个函数）

| 名字 | 签名 |
|---|---|
| `encodedLen(n)` / `decodedMax(n)` | 目标缓冲该多大 |
| `encode` / `decode` | `fn encode(src: slice<u8>, out: mut slice<u8>) -> i64`；标准字母表（RFC 4648 第 4 节） |
| `encodeUrl` / `decodeUrl` | URL 安全字母表（`-` `_`，RFC 4648 第 5 节）；两种都**带 `=` 填充** |

返回值是**写出的字节数**；缓冲不够 / 非法字符 / 长度不是 4 的倍数都给 `-1`
（判据：`tests/b64/run.sh` 与 Python `base64` 逐字节对拍）。不做流式。

```extc
use std::io
use std::text::string
fn main() -> i32 {
    var enc: [64]u8
    let n = string::encode("hello", enc[..])
    var dec: [64]u8
    let m = string::decode(enc[0..n], dec[..])
    io::cout << enc[0..n] << " " << dec[0..m] << " " << string::decode("!!!!", dec[..]) << "\n"
    return 0
}
```
实测：`aGVsbG8= hello -1`（`aGVsbG8=` 与 `echo -n hello | base64` 一致）。

### `std::hash`：sha1 / sha256 / hmac

| 名字 | 签名 |
|---|---|
| `digest::sha256.sum(data, out) -> bool` | `out.len < 32` 给 `false` |
| `digest::sha256.hex(digest, out) -> i64` | 十六进制，返回长度 |
| `digest::sha256State` + `init` / `update` / `final` | 分块哈希 |
| `digest::sha1.sum` / `hex` / `state`（20 字节摘要） | 形状同 sha256，长度换成 20 |
| `digest::hmac.sha256(key, msg, out) -> bool` | `out.len < 32` 给 `false`；键长 > 64 先散列一次（RFC 2104） |
| `digest::hmac.sha1(key, msg, out) -> bool` | |

零分配（state + 64 字节块都在栈上）。

```extc
use std::io
use std::hash::digest
fn main() -> i32 {
    var d: [32]u8
    digest::sha256.sum("abc", d[..])
    var hex: [64]u8
    let hn = digest::sha256.hex(d[..], hex[..])
    io::cout << "sha256=" << hex[0..hn] << "\n"
    var d1: [20]u8
    digest::sha1.sum("abc", d1[..])
    var h1: [40]u8
    let h1n = digest::sha1.hex(d1[..], h1[..])
    io::cout << "sha1=" << h1[0..h1n] << "\n"
    var mac: [32]u8
    digest::hmac.sha256("key", "msg", mac[..])
    var mh: [64]u8
    let mhn = digest::sha256.hex(mac[..], mh[..])
    io::cout << "hmac=" << mh[0..mhn] << "\n"
    return 0
}
```
实测（与 `sha256sum` / `sha1sum` / `openssl dgst -sha256 -hmac key` 三方对齐）：
`sha256=ba7816bf…20015ad` · `sha1=a9993e36…9cd0d89d` · `hmac=2d93cbc1…1b1b8c628`。

### `std::net`：套接字与名字解析

`use std::net` 是公开门面；epoll 三件**不在这里**（属于 `std::loop` 与协程调度器）。约定与内核一致：失败给**负数**，`>= 0` 是 fd / 字节数。

| 名字 | 签名 |
|---|---|
| `sockPair(out)` | 一对已连接的 AF_UNIX fd |
| `accept` / `read` / `write` | `fn read(fd: i64, buf: mut slice<u8>) -> i64` 等 |
| `nonblock` / `nodelay` / `shutdownWr` / `timeout` / `localPort` | |
| `tcpListen` / `tcpListenShared` / `tcpConnectTo` | `SO_REUSEPORT` 版给多进程分片 |
| `dnsLookup(host, out)` / `resolve(addr, out)` | 主机名 → IPv4；`resolve` 也接受字面量 |

**没有 `close(fd)`**：`grep` 整个 `net.extc` / `std/sys/net.extc` 只有 `shutdownWr`，关闭 fd 的原语只在
`std::sys::io::close`（特权层，见本页末）。

```extc
use std::io
use std::net
fn main() -> i32 {
    var sp: [2]i64
    let rc = net::sockPair(sp[..])
    let w = net::write(sp[0], "ping")
    var buf: [8]u8
    let r = net::read(sp[1], buf[..])
    io::cout << "pair=" << rc << " wrote=" << w << " read=" << r << " got=" << buf[0..r] << "\n"
    return 0
}
```
实测：`pair=0 wrote=4 read=4 got=ping`。

### `std::http`：请求/响应解析与连接

| 名字 | 签名 |
|---|---|
| `parseRequest(raw) -> request` | 拆请求行 + 头 |
| `request::path` / `query(name)` / `header(name)` / `bodyLength` / `isGet` / `isPost` | |
| `parseResponse(raw) -> response` | 拆状态行 + 头 |
| `response::header` / `bodyLength` / `isOk` / `is(status)` | |
| `reasonOf` / `headerOf` / `contentLength` / `pathOf` / `queryOf` | 自由函数版本 |
| `beginResponse` / `putHeader` / `putHeaderI64` / `endHeaders` / `simpleResponse` / `beginRequest` | 拼字节 |
| `decode(src, dst)` | 百分号解码 |
| `conn::open` / `send` / `readResponse` / `exchange` / `get` / `post` / `close` | 一条连接上的往返 |
| `session::make` / `ok` / `exchange` / `get` / `post` / `close` | 会自己重连的那种 |
| `request` 的字段 | `method` · `target` · `version` · `headers` · `body` · `complete`（请求行 + 头是否读全）|
| `response` 的字段 | `version` · `status` · `reason` · `headers` · `body` · `complete` |
| `conn` 的字段 | `fd` · `rest`（keep-alive 下还剩多少字节没被上一条响应消费）|
| `session` 的字段 | `c`（一条连接）· `out`（请求头缓冲）· `buf`（接收缓冲，响应里的切片指向它）|

解析与拼字节都**离线可跑**（判据 ）：

```extc
use std::io
use std::net
fn main() -> i32 {
    let raw: slice<u8> = "GET /a/b?x=1 HTTP/1.1\r\nHost: h\r\nContent-Length: 3\r\n\r\nabc"
    var r: net::request = net::parseRequest(raw)
    io::cout << "method=" << r.method << " path=" << r.path() << " host=" << (r.header("host") ?? "none") << " q=" << (r.query("x") ?? "none") << " len=" << r.bodyLength() << " isGet=" << r.isGet() << "\n"
    let resp: slice<u8> = "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nhi"
    var p: net::response = net::parseResponse(resp)
    io::cout << "status=" << p.status << " reason=" << net::reasonOf(p.status) << " ok=" << p.isOk() << " len=" << p.bodyLength() << "\n"
    return 0
}
```
实测：`method=GET path=/a/b host=h q=1 len=3 isGet=true` / `status=200 reason=OK ok=true len=2`。

### `std::ws`：WebSocket 帧

| 名字 | 签名 |
|---|---|
| 操作码 | `OP_CONT=0` `OP_TEXT=1` `OP_BIN=2` `OP_CLOSE=8` `OP_PING=9` `OP_PONG=10`；`GUID` |
| `acceptFor(key, out)` | `Sec-WebSocket-Accept`（base64(SHA1(key + GUID))） |
| `requestInto(host, path, key, out)` | 拼握手请求 |
| `frameInto(op, fin, payload, mask, out)` | 拼一帧 |
| `hdrLen` / `opOf` / `finOf` / `maskedOf` / `lenOf` / `maskAt` / `unmask` | 拆帧 |

判据 。`acceptFor` 与 RFC 6455 的例子逐字节一致：

```extc
use std::io
use std::net
fn main() -> i32 {
    var acc: [64]u8
    let n = net::acceptFor("dGhlIHNhbXBsZSBub25jZQ==", acc[..])
    var m: [4]u8 = [1, 2, 3, 4]
    var frame: [64]u8
    let fl = net::frameInto(net::OP_TEXT, true, "hi", m[..], frame[..])
    io::cout << "accept=" << acc[0..n] << " op=" << net::opOf(frame[0..fl]) << " fin=" << net::finOf(frame[0..fl]) << " masked=" << net::maskedOf(frame[0..fl]) << " len=" << net::lenOf(frame[0..fl]) << "\n"
    return 0
}
```
实测：`accept=s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`（与 `openssl dgst -sha1 -binary | base64` 一致）·
`op=1 fin=true masked=true len=2`。

### `std::env`：环境变量

| 名字 | 签名 |
|---|---|
| `getenv(name)` | `fn getenv(name: slice<u8>) -> ?string`；名字按字节精确匹配 |

语义只有三条，都是「与 C 一致」的那三条：

1. **有值给 `some(拷贝)`**。返回的是 arena 拥有的一份 `string`，不是 `environ` 里的指针 —— 所以值在
   程序里活多久都行，但**改不了环境**：没有 `setenv` / `putenv`（改环境是进程级副作用，等真的需要再说）。
2. **没有给 `none`**，与空值分得开：`EXTC_X=`（存在且为空）是 `some("")`，长度 0；`EXTC_X` 根本没定义才是 `none`。
3. **比内部块更长的值照样对**：实现按 512 字节一块问、逐块拼，值在两次调用之间被别的线程改长也只是截断，不会越读。

为什么需要一个运行期垫片：`getenv` 声明在 `<stdlib.h>` 里，而生成物**必带** `<stdlib.h>`；自己再写一份
`extern!("libc") fn getenv(...)` 就是两份原型冲突（`conflicting types for 'getenv'`）。所以这一层是
`stdlib/std/sys/env.extc` 的 `extc_os_envGet`，运行期只做「查 + 拷」。

```extc
use std::io
use std::env
fn main() -> i32 {
    var pathOk: bool = false
    if let some(v) = env::getenv("PATH") { pathOk = v.len() > i64(0) }
    var missing: bool = true
    match env::getenv("EXTC_DOCS_NOPE") {
        some(v) => { missing = false }
        none => { }
    }
    io::cout << "path:" << pathOk << " missing:" << missing << "\n"
    return 0
}
```
实测：`path:true missing:true`（`PATH` 总在；`EXTC_DOCS_NOPE` 没定义）。

### `std::proc`：进程

| 名字 | 签名 |
|---|---|
| `exit(code)` | 立即结束进程；**不 flush 你自己的 `writer`** |
| `spawn()` | POSIX `fork`：父得子 id，子得 0，失败 -1；**子从这一句继续** |
| `wait(pid)` | 回收并给退出状态（被信号杀死的报 0） |
| `self()` | 本进程 id |
| `pin(cpu)` | 绑核（`cpu < 0` 解除），返回 0 成功 |

```extc
use std::io
use std::proc
fn main() -> i32 {
    let pid = proc::spawn()
    if pid == i32(0) { io::cout << "child\n"  io::flushOut()  proc::exit(i32(3)) }
    io::cout << "child-status=" << proc::wait(pid) << "\n"
    return 0
}
```
实测：`child` / `child-status=3`。

### `std::proc::child`：起一个子进程、双向说话

`child::spawn(cmd, args)` 是 `fork` + 两条 `pipe` + `dup2` + `execv` 的封装：子进程的 stdin/stdout
接到两条管道上，父进程拿到的 `child` 就是「一个活着的程序 + 一个行缓冲」。

| 名字 | 签名 |
|---|---|
| `child::spawn(cmd, args)` | `-> result<child, procError>`；`procError` 是 `pipeFailed` / `spawnFailed` |
| `pid()` | 子进程 id |
| `write(data)` / `writeLine(data)` | 往子进程的 stdin 写（不缓冲，返回写出的字节数；管道没了给 -1） |
| `readLine()` / `tryReadLine()` / `readLineTimeout(ms)` | 读一行（不含换行；`\r\n` 的 `\r` 也去掉）；`try` 是 `ms=0`，`timeout` 没等到给 `none` |
| `eof()` | 子进程的 stdout 已关 **且** 缓冲里没有残行 |
| `wait()` / `waitTimeout(ms)` | 收尸并给退出码；`waitTimeout` 到点给 `none`（**不杀**子进程） |
| `terminate()` / `kill()` | 发 `SIGTERM` / `SIGKILL` |
| `closeInput()` / `closeOutput()` / `close()` | 半关一路 / 全关；`closeInput` 是**把 EOF 告诉子进程**的唯一办法 |

三条容易踩的：

* **`execv` 不查 `PATH`**：`cmd` 必须是路径（`"/bin/echo"`）。`cmd` 与每个 `args` 元素就是
  普通 `slice<u8>`：`spawn` 把它们拷进一块自己的缓冲、逐段补 0（`execv` 要 NUL 结尾是它的实现细节），
  所以字面量、`main(args)`、`env::getenv` 的值、运行时拼的 `string` 都能直接传。
* **收尸前先关 stdin**。`cat`、`sed`、一个 REPL 会一直等 stdin 的 EOF；父进程手里那条写端不关，
  `wait()` 就等到永远。`closeInput()` 就是这一句「我说完了」。
* **SIGPIPE 由库管**：父进程忽略它（子进程退出后写管道是 `-1`，不是父进程死掉），子进程在 `execv`
  之前恢复默认（不把父进程的选择偷偷传给别人的程序）。这是进程级行为，程序里别的地方改了它会互相影响。

```extc
use std::io
use std::proc
fn main() -> i32 {
    var args: [1]slice<u8> = ["hi"]
    var c = proc::child::spawn("/bin/echo", args[..])!
    match c.readLine() {
        some(line) => { io::cout << "line:" << line.view() << "\n" }
        none => { io::cout << "line:<none>\n" }
    }
    let code = c.wait()
    c.close()
    io::cout << "code:" << code << "\n"
    return 0
}
```
实测：`line:hi` / `code:0`。退出码与 shell 同口径：正常退出是 `(status >> 8) & 255`，被信号终止是 `128 + 信号号`
（`SIGTERM` ⇒ `143`）；`proc::wait(pid)` 那个老接口仍按「被信号杀死的报 0」。

常设判据：`tests/proc/run.sh` —— 真起 `/bin/echo`、`/bin/cat`（双向 + `closeInput`）、`/bin/sleep`
（`waitTimeout` + `terminate` ⇒ 143）、`/bin/true`（退出后写 ⇒ -1 且父进程活着）。


### `std::parallel`：线程（可切块的计算）

`parallel::run(worker, <视图实参>…, n, threads) -> i32` 是 `@builtin`：
语言没有一等函数值，"把 worker 放到线程上跑"必须由编译器生成 trampoline。

- worker 形状：`fn worker(id: i64, lo: i64, hi: i64, <只读视图>…, out: mut slice<T>) -> i32`。
- **恰好一个 `mut slice<T>`** 按 `[lo, hi)` 切成互不重叠的一段；只读视图**每个 worker 拿到同一份**（用绝对下标）。
- 返回**第一个非零**的 worker 返回值（0 = 全成功）；每个 worker 有自己的 arena。
- worker 体内只许调 `Thread=0` 的东西或同样形状的顶层函数（检查是传递的，深度上限 16；递归自身
  按环放行，所以递归 worker 也能作 `spawn`/`parallel::run` 的目标）；模块级 `var` 一律拒绝。

```extc
use std::io
use std::parallel

fn worker(id: i64, lo: i64, hi: i64, out: mut slice<i64>) -> i32 {
    var i: i64 = lo
    while i < hi { out[i - lo] = i * i  i = i + 1 }
    return 0
}
fn main() -> i32 {
    var buf: [8]i64
    var out: mut slice<i64> = buf[..]
    let rc: i32 = parallel::run(worker, out, i64(8), i64(2))
    io::cout << "rc=" << rc << " sum=" << (buf[0] + buf[1] + buf[2] + buf[3] + buf[4] + buf[5] + buf[6] + buf[7]) << "\n"
    return 0
}
```
实测：`rc=0 sum=140`（= 0+1+4+9+16+25+36+49）。

### `std::coro::scheduler`：协程调度器

一个 `while` 循环 + 一个事件源。协程返回类型写 `coroutine<T>`；`yield e` 挂起（**负数请求 = 别等，立刻再推我**），
`send(v)` 把值送回去，驱动侧就是 `next()` / `value()` / `send(v)`。

| 名字 | 签名 |
|---|---|
| `loop` | 调度器状态，**只有标量**（含引用的结构体没有零值） |
| `tasks<T>` | 任务表（调用者自己的容器）：`rows` / `runq` / `rqHead` / `freeq` / `acceptq` |
| `tasks::add` | `fn add(self: mut ref tasks<T>, s: mut ref loop, h: coroutine<i64>) -> bool` |
| `tasks::step` / `resumeRow` / `finish` / `runScripted` | 推进一行 / 一路推到挂起 / 收尾 / 按顺序推进 |
| `tasks::pump` / `runEpoll` | 真事件循环：`>=0` 新 accept 的 fd，`-1` 处理了事件，`-2` 超时 |
| `newRows()` / `newQ()` / `s.init(listener)` / `s.pendingTimers()` | 造表 / 造队列 / 初始化 / 定时器计数 |

判据在 （脚本化驱动的 `coro_sched.extc` 用退出码自证，`coro_tasks.extc` 也是）：

```text
$ ./build/extc --run tests/coro/coro_sched.extc ; echo $?
36
$ ./build/extc --run tests/coro/coro_tasks.extc ; echo $?
10
```

### `std::mem` 的板：一块连续内存 + 一道门

一次 `mmap` 保留地址空间（`PROT_NONE` + `MAP_NORESERVE`），`alloc` 按需 `mprotect` 成 RW；**地址一给出就不变**；
每个出口验一次"在板内"（`holds`）；`close` 是 `munmap`，之后再用板内指针是硬缺页。`@noCopy`。

| 名字 | 签名 |
|---|---|
| `PAGE` / `CHUNK` / `DEFAULT_RESERVE` | `4096` / `1 MiB` / `4 GiB` |
| `plate::open(reserve) -> ?plate` | 保留一片地址空间 |
| `reserved` / `committed` / `used`（字段，字节数）+ `reservedBytes` / `committedBytes` / `usedBytes` / `remaining` / `isClosed`（方法） | |
| `alloc(n) -> ?mut slice<u8>` · `allocPtr(n) -> ?ref u8` | 申请（`effects Ret=0`：返回的视图不指向调用方帧） |
| `view(off, n)` · `viewAt(p, n)` · `holds(p)` · `holdsRange` · `holdsView` | 板内视图 / 从裸指针过门造视图 / 区间检查 |
| `copyIn` / `copyOut` / `store` | 进/出板 |
| `loanRO` / `loanRW` | 改页权限（临时只读 / 可写） |
| `quarantine` / `unquarantine` / `poison` | 隔离 / 解除 / 填毒 |
| `close()` | `munmap`，双关安全 |

```extc
use std::io
use std::mem
fn main() -> i32 {
    var pl: mem::plate = mem::plate::open(mem::DEFAULT_RESERVE)!
    var v: mut slice<u8> = pl.alloc(u64(8))!
    v[0] = u8(42)
    let held = pl.holds(v.data)
    io::cout << "used=" << i64(pl.usedBytes()) << " committed=" << i64(pl.committedBytes()) << " v0=" << i64(v[0]) << " holds=" << held << "\n"
    let rc = pl.close()
    io::cout << "close=" << rc << " isClosed=" << pl.isClosed() << "\n"
    return 0
}
```
实测：`used=4096 committed=1048576 v0=42 holds=true` / `close=0 isClosed=true`。

### `std::dl`：动态加载

| 名字 | 签名 |
|---|---|
| `open(path) -> option<ref void>` | `path` **必须 NUL 结尾**：字面量直接传，运行期拼的先 `cstr` |
| `sym(h, name) -> option<ref void>` | `dlsym`；给的是**地址，不是类型** |
| `symOrNull(h, name) -> ?ref void` | 要自己判空时用它 |
| `close(h)` / `cstr(s)` / `cstrLen(p)` / `viewCStr(p)` | 关 / 补终止符 / C 字符串长度 / C 字符串 → 视图 |

把 `dlsym` 回来的地址变成可调用的值，要调用方写一次**显式转换**（`fn(i64) -> i64(raw)`）——
那句话就是签字。

<!-- no-run: 需要 tests/cabi/dlprobe.c 编出的 std-d-probe.so -->
```extc
use std::io
use std::dl
fn main() -> i32 {
    var h: ref void = dl::open("./std-d-probe.so")!     // tests/cabi/dlprobe.c 编出的 .so
    var raw: ref void = dl::sym(h, "triple")!
    var triple: fn(i64) -> i64 = fn(i64) -> i64(raw)
    let t = triple(14)
    let rc = dl::close(h)
    io::cout << "triple=" << t << " close=" << rc << "\n"
    return 0
}
```
实测：`triple=42 close=0`。`<<` 链从左到右求值（见"今天会咬人的组合"第 1 条），`close`
仍建议另起一句：原生运算符与普通调用的实参顺序没有保证。

### `std::mem`：字节块的查找与比较、板

| 名字 | 签名 |
|---|---|
| `find(hay, needle) -> ?i64` | 最左匹配偏移；没有 = `none`；空模式 `some(0)` |
| `contains(hay, needle) -> bool` | |
| `eq(a, b) -> bool` | 整块比较（`n <= 0` 算相同） |
| `copy(dst, src) -> i64` | 原地整块拷贝；装不下 `-1` |

`std::text::string` 的 `find` / `contains` 建在它上面。

```extc
use std::io
use std::mem
fn main() -> i32 {
    let at = mem::find("hello world", "world") ?? -1
    io::cout << "find=" << at << " miss=" << (mem::find("abc", "z") ?? -1) << " eq=" << mem::eq("ab", "ab") << " contains=" << mem::contains("abc", "bc") << "\n"
    var dst: [4]u8
    let n = mem::copy(dst[..], "wxyz")
    io::cout << "copied=" << n << " dst=" << dst[0..n] << "\n"
    return 0
}
```
实测：`find=6 miss=-1 eq=true contains=true` / `copied=4 dst=wxyz`。

### `std::uuid`

`std::loop` 是事件循环的**策略层**：一张按 deadline 排序的表 + 几个纯函数，**没有系统调用、没有 C**，
所以定时语义可以离线判据。`timers` 是 `@noCopy`、容量固定 `CAPACITY = 1024`
（判据：`tests/loop/run.sh` 的 `timers`）：`init` · `add(deadline, tag) -> i64`（表满 `-1`，相同 deadline 保持登记顺序）·
`count` · `next() -> i64`（最近的 deadline；空表 `-1`）· `timeoutMs(now, cap)`（**向上取整**，绝不早醒）·
`popDue(now, out) -> i64`（每个 deadline 恰好取出一次，`out` 满就停手）· `cancel(tag) -> bool` ·
`runOnce(ep, t, tags, now, capMs)`。

`std::uuid` 只做 v5：`v5(ns, name, out)` · `v5dns` · `v5url` · `v5oid` · `v5x500` · `format(id, out) -> i64`
（判据：`tests/hash/uuid.extc`）。

```extc
use std::io
use std::loop
use std::hash::digest
fn main() -> i32 {
    var t: loop::timers
    t.init()
    t.add(i64(100), i64(7))
    t.add(i64(50), i64(8))
    var out: [4]i64
    let due = t.popDue(i64(100), out[..])
    var id: [16]u8
    digest::v5dns("example.com", id[..])
    var u: [36]u8
    let n = digest::format(id[..], u[..])
    io::cout << "next=" << t.next() << " due=" << due << " tag0=" << out[0] << " uuid=" << u[0..n] << "\n"
    return 0
}
```
实测：`next=-1 due=2 tag0=8 uuid=cfbff0d1-9375-5685-968c-48ce8b15ae17`
（`python3 -c "import uuid;print(uuid.uuid5(uuid.NAMESPACE_DNS,'example.com'))"` 给同一个值）。

### `std::weak`：弱引用（指向回收器对象，但不保活）

`weak<T>` 是 **24 字节纯值**（目标地址 + 槽版本 + slab 序号）：可以按字节拷贝、可以当结构体字段 /
容器元素 / `option` 载荷，没有 `@drop`、没有引用计数。它只是「记住一个对象」，不让那个对象活着。

| 成员 | 形状 | 说明 |
|---|---|---|
| `weak<T>::of(p)` | `(ref T) -> weak<T>` | 取句柄；目标必须是回收器管辖的对象，否则运行期 trap |
| `w.upgrade()` | `() -> option<ref T>` | 目标还在给 `some(引用)`，已被回收给 `none` |
| `w.isValid()` | `() -> bool` | 只问活不活，不取引用 |

**拿到的引用在被持有期间是强引用**：`upgrade()` 的结果就是普通 `ref` 局部，回收器扫到栈根就保活。
「拿到之后对象消失」不存在；消失只发生在 `upgrade()` 返回 `none` 的那些调用。

```extc
use std::weak

struct node {
    v: i64
}

fn main() -> i32 {
    var n: mut ref node = new node
    n.v = 7
    var w: weak<node> = weak::of(n)
    var seen: i64 = -1
    let got: option<ref node> = w.upgrade()
    match got {
        some(p) => { seen = p.v + 1 }
        none => { seen = 0 }
    }
    println(seen)              // 8：目标还活着
    println(w.isValid())       // true
    var c: weak<node> = w      // 拷贝就是另一个独立句柄
    println(c.isValid())       // true
    return 0
}
```

**失效时机由存储释放决定，不是「下一次收集」。** 函数体里 `new` 出来的对象属于块作用域的区域，
块退出（函数返回）时整块释放，句柄在那一刻起就是 `none`：

<!-- fragment -->
```extc
fn make() -> weak<i64> {
    var t: mut ref i64 = new i64
    *t = 11
    return weak::of(t)     // 句柄指向的对象随函数返回一起没了
}
```

**限制**：目标只能是回收器管的槽对象（帧 arena / 池块 / 板上的对象 `of()` 会 trap）；句柄绑地址，
对象搬到新地址（超出预留的大块增长）即失效；当前只对单线程有意义。
### 用户层不该直接用：`std::sys::*`

`std::sys::*` 是**声明 C 原语的特权层**：它能把任意 `(指针, 长度)` 变成视图，能 map/unmap 任意地址段。
其中只有 `std::sys::heap` **真的被挡住**——它是  那张表里唯一一项：

```text
$ ./build/extc tests/modules/errors/privileged/main.extc -o /dev/null
tests/modules/errors/privileged/main.extc: error: `std::sys::heap` is the standard library's **privileged layer**: ...
note:  importing it from a program would step around the whole safety net (bounds checks, escape checks, the plate's range check), so only the standard library may.
note:  what a program normally needs is `std::heap`: `plate::open` / `alloc` / `view(off, n)` / `viewAt(p, n)` / `holds(p)` are the checked doors.
```

| 特权层文件 | 装的是 | 用户面对应的公开层 |
|---|---|---|
| `stdlib/std/sys/io.extc` | `read` / `write` / `close`、`O_*`、`STDIN/STDOUT/STDERR`、cout 运行期 | `std::io`、`std::fs` |
| `stdlib/std/sys/term.extc` | `tcgetattr` / `tcsetattr` / `cfmakeraw` / `TCSANOW` / raw 钩子 | `std::term` |
| `stdlib/std/sys/time.extc` | `extc_time_mono_ns` / `extc_time_real_ns` / `extc_time_sleep_ns` | `std::time` |
| `stdlib/std/sys/file.extc` | `extc_file_open` / `extc_file_open_at` / `extc_file_open_cstr` / `extc_file_close` / `extc_sendfile`、`open` / `openAt` | `std::fs`（`struct stat` 不过界）；`open` / `openAt` 是这一层的 shim，不是 libc extern —— 见下条 |
| `stdlib/std/sys/net.extc` | 裸 fd、epoll、socket、DNS 运行期 | `std::net`、`std::loop`、`std::coro::scheduler` |
| `stdlib/std/sys/heap.extc` | `mmap` / `mprotect` / `munmap`、`extc_viewOf`、`extc_memCopy` | `std::heap` |
| `stdlib/std/sys/bufrt.extc` | 缓冲区基质的预留 / 密排槽 / 归还 / 丢页入口 | `std::data::buf`、`std::text::string` |
| `stdlib/std/sys/proc.extc` | `fork` / `waitpid` / `getpid` / `sched_setaffinity` / `exit`、`pipe` / `dup2` / `execv` / `kill`、SIGPIPE 垫片 | `std::proc` |
| `stdlib/std/sys/env.extc` | `extc_os_envGet`（查 + 拷；`getenv` 不能自己声明的原因见 `std::env` 一节） | `std::env` |
| `stdlib/std/sys/coroutine.extc` | 任务表运行期（`extc_task_begin` / `_zone` / `_end` / `_live`） | `std::coro::scheduler` |
| `stdlib/std/sys/domain.extc` | 域的运行期入口 | 编译器 + 库 |

> **为什么 `open` 不在这儿**：glibc 把 `open` 声明成变参（`open(const char *, int, ...)`）。协程运行期
> 会 `#include <fcntl.h>`，所以只要程序同时 import 了协程调度器与 `std::fs`，产物里那条定参原型就是
> `conflicting types for 'open'` —— **编译期直接失败**（实测：只 import 都编不过）。现在 `open` 是运行期
> shim（`extc_file_open_at` / `extc_file_open_cstr`，`stdlib/std/sys/file.extc`），extC 侧不再声明它。

**实测：除了 `std::sys::heap`，其余 `std::sys::*` 都能被用户代码 import 并直接调用**
（`use std::sys::io` / `net` / `domain` / `coroutine` 都编过；直接调 `sysio::write` / `sysio::close` 也跑得通）。
所以这条边界目前是**约定**，不是强制。
还有一条**真的挡**：`@builtin` 声明只能出现在标准库里（`tests/errors/builtin_outside_std.extc`）：

```text
$ ./build/extc --build -o /dev/null std-d-priv6.extc      # 用户文件里写 `@builtin fn f() -> i64`
std-d-priv6.extc: error: `@builtin` declarations are standard-library only
note:  Builtin primitives are how the standard library names what the runtime implements; a program uses the library's checked doors instead ...
```

## 4. 今天会咬人的组合

1. **原生运算符的实参顺序仍是 C 的未指定顺序。** `<<` 链的每一步都是重载运算符，从左到右
   求值（先算左边、再算右边），所以 `io::cout << "x" << a() << b()` 里 `a()` 先于 `b()`；
   而**原生**运算符（`i64 + i64` 这类）和普通函数调用的实参顺序仍按 C 的未指定顺序。
   实测：

   ```extc
   use std::io
   fn a() -> i64 { io::cout << "A"  return 1 }
   fn b() -> i64 { io::cout << "B"  return 2 }
   fn main() -> i32 {
       io::cout << "chain=" << a() << b() << "\n"
       var x: i64 = a() + b()
       io::cout << "sum=" << x << "\n"
       return 0
   }
   ```
   实测输出：`chain=A1B2` / `ABsum=3`（`<<` 链保证先 A 后 B；`+` 这一行恰好也是 A 先，但没有保证）。
   **后果**：`io::cout << f(x) << dl::close(h)` 今天是安全的（链从左到右），但把
   `dl::close(h)` 写进原生运算符或普通调用的实参里，仍可能先关再调 ⇒ 段错误。
   资源释放（`close`）**另起一句**、先把要打印的值取出来，永远是最稳的写法。

2. **`??` 在一条语句里会"提前"算。** 编译器自己会拦下一部分：

   ```text
   error: `??` here would run **before** the call that comes earlier in this statement; split the line so the order you read is the order it runs
   note: The subject of `??` is computed into a temporary **before the whole statement** (that is what makes it run only once). ...
   ```
   实测（`io::cout << "had=" << m.put(k, v) << " v=" << (m.get(k) ?? -1)`）：拆成 `let had = ...` /
   `let v = m.get(k) ?? -1` 再打印即可。

3. **`use std::data::map` + `use std::text::string` + 实例化 `linMap<i64, slice<u8>>`**：生成的 C 里
   `option_slice_u8` 重复定义，C 编译失败：

   ```text
   build/…c:371:8: error: redefinition of 'struct option_slice_u8'
   extc: C compiler failed (exit 1) on `build/…c`
   ```
   把值类型换成 `i64`（不产生 `option<slice<u8>>`）或去掉 `std::text::string` 就过。

4. **`use std::io` 会把 `std::sys::io` 的名字一起并进那张扁平表**，于是用户文件里不能再声明
   `read` / `write` / `open` / `close`：

   ```text
   std-d-w4.extc: error: duplicate function `write`
   ```
   （ 声明了这四个。普通声明会按模块改名，而 `extern!` **不改名**
   ——它必须保持 C 符号名，所以同一个 C 符号声明两次就撞；模块合并会把依赖一起并入。）
