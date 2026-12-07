# extC 语言手册：从第一个程序到并发

> 状态：**当前口径** · 对应 extC 0.0.2-alpha · 最后核对 2026-12-07

这是一本任务导向的语言手册：从打印一行字开始，一路写到结构体、错误处理、容器、内存和并发。它不替代[语言现状](../reference/language.md)的完整规则，也不重复[上手](../guide/getting-started.md)里的安装与命令行细节；每一章末尾都会把你送回那两处。

## 0. 怎么用这本手册

**目标**：知道该按什么顺序读、每个例子怎么跑、每章的信息放在哪。

**读者假设**：你会 C 或 Python 中的至少一种，但从没写过 extC。书里不解释"什么是变量"。

**对应版本**：extC 0.0.2-alpha。编译器自己会报版本：

```bash
extc --version
```

输出两行，第一行是 `extc 0.0.2-alpha`，第二行是目标平台。你手上的编译器如果不是这个版本，先以 `--version` 的输出为准，再对照[开发记录](../devlog/changelog/README.md)看差异。

**读法**：

* 第 1 到第 3 章是地基，按顺序读，代码逐行敲一遍。
* 第 4 到第 6 章是日常写程序要用的部分：拆文件、建对象、报错。
* 第 7 到第 9 章讲数据怎么组织：泛型、引用与视图、容器取舍。
* 第 10、11 章讲程序之外的东西：内存从哪来、文件与进程怎么碰。
* 第 12 到第 14 章是进阶：调 C、开线程、编译期求值。
* 附录 A 当字典查；附录 B 给有别的语言经验的人；附录 C 列出今天还写不出来的写法。

**每章的固定顺序**：

1. 一句话目标。
2. 最小可运行例子，紧接着是真实输出。
3. 不超过 5 条要点。
4. 2 到 3 条常见错误：真实诊断文案、为什么、怎么修。
5. 1 到 2 个练习，指向仓库里的例子或给出完整代码。
6. 延伸阅读。

**例子怎么跑**：把代码存成 `.extc` 文件，然后：

```bash
extc --run hello.extc
```

`--run` 会先生成 C、再调用系统 C 编译器、最后运行。只想看语法过不过，用 `--check-c`；想留下可执行文件，用 `--build -o 名字`。完整开关见[上手](../guide/getting-started.md)。

**约定**：文中"输出"下面的内容都是程序标准输出的原样；错误文案里的 `<file>:<line>:` 前缀省略，只留 `error:` 之后的部分。

### 练习

把第 1 章的例子改一行，让它打印你的名字；再故意把 `return 0` 改成 `return 7`，用 `echo $?` 看退出码。

### 延伸阅读

* 安装、命令行与项目模式：[上手](../guide/getting-started.md)
* 语言规则全文：[语言现状](../reference/language.md)
* 标准库函数表：[标准库](../reference/stdlib.md)

## 1. 第一个程序

**目标**：写出、跑通、并解释一个最小 extC 程序。

```extc
use std::io

fn main() -> i32 {
    io::cout << "hello, extC\n"
    return 0
}
```

输出：

```text
hello, extC
```

**要点**：

1. 语句之间不写分号，换行只是空白；一条语句到语法完整就结束。
2. `main` 的返回类型写 `i32` 时，返回值就是进程退出码；不写返回类型也可以，此时正常结束即退出码 0。
3. `use std::io` 把 `io` 模块的名字带进来；没有它，`io::cout` 里的 `io` 是未知类型。
4. 字符串字面量是 `slice<u8>`，不是单独的 `string` 类型；`io::cout <<` 直接接受它。
5. 打印还有内建的 `print` 与 `println`，它们和 `io::cout` 共用同一个输出缓冲。

**三条命令**（在放 `hello.extc` 的目录里）：

```bash
extc --run hello.extc              # 生成 C、编译、运行
extc --build hello.extc            # 生成 build/hello 可执行文件
extc --build -o hello hello.extc   # 指定可执行文件名
extc -o hello.c hello.extc         # 只写生成的 C
```

`--build` 不给 `-o` 时，产物在 `build/` 下：可执行文件 `build/hello`，生成的 C 在 `build/hello.c`。`--run` 的退出码是被运行程序的退出码。

**常见错误**：

* **error: unknown type `io`** —— 忘了 `use std::io`。补上第一行。
* **error: return value expects `i32`, found `slice<u8>`** —— `main` 声明返回 `i32`，却 `return "x"`。返回码只能是整数。
* **error: call to undefined function `mian`** —— 入口函数名必须是 `main`，拼错就找不到。

**练习**：

1. 让程序打印两行，第二行是你的名字。
2. 写一个返回 7 的 `main`，跑完用 `echo $?` 确认退出码是 7。仓库里的 [hello.extc](../../extC_Compiler/examples/hello.extc) 是最短的起点。

把返回码写成字符串会被拒：

<!-- must-fail -->
```extc
fn main() -> i32 {
    return "7"
}
```

**延伸阅读**：程序结构与入口规则见[语言现状](../reference/language.md)的『一个完整的程序』；命令行细节见[上手](../guide/getting-started.md)。

## 2. 值、变量、函数

**目标**：会声明值、改变量、做无损与有损转换、打印各种类型。

```extc
use std::io

fn add(a: i32, b: i32) -> i32 {
    return a + b
}

fn main() -> i32 {
    let name: slice<u8> = "extC"
    var count: i64 = 3
    let ratio: f64 = 0.5
    let ok: bool = count > 0
    let small: i32 = i32(count)

    io::cout << "name=" << name << " count=" << count
    io::cout << " ratio=" << ratio << " ok=" << ok << " small=" << small << "\n"
    io::cout << "add=" << add(2, 5) << "\n"
    return 0
}
```

输出：

```text
name=extC count=3 ratio=0.5 ok=true small=3
add=7
```

**要点**：

1. 标量类型是 `i8/i16/i32/i64`、`u8/u16/u32/u64`、`f32/f64`、`bool`、`void`。整数字面量默认 `i32`，装不下才退到 `i64`。
2. `let` 只读，`var` 可写；两者都可省类型，由初始化式推断。`let` 可以在同一层用同名新值遮蔽，`var` 在同一层重名会报错。
3. 隐式转换只发生在无损方向：同符号加宽、无符号到更宽的整数、整数到能精确容纳的浮点。其余一律写显式转换 `T(x)`。
4. 有损转换在运行期检查，装不下就 trap：`i8(300)` 不会静默截断。
5. 字符串是字节切片：`len` 是字节数，不是字符数；文本方法（`trim`、`split`、`toI64` 等）挂在 `slice<u8>` 上。

**f-string 一行上手**：`f` 紧贴引号，`{表达式}` 求值后变成文本，`{{` 与 `}}` 是字面花括号。格式写在冒号后：`{n:04}` 补零到四位，`{x:.2f}` 保留两位小数。

```extc
use std::io

fn main() -> i32 {
    let n: i32 = -5
    let pi: f64 = 3.14159
    let ok: bool = true
    io::cout << f"n={n:04} pi={pi:.2f} ok={ok}\n"
    return 0
}
```

输出：

```text
n=-005 pi=3.14 ok=true
```

再看一次转换与格式化：

```extc
use std::io

fn main() -> i32 {
    let small: i32 = 7
    let wide: i64 = i64(small) * 2
    io::println(f"{wide} {3.5:.2f}")
    return 0
}
```

输出：

```text
14 3.50
```

`i64(small)` 是显式转换；`f"{3.5:.2f}"` 把小数位固定为两位，宽度与精度可以分开写。

**常见错误**：

* **error: initializer expects `i8`, found `i32`** —— `let a: i8 = -1`。取负后的 `-1` 不再是裸字面量；写成 `i8(-1)`。
* **trap: value does not fit in the target type** —— `i8(300)`。转换前先确认范围，或用更宽的类型。
* **error: cannot assign to `x`, which is a `let`** —— 想改值却用了 `let`。改成 `var x`。

下面这个例子应当在运行期 trap，用来观察诊断：

<!-- must-fail -->
```extc
use std::io

fn main() -> i32 {
    let big: i64 = 300
    let small: i8 = i8(big)
    io::cout << small << "\n"
    return 0
}
```

**练习**：

1. 声明 `var total: i64 = 0`，用 `for i in 1..11` 累加，打印结果 55。
2. 把 `f"{pi:.3f}"` 与 `f"{pi:8.3f}"` 都打印出来，观察宽度与小数位是分开的。

