## One file

```sh
cat > hello.kc <<'EOF'
fn main() -> int {
    println("Hello from KingCobra!");
    return 0;
}
EOF
kcs hello.kc -o hello
./hello
```

The result is a complete static executable: no libc, no loader, no dependencies.

## A project

```sh
kcs new hello && cd hello    # kcs.toml, src/main.kc, tests/smoke.kc, .gitignore
kcs run                      # build (debug: -O0 -g) and run
kcs build --release          # -O1, no symbols  ->  build/release/hello
kcs check                    # parse + type-check with -Wall, writes nothing
kcs test                     # compile and run every tests/*.kc that has fn main
kcs watch run                # rebuild and rerun when a source file changes
```

Typical output:

```text
   Compiling hello v0.1.0 (release) [x86_64-linux-gnu, -O1]
    Finished build/release/hello (8.0 KB, 85.6 ms)
```

## Cross-compile

```sh
kcs prog.kc --target=windows -o prog.exe     # Windows PE
kcs prog.kc --target=macos   -o prog.macho   # macOS Mach-O
kcs prog.kc --target=aarch64 -o prog_arm     # Raspberry Pi OS
kcs blink.kc --target=riscv32 -o blink.hex   # microcontroller, Intel HEX
```

## Make it fast

```sh
kcs prog.kc -O1 -o prog                  # optimizing back end
kcs prog.kc -O1 -mavx2 -mfma -o prog     # AVX2 loops and fused multiply-add
kcs prog.kc -O1 -fo1-report -o prog      # what the optimizer did, function by function
```

## Next

- Learn the language: [Language Overview](Language-Overview)
- All commands: [Command Line](Command-Line)
- Project settings: [Projects and kcs.toml](Projects-and-kcs-toml)
