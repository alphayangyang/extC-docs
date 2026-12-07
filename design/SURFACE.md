# 能力面：二十个域与它们的清单

> 状态：**当前口径** —— 与 [CORE](CORE.md) 的预算表一起读；每域的清单是"加一删一"的对账基准。最后核对 2026-12-04。

标准库有 35 个 `.extc`（23 个面向用户、11 个 `sys/` 垫片、1 个 `prelude.extc`）、790 个公开成员、247 个内部成员，数字来自 `python3 tools/manual_surface.py`。把"用户能做的事"分成二十个域。域不重排模块（合并目标见 [LIBRARY-SHAPE](../plans/LIBRARY-SHAPE.md)），它是**清单的容器**：每个域写清现在能做到什么、明确不做什么、还缺什么。新能力先找格子，找不到格子就说明它不该进公开面。

## 一、三条对账规则

1. **加一删一**。每加一个公开成员，必须在同一个域里指出一项被删掉、降级成 `@private` 或换掉的成员。删不掉就写理由：这是新的能力格，不是同一件事的第二种写法。
2. **域外不加模块**。新模块必须归入某个域；域内模块数不设上限，域数保持二十。
3. **三处同时成立**。`manual_surface.py` 的计数、[surface.md](../../extC_Compiler/docs/surface.md) 的透明清单、`manual_surface.py --worklist` 为 0。`check.sh` 的 manual 档守住后两者。

## 二、二十个域

### 1. 文本与字节串

模块：`std::text::string`（72）、`prelude` 的 `slice`（14）。

清单：增长与容量（`new`/`withCap`/`withCapacity`/`push`/`append`/`appendByte`/`appendI64`/`appendU64`/`concat`/`grow`/`shrinkToFit`/`clear`/`release`）；视图与借用（`view`/`sub`/`subView`/`snapshot`/`borrow`/`at`/`setAt`）；查找（`find`/`findFrom`/`rfind`/`contains`/`startsWith`/`endsWith`/`count`）；编辑（`insert`/`erase`/`removeFront`/`replace`/`replaceFirst`/`trim`/`trimStart`/`trimEnd`/`split`）；大小写（`toUpper`/`toLower`，按字节 97–122）；数字（`fromI64`/`fromU64`/`fromF64`/`toI64`/`toF64`/`padI64`/`padU64`/`padF64`/`padText`）；百分号编码（`encode`/`decode`/`encodeUrl`/`decodeUrl`/`encodedLen`/`decodedMax`）；整块读（`readAll`/`readLine`/`readToken`）；比较（`bytesEq`/`bytesLt`/`hash`）。

边界：没有 `char` 类型，字符串字面量是 `slice<u8>`；没有码点级 API，也没有 Unicode 归一化 —— 大小写只覆盖 ASCII，缺 UTF-8 的校验与迭代（见缺口一节）。

### 2. 可增长序列

模块：`std::data::vector`（30）、`std::data::buf`（22）、`std::data::seq`（3）。

清单：`vector` 是泛型序列（`new`/`withCap`/`push`/`pop`/`insert`/`removeAt`/`sort`/`reverse`/`fill`/`get`/`set`/`indexOf`/`contains`/`truncate`/`reserve`/`shrinkToFit`/`snapshot`/`view`/`viewMut`/`borrow`/`len`/`capacity`/`maxCapacity`/`relocations`）；`buf` 是 `u8` 字节缓冲（同形体加 `insertAt`/`truncate`/`borrowGuard`）；`seq` 是块级统计（`sumBlocksI64`/`minBlocksF64`/`maxBlocksF64`）。

边界：两者不互换 —— 序列用 `vector`，字节流用 `buf`；不提供链表与双端队列（`vector` 的 `insert` 覆盖中插）。

### 3. 块与视图

模块：`std::data::dense`（12）。

清单：`block.withCap`/`adopt`/`take`/`growTo`/`setLen`/`view`/`viewMut`/`dropAt`/`bytesOf`/`len`/`capacity`/`release`。

边界：这是容器的地基，不是给用户的容器；用户要的是 `vector` 与 `buf`。

### 4. 映射与集合

模块：`std::data::map`（61）、`std::data::hashMap`（74）。