**延伸阅读**：类型、字面量、转换与 f-string 的完整规则见[语言现状](../reference/language.md)的『类型』与『词法』；字符串方法见[标准库](../reference/stdlib.md)的『prelude』与 `std::text::string`。

## 3. 控制流

**目标**：用 `if`、`while`、`for`、`match` 写出分支与循环，并知道 `if let` 什么时候省事。

```extc
use std::io

fn classify(n: i64) -> slice<u8> {
    if n < 0 {
        return "negative"
    } else if n == 0 {
        return "zero"
    } else {
        return "positive"
    }
}

fn main() -> i32 {
    var total: i64 = 0
    for i in 1..5 {
        total += i
    }

    var n: i64 = 3
    while n > 0 {
        n -= 1
    }

    io::cout << classify(-2) << " " << classify(0) << " " << classify(7) << "\n"
    io::cout << "total=" << total << " n=" << n << "\n"
    return 0
}
```

输出：

```text
negative zero positive
total=10 n=0
```

**要点**：

1. `if` 与 `while` 的条件必须是 `bool`，没有"非零即真"。
2. `for i in lo..hi` 是半开区间，`hi` 不包含；上界只求值一次。循环变量类型取两端较宽的类型。
3. `for x in 容器` 遍历元素，元素是拷贝，改它不会写回容器；`vector` 与 `string` 会自动借出视图。
4. `break` 跳出当前循环，`continue` 进入下一轮。C 风格 `for (init; cond; step)` 里 `continue` 会跳到 `step`。
5. `match` 匹配枚举变体，必须穷尽或用 `_` 兜底；`_` 必须是最后一条臂，且不绑定载荷。

**C 风格 `for` 的定位**：它是 `var + while` 的语法糖，适合"初始化、条件、步进"三件事要写在一行的地方。遍历容器仍用 `for x in ...`，三种循环的取舍见[风格指南](../guide/style.md)的『三种循环怎么选』。

**匹配枚举**。`match` 本身是语句，但也可以放在值的位置当表达式用：

```extc
use std::io

type shape = | circle(f64) | rect(f64, f64) | dot

fn area(s: shape) -> f64 {
    return match s {
        circle(r) => 3.0 * r * r,
        rect(w, h) => w * h,
        dot => 0.0
    }
}

fn main() -> i32 {
    let a: shape = shape.rect(2.0, 3.0)
    let b: shape = shape.circle(1.0)
    let n: i64 = match a {
        circle(r) => 10,
        rect(w, h) => 20,
        _ => 30
    }
    io::cout << "area=" << area(a) << " n=" << n << "\n"

    let c: shape = shape.dot
    match c {
        dot => { io::cout << "dot\n" }
        _ => { io::cout << "other\n" }
    }
    return 0
}
```

输出：

```text
area=6 n=20
dot
```

**要点（续）**：

* 值位置的 `match` 每条臂体是一个表达式，用逗号分隔；写 `{ ... }` 会报"臂体不是块"。
* 语句位置的 `match` 每条臂体是一条语句，通常写成块；漏掉变体会报错，不会默认什么都不做。
* `match` 不能匹配整数，只能命名枚举变体或 `_`。

**`if let` 与 `while let`**：只关心一个变体时，比写完整 `match` 短：

```extc
use std::io

fn next(k: i64) -> ?i64 {
    if k < 3 {
        return some(k)
    }
    return none
}

fn main() -> i32 {
    let first: ?i64 = some(42)
    if let some(v) = first {
        io::cout << "first=" << v << "\n"
    } else {
        io::cout << "empty\n"
    }

    var k: i64 = 0
    while let some(v) = next(k) {
        io::cout << v << " "
        k += 1
    }
    io::cout << "\ndone\n"
    return 0
}
```

输出：

```text
first=42
0 1 2 
done
```

**常见错误**：

* **error: expected `bool`, found `i64`** —— `if n`。extC 没有隐式真值判断，写 `if n != 0`。
* **error: `match` does not handle `blue` -- every variant must be listed** —— 漏了变体。补 `blue => { ... }`，或最后加 `_`。
* **error: expected a variant name, found `1`** —— 想写整数 `match`。改用 `if` 链，或把整数包成枚举。

**练习**：

1. 用 C 风格 `for` 打印 0 到 9，遇到 7 就 `break`。
2. 给 `shape` 加一个 `triangle(f64, f64)` 变体，同步改 `area` 与两处 `match`，让编译器帮你找漏掉的臂。仓库里的 [match.extc](../../extC_Compiler/examples/match.extc) 与 [for-loops.extc](../../extC_Compiler/examples/for-loops.extc) 可以对照。

**延伸阅读**：语句、`match` 的两种形态、`for` 的四种写法见[语言现状](../reference/language.md)的『语句与表达式』；什么时候枚举比 `if` 链好，见[风格指南](../guide/style.md)的『状态用枚举』。

## 4. 模块与多文件

**目标**：把代码拆成两个文件，知道哪些名字能裸用、哪些要带模块前缀。

一个文件一个模块，模块名默认取文件名（不含扩展名）。顶层声明默认公开，`@private` 让名字只在本模块可见。下面两个文件放在同一目录（以 `// file:` 分行，闸门会拆成两个文件编译并运行）：

```extc-multi
// file: util.extc
fn double(x: i64) -> i64 {
    return x * 2
}

@private fn secret() -> i64 {
    return 99
}

// file: main.extc
use std::io
use util::{double}

fn main() -> i32 {
    io::cout << "double(21) = " << double(21) << "\n"
    return 0
}
```

输出：

```text
double(21) = 42
```

运行：`extc --run main.extc`。编译器先在入口文件所在目录找 `util.extc`；不在那里时用 `-I 目录` 追加搜索路径，最后才查标准库目录。

同一个程序里也可以只导入需要的名字，而不引入整个模块句柄：

```extc
use std::io::{cout, endl}
use std::data::vector

fn main() -> i32 {
    var v: vector<i64> = vector<i64>::new()
    v.push(1)
    v.push(2)
    cout << "len=" << v.len() << endl
    return 0
}
```

输出：

```text
len=2
```

`cout` 与 `endl` 被点名导入，所以能裸写；`vector` 是类型名，导入模块时自动可见。这两种写法可以混用。

**要点**：

1. 顶层没有 `pub` 关键字：不标 `@private` 就是公开。把 `pub fn double` 写进去会报“顶层只允许 fn/struct/type/let/var”。
2. `use util` 带进模块句柄 `util`，也带进它导出的结构体类型名；函数、全局值这类**值名**要写 `util::double`，或在导入列表里点名。
3. 四种导入：`use util`（限定名）、`use util::{double}`（点名，之后裸用）、`use util::*`（全部公开名）、`use util as u`（改别名）。
4. `@private` 的函数只能在本模块调用；别的模块写 `util::secret` 会被拒绝。
5. `main` 只能待在入口文件里；模块文件里写 `main` 会报错。

**常见错误**：

* **error: cannot find module `alpha` (imported by main.extc)** —— 文件不在搜索路径里。确认 `alpha.extc` 与入口同目录，或加 `-I`。
* **error: `util::secret` is private to module `util`** —— 调了带 `@private` 的函数。去掉注解，或在本模块里提供公开包装。
* **error: call to undefined function `double`** —— 只写了 `use util` 却裸用 `double`。改成 `util::double`，或写 `use util::{double}`。

**练习**：

1. 在 `util.extc` 加 `fn triple(x: i64) -> i64`，在 `main.extc` 里分别用 `use util` 加限定名、`use util::{triple}` 加裸名各调一次。
2. 把 `util.extc` 移到子目录 `lib/`，用 `extc --run -I lib main.extc` 跑通。仓库里的 [gomoku 例子](../../extC_Compiler/examples/gomoku) 是多文件组织的现成参考。

**延伸阅读**：导入语法、再导出、同名冲突与 `@ext` 见[模块与 C 互操作](../reference/modules-cabi.md)的『模块系统』。

## 5. 结构体、方法与构造

**目标**：定义带字段和方法的类型，写出 `T::new` 与 `withX` 这类构造器，知道 `mut ref self` 什么时候用。

```extc
use std::io

struct point {
    x: i64
    y: i64

    fn new(x: i64, y: i64) -> point {
        return { x: x, y: y }
    }

    fn withX(self: ref point, x: i64) -> point {
        return point { x: x, y: self.y }
    }

    fn shift(self: mut ref point, dx: i64) {
        self.x += dx
    }

    fn sum(self: ref point) -> i64 {
        return self.x + self.y
    }
}

fn main() -> i32 {
    var p: point = point::new(1, 2)
    let q: point = p.withX(9)
    p.shift(3)
    let r: point = point(4, 5)
    io::cout << "q=" << q.sum() << " p=" << p.sum() << " r=" << r.sum() << "\n"
    return 0
}
```

