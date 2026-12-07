# 线程与通道（设计稿）

> 状态：**设计稿 v1（实现到 M8）** —— 检查器、运行时地基（M2）、只读外借（M3）、通道运行期（M4）、块形态（M5）、并发门禁（M6）、只读快照发布（M7）与分片容器（M8）已按本页落地。本页是实现的判据来源。最后核对 2026-12-03。

本页讲**任务并行**：多条独立的控制流，各自可以阻塞、可以有自己的事件循环。
它与 [PARALLEL.md](PARALLEL.md) 的数据并行互不替代：`par` 切一片数据、一个纯函数；
本页切的是不同代码、不同生命周期的工作。两者共用同一条用户模型。

## 一句话模型

**可变数据有唯一主人；能共享的只有只读，能传递的只有通道；引用不过线程。**

衍生出的三条硬规则：

1. 一个值的 `mut` 视图只在它所属的那个任务里有效 —— 没有锁、没有原子，也就没有"两个任务
   同时写同一个值"这件事可以表达；
2. 只读数据可以**借**给子任务，借用期由作用域决定（`nursery` 块），不靠运行期引用计数逐对象记账；
3. 把值从 A 任务交给 B 任务，只有两条路：**移动**（`send`，源失效）或**拷贝进消息**；
   "共享一个可变的表"这个形状不存在。

## 范围

| 层 | 内容 |
|---|---|
| v1 任务并行 | `nursery { … }`、`spawn f(…)`（表达式，类型 `task<T>`）、`spawn { … }`、`task<T>::join`、`chan<T>` 的构造/发送/接收/关闭/`fd`、只读外借、每个任务一个 `coro::loop`、子任务 trap 传播 |
| v2 共享只读 | `shared<T>` 快照发布（写者 `publish` 整份交换、读者 `snapshot` 取句柄、旧快照按引用计数归还）、`partitionedMap<K, V>` 分片容器（8 片 + `partOf` 路由 + `takeShard`/`putShard` 搬家） |
| 非目标 | 用户可见的锁、原子、内存序；并行哈希表/树/图的并发写；工作窃取；任务池化复用（v1 一任务一线程）；设备后端；跨进程 |

"并发写同一个结构"不是目标，但**分片**是：把键空间切开，每片单写者，跨片通过通道或快照
协调。这是工业界的主流形状（单写者 + 分片 + 消息），也是这套模型能表达的形状。

## 语法

<!-- fragment -->
```extc
use std::net
use std::sync
use std::coro::scheduler

fn acceptLoop(srv: tcp::Listener, jobs: chan<tcp::Conn>) -> i64 { … }
fn handler(jobs: chan<tcp::Conn>, cfg: slice<Config>) -> i64 { … }

fn serve(cfg: slice<Config>, srv: tcp::Listener) -> i64 {
    let jobs: chan<tcp::Conn> = sync::chan(1024)
    nursery {
        spawn acceptLoop(srv, jobs)
        for i in 0..8 {
            spawn handler(jobs, cfg)
        }
    }
    return 0
}
```

形状的要点：

- **`nursery` 是作用域**，不是一个句柄。块出口必须等所有子任务结束（正常结束或 trap），
  所以"忘了 join"这种泄漏写不出来；子任务的借用期恰好等于块的作用域，编译期可见。
- **`spawn` 是表达式，类型 `task<T>`**：`T` 是被调函数的返回类型，返回 `void` 时是 `unit`。
  写成 `let t = spawn f(x)` 就能后接 `t.join()`；只写 `spawn f(x)` 作语句就是丢掉句柄，
  出口照样等待（等待是 nursery 的属性，不是 join 的属性）。目标要么是顶层函数名加实参，
  要么是一个块（`spawn { … }`）。目标必须是线程安全的：复用既有效果行 `effects … Thread=0`
  （默认 `Thread=1` 保守），传递地检查，深度上限与 `par` 的 worker 一致。递归本身不算「链太长」：
  已经在检查栈上的函数再次进入按环放行（`tests/threads/run_spawn_recursive.extc`）——放行的只是
  递归，体内照旧不许碰模块级 `var`（`tests/threads/neg_spawn_recursive_global.extc`）。
  v1 只接受顶层函数名，函数值、方法、闭包都不行。
