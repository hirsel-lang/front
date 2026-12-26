# Front batch 2 on 26 December 2026

**The pooled relay cut the write count for the sampled 256 KiB plaintext stream from 37 to 13.** Median idle TLS memory fell from 29,985 to 21,279 bytes per connection. Front had zero drops across 370,396 requests during 15 candidate reloads on the two hosts. All ten parity runs passed 51/51. Every combined baseline failed because nginx and Caddy dropped requests. Pingora had no reload drops.

The VM median for plaintext streaming was 2,420 requests/s, close to nginx at 2,424 and Pingora at 2,377. Front was just behind Pingora on plaintext 4 KiB proxy and further behind on TLS. The physical-host pairs also put Front behind Pingora on 4 KiB proxy. Both physical-host candidate runs exceeded 61,000 requests/s on 4 KiB static files. They moved in opposite directions against their paired baselines, and the VM median was below that target. The VM median for 1 MiB fell 25.6% and both physical-host pairs also slowed down despite retaining sendfile. The data do not establish a consistent throughput win over Pingora or a general static speedup.

## What changed

Front lends the boxed upstream HTTP/1.1 connection to the downstream writer. For a fixed body the writer can send the response head and the bytes already in the receive buffer together. It decodes subsequent payload spans in a 32 KiB receive window, writing each before refilling. The old reader task, scratch buffer and per-block channel acknowledgements are gone. Chunked upstream framing still goes through the decoder. A malformed or truncated response ends the downstream connection without a successful terminator.

After the last write the writer offers the drained connection to a one-slot return channel. Only a completed request can put it back in the pool. Publication, expiry and the existing per-endpoint cap still apply. Parking checks the message boundary in memory. Checkout uses a one-byte nonblocking receive to catch delayed input, EOF or errors. That costs a receive syscall on healthy reuse. A bodyless GET, HEAD or OPTIONS can retry once on a stale connection before any response starts.

The two sends on a 4 KiB proxy exchange go to **different sockets**. One sends the request to the upstream TCP server and the other sends the response to the downstream Unix client. A single vectored operation can join the response head and payload on the same socket. It cannot combine the two directions of the exchange. Batch 1 already coalesced a fully buffered 4 KiB response after copying it.

Static 4 KiB still follows the buffered path. Batch 1 introduced a pool completion check on every route and the option to send large files directly. The candidate borrows canonical targets, skips unused admission work and checks for pending leases before touching the queues. The serving path still checks for changed files, ranges and validators. Untransformed proxy replies with a fixed no-store policy reuse checked cache fields, including a separate variant for an upstream no-transform directive.

## Method

The [edge runner](README.md) used an isolated Boat large VM with eight AMD EPYC vCPUs. Each server and Front’s TLS connector ran on CPU 0. CPUs 1–7 ran the driver and origin. Each timed case used four persistent closed-loop clients. The origin served 256 KiB as 64 writes of 4 KiB. The same CA, leaf, request generator, origin and peer executables served both versions. Only the connector code changed in the benchmark driver. Each run checked 51 parity cases before timing. A baseline fails if any server reports a reload drop. The requested per-server figures are retained below, including failed aggregate runs.

The three measured pairs ran in A/B order. The labels start at 2 because an earlier search optimization changed the result for a 12,000-byte target from 503 to 404. The final candidate retains the original bounded scan. CPU 0 accumulated 314 steal ticks at 100 Hz between 02:42:28 and 02:42:48 UTC during B3. The hypervisor withheld that vCPU for about 3.14 seconds in that interval. Treat the short throughput samples as noisy.

Each A run used Front `5a41998bf07c697d5e492cad522528034866b86f`. Each B run used the changes in this commit. Both used the same release kit built from Hirsel `c223c67ce2df876737e63328dc48d8d47c064316` plus the HTTP changes landed as `1a330a5e6f71730559f00223749dd47d08f16bb7`. The later comment-only clarification `c108877b928a70ba4410d2d64a18548785dd65b0` is outside the tested snapshot. The kit already includes `3e3dfe21`, `74a06341` and `25165355`. The receipt revision field records the kit’s source base. The digests below identify the actual kit and executables.

