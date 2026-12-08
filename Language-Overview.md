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

## At a glance

| | |
|---|---|
| **Types** | `int i8 i16 i32 u8 u16 u32 u64 usize bool float f64 f32 string *T T[N] fn(A) -> R`, `struct`, `packed struct`, `union`, `enum`, type aliases |
| **Control flow** | `if while do for` (ranges, arrays, `(i, x in a)`), labeled `break`/`continue`, `switch`, `match`, `goto`, `defer`, `try/catch/throw` |
| **Abstraction** | `impl` methods, generic functions and structs, namespaces (`import "x.kc" as ns;`), default arguments, `...rest` parameters, closures, slices, destructuring |
| **Systems** | `syscall`, port I/O, atomics, `fnaddr`/`callp`, `unsafe {}`, bare-metal interrupts (`isr_*`), raw MMIO through pointers |
| **Preprocessor** | object- and function-like macros, `#x` stringify, `a ## b` paste, variadic macros, `#if defined()`, `#error` |
| **Built-ins** | `print`/`printf`, `alloc`/`free` with leak and double-free detection, `qsort`, string and math functions; only what a program calls is emitted |

## Learning path

| Topic | Document |
|---|---|
| Illustrated tutorial, 14 chapters, every program verified | [LANGUAGE.md](https://github.com/DivyanshuSinha136/KCS/blob/main/LANGUAGE.md) |
| Functions and the built-ins | [FUNCTION.md](https://github.com/DivyanshuSinha136/KCS/blob/main/FUNCTION.md) |
| Strings: literals, f-strings, UTF-8, ownership | [STRING.md](https://github.com/DivyanshuSinha136/KCS/blob/main/STRING.md) |
| Arrays: grids, slices, heap, traps | [ARRAY.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ARRAY.md) |
| Structs, methods, layout, unions | [STRUCT.md](https://github.com/DivyanshuSinha136/KCS/blob/main/STRUCT.md) |
| Pointers: arithmetic, casts, heap | [POINTER.md](https://github.com/DivyanshuSinha136/KCS/blob/main/POINTER.md) |
| Errors explained: cause, fix, silent traps | [ERROR.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ERROR.md) |
| Full grammar and writing libraries and packages | [GRAMMAR.md](https://github.com/DivyanshuSinha136/KCS/blob/main/GRAMMAR.md) |
| RISC-V: bare metal, your own kernel, Linux programs | [RISCV.md](https://github.com/DivyanshuSinha136/KCS/blob/main/RISCV.md) |
| Everything in one reference | [docs/REFERENCE.md](https://github.com/DivyanshuSinha136/KCS/blob/main/docs/REFERENCE.md) |

The tutorial programs are in `examples/tutorial/`; `sh examples/tutorial/check.sh` runs them and compares against the expected output.

## Good to know

- **Subset.** `kcs` compiles the native core. The interpreter-hosted compiler still has the `std.*` modules, dynamic arrays and maps, and closures that share variables by reference. See [Status and Limitations](Status-and-Limitations).
- **Closures capture by value.**
- **Memory.** `alloc`/`free` come with leak and double-free detection; [ERROR.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ERROR.md) explains the runtime failures.