清单：`hashMap`/`hashMapI64`（`withCap`/`put`/`get`/`contains`/`remove`/`take`/`keyAt`/`valAt`/`liveAt`/`iterKeys`/`iterValues`/`compact`/`grow`/`clear`/`clone`/`bytesOf`）、`hashSetI64`；`map`/`set`（有序：`new`/`withCap`/`firstKey`/`lastKey`/`first`/`last`/`lowerBound`/`rankAt`/`height`/`depth`/`nodeCount`/`shrinkToFit`/`vals`）；`linMap`/`linSet`（小表线性）。

边界：默认答案 `hashMap`；要顺序或范围才用 `map`；几十项以内用 `linMap`。三者的选择规则写在这里，不增加第四种答案。

### 5. 分片容器

模块：`std::data::partitioned`（18）。

清单：`partitionedMap.withCap`/`parts`/`partOf`/`shard`/`shardMut`/`put`/`putShard`/`take`/`takeShard`/`get`/`contains`/`remove`/`onLoan`/`len`/`capacity`/`clear`/`bytesOf`/`release`。

边界：分片容器本身不是线程安全的；它给的是"每片一个写者"的切分工具，并发由任务模型保证（见 [THREADS](THREADS.md)）。

### 6. 内存与板

模块：`std::mem`（31）、`std::sys::heap`（1）。

清单：`plate.open`/`alloc`/`allocPtr`/`copyIn`/`copyOut`/`loanRO`/`loanRW`/`view`/`viewAt`/`holds`/`holdsRange`/`holdsView`/`close`/`quarantine`/`unquarantine`/`poison`/`committedBytes`/`reservedBytes`/`usedBytes`/`remaining`；`copy`/`eq`/`find`/`contains`；`extc_viewOf` 是平台缝。

边界：板是手动生命周期的最后手段；普通代码里不该出现 `plate`，它存在的理由是给库作者写容器。

### 7. 所有权与生命周期

模块：`prelude`（23）、`std::weak`（2）。

清单：`@noCopy`/`@value`/`@drop` 三个标签、`clone` 钩子、`weak.upgrade`/`isValid`、`assert`/`assertMsg`/`unreachable`、`pcg32`（`seeded`/`next`/`nextBounded`/`nextFloat`/`withStream`）、`slice` 的 `data`/`len`/`get`/`hasAt`/`isEmpty`/`find`/`startsWith`。

边界：没有逐对象 `free`、没有借用检查；语言规则在 [language](../reference/language.md) 的语义章节，这个域只放标签、钩子和弱引用。

### 8. 输出与格式化

模块：`std::io`（79）。

清单：门面（`print`/`println`/`eprint`/`eprintln`/`flushCout`/`flushOut`）、`stdoutStream`/`stderrStream`（`print`/`println`/`newline`/`flush`）、`ostream`（`padInt`/`padUInt`/`padF`/`padText`）、`reader`/`stdinStream`（`nextByte`/`nextInt`/`nextI64`/`nextLine`/`nextLineRaw`/`nextToken`/`save`/`skipSpace`/`buffered`/`eof`/`readSome`）、`terminal.raw`/`restore`/`on`/`close`、`waitReadable`、`writeBytes`/`fillBytes`/`rawTerminal`。

边界：没有 `printf` 风格格式串（变参被拒绝）；格式化靠 `pad*` 与 `append*` 拼接。

### 9. 文件

模块：`std::fs`（46）、`std::sys::file`（2）。

清单：`ofstream`/`ifstream`（`new`/`open`/`put`/`readAll`/`readSome`/`reader`/`flush`/`close`/`bad`/`failed`/`fd`）、`openRead`/`openWrite`/`openAppend`/`openIn`/`openOut`/`closeIn`/`closeOut`/`outPut`/`flushOut`/`inSync`、`inStream`/`outStream`、`sys::file.open`/`openAt`。HTTP 日期走 libc 的 `strftime`/`strptime`（只取长度与秒数）。

边界：没有目录遍历、删除、改名、`stat`（见缺口）；没有公开 `mmap`（块由分配器与板承担）。

### 10. 进程与环境

模块：`std::proc`（20）、`std::env`（1）。

清单：`spawn`/`child.spawn`、`wait`/`waitTimeout`/`terminate`/`kill`/`pid`/`eof`/`close`/`closeInput`/`closeOutput`、`child.write`/`writeLine`/`readLine`/`readLineTimeout`/`tryReadLine`；`env.getenv`；`exit`/`self`/`pin`。