输出：

```text
q=11 p=6 r=9
```

**要点**：

1. 方法写在结构体体内或 `impl` 块里；接收者只能是 `ref T` 或 `mut ref T`，不能按值拿走 `self`。
2. `T::new(...)` 是普通关联函数；当存在 `new` 时，`T(...)` 也能直接调它。
3. 构造字面量写 `point { x: 1, y: 2 }`；期望类型已知时可以写裸 `{ x: 1, y: 2 }`。字段没写全时缺的按零值补；但含引用的字段不能靠零值，得显式初始化。
4. `withX` 返回新值而不是改自己，适合链式构造；`shift` 用 `mut ref self` 原地改。
5. 字段默认公开，`@private` 修饰的字段只在本模块可读可写。调用点不用写 `ref`，方法接收者会自动取地址。

同一个类型上还可以把“改自己”和“读自己”分开：

```extc
use std::io

struct counter {
    n: i64

    fn new() -> counter {
        return { n: 0 }
    }

    fn bump(self: mut ref counter) {
        self.n += 1
    }

    fn value(self: ref counter) -> i64 {
        return self.n
    }
}

fn main() -> i32 {
    var c: counter = counter::new()
    var i: i64 = 0
    while i < 5 {
        c.bump()
        i += 1
    }
    io::cout << "n=" << c.value() << "\n"
    return 0
}
```

输出：

```text
n=5
```

`bump` 收 `mut ref`，`value` 收 `ref`；调用点都不写 `ref`，编译器按方法签名自动取地址。

**常见错误**：

* **error: `self` of `point.withX` must be `ref point`** —— 方法接收者写成了 `self: point`。改成 `ref` 或 `mut ref`。
* **error: struct `point` has no field `z`** —— 字段名拼错；note 会列出真实字段名。
* **error: cannot zero-initialize `h`: it contains a reference** —— 结构体里有 `vector` 之类字段，却写 `var h: holder`。改成 `holder { v: vector<i64>::new() }`。

**练习**：

1. 给 `point` 加 `fn scale(self: mut ref point, k: i64)`，把两个坐标同乘 `k`，打印结果。
2. 写一个 `struct counter { n: i64 }`，加 `bump(self: mut ref counter)` 与 `value(self: ref counter) -> i64`，循环调 5 次。仓库里的 [structs.extc](../../extC_Compiler/examples/structs.extc) 有更多构造写法。

**延伸阅读**：结构体、方法与可见性规则见[语言现状](../reference/language.md)的『类型』与『变量与可变性』；构造习惯见[风格指南](../guide/style.md)的『构造』一节。

## 6. 枚举、option/result、`?` 与 trap

**目标**：用枚举表示状态，用 `result` 表示可恢复错误，用 `?` 转发失败，只在不变式被破坏时用 `trap`。

```extc
use std::io

fn parse(s: slice<u8>) -> result<i64, slice<u8>> {
    if s.len == 0 {
        return failure("empty")
    }
    return success(42)
}

fn twice(s: slice<u8>) -> result<i64, slice<u8>> {
    let v: i64 = parse(s)?
    return success(v * 2)
}

fn main() -> i32 {
    let ok: i64 = twice("x")?
    io::cout << "ok=" << ok << "\n"

    let bad: i64 = twice("") ?? -1
    io::cout << "bad=" << bad << "\n"
    return 0
}
```

输出：

```text
ok=84
bad=-1
```

**要点**：

1. 不带载荷的枚举写 `type color = | red | green | blue`，带载荷写 `type shape = | circle(f64) | rect(f64, f64)`。变体名小写开头。
2. `?T` 是 `option<T>`，构造用 `some(x)` 与 `none`；`result<T, E>` 用 `success(x)` 与 `failure(e)`。
3. `?` 只放在语句的值位置：成功取出值，失败立刻从当前函数返回。它不改变错误类型，所以当前函数的 `E` 必须与内层一致。
4. `??` 给左边一个兜底：左边是 `some`/`success` 就取里面的值，否则算右边。右边只在需要时求值。
5. `trap("...")` 是逃生舱：打印一行 `trap: ...` 并以非零码退出。它只该用于“这里不可能发生”的不变式，不该用来报告用户输入错误。

**`trap` 的样子**（这是故意失败的例子）：

<!-- must-fail -->
```extc
fn main() -> i32 {
    trap("invariant broken")
    return 0
}
```

标准错误：

```text
trap: invariant broken
```

真实输出在 `trap:` 前还有源文件名与行号，进程退出码是 1。

**常见错误**：

* **error: `?` cannot appear here: this position may be skipped** —— 把 `?` 写进了 `&&` 右侧、循环条件或值 `match` 的臂体。先 `let v = e?` 再使用。
* **error: `?` here would change the error type from `i64` to `slice<u8>`** —— 内外层错误类型不同。统一 `E`，或在调用点用 `match` 手工转换。
* **trap: the variant was asserted to hold a value but is none or failure** —— 对 `none` 用了 `!`。先判断，或用 `??` 兜底。

**练习**：

1. 给 `parse` 加一条规则：字符串以 `-` 开头时返回 `failure("negative")`；在 `main` 里用 `match` 分别打印成功值与错误。
2. 写 `fn half(n: i64) -> ?i64`，偶数返回 `some(n / 2)`，奇数返回 `none`；用 `while let` 反复折半直到 `none`。仓库里的 [option-result.extc](../../extC_Compiler/examples/option-result.extc) 与 [payload-enum.extc](../../extC_Compiler/examples/payload-enum.extc) 可以直接对照。

**延伸阅读**：`option`/`result`/`?`/`??` 的完整规则见[语言现状](../reference/language.md)的『错误与逃生舱』；枚举与 `match` 见同页『类型』与『语句与表达式』。

## 7. 泛型与 trait/dyn

**目标**：写出能复用的泛型函数与容器，并在“编译期选定实现”和“运行期查表”之间做选择。

```extc
use std::io
use std::data::vector

struct pair<A, B> {
    first: A
    second: B
}

fn firstOf<T>(p: pair<T, i64>) -> T {
    return p.first
}

struct stack<T> {
    items: vector<T>

    fn new() -> stack<T> {
        return { items: vector<T>::new() }
    }

    fn push(self: mut ref stack<T>, v: T) {
        self.items.push(v)
    }

    fn pop(self: mut ref stack<T>) -> ?T {
        return self.items.pop()
    }
}

fn main() -> i32 {
    let p: pair<i64, i64> = { first: 7, second: 2 }
    io::cout << "first=" << firstOf<i64>(p) << "\n"

    var s: stack<i64> = stack<i64>::new()
    s.push(3)
    s.push(8)
    let a: i64 = s.pop() ?? -1
    let b: i64 = s.pop() ?? -1
    io::cout << "a=" << a << " b=" << b << "\n"
    return 0
}
```

输出：

```text
first=7
a=8 b=3
```

**要点**：

1. 类型参数写在 `<>` 里，一般用大写开头；函数、结构体、枚举都能带参数。编译器为每套实参各生成一份代码（单态化）。
2. 类型参数通常能从实参推断；推断不出来时显式写 `firstOf<i64>(p)`。
3. extC 没有 `T: Trait` 上界。方法、运算符、`==` 都在实例化时才检查：类型没定义就报错，不是声明处报错。
4. 固定数组不能带类型参数：`[4]T` 报“定长数组的元素类型必须具体”。泛型容器请用 `vector<T>` 当存储。
5. 泛型枚举只能给具体实例写 `impl`，不能给枚举声明本身写。

**静态派发与 `dyn`**：默认是静态派发——每个具体类型生成一份方法，调用点直接跳过去，没有查表。只有需要“同一个容器里放不同实现”时才用 `dyn Trait`：

```extc
use std::io

trait Shape {
    fn area(self: ref Self) -> i64
}

struct rect { w: i64  h: i64 }
struct square { s: i64 }

impl Shape for rect {
    fn area(self: ref rect) -> i64 {
        return self.w * self.h
    }
}

impl Shape for square {
    fn area(self: ref square) -> i64 {
        return self.s * self.s
    }
}

fn main() -> i32 {
    var shapes: [2]dyn Shape = [
        dyn Shape(rect { w: 2, h: 3 }),
        dyn Shape(square { s: 4 })
    ]
    var total: i64 = 0
    for i in 0..2 {
        total += shapes[i].area()
    }
    io::cout << "total=" << total << "\n"
    return 0
}
```