| Build | SHA-256 |
|---|---|
| Kit executable | `0ff9f00baa7eec632df5cba2ca34d00b63c945b62cebcafece037fafc4825d4b` |
| Standard library capture | `66db0491daf09379dbba10865f0d5827da3c72e7a78cdb96f38c1bd0952bc7e9` |
| A Front | `b006cd310334afd465ba16c3c7b24b4ce0334e41de9885a972f06ad91177a02a` |
| B Front | `15ce795c756437c4bd2218f85c16f5d87fcf742415fdaa59a5c384832970f431` |
| A driver | `e1d50cdc0448281786456e756cf1737eca66c57e615a22485cd57ef3e3280206` |
| B driver | `a26ad4c99fd7393eda06584b1c05d14a8a71797d0bb33b02bfdddeee0aeaa88c` |
| nginx 1.28.3 | `89e04e5220b6ad65d8dbea5ff438ed12ab0117ae9a97d612f10e0d87540f4d24` |
| Caddy 2.10.2 | `4ef1f68c70219536b2711fd16547a79841a2dec2d6b4e56b1e3e5e9da76028e6` |
| Pingora 0.9.1 adapter | `57a0de094b21f8f031465aa07464c89669606010967fde2fd529a8727f889387` |

## Paired measurements

Rates are requests per second. The last row of each group reports bytes per connection. Each median covers the three independent runs of that version. Peer medians use the same three runs.

| Median | Front A | Front B | Change | nginx B | Caddy B | Pingora B |
|---|---:|---:|---:|---:|---:|---:|
| HTTP/1.1 proxy 4 KiB | 24,173 | 23,250 | -3.8% | 30,471 | 8,688 | 23,392 |
| TLS proxy 4 KiB | 8,867 | 12,067 | +36.1% | 25,099 | 5,911 | 17,421 |
| HTTP/1.1 stream 256 KiB | 1,644 | 2,420 | +47.2% | 2,424 | 2,209 | 2,377 |
| TLS stream 256 KiB | 1,295 | 1,647 | +27.2% | 1,788 | 1,739 | 2,477 |
| Static 4 KiB | 50,665 | 47,116 | -7.0% | 109,354 | 20,824 | 107,758 |
| Static 64 KiB | 55,343 | 52,079 | -5.9% | 77,070 | 19,600 | 53,687 |
| Static 1 MiB | 14,337 | 10,672 | -25.6% | 11,782 | 3,535 | 7,706 |
| Idle TLS, B/conn | 29,985 | 21,279 | -29.0% | 14,833 | 36,471 | 70,599 |

### Individual paired runs

| Server and workload | A2 | B2 | A3 | B3 | A4 | B4 |
|---|---:|---:|---:|---:|---:|---:|
| Front HTTP/1.1 proxy 4 KiB | 36,593 | 26,533 | 24,173 | 13,929 | 14,741 | 23,250 |
| Front TLS proxy 4 KiB | 23,706 | 16,284 | 6,471 | 9,522 | 8,867 | 12,067 |
| Front HTTP/1.1 stream 256 KiB | 4,013 | 2,420 | 1,635 | 2,183 | 1,644 | 2,475 |
| Front TLS stream 256 KiB | 2,052 | 2,215 | 1,292 | 1,499 | 1,295 | 1,647 |
| Front Static 4 KiB | 67,778 | 57,934 | 15,796 | 44,706 | 50,665 | 47,116 |
| Front Static 64 KiB | 61,491 | 52,079 | 55,343 | 50,910 | 27,764 | 52,309 |
| Front Static 1 MiB | 14,337 | 10,672 | 9,683 | 10,266 | 15,015 | 14,832 |
| Front Idle TLS, B/conn | 29,980 | 21,273 | 29,985 | 21,294 | 29,986 | 21,279 |
| nginx HTTP/1.1 proxy 4 KiB | 45,502 | 48,536 | 41,264 | 19,266 | 32,342 | 30,471 |
| nginx TLS proxy 4 KiB | 21,762 | 30,904 | 24,549 | 14,758 | 14,404 | 25,099 |
| nginx HTTP/1.1 stream 256 KiB | 2,402 | 2,424 | 2,496 | 2,137 | 2,679 | 2,586 |
| nginx TLS stream 256 KiB | 1,265 | 2,362 | 1,201 | 1,284 | 1,288 | 1,788 |
| nginx Static 4 KiB | 86,660 | 98,551 | 105,860 | 109,354 | 132,624 | 132,369 |
| nginx Static 64 KiB | 67,020 | 66,733 | 97,495 | 77,070 | 68,633 | 96,346 |
| nginx Static 1 MiB | 9,739 | 10,509 | 11,976 | 11,782 | 5,897 | 13,886 |
| nginx Idle TLS, B/conn | 14,821 | 14,820 | 14,820 | 14,833 | 14,820 | 14,834 |
| Caddy HTTP/1.1 proxy 4 KiB | 14,992 | 12,137 | 7,673 | 6,554 | 7,344 | 8,688 |
| Caddy TLS proxy 4 KiB | 8,057 | 9,511 | 6,459 | 5,911 | 7,039 | 5,427 |
| Caddy HTTP/1.1 stream 256 KiB | 2,305 | 2,630 | 1,783 | 2,205 | 2,382 | 2,209 |
| Caddy TLS stream 256 KiB | 2,124 | 2,600 | 1,539 | 1,683 | 1,995 | 1,739 |
| Caddy Static 4 KiB | 28,567 | 31,092 | 13,950 | 16,403 | 13,697 | 20,824 |
| Caddy Static 64 KiB | 18,907 | 23,295 | 17,537 | 18,168 | 7,184 | 19,600 |
| Caddy Static 1 MiB | 6,908 | 6,993 | 3,218 | 3,535 | 2,433 | 3,004 |
| Caddy Idle TLS, B/conn | 37,965 | 36,471 | 36,614 | 38,390 | 37,023 | 35,430 |
| Pingora HTTP/1.1 proxy 4 KiB | 18,720 | 23,392 | 27,585 | 19,477 | 11,071 | 26,482 |
| Pingora TLS proxy 4 KiB | 13,960 | 19,896 | 22,769 | 15,821 | 11,815 | 17,421 |
| Pingora HTTP/1.1 stream 256 KiB | 2,246 | 2,377 | 2,424 | 2,220 | 2,140 | 2,707 |
| Pingora TLS stream 256 KiB | 2,820 | 2,477 | 3,871 | 2,367 | 1,156 | 3,436 |
| Pingora Static 4 KiB | 99,500 | 109,846 | 103,766 | 107,758 | 103,914 | 98,740 |
| Pingora Static 64 KiB | 91,811 | 53,687 | 50,552 | 84,313 | 54,033 | 52,638 |
| Pingora Static 1 MiB | 13,964 | 7,004 | 6,738 | 11,345 | 5,990 | 7,706 |
| Pingora Idle TLS, B/conn | 70,584 | 70,593 | 70,580 | 70,599 | 70,580 | 70,609 |

