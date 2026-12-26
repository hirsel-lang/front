# Front edge benchmark

The runner builds test data, starts the origin and one server at a time, verifies responses, drives load, measures Linux process memory and emits a `hirsel-perf-live/v1` receipt. The benchmark code is Hirsel. Run on a quiet Linux test host with a release kit. The runner needs host process execution to manage the servers and profilers.

## Prepare a run

Use an unreserved box with the peer cache at `/home/ops/.cache/hirsel-peers/front-proxy/`. The cache contains nginx 1.28.3 (Ubuntu 1.28.3-2ubuntu1.16), Caddy 2.10.2, the release proxy built against pingora-core and pingora-proxy 0.9.1, the adapter's source and Cargo lock under `source/`, and `versions.json` with SHA-256 digests. The adapter uses a 32-entry upstream pool, an immutable in-memory file map, and an atomic replacement of its policy over a local control socket.

From a scratch copy of Front, prepare a run directory outside the package. Keep it dedicated to this suite. The driver replaces its fixture files, published state, sockets and results. Ports 19441–19444 must be free. Front's readiness port binds both wildcard addresses. Use the same release kit for both builds.

```bash
export HIRSEL_CACHE_DIR=/home/ops/.cache/hirsel HIRSEL_MAX_JOBS=8
HIRSEL=$(readlink -f "$HIRSEL_CACHE_DIR/self-host/hirsel")
front=$PWD
mkdir -p ../run/static ../run/state ../driver
cd ../run
umask 077
cp "$front"/bench/{baseline.hdata,Caddyfile,nginx.conf} .
cp "$(dirname "$HIRSEL")/revision" revision
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -noenc \
  -keyout ca.key -out ca.pem -days 3 -subj /CN=front-bench-ca -addext basicConstraints=critical,CA:TRUE
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -noenc \
  -keyout leaf.key -out leaf.csr -subj /CN=localhost
printf '%s\n' 'subjectAltName=DNS:localhost' 'basicConstraints=CA:FALSE' \
  'extendedKeyUsage=serverAuth' 'keyUsage=digitalSignature' >leaf.ext
openssl x509 -req -in leaf.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
  -out leaf.pem -days 2 -extfile leaf.ext
openssl x509 -in leaf.pem -outform DER -out leaf.der
openssl pkcs8 -topk8 -nocrypt -in leaf.key -outform DER -out leaf.key.der
cp "$front"/bench/{*.hirsel,hirsel.lock} ../driver/
rootsha=$(sha256sum ca.pem | cut -d' ' -f1)
sed "s/0\{64\}/$rootsha/" "$front/bench/hirsel.hdata" >../driver/hirsel.hdata
run=$PWD
cd ..
"$HIRSEL" build driver --release --frozen --output run/front-bench --grant Exec=host
"$HIRSEL" build "$front" --release --frozen --package-store "$front/vendor" \
  --entry hirsel.ai/front@1/main/main --output run/front --set build.root_limit=4294967296 \
  --grant Clock --grant Tasks --grant Process --grant Stdin --grant Stdout --grant Stderr \
  --grant ReadOnlyDir="$run" --grant ReadOnlyDir="$run/static" \
  --grant "Net=UnixRoot tunnel $run;UnixListen tunnel origin.sock;UnixRoot control $run;UnixListen control reload.sock;Listen ::/0 19441-19441;Listen 0.0.0.0/0 19441-19441;Connect 127.0.0.1/32 19442-19442" \
  --dir "$run/state"
cd "$run"
```

If the compiler prints an approval digest for the driver, use the displayed command with that digest for the generated manifest. The grant binds the test CA and loopback ports and permits reading procfs for RSS.

The manifest in the source tree has an all-zero trust pin. The scratch copy binds the generated CA's PEM digest. No private key leaves the run directory.

## Run

Choose an allowed server CPU and leave other physical cores for the generator and upstream. The examples use CPU 0. Raise the descriptor limit in this shell only. The optional last argument is the number of simultaneous idle TLS clients. Choose a value within the local ephemeral port range, available RAM and descriptor cap. One loopback destination with the common 32768–60999 range supports at most 28,232 source ports before accounting for other connections. The runner accepts 1–50,000, defaults to 10,000 for the baseline, and refuses a short count.

```bash
ulimit -Sn 131072
export GOMAXPROCS=1 XDG_CONFIG_HOME=$PWD/cfg XDG_DATA_HOME=$PWD/data
./front-bench parity 0
./front-bench smoke 0
./front-bench baseline 0 10000
./front-bench profile 0
./front-bench trace 0
```

Only `baseline` writes `front-proxy.json`. The isolated answer check (`parity`), short loaded run (`smoke`), stand-alone `idle`, `profile` and `trace` write separate receipts. The last two modes measure proxy traffic outside the baseline. Inspect `PEER-stat`, `perf report --stdio -i PEER-record`, `PEER-trace`, and the saved `*.smaps` snapshots. Preserve the executables until perf symbolization finishes.

## Interpretation

- Public origin traffic uses HTTP/1.1 over a Unix socket on all four servers. Front requires a restricted connector and uses its TCP intake for readiness. Front has no native TLS, H2 or H3 origin listener. For the HTTPS rows a separate Hirsel TLS 1.3 process forwards HTTP/1.1 bytes to Front's origin socket after the first request. The connector runs the handshake in a short-lived task, waits for input before allocating its first HTTP buffer and opens the origin socket only after receiving application data. The other servers terminate TLS directly. The same CA, leaf and client profile are used throughout.
- Each case checks status, media type where relevant, encoding, Content-Range, validators or upstream proof, and a SHA-256 digest before and after the timed loop. Timing uses four persistent closed-loop clients. Each timed request checks status, framing and length. Reload traffic also checks every byte. The per-client upstream connection identifier counts changes including each client's first use. Switching among pooled connections can increase this count.
- The runner prepares all files before starting the servers and leaves their contents unchanged while serving. The asset mount opts into replacement-only publication so large spans can use sendfile. Gzip uses one level-6 sidecar and checks the compressed bytes. Caddy rewrites a matching gzip request to the sidecar because its 2.10.2 precompressed handler forces a synthetic Range and returns 206. A zstd offer checks the identity fallback. Front's asset store supports gzip and Brotli sidecars. It does not negotiate zstd.
- The upstream rejects a surviving X-Discard or a Host other than upstream.test. It streams 256 KiB as 64 writes. All four servers allow up to 32 idle upstream connections. Front clears its pool on each publication. The rate case checks a separate 10-second bucket for two admitted requests followed by a 429, then measures an admitting bucket. Stock Caddy has no limiter.
- Idle runs use new server processes. After TLS handshakes the driver settles for three seconds, checks the established socket count and measures the change in smaps_rollup RSS (status VmRSS when rollup access is denied). It counts the Front connector and service, the nginx worker, or the Caddy or Pingora process. It wakes up to 1,000 spread across the held set with verified 4 KiB GETs. Client memory is excluded.
- During a three-second proxy stream the driver publishes three alternating configurations and verifies each generation on a fresh connection. Front uses its reload socket, nginx uses SIGHUP, Caddy uses its admin API and the Pingora adapter swaps policies while active requests retain the old generation. The driver never retries requests. Drops fail the receipt. Percentiles use nearest ranks on completed requests. The closed-loop results describe this concurrency and include client and scheduler effects.
