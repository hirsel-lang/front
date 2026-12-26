# Front upstream reuse and static transfers

On 26 December 2026 both pairs more than doubled 4 KiB HTTP/1.1 proxy throughput. Front completed 90,396 and 83,075 requests across three reloads per run with zero drops. Static 64 KiB and 1 MiB transfers improved in both pairs. Static 4 KiB was slower in both. The direction of the 256 KiB streaming and reload p99 changes varied by pair.

## Paired measurements

The [edge benchmark](README.md) ran in before, after, before, after order on one shared Intel Core i9-13900 host. Both Front builds used the same release kit, driver, CA, peer binaries, loopback upstream and four persistent clients. The server and TLS connector ran on CPU 0. The driver and upstream used CPUs 2, 4, 6, 8, 10, 12 and 14. Load varied, so these are coarse observations at this concurrency. The candidate's immutable fixture opts into replacement-only publication.

| Front workload | Before 1 | After 1 | Before 2 | After 2 |
|---|---:|---:|---:|---:|
| HTTP/1.1 proxy 4 KiB, req/s | 13,255 | 29,062 | 13,195 | 28,263 |
| HTTP/1.1 stream 256 KiB, req/s | 3,532 | 2,477 | 1,545 | 3,049 |
| TLS proxy 4 KiB, req/s | 10,581 | 19,900 | 7,862 | 20,935 |
| TLS stream 256 KiB, req/s | 2,505 | 2,169 | 1,878 | 2,164 |
| Static 4 KiB, req/s | 60,101 | 52,407 | 61,035 | 60,304 |
| Static 64 KiB, req/s | 36,217 | 55,014 | 39,829 | 50,678 |
| Static 1 MiB, req/s | 4,424 | 11,423 | 5,047 | 10,019 |
| Range 113–4208, req/s | 50,655 | 54,590 | 53,234 | 53,414 |
| If-None-Match 304, req/s | 68,480 | 77,789 | 52,313 | 75,427 |
| Gzip sidecar, req/s | 58,768 | 61,839 | 40,603 | 56,456 |
| Zstd offer, identity 64 KiB, req/s | 38,109 | 56,118 | 36,221 | 49,832 |
| Rate admitted, req/s | 14,883 | 28,126 | 12,582 | 28,551 |
| Proxy during reload, req/s | 13,150 | 30,126 | 13,304 | 27,670 |
| Reload completions | 39,454 | 90,396 | 39,917 | 83,075 |
| Reload p99, ns | 1,300,772 | 180,206 | 473,450 | 628,083 |
| Reload p99.9, ns | 3,043,642 | 399,007 | 3,134,880 | 3,716,702 |
| Front reload drops | 0 | 0 | 0 | 0 |
| 10,000 idle TLS clients, bytes/conn | 75,225 | 75,221 | 75,225 | 75,234 |
| Wake p99, ns | 282,733 | 405,415 | 258,764 | 967,090 |
| Reload drops, nginx / Caddy / Pingora | 7 / 8 / 0 | 5 / 2 / 0 | 8 / 8 / 0 | 5 / 8 / 0 |
| Load average at start, 1 min | 18.30 | 16.40 | 12.93 | 11.01 |
| Receipt time, UTC | 01:49:22 | 01:50:30 | 01:51:39 | 01:52:50 |

All four `parity 0` runs passed 51 cases each across the four servers. Each `baseline 0 10000` receipt is **failed** and unqualified because nginx and Caddy dropped requests during reload. There were no Front or Pingora drops. In the two candidate runs the corresponding 4 KiB proxy rates were 53,788 and 59,867 req/s for nginx, 17,838 and 16,207 for Caddy, and 43,688 and 32,815 for Pingora.

## Connection reuse and CPU

The `trace 0` and `profile 0` commands passed before and after. Each uses independent four-second, single-client loops. Syscalls include startup, the probe and teardown. perf stat counts use the active core PMU and a 4.65 s window. The user cycle shares below sum visible entries from perf report with a 0.1% display threshold, resolving addresses with addr2line against each executable. Both recordings lost zero samples.

| Single-client 4 KiB proxy | Before | After |
|---|---:|---:|
| Traced requests | 14,518 | 50,310 |
| `connect` | 14,519 | 1 |
| `epoll_ctl` | 34,076 | 16 |
| `socket` | 14,523 | 5 |
| `shutdown` | 14,521 | 3 |
| `close` | 14,560 | 42 |
| `sendto` | 43,557 | 50,311 |
| `sendmsg` | 0 | 50,311 |
| `recvfrom` | 32,731 | 101,353 |
| `ppoll` | 4 | 100,625 |
| `epoll_pwait2` | 18,426 | 51,059 |
| `total` | 220,197 | 358,077 |
| Syscalls/req | 15.17 | 7.12 |
| perf stat requests | 48,484 | 88,679 |
| User instructions/req | 170,630 | 137,224 |
| User cycles/req | 123,318 | 86,227 |
| Task CPU, µs/req | 67.74 | 34.25 |
| perf record requests | 35,750 | 68,444 |
| `move_bytes` samples | 8.89% | 6.73% |
| `hirsel_core_alloc_small` samples | 4.90% | 2.05% |
| `hirsel_core_free_small` samples | 1.92% | 1.40% |
| `acquire_pages` samples | 2.06% | <0.10% |

The new path probes twice for pending data or EOF, once before parking and once on checkout. That accounts for about two `ppoll` calls per request. A connection can change hands among downstream clients, so a change of upstream ID per client does not count TCP dials.

The pool owns the HTTP client buffers and a lazy 32 KiB streaming buffer. Funding the connection from a handler in an earlier trial pinned part of that handler's byte allowance after the socket changed hands and caused two reload drops. The final implementation funds sockets from the pool. Uploads use fresh connections to avoid ambiguous replay if the upstream closes between exchanges.

A remaining streaming cost is in `std.http`. Its one-shot relay consumes the upstream connection. To recover the connection after downstream completion, Front passes a bounded buffer between a reader task and the body writer. The standard writer splits each flush at its 8 KiB output capacity, copies each block and waits for acknowledgement. The proxy profile also still shows byte moves and task scheduling. The run did not isolate their individual effect on streaming.

## Static file trace

An independent `strace -f -yy` of parity isolated Front's process and the fixture descriptors. The baseline used 33 `pread64` calls for the 1 MiB file. The candidate used eight `sendfile` attempts including two would-block returns and no `pread64` for that file. Whole 64 KiB identity responses also used `sendfile`. The 4 KiB object, 4 KiB range at offset 113 and 420-byte gzip sidecar still used a single buffered read each. The 304 sent no body. Only mounts whose publisher replaces files atomically may use this optimization.

## Build identifiers

- Baseline source `910dc1877cfe220ed01392ec5837a7530b6e993b`
- Shared kit `d398c3a3447e09c9092b1f6e14eddaea94aa255a` predates the TLS changes in `16aa6e31` and `3e3dfe21`. The idle results include the separate TLS connector.
- Baseline executable SHA-256 `d995e3ca52756046c8441054b58f67ac7c7702b28851cf6b8c1d01ebaa1d19cc`
- Candidate executable SHA-256 `b150a35026a0df08327c4aef9facc1452c0c425e3829c637ac3d88add2c27385`
- Driver SHA-256 `5ca524f780da48013273b55e097feb5f117cb6a01e76f3b476f2938216d6733c`