### Reload and idle clients

| Metric | A2 | B2 | A3 | B3 | A4 | B4 |
|---|---:|---:|---:|---:|---:|---:|
| Front req/s during reload | 30,426 | 24,685 | 14,094 | 14,618 | 15,489 | 17,762 |
| Front completions | 91,292 | 74,067 | 42,289 | 43,887 | 46,475 | 53,298 |
| Front p99, ns | 231,972 | 797,489 | 3,274,238 | 3,187,456 | 2,648,468 | 2,335,415 |
| Front p99.9, ns | 1,031,091 | 2,897,532 | 5,000,576 | 5,269,610 | 4,516,817 | 4,227,635 |
| Front reload drops | 0 | 0 | 0 | 0 | 0 | 0 |
| nginx reload drops | 4 | 7 | 11 | 10 | 11 | 7 |
| Caddy reload drops | 7 | 6 | 6 | 8 | 6 | 6 |
| Pingora reload drops | 0 | 0 | 0 | 0 | 0 | 0 |
| Front base RSS, KiB | 12,412 | 12,376 | 12,368 | 12,444 | 12,384 | 12,148 |
| Front settled RSS, KiB | 305,188 | 220,124 | 305,200 | 220,400 | 305,224 | 219,960 |
| Established TLS clients | 10,000 | 10,000 | 10,000 | 10,000 | 10,000 | 10,000 |
| Front wake p99, ns | 387,244 | 697,468 | 465,125 | 1,589,898 | 1,160,812 | 1,544,546 |
| Connector RSS change, KiB | 292,816 | 207,800 | 292,880 | 208,008 | 292,880 | 207,864 |
| Front service RSS change, KiB | -40 | -52 | -48 | -52 | -40 | -52 |
| One-minute load at start | 0.71 | 1.19 | 1.08 | 1.46 | 1.61 | 1.27 |
| Receipt UTC | 02:38:45 | 02:39:56 | 02:42:04 | 02:43:39 | 02:45:14 | 02:46:36 |
| Aggregate status | failed | failed | failed | failed | failed | failed |