边界：不做 shell（没有隐式 `sh -c`）；不做进程组与会话管理。

### 11. 时钟与定时器

模块：`std::loop`（20）。

清单：`now`（单调）/`real`（墙钟）/`start`/`sleepNs`/`sleepUs`/`sleepMs`/`runOnce`；`timer.elapsedNs`/`elapsedUs`/`elapsedMs`/`elapsedSecs`；`timers.init`/`add`/`at`/`cancel`/`count`/`next`/`popDue`/`tag`/`timeoutMs`。

边界：两种钟两个名字，不给"默认钟"；没有日历格式化（时间格式化没有库内受众）。

### 12. 事件循环与就绪

模块：`std::loop`、`std::net` 与 `std::sys::net` 的就绪原语。

清单：`loop.runOnce` 驱动一轮；TCP 的 `nonblock`/`acceptFor`/`timeout` 与 HTTP 服务器的会话循环都建在就绪原语上；键盘就绪走 `tui.screen.pollKey` 或 `io.waitReadable`。

边界：单线程事件循环；reactor 不给多线程 API（多线程走任务加通道）。

### 13. 网络协议

模块：`std::net`（78）。

清单：TCP（`tcpListen`/`tcpListenShared`/`tcpConnectTo`/`accept`/`acceptFor`/`nonblock`/`nodelay`/`timeout`/`shutdownWr`/`sockPair`/`localPort`）；名字解析（`resolve`/`dnsLookup`）；HTTP/1.1 请求（`parseRequest`/`beginRequest`/`request.*`）与响应（`parseResponse`/`simpleResponse`/`beginResponse`/`endHeaders`/`putHeader`/`putHeaderI64`/`response.*`）；客户端（`conn.open`/`get`/`post`/`send`/`readResponse`/`exchange`/`exchangeClose`/`rest`）；会话（`session.make`/`out`/`get`/`post`/`exchange`/`close`/`ok`）；WebSocket 帧层（`decode`/`unmask`/`frameInto`/`maskAt`/`finOf`/`opOf`/`maskedOf`）。

边界：没有 TLS（见缺口）；WebSocket 只有帧层，没有协议对象；没有代理与 cookie。

### 14. 并发任务

模块：`std::parallel`（1）、`prelude` 的 `task`/`chan`/`shared`/`snapshot`。

清单：`parallel.run`；`spawn`（函数与块两种形态）、`nursery`；`chan<T>`（`withCap`/`send`/`recv`/`tryRecv`/`close`/`fd`）；`shared<T>` 与 `snapshot<T>`（`publish`/`snapshot`/`generation`/`clone`/`release`）；`@owning` 分片所有权；`sys::domain.single`；分片容器（第 5 域）。

边界：没有取消、超时、`select`、`trySend`（见缺口）；没有跨进程通道；线程池与调度参数不在语言里。

### 15. 协程

模块：`std::coro::scheduler`（27）。

清单：`loop` 的 `init`/`listener`/`live`/`pendingFd`/`pendingTimers`/`pendingUntil`/`timers`；`tasks.add`/`count`/`finish`/`pump`/`resumeRow`/`step`/`runEpoll`/`runScripted`/`rows`/`runq`/`freeq`/`rqHead`；`row` 的 `h`/`fd`/`mode`/`done`/`started`；`newQ`/`newRows`。

边界：调度器是库不是语言；协程的语法与帧布局在编译器里。

### 16. 数值数组

模块：`std::nd`（41）。

清单：`ndarray.zeros1`/`zeros2`/`zeros3`/`zeros4`/`empty`/`allocate`/`view`/`viewMut`/`shape`/`rank`/`data`；`tensor2.empty`/`fromFlat`/`fromStrided`/`get`/`set`/`fill`/`sum`/`transpose`/`subview`/`addScaled`/`copyFrom`/`nRows`/`nCols`/`rowStride`/`colStride`；`ndview.count`/`isContig`/`strided`/`rowMajor`/`strides`/`shape`/`rank`/`off`。

边界：只有二维有逐元素入口（一维是 `ndarray` 加 `ndview`）；没有广播、没有自动微分；没有 `f32` 专用路径（见缺口）。

### 17. 摘要与编码

