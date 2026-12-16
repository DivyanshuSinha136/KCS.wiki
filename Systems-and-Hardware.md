# Systems and Hardware

Full text: [HARDWARE.md](https://github.com/DivyanshuSinha136/KCS/blob/main/HARDWARE.md) (x86-64) and [RISCV.md](https://github.com/DivyanshuSinha136/KCS/blob/main/RISCV.md). kcs produces freestanding code, which makes it usable for kernels, boot loaders, drivers and firmware. The programs on this page were compiled and run with kcs 2.10.2.

## System syntax

```rust
@align(64) struct CacheLine { data: int }
@packed struct Header { tag: u8, len: u32, crc: u8 }
static_assert(sizeof(CacheLine) == 64 && sizeof(Header) == 6, "layout");

struct Node { value: int, link: int }

fn wait_for(flag: *int) -> int {
    var spins = 0;
    loop {                                          // endless loop; conditions need no parentheses
        if volatile *flag != 0 { break; }           // this load really happens every time
        spins++;
        if spins == 3 { volatile *flag = 1; }
    }
    return spins;
}

fn main() -> int {
    var n = Node { value: 7, link: 9 };
    let back = container_of(&n.link, Node, link);   // pointer to the struct that contains a field
    println("container_of ok:", back == &n);
    return 0;
}
```

| Feature | Notes |
|---|---|
| `volatile *p` | an access that always happens, in the order written (MMIO, shared flags) |
| `@align(N)` | power of two up to 4096; on a struct it rounds the size up, on a global it aligns the start |
| `@packed` | no padding |
| `@used`, `@inline`, `@noinline`, `@cold`, `@hot` | keep a function from being dropped; code-placement and inlining hints |
| `container_of(ptr, Type, field)` | the pattern behind intrusive lists |
| `syscall(nr, ...)` | a raw Linux system call, no libc |
| `static_assert` | compile-time check, see [Patterns and Compile Time](Patterns-and-Compile-Time) |

A function that uses `volatile` or `asm` is never touched by the `-O1` optimizer.

## Intrinsics

User-mode intrinsics work in any x86-64 program; privileged ones need ring 0 (a `--target=flat` kernel, a boot loader or an emulator).

| Group | Intrinsics |
|---|---|
| CPU identification | `cpuid(leaf[, sub[, out]])`, `rdtsc()`, `rdtscp`, `rdrand`, `rdseed`, `xgetbv`, `rdpmc` |
| MSRs and control registers | `rdmsr`, `wrmsr`, `read_cr0/2/3/4/8`, `write_cr0/2/3/4/8`, `read_flags`, `write_flags`, `read_rsp` |
| Descriptor tables | `lgdt`, `lidt`, `sgdt`, `sidt`, `ltr`, `lldt`, `swapgs` |
| Caches and memory | `lfence sfence mfence`, `clflush`, `prefetch`, `invlpg`, `wbinvd`, `monitor`, `mwait` |
| String and port I/O | `rep_movsb`, `rep_stosb`, `insb/insw/insl`, `outsb/outsw/outsl` |
| Bits and atomics | `popcnt bswap ctz clz rotl rotr`, `atomic_add`, `atomic_or/and/xor` (return the old value) |
| Raw code | `emit(0x0F, 0x05, ...)` inserts constant bytes |

`cpuid` works in a normal program. This reads the vendor string:

```rust
fn main() -> int {
    var r: u32[4];
    let max_leaf = cpuid(0, 0, &r[0]);          // returns eax; r gets eax, ebx, ecx, edx
    var v: u8[13];
    for (j in 0..4) {
        v[j]     = (r[1] >> (8 * j)) as u8;     // ebx
        v[4 + j] = (r[3] >> (8 * j)) as u8;     // edx
        v[8 + j] = (r[2] >> (8 * j)) as u8;     // ecx
    }
    v[12] = 0;
    println("max leaf:", max_leaf, "vendor:", &v[0] as *u8);
    return 0;
}
```

`kcs cpu` prints the same information and says whether `-O1 -mavx2` and `-march=native` can run on this CPU.

## Interrupt handlers

A function named `isr_*` saves every general-purpose register, receives a pointer to the interrupt frame and returns with `iretq`; `isr_err_*` is for exceptions that push an error code. On RISC-V and AArch64, `isr_*` and `trap_handler` return with `mret` / `eret` instead.

```rust
fn isr_err_pf(frame: *int, code: int) {      // page fault
    frame[0] = frame[0] + 2;                 // frame[0] = rip: skip the faulting instruction
}
// idt_set(idt, 14, fnaddr(isr_err_pf));
```

SSE state is not saved: use no floating point inside a handler. Handlers always use the stock code generator, also under `-O1`.

## Inline machine code: `asm { ... }`

`asm("nop; hlt")` takes fixed instructions that **take no operands**. `asm { 0x0F, 0x05 }` emits **raw machine code**: bytes on x86-64, 32-bit instruction words on RISC-V and AArch64. There is no assembler inside the compiler and nothing rewrites your bytes.

```rust
fn forty_two() -> int {
    asm { 0xB8, 0x2A, 0x00, 0x00, 0x00 }        // mov eax, 42
    asm("leave; ret");
    return 0;                                   // never reached; keeps the compiler happy
}

fn add2(a: int, b: int) -> int {
    asm { 0x48, 0x8D, 0x04, 0x37 }              // lea rax, [rdi + rsi]
    asm("leave; ret");
    return 0;
}
```

On x86-64, arguments arrive in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, the result goes in `rax`, and the frame is `rbp`-based, so `leave; ret` is the correct exit. If the `asm` block is the **first statement**, the arguments are still in their registers. A block **cannot name KingCobra variables** (`asm { a }` is an error), so pass values in as arguments and out as the return value.

```text
error: asm: a byte must be 0..255
error: asm bytes must be constants
error: asm: unknown x86-64 instruction 'mov' (only instructions without operands, `int N` and
       .byte/.short/.long/.quad/.zero are built in; spell others as bytes: asm { 0x0F, 0x05 })
```

The compiler checks the *form* of what you wrote, not that your bytes make sense: a wrong byte is a crash at run time. Prefer an intrinsic when one exists (`syscall`, `cpuid`, `popcnt`, `rotl`, `atomic_add`, `rdmsr`, `lgdt`).

## Libraries and tools

- `lib/x86.kc`: feature tests, GDT/IDT/TSS, 8259 PIC, 8254 PIT, TSC calibration, 16550 serial, VGA text, PCI configuration space, CMOS clock, local and I/O APIC, 4-level paging.
- `lib/hw.kc` (Linux): sysfs and procfs readers, I/O ports, physical memory mapping, I2C, SPI, GPIO, serial ports, RTC.
- `lib/` MCU libraries for RISC-V and AArch64: GPIO/HAL, I2C, SPI, UART, CAN and a USB 2.0 device stack.
- `examples/kernel_x86.kc`: a runnable kernel example; build it with `--target=flat` ([Targets](Targets)).

**Tested where:** user-mode instructions were run natively. Privileged instructions (`lgdt`, `wrmsr`, control registers, interrupt handlers) were run **only inside a CPU emulator**, and `hw.kc` I2C, SPI and GPIO only against absent devices. Nothing was run on physical hardware yet.
