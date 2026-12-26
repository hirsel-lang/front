# Rate admission on one persistent connection

On 26 December 2026 the median time per admitted request fell from 841.0 to 814.9 ns (3.1%). The candidate took less time in all six pairs. These measurements cover the rate ledger round trip only.

| Run order | First A, ns | First B, ns | Second B, ns | Second A, ns |
|---|---:|---:|---:|---:|
| ABBA 1 | 861.4 | 809.6 | 809.6 | 841.2 |
| ABBA 2 | 840.2 | 815.2 | 814.5 | 840.7 |
| ABBA 3 | 838.8 | 819.6 | 853.1 | 917.7 |

A was `c186140e333cfc839afcaeac7cac5c2dc24ff7f2`. B was the change accompanying this note. Both used the same shared Hirsel kit `1aad8ea489956a6f92d02c2be7ba558610c3d285` with `--release` on unreserved bazelbox-05, pinned to CPU 24. No run migrated. The last A had 1,025 context switches, versus 4–12 for the other runs. All runs are included.

The scratch entry started one socket with 1,024 client slots and one class, bound the rule once and used a single IPv4 address. A used `share` and B used `session` with a shared rule. Each process warmed up with 10,000 calls, then timed 2,000,000 calls to `front_rate.admit` with `host.mono_ns`. Each call had to return `Admit` with no credit or caller lease. The client bucket used a 1 ns interval and burst 255 to avoid rate limiting. No global bucket or active caps were enabled. The timing excludes connection setup, HTTP, lease release and reload.

`perf stat` counted 8.4% fewer user instructions and 3.7% fewer user cycles at the median across whole processes, including warmup. Separate 799 Hz user-cycle profiles of 1,500,000 timed calls showed ring transfers and locking among the largest costs in both builds.

GDB counted calls to `hirsel_core_channel_new` separately from timing. After the same warmup, running 1 and 1,001 extra admissions gave 10,002 and 11,002 total calls on A, and 7 and 7 on B. B creates the request queue and three channels each for the root and connection handles. Each bound rule now has one shared allocation. The old rule contained only scalar data, so removing its clone does not imply a heap allocation saved.

The `admission_slots_follow_order_and_ownership` law also exercises the caller with zero bytes available. Active credits can still allocate in the ledger.
