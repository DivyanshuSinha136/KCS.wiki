# Language Overview

KingCobra is a small, C-like systems language with modern conveniences. `kcs` compiles the *native core* of the language, which is exactly the subset `kcs` itself is written in.

## A tour

```rust
struct Vec2 { x: float, y: float }

impl Vec2 {
    fn len(self) -> float { return sqrt(self.x * self.x + self.y * self.y); }
    fn scale(self, k: float) { self.x = self.x * k; self.y = self.y * k; }
}

fn largest<T>(a: T, b: T) -> T { return a > b ? a : b; }   // generics: one instance per type

enum Shape { Circle, Square, Triangle }
fn sides(s: Shape) -> int {
    return match (s) { Shape.Circle => 0, Shape.Square => 4, _ => 3 };
}

fn main() -> int {
    var v = Vec2 { x: 3.0, y: 4.0 };
    println(f"|v| = {v.len()}");                          // f-strings
    v.scale(2.0);
    println(f"|2v| = {v.len()}, max(7, 12) = {largest(7, 12)}");

    let offset = 100;
    let shift = fn(n: int) -> int { return n + offset; };   // closures capture by value
    println(f"closure: {shift(23)}, square has {sides(Shape.Square)} sides");

    var total = 0;
    for (i in 1..11) { total += i * i; }
    println(f"sum of squares: {total}");
    return 0;
}
```

Output:

```text
|v| = 5
|2v| = 10, max(7, 12) = 12
closure: 123, square has 4 sides
sum of squares: 385
```

## The newer features in one program

Interfaces, `Result` with `?`, patterns, `const fn` and `async` (kcs 2.10):

```rust
interface Area { fn area(self) -> int; }
struct Sq { s: int }
impl Area for Sq { fn area(self) -> int { return self->s * self->s; } }

const fn bit(n: int) -> int { return 1 << n; }
static_assert(bit(3) == 8, "bit");              // checked while compiling

fn digit(c: int) -> Result<int, int> {
    if c >= '0' && c <= '9' { return Ok(c - '0'); }
    return Err(c);
}

fn add_digits(a: int, b: int) -> Result<int, int> {
    let x = digit(a)?;                          // returns the Err early
    let y = digit(b)?;
    return Ok(x + y);
}

fn show(r: Result<int, int>) -> int {
    match (r) {
        Ok(v) if v > 9 => { return 100; }
        Ok(v) => { return v; }
        Err(e) => { return -e; }
    }
    return 0;
}

async fn answer() -> int { await sleep 1ms; return 42; }

async fn main() -> int {
    var q = Sq { s: 4 };
    let d = &q as dyn Area;                     // dynamic dispatch through the interface
    println("area:", d.area());
    println("digits:", show(add_digits('4', '5')), show(add_digits('9', '9')), show(add_digits('x', '1')));
    println("async:", await answer());
    return 0;
}
```

```text
area: 16
digits: 9 100 -120
async: 42
```

## At a glance

| | |
|---|---|
| **Types** | `int i8 i16 i32 u8 u16 u32 u64 usize bool float f64 f32 string *T T[N] fn(A) -> R`, `Result<T, E>`, `Chan<T>`, `struct`, `packed struct`, `union`, `enum`, `interface` / `dyn`, type aliases |
| **Control flow** | `if while do loop for` (ranges, arrays, `(i, x in a)`), labeled `break`/`continue`, `switch`, `match` (ranges, guards, bindings, `Ok`/`Err`, struct patterns), `goto`, `defer`, `try/catch/throw` |
| **Abstraction** | `impl` methods, `interface` + `impl Iface for Type`, generic functions and structs with bounds (`<T: Iface>`), namespaces (`import "x.kc" as ns;`, `import { a, B as C } from "x.kc";`), default arguments, `...rest` parameters, closures, slices, destructuring |
| **Errors** | `Result<T, E>` with `Ok`, `Err` and `?`; `try/catch`; checked arithmetic (`checked_add`, `wrapping_add`); `--check` builds that trap |
| **Concurrency** | `async fn`, `await`, `spawn`, `join`, `select`, `timeout ... else`, `Chan<T>`, `Mutex`, `WaitGroup`, `Ticker`, a worker-thread pool |
| **Networking** | `listen accept connect send recv close`, DNS, UDP, IPv6, `connect tls` |
| **Compile time** | `const`, `const fn`, `static_assert`, `sizeof`/`alignof`/`offsetof`, the preprocessor |
| **Systems** | `syscall`, `volatile`, `asm`, `container_of`, `@align @packed @used @inline @noinline @cold @hot`, port I/O, atomics, `fnaddr`/`callp`, `unsafe {}`, interrupt handlers (`isr_*`), raw MMIO through pointers, x86-64 hardware intrinsics |
| **Source** | UTF-8 and UTF-16 files, identifiers in any script, `\u{...}` escapes |
| **Preprocessor** | object- and function-like macros, `#x` stringify, `a ## b` paste, variadic macros, `#if defined()`, `#error` |
| **Built-ins** | `print`/`printf`, `alloc`/`free` with leak and double-free detection, `qsort`, string and math functions; only what a program calls is emitted |