模块：`std::hash::digest`（24）。

清单：SHA-1 与 SHA-256 的流式接口（`init`/`update`/`final`/`sum`/`hex`，状态字段 `h`/`total`/`used`）；`hmacOps.sha1`/`sha256`；UUID v5（`v5`/`v5dns`/`v5url`/`v5oid`/`v5x500`）与 `format`；`hashMap` 的 `hashI64`。

边界：没有通用哈希结构（每种容器带自己的 key 哈希）；base64 不是独立模块 —— 它在 `string` 的百分号编码族与 WebSocket 握手处就地实现。

### 18. JSON

模块：`std::json`（70）。

清单：解析（`parse`/`parser.run`/`doc.of`/`doc.root`/`doc.text`/`doc.ok`/`doc.errAt`）；值访问（`doc.get`/`doc.member`/`doc.at`/`doc.count`/`value.kind`/`value.is*`/`value.int`/`value.num`/`value.str`/`value.truth`/`value.at`/`value.nth`/`value.find`/`value.member`/`value.keyAt`/`value.raw`/`value.text`）；流式编码（`builder.open`/`beginObj`/`beginArr`/`key`/`str`/`int`/`flt`/`boolean`/`nul`/`raw`/`endObj`/`endArr`/`put`/`ok`/`failed`/`len`）；助手（`unescape`/`escOf`/`intOf`/`numOf`/`boolOf`/`strOf`/`rawOf`/`kindOf`/`typeName`/`find`/`member`/`elem`/`valueAt`/`keyAt`/`countOf`/`rootOf`/`isOk`/`errAt`）。

边界：没有路径查询语言；没有反射驱动的编码（`builder` 是显式的）。

### 19. 终端

模块：`std::tui`（24）。

清单：`screen.open`/`close`/`goto`/`draw`/`put`/`fg`/`bg`/`bold`/`clear`/`flush`/`dims`/`isOpen`/`hideCursor`/`showCursor`/`resetStyle`/`nextKey`/`pollKey`；`readKey`/`termSize`/`pollKey`/`fgColor`/`bgColor`；`dims.rows`/`dims.cols`。

边界：不是全屏 UI 框架（没有窗口、布局、事件分发）；只给光标、颜色与按键。

### 20. 动态库与 ABI

模块：`std::dl`（7）。

清单：`open`/`sym`/`symOrNull`/`close`/`cstr`/`cstrLen`/`viewCStr`。

边界：语言侧的 C 互操作是 `extern!`/`@export`/`@frozen` 与 `tools/cbindgen.py`，不在这个域里；`dl` 只负责加载与取符号。

## 三、缺口

按"域内还没有格子"排，不排期：

- 文件：目录遍历、删除、改名、`stat`。
- 文本：UTF-8 的码点迭代与校验。
- 数值：`std::math` 整块（三角函数、对数、幂、整数开方）。
- 网络：TLS；WebSocket 的协议对象。
- 并发：取消、超时、`select`、`trySend`。
- 进程：管道链与进程组。

每个缺口补上时，先按第一节的规则在对应域里划格子。

## 四、为什么公开面不设全局上限

预算表里有一行"公开成员 664 → 300"，那个数没有依据：它来自一次模块去重（[TRIM](../plans/TRIM.md) 记着 20 个模块怎么数出来），不是覆盖度分析；现在的读数是 790 个公开成员、247 个内部成员。把 300 当硬门禁只有两种结果：把能力砍掉一半，或者在计数上做假（把 API 塞进 `@private`，让用户抄代码）。

所以公开面**只对账，不设目标**：它必须与 [surface.md](../../extC_Compiler/docs/surface.md) 逐条对得上、`--worklist` 为 0；增长由"加一删一加域清单"约束。真正不可让步的是每个需求一个答案。

## 五、与其它文档

- [CORE](CORE.md)：不许破的决定与预算表。
- [LIBRARY-SHAPE](../plans/LIBRARY-SHAPE.md)：模块合并目标与命名规则。
- [TRIM](../plans/TRIM.md)：体量数字的口径。
- [language](../reference/language.md)、[stdlib](../reference/stdlib.md)：语义与逐 API 手册；本页不重复签名。
- [surface.md](../../extC_Compiler/docs/surface.md)：内部成员的透明清单（生成的）。