输出：

```text
total=22
```

**要点（续）**：

* trait 名大写开头，方法体只写签名；实现用 `impl Trait for Type`。
* `dyn Trait(值)` 把值装进槽里；`dyn` 值本身携带存储，所以它不能凭空跨帧返回。
* 返回 `Self` 的方法不能进 `dyn` —— 运行期不知道具体类型有多大。
* 循环里现造 `dyn` 再推进容器，会被检查期拒绝；先把值放进有名字的变量，或改用枚举。

**常见错误**：

* **error: box does not implement Named** —— 给 `dyn` 装了没实现该 trait 的类型。补 `impl Named for box`。
* **error: impl cannot extend a fixed array [N]T** —— 想给定长数组加方法。把方法写到元素类型上，或先切片成 `slice<T>`。
* **error: an arm of a value match is an expression, not a block** —— 值位置的 `match` 臂体写了 `{ ... }`。去掉花括号，只留表达式。

**练习**：

1. 给 `stack<T>` 加 `fn peek(self: ref stack<T>) -> ?ref T`，返回栈顶的只读引用。
2. 给 `Shape` 加第二个方法 `fn name(self: ref Self) -> slice<u8>`，两个实现分别返回 rect 与 square，再遍历 `shapes` 打印名字。仓库里的 [generics.extc](../../extC_Compiler/examples/generics.extc) 与 [showcase-impl.extc](../../extC_Compiler/examples/showcase-impl.extc) 可以对照。

**延伸阅读**：泛型、单态化与 `dyn` 的完整规则见[语言现状](../reference/language.md)的『泛型』与『协议』；什么时候该用 `dyn`，见[风格指南](../guide/style.md)的『多态』一节。

## 8. 切片、引用与视图

**目标**：会用 `ref`/`mut ref` 传参、用视图切开数组，知道哪些取地址写法会被拒绝。

```extc
use std::io

fn bump(p: mut ref i64) {
    *p += 1
}

fn total(a: slice<i64>) -> i64 {
    var s: i64 = 0
    for x in a {
        s += x
    }
    return s
}

fn main() -> i32 {
    var a: [5]i64 = [10, 11, 12, 13, 14]
    var v = a[1..4]
    v[0] = 20

    var p: mut ref i64 = ref a[0]
    *p = 42
    bump(p)

    io::cout << a[0] << " " << v[0] << " " << total(a[..]) << "\n"
    return 0
}
```

输出：

```text
43 20 102
```

**要点**：

1. `ref T` 是只读借用，`mut ref T` 是可写借用，`?ref T` 可以为 `null`。调用点不写 `ref`：`bump(p)` 就够了，方法接收者也会自动取地址。
2. 读整个值要解引用：`*p` 是值本身；`p.field` 与 `p.method()` 会自动穿透，`println(p)` 也会自动解。
3. 切片 `a[lo..hi]`、`a[lo..]`、`a[..hi]`、`a[..]` 产生 `slice<T>` 视图，不复制。`var` 视图可写，`let` 视图只读。
4. 视图的寿命不能超过被看的存储：返回本帧容器的视图会被拒；容器扩容后旧视图作废。
5. 只有变量、字段、`*p`、定长数组元素、本帧 `new T[n]` 分配出来的视图元素能取地址；函数调用结果、字面量、指向已有数组或容器的视图元素都不行。

**常见错误**：

* **error: cannot take a reference to this expression** —— `ref make()` 想借一个临时值。先 `let v = make()`，再 `ref v`。
* **error: cannot take a reference to an element of this view** —— 对 `a[0..2]` 这种指向已有数组/容器的视图元素取 `ref`。这类视图背后的存储可能扩容搬走，地址不稳定；只有本帧 `new T[n]` 分配出来的视图元素能取地址。
* **error: mut ref i64 is a reference, not a value -- dereference it first: *p** —— 直接把引用交给 `io::cout`。写 `*p`。

下面这个例子故意返回本帧打开的视图，用来看逃逸检查：

<!-- must-fail -->
```extc
use std::data::vector

fn bad() -> slice<i64> {
    var v: vector<i64> = vector<i64>::withCap(2)
    v.push(1)
    return v.view()
}

fn main() -> i32 {
    let s = bad()
    return i32(s.len) - 1
}
```

诊断：

```text
error: this return value is a view of vector::vector<i64>, whose storage this frame releases when it ends
```

修法：返回 `v.snapshot()` 拿一份拥有所有权的拷贝，或直接返回容器。

再看一个只读视图被写的例子：

<!-- must-fail -->
```extc
fn main() -> i32 {
    var a: [3]i64 = [1, 2, 3]
    let v = a[0..2]
    v[0] = 9
    return 0
}
```

诊断：

```text
error: cannot write through `v`: it is a read-only view `slice<i64>`
```

把 `let v` 改成 `var v` 就能写。

**练习**：

1. 写 `fn fill(a: mut slice<i64>, v: i64)`，把视图里每个元素设成 `v`，在 `main` 里对 `a[1..4]` 调用后打印整个数组。
2. 写 `fn firstPositive(a: slice<i64>) -> ?i64`，用 `for x in a` 找第一个正数。仓库里的 [slices.extc](../../extC_Compiler/examples/slices.extc) 与 [borrowing.extc](../../extC_Compiler/examples/borrowing.extc) 可以对照。

**延伸阅读**：借用、视图、解引用与“现在写不出来”的取地址写法见[语言现状](../reference/language.md)的『引用与视图』；内存寿命见本手册第 10 章与[内存模型](../design/MEMORY-MODEL.md)。

## 9. 容器怎么选

**目标**：在定长数组、`vector`、`buf`、`map`、`hashMap`、`string` 之间按访问模式选，而不是凭习惯。

```extc
use std::io
use std::data::vector
use std::data::map
use std::text::string

fn main() -> i32 {
    var v: vector<i64> = vector<i64>::withCap(2)
    v.push(3)
    v.push(4)
    v.push(5)
    let first: i64 = v.get(0) ?? -1
    io::cout << "len=" << v.len() << " cap=" << v.capacity() << " first=" << first << "\n"

    var m: map<i64, i64> = map<i64, i64>::new()
    m.put(1, 10)
    m.put(2, 20)
    let one: i64 = m.get(1) ?? -1
    io::cout << "map len=" << m.len() << " one=" << one << "\n"

    var s: string = string::from("extC")
    s.append(" rocks")
    io::cout << s << "\n"
    return 0
}
```

输出：

```text
len=3 cap=4 first=3
map len=2 one=10
extC rocks
```

```extc
use std::io
use std::data::buf
use std::data::hashMap

fn main() -> i32 {
    var b: buf<i64> = buf<i64>::withCap(4)
    b.push(1)
    b.push(2)
    let top: i64 = b.pop() ?? -1
    io::cout << "buf len=" << b.len() << " cap=" << b.capacity() << " top=" << top << "\n"

    var h: hashMap<i64, i64> = hashMap<i64, i64>::withCap(4)
    h.put(1, 10)
    h.put(2, 20)
    var sum: i64 = 0
    for k in h.iterKeys() {
        sum += h.get(k) ?? 0
    }
    io::cout << "hash len=" << h.len() << " sum=" << sum << "\n"
    return 0
}
```

输出：

```text
buf len=1 cap=4 top=2
hash len=2 sum=30
```

**怎么选**：

| 需求 | 用什么 | 理由 |
|---|---|---|
| 长度编译期已知、要内联 | `[N]T` | 存储就在值里，没有额外分配；长度是类型的一部分 |
| 要增长、按下标随机访问 | `vector<T>` | 连续存储，`push` 摊还 O(1)，`get` 返回 `?T` |
| 定容、两端进出、反复复用 | `buf<T>` | 容量上限固定，`push`/`pop` 不搬家，适合流水线 |
| 要按 key 有序遍历、范围查询 | `map<K, V>` | B+ 树，有序；`lowerBound`/`rankAt` 可用 |
| 只要平均 O(1) 查找 | `hashMap<K, V>` | 无序；遍历要写 `iterKeys()`/`iterValues()` |
| 只读的字节或元素窗口 | `slice<T>` | 视图，不拥有存储，不分配 |
| 要拼接的文本 | `string` | 自带 16 字节小串优化；`+` 返回新值 |

**要点**：