## Learning path

| Topic | Document |
|---|---|
| Illustrated tutorial, every program verified | [LANGUAGE.md](https://github.com/DivyanshuSinha136/KCS/blob/main/LANGUAGE.md) |
| Functions and the built-ins | [FUNCTION.md](https://github.com/DivyanshuSinha136/KCS/blob/main/FUNCTION.md) |
| Strings: literals, f-strings, UTF-8, ownership | [STRING.md](https://github.com/DivyanshuSinha136/KCS/blob/main/STRING.md) |
| Arrays: grids, slices, heap, traps | [ARRAY.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ARRAY.md) |
| Structs, methods, interfaces, layout, unions | [STRUCT.md](https://github.com/DivyanshuSinha136/KCS/blob/main/STRUCT.md) |
| Pointers: arithmetic, casts, heap | [POINTER.md](https://github.com/DivyanshuSinha136/KCS/blob/main/POINTER.md) |
| Errors explained: cause, fix, silent traps | [ERROR.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ERROR.md) |
| `match`, `const fn`, `static_assert`, the preprocessor | [PATTERNS.md](https://github.com/DivyanshuSinha136/KCS/blob/main/PATTERNS.md) - wiki: [Patterns and Compile Time](Patterns-and-Compile-Time) |
| Tasks, TCP/UDP, DNS, channels, worker pool | [ASYNC.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ASYNC.md) - wiki: [Async and Networking](Async-and-Networking) |
| x86-64 hardware control, interrupt handlers | [HARDWARE.md](https://github.com/DivyanshuSinha136/KCS/blob/main/HARDWARE.md) - wiki: [Systems and Hardware](Systems-and-Hardware) |
| The TLS 1.3 library | [KTLS.md](https://github.com/DivyanshuSinha136/KCS/blob/main/KTLS.md) - wiki: [TLS and KTLS](TLS-and-KTLS) |
| Debugging and editor tools | [TOOLS.md](https://github.com/DivyanshuSinha136/KCS/blob/main/TOOLS.md) - wiki: [Debugging and Editor Tools](Debugging-and-Editor-Tools) |
| Full grammar and writing libraries and packages | [GRAMMAR.md](https://github.com/DivyanshuSinha136/KCS/blob/main/GRAMMAR.md) |
| RISC-V: bare metal, your own kernel, Linux programs | [RISCV.md](https://github.com/DivyanshuSinha136/KCS/blob/main/RISCV.md) |
| Everything in one reference | [docs/REFERENCE.md](https://github.com/DivyanshuSinha136/KCS/blob/main/docs/REFERENCE.md) |

The tutorial programs are in `examples/tutorial/`; `sh examples/tutorial/check.sh` compiles and runs them, compares the output with the expected files and checks that the code blocks in the Markdown documents are in sync with the sources.

## Good to know

- **Subset.** `kcs` compiles the native core. The interpreter-hosted compiler still has the `std.*` modules, dynamic arrays and maps, and closures that share variables by reference. See [Status and Limitations](Status-and-Limitations).
- **Closures capture by value.**
- **Memory.** `alloc`/`free` come with leak and double-free detection; [ERROR.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ERROR.md) explains the runtime failures.
- **Matching.** Strings cannot be used as patterns (use `strcmp`). A `match` used as a *value* needs a `_` arm for integers and for `Result`; see [Patterns and Compile Time](Patterns-and-Compile-Time).
