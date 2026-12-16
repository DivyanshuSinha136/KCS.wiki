# Optimizer and Benchmarks

## The two code generators

| Option | Generator |
|---|---|
| default, `-O0`, `-O2`, `-O3`, `-Os` | the single-pass generator (`-O2`/`-O3`/`-Os` are aliases) |
| `-O1` | the optimizer: lowers each function to a virtual-register IR, optimizes, allocates registers by linear scan and emits x86-64 directly |

`-O1` is **x86-64 only**. RISC-V and AArch64 use the one-pass generator. In projects, `kcs build --release` uses `-O1`. The optimizer was not changed on purpose between 2.6 and 2.10.2.

```sh
kcs prog.kc -O1 -o prog
kcs prog.kc -O1 -mavx2 -mfma -o prog     # needs a CPU with AVX2 / FMA3 (kcs doctor shows yours)
kcs prog.kc -O1 -fo1-report -o prog      # per-function report
```

```text
o1: optimized Vec2.len (13 IR, 0 spills)
o1: kept stock code for sides (unsupported expression)
```

## What it does

- algebraic identities that hold even when no operand is constant (`x^x`, `x&~x`)
- division and modulo by constants through multiply-high
- compile-time evaluation of calls with constant arguments
- inlining, including two levels of self-recursion
- loop-invariant hoisting
- `cmov` for side-effect-free `if` and `?:`
- compare-and-branch macro-fusion
- an SSE2/AVX2 loop vectorizer with a runtime alias check (`-fno-tree-vectorize` turns it off)
- a tensor pass that unroll-and-jams GEMM `k` loops with bit-identical results (`-fno-tensor-opt`)
- opt-in FMA

## Tip: put hot loops in their own function

`-O1` leaves a function on the stock generator if it uses something outside the IR subset: struct values, `defer`, closures, `goto`, or a call to an intrinsic such as `println`. Functions that use `asm` or `volatile`, and `isr_*` handlers, are never optimized. A kernel written inline in a `main` that prints its result runs at stock speed. Moving it into `fn kernel() -> int` lets `-O1` see it. Use `-fo1-report` to check.

## Benchmarks

> **Not re-measured for 2.10.2.** These numbers were measured with kcs 2.6.0 on the author's hardware. The optimizer was not changed on purpose since, but the benchmarks were not re-run, so read them as 2.6.0 figures.

Six small kernels written in KingCobra, Rust, LuaJIT, Node.js, Lua 5.4 and Python, pinned to one CPU. Numbers are **nanoseconds per unit of work** (lower is faster). Compiled languages report the best of 7 runs, the JITs the best of 3, Lua 5.4 the best of 2, Python a single run.

| ns per ... | fib call | sieve elem | matmul mul-add | collatz step | sqrt iter | isort shift | geo. mean |
|---|---:|---:|---:|---:|---:|---:|---:|
| kcs `-O1` | 0.96 | **4.62** | **0.54** | **0.84** | 16.24 | **0.31** | **1.48** |
| kcs default | 2.04 | 10.51 | 2.11 | 2.09 | 16.23 | 1.62 | 3.68 |
| Rust | **0.61** | 5.22 | 0.65 | 1.02 | **2.67** | 0.40 | **1.14** |
| LuaJIT | 2.79 | 14.66 | 1.94 | 3.49 | 4.76 | 1.77 | 3.64 |
| Node.js | 2.52 | 6.86 | 1.62 | 10.04 | 3.16 | 0.84 | 3.01 |
| Lua 5.4 | 15.27 | 85.84 | 23.84 | 14.37 | 19.23 | 13.53 | 22.11 |
| Python | 24.46 | 102.38 | 83.18 | 43.53 | 58.77 | 44.51 | 53.60 |

By geometric mean, `-O1` is about 2.5x faster than LuaJIT, 2x faster than Node.js and within 1.3x of Rust. It is slower than the others on the `sqrt` kernel. Default `kcs` is roughly level with LuaJIT and Node.js.

Compile speed, from the same section of the README and equally unmeasured since 2.6: the default generator compiles a 20,006-line generated program in about 63 ms (`-O1`: 246 ms), against 1.2 s for `gcc -O0` and 6.0 s for `gcc -O2`. An unstripped hello world is 4,096 bytes.

These results are from the project's own benchmark harness (`bench/` in the repository, with the data behind the charts). They are one machine and six kernels; measure your own workload.