Front uses a separate TLS connector. Each idle test creates 10,000 fresh TLS connections, waits three seconds, checks the established socket count and wakes 1,000 clients with verified 4 KiB requests. The connector opens the Unix origin connection only on application data. The B connector completes the handshake in a short-lived task and waits for readability before allocating the first 8 KiB request buffer. The VM median wake p99 increased from 465,125 to 1,544,546 ns. The process-level RSS split isolates the connector. It cannot separate the individual stack and buffer contributions. The earlier 75,221 B/conn in [Batch 1](pooling.md) used an older kit and host. Only the matched A and B rows here measure the connector change.

### Receipt identifiers

| Baseline run | SHA-256 of runner JSON |
|---|---:|
| A2 | `d605c3a70f9f713ea0569bff5513c1c2aa203358aac84fbcd8e19caf80b24115` |
| B2 | `ccd10b267fda5d1ace8d82746a7adb84b2a5cf3d72b884542f5e3256a9f728d5` |
| A3 | `cc87e7c51ef0f25c3c42e0bb3f72f72cabcfeac3aba57a3da05269aa432a7d16` |
| B3 | `f1df8f498a4e49f04a563808ab9b3bd3b9e6c09e050e8c522902034573a8192e` |
| A4 | `34ba8f30e0c5d9025870d7a7ee0f91dea7e8694de0662fe1456531ed223a287a` |
| B4 | `017dac563bad3c7e16c3a027bd20e3ba5b67a828f69e7046a3de900fc5c0ec57` |

## Single-client 4 KiB proxy cost

The runner starts independent four-second traffic loops for strace, perf stat and perf record. Syscalls include startup, one readiness request and teardown. The perf stat interval is 4.65 seconds. Per-request costs use the completed count from their own run.

| Syscall | A calls | A calls/req | B calls | B calls/req |
|---|---:|---:|---:|---:|
| ppoll | 50,205 | 2.00012 | 2 | 0.00012 |
| sendto | 25,102 | 1.00004 | 17,307 | 1.00006 |
| sendmsg | 25,102 | 1.00004 | 17,307 | 1.00006 |
| recvfrom | 55,390 | 2.20668 | 79,162 | 4.57425 |
| of which recvfrom errors | 5,182 | 0.20645 | 44,544 | 2.57391 |
| epoll_pwait2 | 30,330 | 1.20832 | 28,127 | 1.62527 |
| connect | 1 | 0.00004 | 1 | 0.00006 |
| epoll_ctl | 18 | 0.00072 | 18 | 0.00104 |
| total | 190,312 | 7.58185 | 145,896 | 8.43037 |

| Measure | A | B |
|---|---:|---:|
| Traced requests | 25,101 | 17,306 |
| perf stat requests | 29,509 | 42,482 |
| User cycles | 3,743,762,567 | 4,116,754,251 |
| User instructions | 4,077,212,163 | 5,351,226,876 |
| Task CPU, ms | 2,822.07 | 2,983.03 |
| Context switches | 56,568 | 80,853 |
| perf record requests | 28,347 | 46,283 |
| User cycles/req | 126,868.5 | 96,905.85 |
| User instructions/req | 138,168.43 | 125,964.57 |
| Task CPU, µs/req | 95.63 | 70.22 |
| trace UTC | 02:40:15 | 02:40:33 |
| profile UTC | 02:47:29 | 02:48:11 |

The VM trace traded two readiness checks for one checkout receive. An empty nonblocking socket normally reports EAGAIN. Errors in this row count syscall returns, including would-block, and are a subset of recvfrom. Additional nonblocking receives and event waits brought total calls per traced request up 11.2%. In the separate untraced counter run user cycles per request fell 23.6% and user instructions fell 8.8%.

## Wire checks

A separate `strace -f -yy` of parity isolated Front’s process and the Unix origin socket. The TCP request was a 63-byte `sendto`. Each observed 4 KiB response was one 4,290-byte `sendmsg` with iovecs of 194 and 4,096 bytes in both builds.

| Downstream writes per response, including the head | A | B |
|---|---:|---:|
| HTTP/1.1 proxy 4 KiB | 1 | 1 |
| HTTP/1.1 stream 256 KiB | 37 | 13 |
| Stream 256 KiB to the TLS connector | 35 | 11 |
| Largest streaming payload per write, bytes | 8,192 | 32,768 |

The A streams began with a standalone 196-byte head. B paired that head with 4,096 bytes and later wrote five and six full 32 KiB blocks, respectively. Receive boundaries vary. These counts describe the two observed streams and exclude encryption and client writes.