- **`task<T>`** 只在同一个 nursery 里可命名；出块以后不可持有、不可复制。detach 没有对应
  语法：想不等待，就把生命周期放进更大的 nursery。
- **`chan<T>` 是唯一可跨任务共享的类型**：句柄可复制、内部同步、跨线程安全。
  元素类型 `T` 必须是"可搬进消息的拥有类型"：标量、`block<T>`、由它们组成的 `struct`、
  `chan` 句柄；`slice`/`ref`/`mut ref`/协程句柄不行。

## 方法表

`task` 与 `chan` 的成员由编译器合成。它们和 `domain`、`coroutine` 一样是"语言级类型"：
形状声明在 `stdlib/prelude.extc`，方法不需要用户代码，也不占标准库的函数名。

| 接收者 | 方法 | 签名 | 说明 |
|---|---|---|---|
| `task<T>` | `join` | `fn join(self: ref task<T>) -> T` | 等任务结束并取回返回值；可重复调用，返回同一个结果 |
| `chan<T>` | `withCap` | `fn withCap(capacity: i64) -> chan<T>` | 关联函数，写法 `chan<i64>::withCap(16)`；容量 > 0 有界、`0` 无界 |
| `chan<T>` | `send` | `fn send(self: mut ref chan<T>, v: T) -> bool` | 有界且满时阻塞；返回 `false` 表示通道已关闭（此时不阻塞） |
| `chan<T>` | `recv` | `fn recv(self: mut ref chan<T>) -> option<T>` | 阻塞；`none` 表示已关闭且读空 |
| `chan<T>` | `tryRecv` | `fn tryRecv(self: mut ref chan<T>) -> option<T>` | 不阻塞；`none` 表示暂时没有或已关闭 |
| `chan<T>` | `close` | `fn close(self: mut ref chan<T>)` | 不再发送；接收方把剩余元素读完才得到 `none` |
| `chan<T>` | `fd` | `fn fd(self: ref chan<T>) -> i64` | 通道的 eventfd，可直接进 `coro::loop`；只给 epoll 看，读它会打乱计数 |

`send`/`recv`/`tryRecv`/`close` 带 `mut ref`，所以接收者所在的绑定必须是 `var`；
`join` 与 `fd` 只读，`let` 绑定即可。`stdlib/std/sync.extc` 还会提供 `fn chan<T>(capacity: i64)`
作为 `withCap` 的包装（随 M4 的通道运行期一起进标准库），让 `let c: chan<i64> = sync::chan(16)`
这种写法不必重复类型实参。

### 块形态：`spawn { … }`

`spawn` 后面跟一个块，就是**块形态**：类型是 `task<unit>`（块没有返回值）。

```extc
fn main() -> i32 {
    let base: i64 = 21
    var jobs: chan<i64> = chan<i64>::withCap(4)
    nursery {
        spawn { jobs.send(base * 2) }      // 读到的 base 与 jobs 都是捕获
        match jobs.recv() {
            some(v) => println(v)
            none => trap("closed early")
        }
    }
    return 0
}
```

语义按一条规则落地：**块里读到的外层绑定是捕获，按值进入任务**。只读视图的外借同样适用
（借用期是这个 nursery）。实现上块被收成一个**私有顶层函数**，捕获成为它的参数，所以
R1（线程安全）、R2（不能借出可变视图）、R4（不能碰模块级 `var`）、R8（不可搬运的类型）
与只读外借的冻结**原样适用**，没有第二套规则。

由此推出的三件事：

- 块里给捕获赋值只改**副本**，父线程的绑定不变（值是搬进任务的，不是共享的）；
- 块里不能用模块级 `var`，也不能写 lambda（lambda 带着外层帧，跨线程没有对应规则）；
  泛型函数体里也不能写块形态（捕获的类型可能依赖类型参数，需要按实例再开一套函数）；
