# Front

`hirsel.ai/front` is the HTTP Front: one compiled service that owns its public
origin listener, its private readiness listener and a private reload listener
for the life of the process. It serves a policy compiled from a `front_v1.Config`
Hirsel data bundle, and replaces that policy without restarting or rebinding.

## Commands

- `hirsel-front --check-config FILE` compiles `FILE` from the config directory and
  binds it as `--serve` binds its baseline, under the image's own grants, without
  listening. It prints the plan summary, starting with `sha256=<bundle digest>`;
  a refusal is printed as `Front: <reason>`, the reason a reload would give.
- `hirsel-front --serve` serves the epoch last committed in the state directory
  and accepts reloads until SIGTERM. With no commit yet, it starts from
  `baseline.hdata` in the config directory and commits it as epoch 1.
  A deploy that changes the baseline's listeners, sources, intake ceilings, table
  names or rate namespace, or removes a file, the asset root or an upstream the
  committed bundle reads, makes that commit stale: the start serves
  `baseline.hdata` instead and commits it as the next epoch, with nothing to roll
  back to. A committed epoch that is not stale and still fails to build, or a
  `committed.front` this version cannot read, stops the start with exit 65; the
  operator removes `committed.front` to start again from `baseline.hdata`.

## Upstream connections

Front shares idle HTTP/1.1 connections across requests for the same upstream name, authority and port. The pool keeps up to 32 idle connections per upstream, bounded across all upstreams by the launch socket count. Idle connections expire after 30 seconds. Publishing a configuration closes the old idle set and prevents old requests from returning their connections to the new set.

The pool handles bodyless GET, HEAD and OPTIONS requests. Other requests use fresh sockets. A connection is eligible for reuse only after a complete upload, an exact fixed-length or terminated chunked response and a successful downstream write. It checks for buffered surplus, pending data and peer closure. A stale connection can trigger one fresh dial for a bodyless GET, HEAD or OPTIONS before any response byte arrives. Front never replays an upload.

Responses that need the longer relay lifetime, responses delimited by close, HEAD responses and gzip transforms retain the one-exchange relay or transform path. The pooled writer sends the response head together with any fixed-length payload already in the upstream receive window. It decodes later blocks in that same 32 KiB window and waits for each downstream write before refilling it. The pool checks the protocol boundary at completion and attempts one nonblocking receive on checkout to reject delayed bytes or EOF.

## Static file updates

By default, Front copies file spans so a publisher can edit files in place. A publisher that always writes new files and atomically renames them over the old files can set `replaced_only: Some(true)` on its `AssetMount`. This promise includes encoded sidecars. It lets the HTTP writer send large spans directly from the file's pages. Never truncate or overwrite a published file on such a mount, even after the send returns. Reload to index the new files and their validators.

## Proxy deadlines

Each intake accepts three optional, positive millisecond limits in `Limits`.
For example, `write_ms: Some(1500)` sets the write progress timeout for
upstream uploads and downstream replies. It defaults to `handler_ms`.
`proxy_idle_ms` limits each upstream response read and defaults to 5000.
`proxy_lease_ms` limits the relay lifetime from request head completion and
defaults to the standard stream lease of 300000.

The route's `deadline_ms` covers the upstream exchange and the relayed reply
together. Progress renews idle timers only. The earlier of the route deadline
and the intake lease ends the relay. If the response has started, Front closes
the connection without completing the body or sending a second status.

## Compression

A proxy route with a `transform` gzips a reply only when its config declares
`secrecy: Some(SecretFree)`: the origin's statement, through its trusted
config, that the route's bodies hold no secret. Without it the route never
encodes (BREACH default deny), and no request or response field can declare it.
The decision is `std.http1.dynamic_coding` (spec rule HTTP-19), read from the
origin's head before the route's cache policy rewrites it. Origin
`no-transform`, `private`, `no-store`, `Set-Cookie` or a Vary on `Cookie`,
`Authorization` or `*` still veto it. A cache policy never relaxes an origin
`private` or `no-store`, and carries an origin `no-transform`. A reply that
finds no free read slot relays the identity body with `Vary: Accept-Encoding`.

## Test

From the repository root, use an installed Hirsel toolchain. The lockfile and
vendored assets package let both commands run offline. The native test needs
Linux and a writable output directory.

```sh
hirsel test . --all --frozen --package-store vendor --grant Clock --grant Tasks --grant Fs --grant Net --rerun --test-timeout 300
python3 tests/native_reload.py "$(command -v hirsel)" "$(mktemp -d)/hirsel-front"
```