Both builds served the static 4 KiB case with one `newfstatat`, one `openat2`, one `pread64` and one 4,377-byte socket write. Both used one `sendfile` attempt for the whole 64 KiB object and six attempts for 1 MiB. There was no additional metadata lookup in the candidate. The earlier Batch 1 regression cannot be attributed to an extra stat from these traces.

## Physical host cross-check

The same Front executables also ran on an Intel Core i9-13900. The server and TLS connector used CPU 6. The driver and origin used CPUs 0, 2, 4, 8, 10, 16 and 18. The box was shared. These rates are separate from the VM results. Drivers A and B bound a host-local test CA. Their SHA-256 digests are `8d061e649d540a83120661f2988e36a97d21be6b0b7210588bafc8e94dedfef3` and `281f6fca5d02c31b9c34cc8d1968c8e454388455551cbf0f8d7fcfe0e6f93536`.

### Individual paired runs

| Server and workload | A2 | B2 | A3 | B3 |
|---|---:|---:|---:|---:|
| Front HTTP/1.1 proxy 4 KiB | 46,515 | 37,858 | 38,916 | 28,668 |
| Front TLS proxy 4 KiB | 27,913 | 25,407 | 24,465 | 23,203 |
| Front HTTP/1.1 stream 256 KiB | 3,856 | 2,642 | 3,905 | 3,875 |
| Front TLS stream 256 KiB | 2,878 | 3,610 | 2,457 | 2,672 |
| Front Static 4 KiB | 67,004 | 74,084 | 78,814 | 66,061 |
| Front Static 64 KiB | 63,278 | 63,182 | 69,285 | 59,984 |
| Front Static 1 MiB | 13,846 | 10,049 | 10,749 | 5,665 |
| Front Idle TLS, B/conn | 29,966 | 21,261 | 29,931 | 21,272 |
| nginx HTTP/1.1 proxy 4 KiB | 76,270 | 63,959 | 85,753 | 45,455 |
| nginx TLS proxy 4 KiB | 44,903 | 36,293 | 50,214 | 33,498 |
| nginx HTTP/1.1 stream 256 KiB | 4,575 | 3,472 | 4,097 | 2,929 |
| nginx TLS stream 256 KiB | 2,922 | 2,109 | 2,611 | 1,773 |
| nginx Static 4 KiB | 82,900 | 86,198 | 133,852 | 73,219 |
| nginx Static 64 KiB | 59,189 | 63,698 | 93,714 | 53,921 |
| nginx Static 1 MiB | 9,184 | 5,790 | 12,977 | 6,620 |
| nginx Idle TLS, B/conn | 22,730 | 22,744 | 22,742 | 22,752 |
| Caddy HTTP/1.1 proxy 4 KiB | 27,244 | 23,763 | 20,904 | 12,918 |
| Caddy TLS proxy 4 KiB | 20,676 | 15,700 | 16,225 | 13,710 |
| Caddy HTTP/1.1 stream 256 KiB | 2,450 | 3,079 | 4,072 | 2,646 |
| Caddy TLS stream 256 KiB | 5,163 | 4,133 | 4,444 | 3,269 |
| Caddy Static 4 KiB | 43,719 | 44,704 | 36,465 | 30,527 |
| Caddy Static 64 KiB | 34,484 | 36,095 | 27,495 | 20,841 |
| Caddy Static 1 MiB | 7,126 | 8,017 | 4,269 | 3,972 |
| Caddy Idle TLS, B/conn | 36,550 | 37,346 | 36,236 | 36,875 |
| Pingora HTTP/1.1 proxy 4 KiB | 52,072 | 39,532 | 39,240 | 54,101 |
| Pingora TLS proxy 4 KiB | 34,932 | 31,540 | 24,073 | 38,743 |
| Pingora HTTP/1.1 stream 256 KiB | 3,237 | 3,498 | 3,944 | 4,641 |
| Pingora TLS stream 256 KiB | 2,495 | 4,387 | 1,924 | 4,630 |
| Pingora Static 4 KiB | 143,601 | 126,229 | 93,877 | 127,972 |
| Pingora Static 64 KiB | 44,641 | 63,525 | 47,113 | 87,823 |
| Pingora Static 1 MiB | 6,300 | 6,577 | 10,470 | 11,613 |
| Pingora Idle TLS, B/conn | 70,530 | 70,507 | 70,516 | 70,529 |

### Reload and idle clients