- 嵌套 nursery 合法：内层出口 join 内层任务，外层任务继续跑，外层 nursery 出口再 join 它。

v1 在 trap 之后**不取消**：一个任务 trap 过，其余任务照常跑到结束，nursery 出口按 spawn 序
join 完所有任务，然后进程退出码非零、stderr 只有第一条 trap 信息。

## 三条搬运规则

### 1. 只读外借（父 → 子）

`spawn` 的实参可以是只读视图（形参是只读视图或只读 `ref`）。编译器把**实参的根绑定**记成
"借给这个 nursery 的块"，块在借用期内**冻结**：父线程不能增长、搬走、写或 `drop` 它，子任务
只能读。冻结是一行编译期状态，挂在绑定上，不产生运行期计数；嵌套 nursery 用栈恢复，内层结束
不会解冻外层。借出的块活到父帧退出，所以"父在借用期内提前释放"就是编译错误，不是运行期概率。

冻结的代价是明确的：**借出期间父线程不能改这块数据**。要改，就等这一轮 nursery 结束；
需要"边改边读"，那是 v2 快照发布的事。

### 2. 移动（任务 → 任务，经通道）

`send(ch, v)` 的 `v` 是**移动**：发送后源失效（与 `drop` 后不可用同一套检查）。

第一版的元素类型限定为**自包含的值**：标量、无载荷或有载荷的枚举、字段全为自包含值的 `struct`、
`option`/`result`、定长数组、以及 `chan` 句柄本身；带内部指针的类型（`slice`、`block`、`string`、
`ref`、`mut ref`、协程句柄、`task`）不能过通道（R7）。因此一条消息就是**按值拷贝的一格**：
`send` 复制进通道内部的一块存储，`recv` 取走并立即归还那一格，不存在共享生命周期。
也正因如此，R5（`send` 是移动）在第一版没有可触发的形状：元素没有"内部所有权"可搬，
源在发送后仍然可用。等元素能带自有存储（消息 arena）时，R5 才会真正生效。

`chan` 的契约：有界（容量 > 0 时发送方在满时阻塞）、先进先出、`close` 之后剩余元素照常可读、
读空返回 `none`；`withCap(0)` 表示无界（满时内部环形翻倍，内存不设上限，由调用方自己约束）。
通道句柄是**进程生命周期**的对象：它被复制进任务、可能被任一线程使用，第一版没有句柄计数，
内存由进程在退出时统一归还（运行期注册表）。`close` 只表示"不再发送"，不释放存储。

### 3. join 取回（子 → 父）

`join` 得到一个值，值的存储归属必须跟着搬：任务退出时把它的 arena **挂到当前作用域的
arena 链上**（O(1)），由父作用域到期统一归还。子任务分配的所有块因此都"搬回"了父线程，
不需要逐块复制，也不需要在任务退出时销毁 arena。

## 示例：一个连接的交接

<!-- fragment -->
```extc
fn handler(jobs: chan<tcp::Conn>, cfg: slice<Config>) -> i64 {
    var lp: mut loop = scheduler::make()
    lp.watch(tcp::fd(listenFd), jobs.fd())
    for {
        if let some(c) = jobs.tryRecv() {
            lp.add(tcp::fd(c), c.handle())
        }
        lp.step()
    }
    return 0
}
```

要点：**每个任务一个自己的事件循环**，不共享。通道带一个 eventfd，可以直接进现有的 epoll，
所以"协程等一个通道"不需要新机制，也不需要条件变量参与调度。跨线程唤醒只有通道这一个方向。

## 规则清单（每条一个负例）