1. `vector` 的 `get` 返回 `?T`，越界给 `none`；`[]` 越界直接 trap。需要“可能没有”就用 `get`。
2. `map` 的 `put` 返回 bool：键已存在时为 true。`hashMap` 同理；`set` 的 `put` 返回“是否新元素”，语义相反，读文档时别混。
3. `hashMap` 没有 `iter`。`for k in m` 会把表移走；写 `for k in m.iterKeys()`。
4. `buf` 不能直接下标，先 `view()`；`vector` 扩容会换存储，之前拿的视图与元素引用随之作废。
5. `string` 与 `slice<u8>` 分工：要改、要拼接用 `string`；只读传参用 `slice<u8>`，调用点传 `s.view()` 或字符串字面量。

**性能建议**：循环里反复 `push` 前先 `withCap` 估个容量；热路径别在循环体里 `new` 容器；只读遍历用视图，别为了“安全”每轮 `snapshot()`。

定长数组可以装结构体，元素直接内联在数组里：

```extc
use std::io

struct pt {
    x: i64
    y: i64
}

fn main() -> i32 {
    var a: [3]pt = [{ x: 1, y: 2 }, { x: 3, y: 4 }, { x: 5, y: 6 }]
    var s: i64 = 0
    for p in a {
        s += p.x + p.y
    }
    io::cout << "sum=" << s << "\n"
    return 0
}
```

输出：

```text
sum=21
```

`for p in a` 依次拷出每个元素；元素类型是 struct 时拷的是整个 struct。要原地改就用下标。

**常见错误**：

* **error: cannot index a value of type buf::buf<i64>** —— 对 `buf` 直接 `b[0]`。先 `b.view()` 再下标。
* **error: v changes the storage that s views** —— 拿到视图后又 `push` 扩容。先用完视图，或先 `snapshot()`。
* **error: v was moved into w and cannot be read here** —— `vector` 赋值是移动不是拷贝。要两份就 `clone()`。

**练习**：

1. 用 `map<i64, i64>` 统计数组中每个值出现的次数，再按 key 顺序打印。
2. 用 `buf<i64>` 实现一个固定容量的“最近 N 个”：满了先 `pop` 再 `push`。仓库里的 [vector.extc](../../extC_Compiler/examples/vector.extc)、[container-of-struct.extc](../../extC_Compiler/examples/container-of-struct.extc) 与 [stl-string.extc](../../extC_Compiler/examples/stl-string.extc) 可以对照。

**延伸阅读**：每个容器的方法表见[标准库](../reference/stdlib.md)的『容器』；存储与扩容的底层规则见[语言现状](../reference/language.md)的『内存模型』。

## 10. 内存模型入门

**目标**：知道 `new` 出来的值活多久、什么时候会被搬到外层、以及怎么在生成物里确认回收代码有没有发射。

```extc
use std::io

struct node {
    value: i64
    next: ?ref node
}

fn build(n: i64) -> ref node {
    var head: ?ref node = null
    var i: i64 = 0
    while i < n {
        var p: mut ref node = new node
        p.value = i
        p.next = head
        head = p
        i += 1
    }
    return head!
}

fn main() -> i32 {
    let h = build(3)
    io::cout << "top=" << h.value << "\n"
    return 0
}
```

输出：

```text
top=2
```

`build` 里的三个节点都从这一帧的 arena 分配。返回 `head!` 时，节点必须比 `build` 活得久，于是它们被提升到调用方的区域——地址不变，也没有拷贝。

**要点**：

1. 没有 `free`。`new T` 从当前块拿到清零的存储；块退出时整片归还。作用域就是寿命。
2. 逃逸会被提升：返回值、存进外层变量、推进外层容器，都会让对象改挂到外层区域。提升是编译期决定的，运行期只是把块链挂上去。
3. 回收按 unit 在编译期选档：无回收工作（T0）不发射任何回收代码；无环且不增长（T1，事件档）打开计数，最后一个持有者死时当场释放；有环、拿不准或会增长（T2，清扫档，默认）把计数入口做成空操作，靠区域清扫。
4. 回收器不搬对象，没有独立的 GC 线程；清扫按区域切片，在分配路径上跑，每片有预算。
5. 看生成物：`extc -o out.c prog.extc`，在 `out.c` 里搜 `extc_rc_`（计数与回收入口）与 `extc_arena`（区域分配与归还）。`extc_rc_` 一次都不出现，说明这个 unit 不需要回收运行期；`extc_arena` 也一次都不出现，说明连堆分配都没有。本章的 `build` 例是前者为 0、后者非 0；`escape-promotion.extc` 两类都非 0。

**开关**（做对照实验用）：`EXTC_RC_NOCOUNT=0` 打开计数，`EXTC_RC_SWEEPFREE=1` 或 `=0` 强制事件档或清扫档，`EXTC_RECLAIM=0` 关掉回收（只 bump 分配，用来观察峰值），`EXTC_RC_PAUSE=1` 打印每片清扫的耗时。

**常见错误**：

* **error: return value expects mut ref node, found ref node** —— `let` 绑定只能读，`head!` 拿到的是只读引用。要写就用 `var` 声明，或把返回类型改成 `ref node`。
* **error: cannot zero-initialize `h`: it contains a reference** —— struct 里有 `vector` 之类没有零值的字段时，`var h: holder` 不行。写 `holder { v: vector<i64>::new() }` 初始化。
* **error: holder may not be copied by value: it holds vector::vector, which is @noCopy** —— 按值复制带容器的 struct：对 `vector<holder>` 写 `for h in a { }`（元素按值拷出），或把元素按值传给函数（如 `take(a[0])`）；按变量传（`take(a)`）是移动，之后不能再用 `a`。`let b = a` 不是复制而是移动（之后再用 `a` 会报 `a was moved into b`）。要共用就传 `ref`，要独立就显式 `clone` 容器字段。

**练习**：

1. 把 `build(3)` 改成 `build(100000)`，用系统的 time 命令加 -v 看峰值内存；再用 `EXTC_RECLAIM=0` 对比。
2. 编译任意例子到 C，分别数 `extc_rc_` 与 `extc_arena` 的出现次数，判断它属于 T0、无分配，还是 T1/T2。仓库里的 [escape-promotion.extc](../../extC_Compiler/examples/escape-promotion.extc) 两类都非 0，可以对照。

**延伸阅读**：区域、提升与三档的完整说明见[内存模型](../guide/memory-model.md)；实现细节与局限见[回收设计](../design/RECLAMATION.md)。

## 11. IO、文件、进程、环境

**目标**：会往屏幕写、从文件读，给一个“读文件统计行数”的完整程序。

<!-- no-run -->
```extc
use std::io
use std::fs
use std::text::string

fn main() -> i32 {
    var out: fs::ofstream = fs::openWrite("probe.txt")?
    out.put("one two\nthree\n")?
    out.close()?

    var f: fs::ifstream = fs::openRead("probe.txt")?
    var buf: [256]u8
    let n: i64 = f.readAll(buf[..])?
    f.close()?

    let text: string = string::from(buf[0..n])
    let lines = string::split(text.view(), "\n")
    io::cout << "bytes=" << n << " lines=" << lines.len() << "\n"
    return 0
}
```

输出：

```text
bytes=14 lines=3
```

这是唯一一个会写磁盘的完整例子，闸门只编译不运行。把它放进空目录再跑，`probe.txt` 会留在当前目录。

**要点**：

1. `io::cout` 走缓冲，`io::endl` 或 `flushOut()` 才保证立刻可见；`io::cerr` 是错误流；诊断写 stderr，正常输出写 stdout。
2. `io::cin >> x` 读一个 token，坏输入后 `io::cin.bad()` 为 true。读整行用 `while let some(line) = string::readLine() { ... }`：它返回 `?string`，而 `string` 是 `@noCopy`，不能 `?? break` 之后再读。转数字用 `string::toI64(line) ?? 0`。
3. `fs::openRead` 给 `ifstream`，`fs::openWrite` 截断，`fs::openAppend` 追加；`readAll` 要一个 `mut slice<u8>` 当缓冲，返回读到的字节数。`ofstream.put` 不缓冲，写完仍然要 `close()`。
4. `env::getenv("NAME")` 返回 `?string`；用 `if let some(v) = p` 取出来。
5. `proc::child` 起子进程并与它双向说话：`child::spawn(路径, 参数视图)` 返回 `result<child, procError>`，路径不走 `PATH` 查找。

```extc
use std::io
use std::env

fn main() -> i32 {
    let p = env::getenv("EXTC_MANUAL_DEMO")
    if let some(v) = p {
        io::cout << "set, bytes=" << v.len() << "\n"
    } else {
        io::cout << "unset\n"
    }
    return 0
}
```