| Metric | A2 | B2 | A3 | B3 |
|---|---:|---:|---:|---:|
| Front req/s during reload | 45,897 | 37,435 | 36,557 | 28,931 |
| Front completions | 137,735 | 112,332 | 109,707 | 86,812 |
| Front p99, ns | 167,094 | 349,473 | 356,841 | 1,133,292 |
| Front p99.9, ns | 376,146 | 3,223,033 | 3,153,285 | 4,134,901 |
| Front reload drops | 0 | 0 | 0 | 0 |
| nginx reload drops | 7 | 11 | 4 | 3 |
| Caddy reload drops | 9 | 8 | 4 | 5 |
| Pingora reload drops | 0 | 0 | 0 | 0 |
| Front base RSS, KiB | 11,968 | 12,024 | 12,044 | 12,208 |
| Front settled RSS, KiB | 304,608 | 219,656 | 304,348 | 219,952 |
| Established TLS clients | 10,000 | 10,000 | 10,000 | 10,000 |
| Front wake p99, ns | 1,279,216 | 1,094,969 | 230,562 | 1,251,245 |
| Connector RSS change, KiB | 292,680 | 207,684 | 292,608 | 207,860 |
| Front service RSS change, KiB | -40 | -52 | -304 | -116 |
| One-minute load at start | 8.6 | 11.07 | 13.93 | 16.43 |
| Receipt UTC | 02:44:28 | 02:45:34 | 02:46:38 | 02:47:46 |
| Aggregate status | failed | failed | failed | failed |

### Receipt identifiers

| Baseline run | SHA-256 of runner JSON |
|---|---:|
| A2 | `6a1d9a4987ae0cc7d132fd48cf6b4ee389a9c3d338f484c74b158ebc11454412` |
| B2 | `4288f1187d32b400471b01c074b69a9ce5f087fa1b39bfed73d7c7fbba307633` |
| A3 | `0981da9132bd4cf22d9a1997783e3c7a43805e43acf301e838b77c6cd66008cc` |
| B3 | `23eb698932797bba8d69da6292d5b64c91f4768bbb301075dfd862c5f879b087` |

### Physical host single-client 4 KiB proxy cost

The runner starts independent four-second traffic loops for strace, perf stat and perf record. Syscalls include startup, one readiness request and teardown. The perf stat interval is 4.65 seconds. Per-request costs use the completed count from their own run.

| Syscall | A calls | A calls/req | B calls | B calls/req |
|---|---:|---:|---:|---:|
| ppoll | 104,635 | 2.00006 | 3 | 0.00005 |
| sendto | 52,317 | 1.00002 | 56,121 | 1.00002 |
| sendmsg | 52,317 | 1.00002 | 56,121 | 1.00002 |
| recvfrom | 105,967 | 2.02552 | 185,855 | 3.31174 |
| of which recvfrom errors | 1,329 | 0.02540 | 73,609 | 1.31164 |
| epoll_pwait2 | 53,670 | 1.02588 | 35,550 | 0.63346 |
| connect | 1 | 0.00002 | 1 | 0.00002 |
| epoll_ctl | 17 | 0.00032 | 18 | 0.00032 |
| total | 373,292 | 7.13533 | 336,552 | 5.99701 |

| Measure | A | B |
|---|---:|---:|
| Traced requests | 52,316 | 56,120 |
| perf stat requests | 77,593 | 76,427 |
| User cycles | 6,945,510,766 | 7,304,277,261 |
| User instructions | 10,648,359,218 | 9,576,135,652 |
| Task CPU, ms | 3,006.11 | 3,131.59 |
| Context switches | 154,340 | 147,040 |
| perf record requests | 70,504 | 95,649 |
| User cycles/req | 89,512.08 | 95,571.95 |
| User instructions/req | 137,233.5 | 125,297.81 |
| Task CPU, µs/req | 38.74 | 40.97 |
| trace UTC | 02:48:05 | 02:49:02 |
| profile UTC | 02:48:44 | 02:49:41 |

The pinned P-core counters show 8.7% fewer instructions per request and 6.8% more user cycles. Total traced syscalls fell 16.0% on this host. Both hosts show the same removal of the readiness probes, with different changes in nonblocking receive and wait counts. Neither the cycle change nor the total syscall change was consistent across hosts.

## Checks

The uncached standard library run selected HTTP, router and pipelining tests and passed 361/361. The Front package passed 29/29 uncached and the native control-socket reload test passed. The wire cases exercise exact payloads around the 8 KiB and 32 KiB boundaries, a larger multi-window response, truncated and malformed bodies, late surplus data, upstream closure and alternating cache directives on a reused connection. Formatting passed in both repositories.