| # | 规则 | 拒绝时的文案 |
|---|---|---|
| R0 | `spawn` 只能出现在 `nursery` 块里 | ``spawn` is only legal inside a `nursery { ... }` block` |
| R1 | `spawn` 目标必须线程安全（`Thread=0`，传递） | `spawn target has thread effects` |
| R2 | `mut ref`/`mut slice` 不能跨任务 | `cannot lend a mutable view to a task` |
| R3 | 只读外借在 nursery 内冻结（父不能写/增长/搬走/`drop`） | cannot write through \<name\>: it is lent to a nursery |
| R4 | 任务体只碰自己的参数与局部，不共享模块级 `var` | `this function cannot run on a task: it names something that is neither a parameter nor a local of the worker` |
| R5 | `send` 是移动，源随后不可用 | `use of moved value` |
| R6 | `task` 句柄不可离开它的 nursery | `task handle escapes its nursery` |
| R7 | 通道元素必须是自包含的拥有值 | `` `slice<i64>` cannot cross a channel `` |
| R8 | 按值传递的值必须自包含；只读 `ref`/视图可以跨（同时冻结父），`mut ref` 不行；`task`/`snapshot`/协程/`loop` 句柄不行 | `` `slice<i64>` cannot cross a thread `` |
| R9 | 任务数有上限（默认 256），超了运行期 trap | `trap: too many live tasks (the limit is 256)` |

**R7/R8 的通行证是 `@owning`**：结构体标上它，等于作者签名「这个值带的每个指针都指向它自己
拥有的存储，`@drop` 把那片交还」，于是整个值可以搬过通道、搬给任务；检查器仍然继续查**存储
里装的东西**能不能走（视图按元素类型判，`ref` 字段仍拒 —— 目标没跟着来）。`string`、
`buf<T>`、`dense::block<T>`、`partitionedMap<K, V>` 都标了它；`@buffer` 是同一承诺在
`new T[n]` 家族里的写法。反方向有两条收紧：`snapshot<T>` 句柄不能跨线程（它是 `@noCopy`，
一个句柄一个主人，绑到新名字在编译期就是移动，不是复制）；元素带 `@drop` 的类型不能进快照（快照只 `free` 字节、不跑元素
钩子，`shared<string>` 在类型层被拒）—— 拥有存储的值要跨线程就走通道。

trap 语义：子任务 trap ⇒ 该线程先把原始信息打到 stderr（`extc_die` 上挂的任务钩子
`longjmp` 回线程入口，不结束进程），nursery 出口按 spawn 顺序 join 完所有任务，只要有任务
trap 过，进程退出码非零。**第一版不做中途取消**：trap 之后其余任务各自跑完；
取消点（通道操作、事件循环一步、显式检查）留给后续版本。

## 运行时

| 对象 | 形状 |
|---|---|
| 任务 | `pthread` 一条，栈 512 KB，自带 `extc_arena`；`join` 把子 arena 的块链尾接到父的 home arena（O(块数)，不逐块复制），父帧退出时统一释放 |
| 通道 | 进程堆上的对象：互斥量 + 两个条件变量 + 环形下标 + eventfd；一个槽是消息值的一份拷贝（`malloc`/`free`），`close` 只改标志 |
| 消息 | 一格按值搬的槽：拥有元素的 `send` 是**移动**（R5，源随后不可用）、`@value` 元素**克隆**一份；`recv` 取走并立即归还；元素守 R7，所以不需要消息 arena |
| 分片容器 | 纯 stdlib，没有新的运行期对象：定长数组里的 8 份 `hashMap`；`takeShard`/`putShard` 发成 `elemTake`/`elemPut` 的搬移 |
| 外借 | 编译期：实参的根绑定带一个"借给这个 nursery"的行号，写/增长/搬走/`drop` 都查它；没有运行期计数 |
| 线程本地状态 | 地方表、`dyn` 槽表、协程帧表与任务表都按线程各一份（`_Thread_local`）；任务退出时经弱符号钩子归还自己那份，`main` 线程的表随进程结束 |

回收的形状继承既有规则：**谁 arena 谁回收**。子任务的 arena 跟着子任务走（或搬回父作用域），
父借出的块按整块计数活着 —— 收集器不需要跨线程同步，也没有"全局根表"。

## v2：共享只读的快照

读多写少是唯一需要真正共享的形状：缓存、路由表、配置。形态是单写者 + 快照发布，不给用户
可见的原子。落地的词汇是 `shared<T>`（写者手里的格子）与 `snapshot<T>`（读者手里的只读
快照）：