输出（环境里没有这个变量时）：

```text
unset
```

流对象也能直接写，两个输出流分开：

```extc
use std::io

fn main() -> i32 {
    io::cout << "out" << io::endl
    io::cerr << "err" << io::endl
    io::cout << "n=" << 42 << "\n"
    return 0
}
```

标准输出是两行，标准错误一行：

```text
out
n=42
```

`io::endl` 写一个换行并冲刷；最后一行用 `\n` 只换行不冲刷，进程退出时仍会刷出来。

**常见错误**：

* **error: unknown type string** —— 用了 `string` 但没 `use std::text::string`。标准库类型不会自动进作用域。
* **error: cannot pass a value of type slice<u8> to a parameter of type mut slice<u8>** —— 把只读视图交给 `readAll`。用 `var buf: [256]u8` 再传 `buf[..]`。
* 忘记 `close()` 或 `flushOut()`：进程正常退出会 flush，但提前 `return` 的路径上可能丢最后几行。写文件后显式关。

**练习**：

1. 给统计程序加一个参数：从 `main` 读 `env::getenv("EXTC_FILE")`，没有就用 `probe.txt`。
2. 把行数统计改成“最长行的长度”，空行跳过。仓库里的 [tour-wordcount.extc](../../extC_Compiler/examples/tour-wordcount.extc) 与 [stream-sum.extc](../../extC_Compiler/examples/stream-sum.extc) 可以对照。

**延伸阅读**：流的完整方法与 `ioError` 变体见[标准库](../reference/stdlib.md)的『io』与『fs』；子进程的限制见同页的『proc』与[语言现状](../reference/language.md)。

## 12. 与 C 互操作

**目标**：声明一个 C 函数并调用它；知道哪些类型能过 C 边界；会加一个 C 源文件或 `--pkg-config` 链接。

```extc
use std::io

extern!("libc") fn getpid() -> i32

fn main() -> i32 {
    let p = getpid()
    io::cout << "pid positive: " << (p > 0) << "\n"
    return 0
}
```

输出：

```text
pid positive: true
```

**要点**：

1. `extern!("库名")` 只声明、不定义；库名是链接期的名字（`libc`、`extc-runtime` 等），C 符号名就是函数名。
2. 能过边界：标量、`ref T`/`?ref T`/`ref void`、函数指针、标了 `@frozen` 的 struct（按值）。`slice<T>`、`option`/`result`、没标 `@frozen` 的 struct 都不能按值过界。
3. effects 可以写在声明后：`Addr`/`Cont` 说明参数会不会被存下来，`Ret=0|1` 说明返回值是否指向调用方，`Thread=0|1` 说明能不能在 worker 里调用。不写就按最坏情况处理。
4. `@export` 让一个自由函数能被 C 调用；生成的 C 符号就是函数名。泛型函数、方法、struct、带 `slice` 参数的函数都不能导出。
5. 链接外部 C：小文件用 `--ccflag helper.c`；已安装的库用 `--pkg-config zlib`，其余用 `-I`/`-L`/`-l`。

两文件的最小例子。`helper.c`：

```text
#include <stdint.h>
int32_t helper_answer(void) { return 42; }
```

`app.extc`：

<!-- no-run -->
```extc
use std::io

extern!("helper") fn helper_answer() -> i32

fn main() -> i32 {
    io::cout << "answer=" << helper_answer() << "\n"
    return 0
}
```

命令：

```text
extc --run --ccflag helper.c app.extc
```

输出 `answer=42`。把 helper 编成库之后再换 `-L . -l helper`，两种方式选一种。

导出给 C 调用：

<!-- fragment -->
```extc
@export fn answer() -> i32 {
    return 42
}
```

C 侧写 `extern int32_t answer(void);` 就能链接。注意 `@export` 的函数被同程序另一个模块调用时，生成的名字可能对不上——跨模块调用请走普通的 extC 函数。

**常见错误**：

* **error: extern! argument 1 has type slice<u8>, which cannot cross the C boundary** —— 想直接传字节视图。传 `ref` 加长度，或在 C 侧约定指针与长度两个参数。
* **error: duplicate function write** —— 同一个 C 符号被 `extern!` 声明了两次。`extern!` 不做重命名，两个声明必须合并。
* **链接期 undefined reference** —— 忘了 `--ccflag`/`-l`，或库名写错。`extern!` 的字符串是链接期库名，不是头文件名。

**练习**：

1. 写一个 C 函数 `int32_t add3(int32_t a, int32_t b, int32_t c)`，在 extC 里声明并调用，用 `--ccflag` 链接。
2. 给 `answer` 加一个 `@frozen` struct 参数，在 C 侧用同样的布局接收，确认生成物里有布局断言。仓库里的 [showcase-extern.extc](../../extC_Compiler/examples/showcase-extern.extc) 可以对照。

**延伸阅读**：能过界的类型、effects 语义、`@export` 的报错清单见[模块与 C 互操作](../reference/modules-cabi.md)；完整命令行选项见[上手](../guide/getting-started.md)。

## 13. 并发

**目标**：用 nursery 起任务、用通道传值，写出一个能跑的生产者—消费者。

```extc
use std::io

fn produce(out: mut ref chan<i64>, n: i64) effects Thread=0 {
    var i: i64 = 0
    while i < n {
        out.send(i * i)
        i += 1
    }
}

fn main() -> i32 {
    var c: chan<i64> = chan<i64>::withCap(64)
    nursery {
        let t = spawn produce(c, 5)
        var sum: i64 = 0
        var got: i64 = 0
        while got < 5 {
            let v: i64 = c.recv() ?? -1
            sum += v
            got += 1
        }
        c.close()
        t.join()
        io::println(f"sum = {sum}")
    }
    return 0
}
```

输出：

```text
sum = 30
```

**要点**：

1. `nursery { ... }` 是作用域，不是句柄。块里 `spawn f(实参)` 是表达式，类型 `task<T>`；块出口必须等所有任务结束，写 `t.join()` 只是提前取结果。
2. 父作用域借给子任务的东西在整个 nursery 期间冻结：不能写、不能扩容、不能 drop。只读外借可以，`mut ref`/`mut slice` 不行。
3. `chan<T>::withCap(n)` 的 n > 0 是有界队列，0 是无界。`send` 满时阻塞、通道关闭时返回 false；`recv` 返回 `?T`，关闭且读空给 `none`；`tryRecv` 不阻塞；`close` 需要 `var` 句柄。
4. 通道元素必须是自包含的拥有值：标量、定长数组、由它们组成的 struct、`buf<T>` / `vector<T>` 这类自己持有存储的容器、`chan` 与 `shared<T>` 句柄。`slice`、`ref`、`task` / `snapshot` 句柄、协程句柄都不能过通道。
5. 没有 `detach`，没有取消、超时、`select`。子任务 trap 会打到 stderr，nursery 照常按 spawn 顺序收完，进程退出码非零；v1 不做中途取消。互斥量、原子、内存序不暴露给用户。

**任务句柄不能出 nursery**：`task<T>` 只在同一个 nursery 块里可命名，出了块既不能持有也不能复制。需要“后台常驻”就把它写成 nursery 里的循环。

**跨任务共享只读数据**：`shared<T>::new()` 建一个发布槽，`publish` 整份交换，读者拿 `var snap: snapshot<T> = idx.snapshot()`，用 `snap.len()`/`snap.at(k)` 读。快照句柄不能跨线程；读已释放的快照会 trap。

**十条规则（摘要）**：

| 编号 | 规则 | 典型文案 |
|---|---|---|
| R0 | `spawn` 只能在 `nursery { ... }` 块里 | `` `spawn` is only legal inside a `nursery { ... }` block `` |
| R1 | spawn 目标必须线程安全（`extern!` 或无体声明要显式写 `effects Thread=0`） | spawn target has thread effects |
| R2 | `mut ref`/`mut slice` 不能借给任务 | cannot lend a mutable view to a task |
| R3 | 借出的父值在 nursery 期间冻结 | cannot write through ...: it is lent to a nursery |
| R4 | 任务体不碰模块级 `var` | this function cannot run on a task: it names something that is neither a parameter nor a local of the worker |
| R5 | `send` 是移动 | use of moved value |
| R6 | 任务句柄不能离开 nursery | task handle escapes its nursery |
| R7 | 通道元素必须自包含 | `` `slice<i64>` cannot cross a channel `` |
| R8 | 按值传递的必须自包含；只读 `ref`/视图可跨，`mut ref` 不行；`task`/`snapshot`/协程句柄不行 | `` `S` cannot cross a thread ``（`S` 含视图字段） |
| R9 | 同时存活任务上限 256 | trap: too many live tasks (the limit is 256) |

