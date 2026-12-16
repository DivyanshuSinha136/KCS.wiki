# Async and Networking

Full text: [ASYNC.md](https://github.com/DivyanshuSinha136/KCS/blob/main/ASYNC.md). Networking is part of the language: `listen`, `accept`, `connect`, `send`, `recv` and `close` are keywords, tasks are cooperative coroutines, and the runtime (`lib/async.kc`) is ordinary KingCobra **embedded in the compiler**, loaded when a program uses one of the words below. No libc, no library to link.

## The model

- An `async fn` is a function whose call **starts a task** and returns a handle.
- Tasks are stackful coroutines scheduled by one event loop on one thread. Nothing is preempted: a task runs until it waits.
- `await` suspends only the current task. `recv`, `send`, `accept` and `connect` suspend by themselves; writing `await` in front is recommended.
- `async fn main()` is allowed. `join a, b, c;` waits for several tasks, `select { case a { } case b { } timeout 2s { } }` runs the block of whichever finishes first.

| Syntax | Meaning |
|---|---|
| `await sleep 200ms;` `await yield;` | wait, or let other tasks run |
| `await f() timeout 20ms else -1` | give up after a time (the timed-out task keeps running) |
| `listen 8080` | non-blocking TCP socket; port `0` picks a free port; `sock_port(fd)` tells you which |
| `await accept srv` | the next connection |
| `await connect "host", port` | an outgoing connection (name, IPv4 or IPv6 literal) |
| `await connect tls "host", 443` | the same, encrypted: see [TLS and KTLS](TLS-and-KTLS) |
| `await recv c, buf, n` | bytes read; `0` = peer closed; negative = error |
| `await send c, buf, n` | writes all `n` bytes; `send c, "text"` works too |
| `close c` | close |

## A complete program

TCP clients, a UDP ping and a timeout, all on loopback:

```rust
async fn handle(c: int) {
    var buf: u8[256];
    loop {
        let n = await recv c, buf, 256;
        if n <= 0 { break; }
        await send c, buf, n;
    }
    close c;
}

async fn accept_loop(srv: int, clients: int) {
    for (i in 0..clients) {
        let c = await accept srv;
        handle(c);                             // calling an async fn starts a task
    }
}

async fn client(port: int, id: int) -> int {
    let c = await connect "127.0.0.1", port;
    if c < 0 { return -1; }
    await send c, "hello", 5;
    var back: u8[16];
    let n = await recv c, back, 16;
    close c;
    return (n == 5 && back[0] == 'h') ? id : -2;
}

async fn udp_server(s: int) {
    var buf: u8[64];
    var from: UdpAddr;
    let r = udp_recvfrom(s, &buf[0], 64, &from);
    udp_sendto(s, &buf[0], r, udp_addr_str(&from), from.port);
}

async fn udp_ping(port: int) -> int {
    let c = udp_open(0);
    udp_sendto(c, "ping", 4, "127.0.0.1", port);
    var buf: u8[64];
    let r = udp_recvfrom_to(c, &buf[0], 64, null, 2000);    // -110 on timeout
    close c;
    return r;
}

async fn slow() -> int { await sleep 200ms; return 1; }

async fn main() -> int {
    let srv = listen 0;
    let port = sock_port(srv);
    accept_loop(srv, 3);
    let a = client(port, 1);
    let b = client(port, 2);
    let c = client(port, 3);
    join a, b, c;
    println("tcp clients:", await a, await b, await c);

    let us = udp_open(0);
    udp_server(us);
    println("udp reply bytes:", await udp_ping(sock_port(us)));

    let t = await slow() timeout 20ms else -1;
    println("slow with 20ms timeout:", t);
    return 0;
}
```

```text
tcp clients: 1 2 3
udp reply bytes: 4
slow with 20ms timeout: -1
```

Connecting to a closed local port does not crash: `connect` returns a negative errno, for example `-111` (connection refused).

## Names, DNS and TLS

`connect` accepts an IPv4 or IPv6 literal, `localhost`, a hosts-file name or any DNS name. On Linux and macOS the resolver is written in KingCobra: `/etc/hosts`, then `/etc/resolv.conf` (falling back to 1.1.1.1 and 8.8.8.8), CNAMEs followed, answers cached for 60 seconds, lookups from different tasks overlapping. On Windows, names go through the system resolver, which blocks the event loop while it runs.

## Concurrency toolkit

| Item | What it is |
|---|---|
| `Chan<T>` | typed channels between tasks |
| `Mutex`, `WaitGroup` | locks and waiting for a group of tasks |
| `Ticker` | a drift-free periodic timer |
| `udp_open`, `udp_sendto`, `udp_recvfrom`, `udp_recvfrom_to` | UDP (`udp6_open` is dual-stack) |
| `pool_start(n)`, `pool_run(fnaddr(f), arg)` | worker **threads** for CPU-heavy pure jobs; suspends only the calling task |
| `afile_*` | async file I/O, run as pool jobs (negative errno on failure) |
| `try` / `catch` with `await` | the exception chain is per task |

## Rules of thumb

- **A task that never awaits blocks all the others.** Put `await yield;` in long loops and move CPU work to `pool_run`.
- **Big buffers go on the heap or in globals.** Each task has a 256 KiB stack.
- Pool jobs are `fn(int) -> int` pure computations: no allocation, no printing.

## Where it runs

| | Linux | macOS | Windows |
|---|---|---|---|
| async, TCP, `connect tls`, channels, mutexes, `Ticker` | yes | yes | yes |
| UDP, IPv6 sockets, worker pool, async file I/O | yes | yes | no (UDP calls return `-38`) |
| the built-in DNS resolver | yes | yes | no (system resolver) |

Async is for **x86-64 executables**; there is no async on RISC-V or AArch64, and no Windows IOCP. On macOS timers use the wall clock, clamped never to run backwards. The IPv6 sockets were compiled but never run (the test machine had no IPv6). Details: [Status and Limitations](Status-and-Limitations).