<!-- fragment -->
```extc
var idx: shared<Index> = shared<Index>::new()
idx.publish(entries)                        // 写者：实参 slice 的每个元素拷进一份新快照，整份交换
var snap: snapshot<Index> = idx.snapshot()  // 读者：锁内把当前快照的引用计数 +1
let n = snap.len()                          // 空快照合法：第一次 publish 之前 len() = 0
let e = snap.at(k)                          // 按值取回（元素自包含，守 R7）
var snap2: snapshot<Index> = snap.clone()   // 第二个主人：引用计数 +1（句柄是 @noCopy，各持一份）
snap.release()                              // 提前归还并清空句柄；不写就在块尾自动归还
```

- 发布单元由用户定：一次 `publish` 换一整份快照，没有局部更新的语义（局部更新属于锁或并行
  结构，不在目标里）；
- 快照的存储是 `malloc` 出来的一块（元素紧挨着）。写者在新块里写完、锁内换指针，于是读者
  要么看见旧整份、要么看见新整份，没有半份；
- 旧快照按**引用计数**归还：`snapshot()` retain、`clone()` 再 retain 一份、`release()` release（写不写都行 —— 句柄在块尾
  自动归还），最后一个读者离开
  时整份 `free`；不是设计稿先前写的 region 记账，因为读者可能在不同任务、各自不共享 arena；
- `shared<T>` 句柄可以跨线程（它就是单写者的入口，写仍要走 `mut ref`）；`snapshot<T>`
  的句柄**不能**跨线程——它是 `@noCopy`，一个句柄一个主人，检查器按 R2/R8 拒
  （`snapshot<i64> cannot cross a thread`）；句柄的所有权协议：一个主人、`clone()` 加一个、
  块尾自动归还、`release()` 提前归还并把句柄清空（事后自动归还是空操作），读已归还的句柄
  在运行期 trap（`trap: read a snapshot that was released`），进程退出时注册表兜底释放残留
  句柄；
- 元素守 R7：`shared<slice<i64>>` 在类型层就被拒（`slice<i64>` cannot be published in a
  snapshot），所以快照块里不需要再挂别的存储，`release` 一次就能整块归还；
- 读者看不见原子、看不见内存序：`snapshot()` 返回编译器认定的只读句柄，写者手里没有读者
  句柄，写者改一半被读到的形状不存在；
- 空的 `shared<T>` 出生就持一块 `len() = 0` 的快照，所以 `snapshot()` 总有值、不用
  `option`；
### 分片：`partitionedMap<K, V>`

写多、但键空间可以切开，是第二个需要形状的场景：8 片独立的 `hashMap<K, V>` 加一次路由。
它不提供锁，也不允许多个任务同时碰同一片 —— 给的是**按片的所有权**：一片同一时刻只有一个主人。

<!-- fragment -->
```extc
var m: partitionedMap<i64, i64> = partitionedMap<i64, i64>::withCap(16)
m.put(i64(7), i64(70))                                    // 按 partOf(k) 路由，片内是普通 hashMap
var shard: hashMap<i64, i64> = m.takeShard(i64(0))        // 整片搬出来：容器里那一格变空槽
let back: bool = m.putShard(i64(0), shard)                // 任务交回后装回空槽
```

- 片数写死在字段类型里（定长数组 `[8]hashMap<K, V>`）：元素引用只给定长数组，数组长度必须是
  字段类型的一部分；`const` 泛型参数只给函数，所以片数是模块里的一个常量；
- 路由只有一条：`partOf(k)` = `(k.hash() & HASH_MASK) % 8`（`hash()` 的负数先清符号位）；
- 「在外借」是运行期的一格簿记，不是锁：`takeShard` 把整片搬出、`onLoan` 为 true，`len` /
  `capacity` / `bytesOf` / `clear` 只算在家的片；对借走的片调 `shard` / `shardMut` 会 trap；
  `release` 时有片在外借也 trap（那片会被漏掉）。这些 trap 让「一片两个主人」在第一时间变成
  一条能读的诊断，而不是事后的一条数据竞争；