**常见错误**：

* **error: spawn is only legal inside a nursery { ... } block** —— 在块外起任务。把 `spawn` 挪进 `nursery`。
* **error: cannot lend a mutable view to a task** —— 把 `mut slice<i64>` 传给子任务。改传 `slice<i64>`，或把值经通道送过去。
* **error: this type cannot cross a channel** —— 通道里塞了 `slice`/`ref`。发送拥有值，或先 `snapshot()`。

**练习**：

1. 把容量改成 `chan<i64>::withCap(0)`（无界）与 `withCap(1)`（有界）各跑一次，观察发送顺序与阻塞。
2. 加第二个生产者，两个任务各发 5 个数，主任务收 10 个求和。仓库里的 [task-place-release.extc](../../extC_Compiler/examples/task-place-release.extc) 可以对照。

**延伸阅读**：nursery、通道、外借与规则全文见[线程设计](../design/THREADS.md)；`shared`/`partitionedMap` 的 v2 细节见同一篇的后半。

## 14. comptime

**目标**：把能在编译期算完的表、常量与结构体放到编译期算，知道哪些值能过这条边界。

```extc
use std::io

@comptime fn sq(n: i64) -> i64 {
    return n * n
}

struct pair {
    a: i64
    b: i64
}

@comptime fn mk(n: i64) -> pair {
    var p: pair
    p.a = sq(n)
    p.b = n * 1000
    return p
}

@comptime let LIMIT: i64 = sq(6)

fn main() -> i32 {
    let p: pair = mk(7)
    io::println(f"LIMIT={LIMIT} a={p.a} b={p.b}")
    return 0
}
```

输出：

```text
LIMIT=36 a=49 b=7000
```

编译期也能把整张定长数组算出来：

```extc
use std::io

@comptime fn squares(n: i64) -> [5]i64 {
    var a: [5]i64
    var i: i64 = 0
    while i < n {
        a[i] = i * i
        i += 1
    }
    return a
}

@comptime let TABLE: [5]i64 = squares(5)

fn main() -> i32 {
    var s: i64 = 0
    for x in TABLE {
        s += x
    }
    io::println(f"sum={s}")
    return 0
}
```

输出：

```text
sum=30
```

`TABLE` 在编译期就是 `[0, 1, 4, 9, 16]`，运行期只是遍历一个常量数组。

**要点**：

1. `@comptime fn` 的函数只在编译期调用；实参必须是常量表达式。运行期调用报 “comptime call must have constant arguments”。
2. `@comptime let` 是模块级绑定，初始化式在编译期求值，之后当普通常量值用；它不能当定长数组的长度（长度只认字面量、`const` 参数与模块级 `const`）。
3. 能过的值：bool、整数、`f32`/`f64`、无载荷枚举、定长数组、由这些组成的 struct、unit。不能过：`ref`/视图、`string`、`buf`、`task`/`chan`、带载荷枚举、函数值。
4. 结果进缓存，目录是 `.extc-cache/comptime`；`--no-comptime-cache` 关缓存，`EXTC_COMPTIME_TIMEOUT`（默认 10 秒）与 `EXTC_COMPTIME_MEM`（默认 1024MiB）限住失控的编译期计算。
5. 值得用的场景：生成查找表、把配置算成常量、在编译期构造固定大小的表。运行期数据不要硬塞进来。

**常见错误**：

* **error: comptime call must have constant arguments: x is computed at run time** —— 把 `var` 传给了 `@comptime` 函数。改成字面量或 `@comptime let` 常量。
* **error: a comptime argument cannot contain a view** —— 传了字符串字面量或切片。改成定长数组，或把长度当整数参数传。
* **error: argument expects i64, found slice<u8>** —— 参数类型对不上；comptime 调用不做隐式收窄或视图转换。

**练习**：

1. 写 `@comptime fn fib(n: i64) -> i64`，生成前 10 个斐波那契数的定长数组常量。
2. 写一个 `@comptime fn` 返回 struct，字段分别是两个整数参数的平方与和，在 `main` 里打印。

**延伸阅读**：值边界、缓存与超时的完整规则见[语言现状](../reference/language.md)的『comptime』；实现说明见[comptime 设计](../design/COMPTIME.md)。

## 附录 A 错误信息索引

下面每条文案都用 0.0.2-alpha 亲手触发过；片段是最小触发式（省略外层 `fn main` 的不影响复现）。

| 文案 | 最小触发 | 原因与修法 |
|---|---|---|
| initializer expects `i8`, found `i32` | `let a: i8 = -1` | 取负后不是裸字面量，不参与窄化。写 `let a: i8 = i8(-1)`。 |
| trap: value does not fit in the target type | `i8(300)` | 显式转换有损且运行期超范围。检查取值范围，或改用更宽类型。 |
| trap: index 5 out of range (length 3) | `v[5]`，`v` 是长度 3 的运行期容器（如 `vector<i64>`） | 下标越界。定长数组 `[3]i64` 在编译期就报 `index 5 is not inside`；运行期容器才走到这条 trap。改用 `get(5)` 拿 `?T`，或先判 `len()`。 |
| trap: division by zero | `x / 0` | 除数为 0（运行时值）。先判 0，或用 `?` 返回失败。 |
| shift count 32 does not fit in `i32` (width 32) | `1 << 32` | 字面量按 i32 定型，移位量超宽度。写 `i64(1) << 32`。 |
| cannot assign to `x`, which is a `let` | `let x = 1` 后 `x = 2` | `let` 是只读命名。要改就声明成 `var`。 |
| call to undefined function `nope` | `nope()` | 名字未定义或没导入。检查 `use`，模块函数要写限定名。 |
| cannot find module `alpha` (imported by 文件) | `use alpha` | 找不到 `alpha.extc`。补 `-I`、改模块名，或设 `$EXTC_STD`。 |
| expected `bool`, found `i64` | `if n { }` | extC 没有隐式真值。写 `if n != 0`。 |
| `match` does not handle `blue` -- every variant must be listed | 枚举新增 `blue` 但 match 没写 | 语句位置的 match 必须穷尽。补 `blue => { }` 或加 `_`。 |
| expected a variant name, found `1` | `match n { 1 => ... }` | match 只匹配枚举变体，没有整数模式。改用 if/else。 |
| left of `??` is `i32`, which always has a value | `let y = 3 ?? 0` | `??` 左边必须是 option/result/?ref；报的是左操作数的类型，字面量 `3` 默认 `i32`（先 `let x: i64 = 3` 再 `x ?? 0` 就报 `i64`）。去掉 `??` 或换类型。 |
| struct literal in a condition needs parentheses: `(pt { ... })` | `if pt { x: 1 } == p` | 条件里的结构体字面量要加括号：`if (pt { x: 1 }) == p`。 |
| cannot take a reference to this expression | `ref make()` | 只能借有地址的 place。先 `let v = make()` 再 `ref v`。 |
| cannot take a reference to an element of this view | `ref v[0]`，`v` 是指向已有数组/容器的视图 | 这类视图背后的存储可能扩容搬走，元素地址不稳定；本帧 `new T[n]` 分配出来的视图元素才有稳定地址。借整个视图，或把元素拷出来。 |
| cannot write through `v`: it is a read-only view `slice<i64>` | `let v = a[0..2]` 后 `v[0] = 9` | `let` 视图只读。改成 `var v`。 |
| cannot index a value of type `buf::buf<i64>` | `b[0]`，`b` 是 `buf` | `buf` 没有下标。先 `b.view()`。 |
| identifiers starting with `__` are reserved for the compiler | `let __x = 1` | 双下划线前缀保留。换名字。 |
| trap: the variant was asserted to hold a value but is none or failure | `none!` | 对 none/failure 用了 `!`。先 `if let some(v)` 或用 `??` 兜底。 |
| array length must be positive, got 0 | `var a: [0]i64` | 定长数组长度必须 > 0。至少给 1，或换 `vector`。 |
| `spawn` is only legal inside a `nursery { ... }` block | 块外 `spawn work()` | 任务只能在 nursery 里起。把调用挪进块。 |
| `?` cannot appear here: this position may be skipped … Bind it first: `let v = e?` | `a && f()?` | `?` 只在语句值位置。先绑定再参与表达式。 |
| `mut ref i64` is a **reference**, not a value -- dereference it first: `*p` | `io::cout << p` | 引用不能直接打印。写 `*p`。 |
| `v` changes the storage that `s` views | 拿 `v.view()` 后 `v.push(...)` | 扩容让旧视图作废。先用完视图，或先 `snapshot()`。 |

