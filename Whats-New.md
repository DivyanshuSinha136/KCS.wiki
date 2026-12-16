# What's New since 2.6

Everything from 2.7 to **2.10.2**. The full list is `docs/CHANGELOG.md` in the source package; the repository README has a matching table.

## 2.10.2

- **Hardware control** (merged from the 2.8.1 branch): x86-64 intrinsics (`cpuid`, MSRs, control registers, descriptor tables, `rep movs/stos`, `popcnt`/`ctz`/`clz`/`rotl`, atomics, `emit`), `isr_*` interrupt handlers, `lib/x86.kc`, `lib/hw.kc`, `kcs cpu`, `examples/kernel_x86.kc`. See [Systems and Hardware](Systems-and-Hardware).
- **KTLS 2.0.0** replaces the TLS layer: the post-quantum hybrid `X25519MLKEM768`, secp256r1/secp384r1 key exchange, session tickets, ECDSA and RSA-PSS signing, mutual TLS, an exporter and an NSS key log. `connect tls` and `kcs get` use it unchanged. See [TLS and KTLS](TLS-and-KTLS).

## 2.10.1

- **`match` patterns:** integer and character ranges, alternatives, bindings, guards, `Ok(p)` / `Err(p)`, struct destructuring, with exhaustiveness checks. See [Patterns and Compile Time](Patterns-and-Compile-Time).
- **`const fn`**, checked arithmetic (`checked_add`, `wrapping_add`), and `--check` builds that trap with exit status 101.
- **`await` inside `try`** (the exception chain is per task), typed channels `Chan<T>`, `Mutex`, `WaitGroup`, `Ticker`.
- **UDP, IPv6**, a worker-thread pool and async file I/O. See [Async and Networking](Async-and-Networking).
- **Tools:** `kcs fmt`, `kcs lint`, `kcs lsp`. See [Debugging and Editor Tools](Debugging-and-Editor-Tools).
- Programs end with `exit_group`, so worker threads cannot keep a process alive.

## 2.10.0

- **Real DNS** for `connect` (a UDP resolver in KingCobra) on Linux and macOS.
- **TLS 1.3 client:** `connect tls host, port`, certificate validation, `tls_verify_error()`.
- **`Result<T, E>`** with `Ok`, `Err` and the `?` operator.
- **Interfaces:** `interface`, `impl Iface for Type`, `dyn Iface`, generic bounds `<T: Iface>`.
- **DWARF 4** debug information with `-g`, for gdb.
- **Packaging:** semver ranges (`^ ~ >= < 1.x *`) pinned in `kcs.lock`; `kcs doc` for API references.

## 2.9

- **Async** (2.9.0): `async fn`, `await`, `spawn`, `join`, `select`, `timeout ... else`, `sleep`, `yield`, and the network keywords `listen`, `accept`, `connect`, `send`, `recv`, `close`.
- **Unicode source:** UTF-8 and UTF-16 files, identifiers in any script, `\u{...}` escapes.
- **Windows and macOS async** (2.9.1); the async runtime is embedded in the compiler, so no `lib/` directory is needed.

## 2.8

- `import "f.kc" as ns;` rewritten (methods, static calls, struct literals, generics through the alias) and selective imports `import { a, B as C } from "f.kc";`.
- **System syntax:** `loop`, conditions without parentheses, `static_assert`, `container_of`, `volatile`, `asm`, `@align`, `@packed`, `@used`, `@inline @noinline @cold @hot`.

## 2.7

- Executables with `extern fn` imports are written as dynamically linked PIE files.

## What did not change

The `-O1` optimizer was not changed on purpose since 2.6. The benchmark numbers were **not re-measured** for 2.10.2: see [Optimizer and Benchmarks](Optimizer-and-Benchmarks).

The compiler grew from 939,552 to 1,460,576 bytes, because the package manager, the TLS stack, the async runtime, the formatter and the language server all live in the same binary.