- 整张表是 `@owning`：没有片在外借时它与内部所有表的存储可以整体搬给另一个任务；有片在外借时
  仍可作为 `mut ref` 接收者继续填别的片；
- 配套形状：8 个 handler 各领一片，任务里填表、`join` 把表交回、主线程装回；条数走通道、
  每片大小走快照发布（`tests/threads/run_partitioned.extc` 就是这条判据）；
- 它不改变单表语义：片内的 `put` / `get` / `remove` / `len` 与 `hashMap` 逐条相同。

## 落地进度

| 里程碑 | 内容 | 状态 |
|---|---|---|
| M1 | 语法（`nursery`、`spawn` 表达式）、7 个合成方法的解析、R0/R1/R2/R4/R6/R7/R8 的检查器、3 正例 + 8 反例 | 完成 |
| M2 | 运行时地基：每任务一条 `pthread`（栈 512 KB、上限 256）、任务 arena、`join` 时块链并入父 home arena、trap 经 `extc_die` 钩子 `longjmp` 捕获、4 条真跑判据 | 完成 |
| M3 | 只读外借的冻结（记在实参的根绑定上、嵌套用栈恢复）、每任务一个 `coro::loop`（地方表/`dyn` 槽表/协程表按线程分开，任务退出时经弱钩子归还） | 完成 |
| M4 | `chan<T>` 运行期：互斥量 + 两个条件变量 + 环形队列 + eventfd；消息按值拷贝、接收即归还；`withCap`/`send`/`recv`/`tryRecv`/`close`/`fd` 六个方法发射；5 条真跑判据（收发、背压、千条消息、结构体消息、eventfd 可读） | 完成 |
| M5 | `spawn { … }` 块形态（块收成一个私有顶层函数，捕获按值成为它的参数）、嵌套 nursery、trap 之后不取消（其余任务跑完、按 spawn 序 join、退出码非零） | 完成 |
| M6 | 并发门禁：`tests/threads` 进提交档与 CI（M6 时 34 项，快照所有权之后 56 项、约 4 s）；`gate-tsan` 把可运行线程用例放进 ThreadSanitizer 构建，要求零报告，并且自带注入自测（合成竞争必须被报出）（M6 时 14 例，快照所有权之后 29 例）| 完成 |
| M7 | 只读快照发布：`shared<T>` 写者发布整份 `slice<T>`、`snapshot<T>` 读者句柄（`len`/`at`/`release`/`clone`）、引用计数快照、句柄所有权协议（`@noCopy` + 块尾自动归还）、元素守 R7、13 条用例（单线程、旧快照存活、两个 reader 任务、边发布边读、临时句柄、`clone` 两个主人、提前归还、读已归还句柄 trap、复制句柄被拒）| 完成 |
| M8 | 分片容器 `partitionedMap<K, V>`：8 片定长数组 + `partOf` 路由、`takeShard`/`putShard` 搬家（在外借的片不在容器里）、本身不线程安全；`@owning` 让自包含值可跨线程（R7/R8 的通行证）；通道 `send` 改成「拥有元素移动、`@value` 元素克隆」；快照元素拒 `@drop`；8 个 handler 分工的并发用例 + 分片单测 | 完成 |

M1 期间 `nursery` 与 `spawn` 只被检查、不被发射；M2 已把发射接上：`nursery` 发成
`extc_nursery_open/add/close`，`spawn` 发成站点上一个参数结构体加一条 `pthread`，`join` 发成
`extc_thr_join`。M4 把通道也接上了：`chan<i64>::withCap(n)` 发成 `extc_chan_new`，`send` 发成
一次按值构造的发送，`recv`/`tryRecv` 先声明一个 `option<T>` 再按返回值改标签，`close`/`fd` 各是
一行调用。两条任务门禁（任务运行期与回收运行期在这一步共用进程级状态）在发射期判定，
检查器没有单元剪枝后的函数集与泛型实例可依据，所以 `--check-only` 对含 `spawn` 的单元也生成一遍
C 写进缓冲区丢掉，诊断来自同一条路径；含构建期调用的单元仍停在检查边界，因为那条路径不求值。