Hirsel's own CI tests a pinned revision of the compiled service under SIGHUP, in
[`tools/tests/front_gate.py`](https://github.com/hirsel-lang/hirsel/blob/main/tools/tests/front_gate.py).

## Benchmark

The [edge benchmark](bench/README.md) compares Front, nginx, Caddy and Pingora
on the same HTTP/1.1 origin, then measures idle TLS and live policy changes.
The Hirsel driver checks response parity and writes a JSON comparison. See the [paired relay measurements](bench/batch2.md).

## Build

Build the direct entry with the grants it seals. `reload_wake` must be a Stdin
grant, and `Net` must include `UnixListen control reload.sock`:

```sh
hirsel build . --frozen --package-store vendor --entry hirsel.ai/front@1/main/main \
  --output /opt/front/hirsel-front --set build.root_limit=1342177280 \
  --grant Clock --grant Tasks --grant Process --grant Stdin --grant Stdout --grant Stderr \
  --grant ReadOnlyDir=/etc/front/config --grant ReadOnlyDir=/srv/front/assets \
  --grant 'Net=UnixRoot tunnel /run/front/tunnel;UnixListen tunnel origin.sock;UnixRoot control /run/front/control;UnixListen control reload.sock;Listen ::/0 9090-9090;Listen 0.0.0.0/0 9090-9090;Connect 127.0.0.1/32 8080-8080' \
  --dir /var/lib/front
```

`build.root_limit` must cover what the config can hold at once, which is reserved
at start: mostly `sockets` times `handler_bytes` of each intake. The value above
(1.25 GiB) fits `fixtures/registry.hdata`, whose public intake reserves 256 times
4 MiB. The package's own default, 128 MiB, stops that config at start with
`Capacity(requested: 1093660936, ...)`.

Only this entry, built standalone for Linux with those grants, gets the reload
wake. It blocks SIGHUP before its workers start and reads it from a signalfd as
its standard input. Any other image keeps the default SIGHUP disposition.

## systemd unit

Run the image directly, so the service manager signals the compiled service as
`MainPID`. Do not wrap it in `hirsel run` or a launcher.

```ini
[Service]
ExecStart=/opt/front/hirsel-front --serve
ExecReload=/bin/kill -HUP $MAINPID
KillSignal=SIGTERM
WorkingDirectory=/var/lib/front
StandardInput=null
UMask=0077
```

`systemctl reload front` is the public reload switch. The private control
socket `reload.sock` is the only other trigger: each connection asks for one
attempt and receives `ok <epoch>` or `error <reason>`. SIGTERM stops accepting
reloads, drains admitted exchanges within the stop deadline and exits through
`Process`.

## Reload

A reload is a wake, not a message. The signal carries no policy and no path.
Before sending it, the operator writes the bundle as
`bundle-<sha256>.hdata` into the state directory, then atomically replaces
`reload.json` in that directory:

```json
{"expected": "2", "digest": "<sha256 of the bundle>", "rollback": false}
```

`{"expected": "<epoch>", "digest": "", "rollback": true}` asks for the previous
committed bundle instead.

Each wake runs one attempt. The attempt validates first and publishes after:

1. It reads the newest `reload.json`. `expected` must equal the committed epoch.
2. It checks the bundle bytes against `digest` and compiles them.
3. It binds the new policy against the grants the image was built with, keeping
   the same listeners. A bundle that moves or reshapes a listener, or names a
   directory or endpoint outside those grants, is refused.
4. It commits the bundle as epoch `expected + 1` by atomically replacing
   `committed.front`, and then publishes it to new requests.

A stale epoch, a digest mismatch, invalid Hirsel data, a changed listener or a refused
grant consumes the wake and changes nothing: the committed record and the served
policy stay as they were, and the service keeps running. On the signal path the
refusal is written to stderr as `error <reason>`; a success is silent. The next
valid wake still publishes. An attempt is also refused this way while an
admitted request still holds the generation before the active one.

Requests admitted before publication finish on the generation that admitted
them. The process, its PID, its listener file descriptors and its socket inodes
do not change.

Wakes coalesce. A HUP sent while an attempt runs stays pending and drives
exactly one further attempt, which reads whatever `reload.json` holds then.
Several HUPs sent while one is pending still give one further attempt. Send one
HUP per manifest you need applied, and read the committed epoch, not the
number of signals, to learn what was published.