还有几条不在上表但更常见的：`v was moved into w and cannot be read here`（容器赋值是移动）、``cannot zero-initialize `h`: it contains a reference``（用构造函数初始化）、`box does not implement Named`（dyn 装错类型）、`impl cannot extend a fixed array [N]T`（方法写到元素类型上）、`comptime call must have constant arguments`（实参是运行期值）。

## 附录 B 从 C/C++/Rust/Go/Python 过来

### 从 C

| 概念 | C 写法 | extC 写法 |
|---|---|---|
| 变量 | `int x = 1;` | `var x: i32 = 1` |
| 常量 | `#define N 8` | `const N: i64 = 8` |
| 函数 | `int add(int a, int b)` | `fn add(a: i32, b: i32) -> i32` |
| 结构体 | `struct point { int x; };` | `struct point { x: i32 }` |
| 字符串 | `char *s = "hi";` | `let s: slice<u8> = "hi"` |
| 数组 | `int a[3];` | `var a: [3]i32` |
| 循环 | `for (i = 0; i < n; i++)` | `for i in 0..n` |
| 指针参数 | `void f(int *p)` | `fn f(p: mut ref i32)` |

### 从 C++

| 概念 | C++ 写法 | extC 写法 |
|---|---|---|
| 方法 | `p.shift(3);` | `p.shift(3)`，接收者写 `self: mut ref point` |
| 构造 | `point(1, 2)` | `point::new(1, 2)` 或 `point(1, 2)` |
| 容器 | `std::vector<int>` | `vector<i32>` |
| 字符串 | `std::string` | `string`（要拼接时） |
| 引用参数 | `void f(int &x)` | `fn f(x: ref i32)` |
| 只读借用 | `const T&` | `ref T` / `slice<T>` |
| 多态 | `virtual` + 继承 | `trait` + `dyn`，没有继承 |
| 模板 | `template<class T>` | `fn f<T>(...)`，单态化 |

### 从 Rust

| 概念 | Rust 写法 | extC 写法 |
|---|---|---|
| 不可变绑定 | `let x = 1;` | `let x = 1` |
| 可变绑定 | `let mut x = 1;` | `var x = 1` |
| 借用 | `&T` / `&mut T` | `ref T` / `mut ref T` |
| 切片 | `&[T]` | `slice<T>`（值，不是引用套切片） |
| 错误 | `Result<T, E>` + `?` | `result<T, E>` + `?` |
| 可空 | `Option<T>` | `option<T>` / `?T` |
| 枚举 | `enum Shape { ... }` | `type shape = | circle(f64) | ...` |
| 生命周期标注 | `fn f<'a>(x: &'a T)` | 不写生命周期，作用域即寿命 |
| trait 对象 | `Box<dyn Trait>` | `dyn Trait` 槽句柄 |

### 从 Go

| 概念 | Go 写法 | extC 写法 |
|---|---|---|
| 变量 | `x := 1` | `let x = 1` / `var` |
| 函数 | `func add(a, b int) int` | `fn add(a: i32, b: i32) -> i32` |
| 结构体 | `type point struct { X int }` | `struct point { x: i32 }` |
| 方法 | `func (p *point) Shift()` | `fn shift(self: mut ref point)` 写在 struct 体内 |
| 接口 | `type Shape interface { Area() int }` | `trait Shape { fn area(self: ref Self) -> i64 }` |
| 错误 | `if err != nil` | `match r { success(v) => ..., failure(e) => ... }`（示意，省略号要换成真代码） |
| 并发 | `go f()` + channel | `nursery { spawn f() }` + `chan<T>` |
| 切片 | `s := a[1:3]` | `let s = a[1..3]` |

### 从 Python

| 概念 | Python 写法 | extC 写法 |
|---|---|---|
| 变量 | `x = 1` | `let x = 1`（要改就 `var`） |
| 函数 | `def add(a, b):` | `fn add(a: i32, b: i32) -> i32` |
| 类 | `class Point:` | `struct point` + `impl` 方法 |
| 列表 | `[1, 2, 3]` | `vector<i64>` 或 `[3]i64` |
| 字典 | `{"a": 1}` | `map<string, i64>` / `hashMap<string, i64>`（键用 `string`；`slice<u8>` 键要自己写 `fn <` 或 `fn hash`） |
| 字符串 | `s = "hi"` | `let s: slice<u8> = "hi"` / `string::from("hi")` |
| 异常 | `try/except` | `result` + `?`；不变式用 `trap` |
| 推导式 | `[x*x for x in xs]` | 先用 `var` 建容器再 `for` 填 |

**一句话**：extC 借用了 C 的语法外形、Rust 的借用词汇、Go 的并发形状，但没有 GC、没有异常、没有继承。

## 附录 C 现在还不能写/别这么写

以下都是当前会被拒绝或明确不支持的写法。括号里是替代方案。

**语法位置**

* `f().field = v`：函数调用结果不是 place，不能赋值。（先 `let t = f()`，再改 `t.field`。）
* `ref f()`、`ref 3`：不能借临时值。（先绑定到变量。）
* `ref v[0]`（`v` 是容器视图）：视图元素不让取地址。（借整个视图，或把元素拷出来。）
* 函数体里嵌套 `struct`/`fn`：类型与函数只能写在模块层。（挪到顶层。）
* `match n { 1 => ... }`：match 没有整数模式，只能枚举变体加 `_`。（用 if/else。）
* `let a: i8 = -1`：取负后不是裸字面量，不参与窄化。（`i8(-1)`。）
* 值位置的 `match` 臂体写 `{ ... }`：值 match 的臂体必须是表达式。（去掉花括号。）
* `??` 放在 `while` 条件、`&&`/`||` 右侧、lambda 体：这些位置可能被跳过。（先 `let v = e?`。）

**类型与泛型**

* `T: Trait` 上界：没有这个语法，方法/运算符在实例化时才检查。
* `impl [3]i64`、`[4]T`：定长数组不能扩、不能带类型参数。（把方法写到元素类型上，或换成 `vector<T>`。）
* 给泛型枚举声明本身写 `impl`：只支持给具体实例写。
* trait 里写字段、返回 `Self` 的方法进 `dyn`：都不行。（用普通方法 + 枚举，或让返回类型具体。）
* 带载荷枚举用 `==`：没有自动派生。（手写比较函数，逐字段比。）
* `fn(i64) -> i64` 当零值：函数类型没有零值，必须初始化。

**值、容器与引用**

* 直接 `io::cout << p`：引用不是值。（`*p`。）
* `b[0]`（`b` 是 `buf<T>`）：没有下标。（`b.view()` 后下标。）
* `v.push` 之后继续用旧视图或旧元素引用：检查期报 “changes the storage”。（先用完视图，或 `snapshot()`。）
* `i8(300)`、`i32(huge)`：运行期 trap，不是截断。（先判断范围。）
* `string` 当 `slice<u8>` 直接传：要 `s.view()`；反过来，只读参数别写 `string`。

**并发**

* `spawn` 闭包、方法、函数值：v1 只接受顶层函数名加实参，或 `spawn { ... }` 块。
* 取消、超时、`select`、`detach`：没有。任务在 nursery 出口统一收。
* 用户可见的互斥量、原子、内存序：不暴露。跨任务共享用 `chan<T>` 或 `shared<T>` 快照。
* 带引用计数治理分配点的编译单元里 `spawn`：门禁拒绝（回收层还不能跨任务）。容器与 `shared<T>` 不受限。
* `slice`/`ref` 过通道、`mut ref` 借给任务：类型层拒绝。（发拥有值，或只读外借。）

**规模限制**

* 嵌套超过 64 层、表达式超过 2048 层：编译期拒绝。
* 同时存活任务超过 256：运行期 trap。
* `f-string` 定点格式在 >= 1e15 时 trap；宽度按字节算，不按字符。

**已知缺口（会编过但结果不对，别依赖）**

* 私有 struct 用裸类型名仍能编过。
* `@export` 函数被同程序另一个模块调用时，生成的 C 名字可能对不上。
* `use std::data::map` 与 `use std::text::string` 同时用，且实例化 `linMap<i64, slice<u8>>` 时，会出现重复定义的 `option_slice_u8`。