M4 的两处取舍值得记下来。一是**消息不做 arena**：元素类型被 R7 限成自包含值，
按值拷贝一格比引入消息 arena、挂链、再归还简单得多，也不会留下"消息 arena 被谁拥有"的问题；
等元素能带自有存储时再换。二是**不能在持锁时 trap**：任务里的 `extc_die` 走 `longjmp`，
持锁 trap 会把互斥量永久锁死，所以所有失败路径都先解锁再 `extc_die`。通道的 eventfd 计数与队列长度在同一把锁内维护：`send` 入队时如果 fd 还不可读就抬起一次，
`take` 把队列取空时落下，`evSet` 记住 fd 当前是否可读——于是交错下"fd 可读"精确等价于
"队列非空"，这正是 level-triggered epoll 要的契约；直接读这个 fd 会打乱计数，程序应该走 `tryRecv`。
通道句柄的内存由运行期注册表在进程退出时归还（`atexit`），所以泄漏检查看到的是一份干净退场，
而 `close` 仍然只是"不再发送"。

M3 没有新增发射：冻结是编译期的事，`nursery` 结束时也不发任何计数调用。它在检查器里做了两件
事：一是把"借给这个 nursery"记在实参的根绑定上（`spawn` 按**形参**判断是否只读，因此把
`mut slice` 整体传给只读形参是合法的，借出期内它被冻结），二是把进程级的并发运行期状态改成
线程本地——地方表、`dyn` 槽表、协程帧表与任务表都按线程各一份，于是任务里可以建协程、驱动
`coro::loop`，父线程的表不会被另一个线程碰到。任务线程退出时用弱符号钩子（`extc_place_threadFree`
等）归还自己那份，钩子缺失就表示该运行时没有被发射；就地执行的任务（线程起不来）不归还，
因为它借的是调用者的表。
M7 把快照发布接上了：`shared<T>::new()` 发成 `extc_cell_new(sizeof(T))`，`publish` 先把实参
slice 存进一个临时、再发 `extc_cell_publish(cell, p.data, p.len)`，`snapshot()` 发成
`extc_cell_snapshot`，`len`/`at`/`release` 各是 `extc_snap_*` 的一行调用。发布块与
快照块都在进程堆上（不是 arena），因为读者可能在另一个任务的 arena 里，最后一块必须能被最后
一个 `release` 的线程整块 `free`。一个真 bug 记在这里：词表选名。prelude 里这两个类型最初
叫 `cell<T>`/`snap<T>`，提交档立刻变红——`cell` 是既有语料里 5 处用户自定义 `struct`
的名字，而 prelude 的保留定义会把它顶掉。结论是不把常用词变成语言的保留名，改用
`shared<T>`/`snapshot<T>`（内部 C 类型与 plan 位不变，只改用户可见的名字）。

快照句柄的所有权协议是在这一步收口的：`snapshot<T>` 标成 `@noCopy`，于是把它绑到新名字、按值传参、
从函数按值返回都是移动，复制在编译期就被拒；`clone()` 是唯一能加主人的入口（发成 retain 后返回同一个
指针）。自动归还不靠合成 `@drop` 钩子——合成的 `FuncDef` 会绕过解析期「`@drop` needs a `@noCopy`
or `@value` struct」的检查，还会被实例登记当成真的钩子；改成发射端按类型名识别（与 `cType` 把
`snapshot` 映成 `ExtcSnap *` 同源），块尾发一行 `extc_snap_drop`。`release()` 发成
`extc_snap_release_ex(&(句柄))`，先把句柄置空再减计数，所以「先 `release()` 再离开作用域」不会二次
归还；`len`/`at` 碰到空句柄 trap，不静默给 0。计数减到零才 `free`，进程退出时由一张侵入式链表注册表
兜底释放残留句柄（`c.snapshot().len()` 这样的临时量也不泄漏），`extc_cell_freeAll` 因此只收格子本身，
退出清理只走注册表一条路。

