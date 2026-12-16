# Patterns and Compile Time

Full text: [PATTERNS.md](https://github.com/DivyanshuSinha136/KCS/blob/main/PATTERNS.md). Every program on this page was compiled and run with kcs 2.10.2.

## match

`match (value) { pattern => result, ... }` is both an **expression** and a **statement**. Arms are tried top to bottom; the first pattern that matches and whose guard holds wins.

```rust
enum Light { Red, Yellow, Green }
const LIMIT = 100;

fn grade(n: int) -> int {
    return match (n) {
        ..0 => -1,                  // below zero
        0 => 0,
        1..=9 => 1,                 // 1 through 9
        10..LIMIT => 2,             // 10 through 99; LIMIT is a const
        LIMIT | 200 => 3,           // alternatives
        k if k % 2 == 0 => 4,       // k binds the value; the guard must hold
        _ => 5,
    };
}

fn wait_ms(l: Light) -> int {
    return match (l) { Light.Red => 3000, Light.Yellow => 500, Light.Green => 2000 };
}
```

`grade(-5)`, `grade(0)`, `grade(7)`, `grade(50)`, `grade(100)`, `grade(300)`, `grade(301)` give `-1 0 1 2 3 4 5`.

### Pattern forms

| Pattern | Matches |
|---|---|
| `0`, `'a'`, `LIMIT`, `Light.Red` | one constant: a literal, a `const` or an enum member |
| `1..=9` | 1 through 9 (`..=` includes the end) |
| `10..100` | 10 through 99 (`..` excludes the end) |
| `..0`, `100..` | open ranges: everything below 0, everything from 100 up |
| `p1 \| p2` | either pattern |
| `name` | anything; binds the value to `name` for that arm |
| `_` | anything, without binding |
| `Ok(p)`, `Err(p)` | the two cases of a `Result`, with a sub-pattern |
| `Type { f: p, g }` | a struct: field `f` must match `p`; a bare `g` binds field `g` |
| `pattern if cond` | a guard, evaluated with the bindings in scope |

Patterns work on integers, characters, enums, `Result` and structs. **Strings are not supported** (use `strcmp`). The older `switch` statement still exists and falls through between cases like C.

### Result and structs

```rust
fn describe(r: Result<int, int>) -> int {
    match (r) {
        Ok(v) if v > 10 => { return 100 + v; }
        Ok(0) => { return 50; }
        Ok(v) => { return v; }
        Err(e) => { return -e; }
    }
    return 0;
}

struct Pt { x: int, y: int }
fn where_is(p: Pt) -> int {
    return match (p) {
        Pt { x: 0, y: 0 } => 1,              // origin
        Pt { x: 0, y } => 10 + y,            // on the y axis; binds y
        Pt { x, y: 0 } => 20 + x,
        Pt { x, y } if x == y => 30,         // diagonal
        _ => 99,
    };
}
```

## Exhaustiveness

The compiler checks that you covered every case, so adding a member to an enum points at every `match` that must handle it.

| Matching on | Rule |
|---|---|
| an `enum`, used as a **value** | every member named, or end with `_`: otherwise error `KC0503` |
| an `enum`, used as a **statement** | a missing member is a warning (`-Wmatch`, on by default) |
| a `Result`, as a **statement** | both `Ok` and `Err`, or `_` |
| a `Result` or an integer, used as a **value** | needs a `_` arm (or a name that matches everything) |
| a struct | needs an arm that always matches |

```text
error: this match does not cover Light.Yellow; add the missing arms or a `_` arm [KC0503]
error: this match on a Result does not cover Err(..); add the arms or a `_` arm [KC0503]
error: a match used as a value needs a `_` arm (or a name that matches everything) [KC0503]
```

`kcs explain KC0503` explains the code. To use a `Result` match as a value, add a final `_ => ...` arm, or write it as a statement with `return` in each arm, as `describe` does above.

## const, const fn, static_assert

```rust
const fn bit(n: int) -> int { return 1 << n; }
const READY = bit(0);
const ERROR = bit(7);
static_assert((READY | ERROR) == 0x81, "flags");
```

A `const fn` is an ordinary function the compiler can also run while compiling: for `const` initializers, array sizes and `static_assert`. It is an **integer-only** interpreter with loops, recursion, and step and depth limits, and the function must be defined before its first compile-time use. A failed assertion stops the build:

```text
error: static assertion failed: S must be packed
```

`sizeof`, `alignof` and `offsetof` work in constant expressions, which makes `static_assert(sizeof(Header) == 6, "layout")` the cheapest way to freeze a wire or hardware layout.

## The preprocessor

A line-based preprocessor runs before parsing.

| Feature | Notes |
|---|---|
| `#define NAME text` | object-like macros |
| `#define SQ(x) ((x) * (x))` | function-like macros; `#x` stringifies, `a ## b` pastes, `__VA_ARGS__` for variadics |
| `#if`, `#ifdef`, `#ifndef`, `#else`, `#endif`, `#undef` | conditional compilation |
| `#include "file"` | textual include |
| `#error message` | stop the build |
| predefined | `__KCS__`, `__LINUX__`, `__WINDOWS__`, `__MACOS__`, `__FLAT__`, `__RISCV__`, `__AARCH64__`, `__BAREMETAL__` |

`-DNAME=value` defines a macro on the command line, and `-E` prints the preprocessed token stream without compiling:

```console
$ kcs -E e.kc          # #define N 3 / fn f() -> int { return N; }
fn f ( ) -> int { return 3 ; }
```

Macros are plain text. Prefer `const`, `const fn` and generics when you can: they are type-checked.