M8 没有新增运行期对象：`partitionedMap` 是纯 stdlib（一份 `[8]hashMap<K, V>` 加每片一格簿记），
`takeShard`/`putShard` 分别发成 `elemTake`/`elemPut` 的搬移。语言这一侧补的是**值能不能走**：
新属性 `@owning` 让自包含容器第一次过 R7/R8；通道 `send` 这一侧把拥有元素的实参标成移动
（此前只按字节拷一格、源随后仍跑 `@drop`，消息指向已归还的块 —— 这条真竞争由 TSan 在跨任务
传容器的用例上抓到），`@value` 元素则克隆一份；快照那边反过来收紧：元素带 `@drop` 在类型层
就拒。另有两个真 bug 记在这里：一是「按值 `@noCopy` 形参被 `return`」先跑了形参 `@drop` 再把
值交给调用者，`hashMap` 的块当场悬垂，修法是把这种返回记成移动、让形参 `@drop` 跳过它
（`@value` 形参仍走 `clone`，语义不变）；二是泛型体里对定长数组字段取 `[..]` 视图，`slice<T>`
的具体实例在发射时才诞生、单元闭包看不见，生成的 C 里那个 typedef 不存在 —— 修法是「数组单元
必然带来 `slice<元素>` 单元」，对任何数组字段通用。分片容器的边界也写清楚：今天有 rc 治理分配点
（`new T`、`alloc<T>(n)`、单值 `@overwrite` 格）的编译单元还不能 `spawn`（门禁文案
`spawn: the reclamation layer cannot cross tasks yet`）；容器（`buf` 的缓冲区基质、`hashMap` 的块）
与 `shared<T>` 不走这套治理，不受此限，回收运行时线程化是独立工程。

## 判据（先红后绿）

编译期：

1. R0–R8 每条一个负例，必须编译失败且文案固定；
2. 借用期检查：借出的视图在 nursery 内被写 / 被 drop / 被再次借出为 `mut`，必须失败；
3. 正例：`spawn` + 只读外借 + 通道三件组合能编过；
4. 生成代码里除了运行期的线程原语，不出现别的调度机制。

运行期：

5. 等价与确定性：同一程序跑 20 次，stdout 与退出码逐位相同；可见顺序由程序决定（每个发送
   方 FIFO），不依赖调度；
6. trap 传播：子任务 trap ⇒ 父进程退出码非零，且 stderr 含子任务的原始 trap 信息；
7. 无泄漏：10,000 次 spawn/join 与 1,000,000 条消息之后，分配计数归零、常驻内存不增长；
8. 借用期安全：借出的块在父作用域被提前释放必须是编译失败，而不是运行期概率；
9. 并发正确性：ThreadSanitizer 下跑通道 + 8 个 handler + 快照发布，零报告。由 `gate-tsan` 守着
   29 个可运行的线程用例（收发、背压、块形态、嵌套、trap、协程、快照发布与双读者压力、句柄
   的所有权、容器过通道的搬运、8 个 handler 各领一片的分片形状）；
10. 性能下限：spawn+join < 100 µs；4 线程 1M 条 i64 消息吞吐 > 1 M/s。由 `bench/threads`
    守着（`bash bench/threads/run.sh`，口径与机器写在同一目录的 SPEC.md / RESULTS.md）：本机
    1 个空任务的往返约 14 µs、4 个生产者各发 25 万条的通道约 220 ms（4.6 M/s），两条下限
    都留着 4 倍以上的余量；同一份卡具还验了 10,000 次 spawn/join 与 1,000,000 条消息之后
    LSan 干净（峰值 RSS 约 5.9 MB）与 20 次 stdout 逐字节相同。

## 与既有机制的关系

- `par` 不变：它继续用常驻池与"只写自己槽位"的分区证明，与本页的 nursery 互不影响；
  任务内部可以再写 `par`（池线程再进 `par` 时退回单线程，现有规则）。
- 效果行 `Thread=0/1` 复用，不新增效果；超时与取消不引入新效果。
- 借用分析扩一个"借给任务"的作用域种类，冻结位复用既有的整块冻结。
- 回收不新增机制：整块计数 + arena 挂链，就是既有规则在多线程下的用法。
