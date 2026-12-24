# kobold-miner — all options

Every command-line option of `km`, what it is for, and its default. `km --help` prints the same list.
Back to the [README](README.md).

Options that take a value per GPU accept one value for every card (`--tstop 80`) or `id,value` pairs
(`--tstop 0,80,2,75`), where `id` is the card number from `km -d LIST`.

### General

| Option | What it is for | Default / example |
|---|---|---|
| `-a`, `--algo` | The algorithm to mine: `pearlhash`, `kawpow`, `nebhash`, `poseidon2b`, `qpow`, `randomx`, or an alias (`prl`, `rvn`, `neb`, `noid`, `qtc`, `xmr`, `zeph`); `--list-algos` prints them | required |
| `-d`, `--devices` | Which GPUs to use; `-d LIST` prints the cards the miner sees and exits | all GPUs; `-d 0,2` |
| `--bench N` | Measure the hashrate for N seconds without a pool, then exit | 30; `--bench 60 -a pearlhash` |
| `--list-algos` | Print the algorithms this build mines and exit | |
| `-V`, `--version` | Print the version and exit | |
| `-h`, `--help` | Print every option and exit | |
| `--log-file FILE` | Also write the console output to a file (appends) | off |
| `--log-file-max MB` | The `--log-file` size cap: past it the file becomes `<name>.1` (the previous `.1` is replaced) and a fresh one starts, so at most about twice the cap stays on disk; `0` = no cap | 50 |
| `--no-update-check` | Do not check for a newer release. The check is one HTTPS request for the latest release's version to api.github.com, 0-60 min after start and then every 24 h, sending only `kobold-miner/<version>` as its User-Agent; it only reports (one log line, a mark on the dashboard, the API's `update` field) and never downloads or replaces the miner | check on |
| `--report-interval S` | How often the hashrate table is printed, in seconds | 10 |
| `-m`, `--no-color` | Plain console output without colours | colours on |
| `--no-tui` | Keep the plain scrolling console instead of the live dashboard. A pipe, a file, HiveOS and `--bench` always get the plain console | dashboard on an interactive console |
| `--tui` | Show the live dashboard even where the console was not detected as interactive -- e.g. `docker run -t`, whose image passes `--no-tui` by default. The last of `--tui` / `--no-tui` wins | off |
| `--tui-glyphs full\|basic` | The dashboard's glyph set: `full` (braille trends, rounded frames) for Windows Terminal and any modern terminal, `basic` for the classic Windows console | detected from the console |
| `-v`, `--protocol-dump` | Print every message exchanged with the pool, for debugging a pool problem | off |
| `--trace`, `--debug` | Very detailed diagnostic log, for a bug report | off |
| `--grant-lockpages` | Windows: give your account the right to use large memory pages (RandomX runs faster with them), then exit; needs admin and a log-off | |

### Pool

| Option | What it is for | Default / example |
|---|---|---|
| `-o`, `-P`, `--pool`, `--url` | The pool address; repeat it, or list several comma-separated, for failover in order | `-o prl.2miners.com:1818` |
| `-u`, `--user` | Your wallet address (the pool login) | `-u YOUR_WALLET` |
| `-w`, `--worker` | The rig name shown on the pool's dashboard | `-w rig0` |
| `-p`, `--pass` | The pool password; most pools ignore it | `x` |

A pool address may start with `stratum+ssl://` (always TLS), `stratum+tcp://` (never TLS) or nothing
(TLS is tried first, plain TCP if the pool does not speak it). The login can also go into the address:
`-o stratum+tcp://WALLET.rig0@prl.2miners.com:1818`.

### Connection

| Option | What it is for | Default / example |
|---|---|---|
| `--tls`, `--ssl` `auto\|on\|off` | TLS for an address without a scheme: `auto` tries TLS first and falls back to plain TCP, `on` always TLS, `off` never | `auto` |
| `--strict-ssl` | Refuse a TLS pool whose certificate is not signed by a trusted authority | off: such a pool is used, with a warning |
| `--no-strict-ssl` | Do not check the pool's certificate at all | off |
| `--tls-fingerprint HEX` | Connect only to a pool with exactly this certificate (its SHA-256, 64 hex digits) — for a pool with a self-signed certificate | off |
| `--no-sni` | Do not send the server name in the TLS handshake (for a pool behind an odd proxy) | off |
| `--dns-over-https on\|off\|strict` | How the pool's name is turned into an address: `on` = DNS over HTTPS first, then the normal resolver; `off` = the normal resolver only; `strict` = never a plaintext DNS query (for a network that tampers with DNS) | `on` |
| `--doh-url URL` | Your own DNS over HTTPS server(s) instead of 1.1.1.1 and 8.8.8.8; repeat for several | `--doh-url https://dns.quad9.net/dns-query` |
| `--proxy URL` | Send every connection (your pool, the dev fee, DNS over HTTPS) through a SOCKS5 proxy, `socks5://[user:pass@]host:port`. Nothing goes around it: if the proxy is down, the miner waits for it | `--proxy socks5://10.0.0.5:1080` |
| `--proxy-user NAME` | The proxy's user name, instead of writing it into `--proxy` | `--proxy-user rig7` |
| `--proxy-pass-file FILE` | Read the proxy's password from the first line of FILE, so it is not visible in the process list | `--proxy-pass-file /etc/km-proxy.pass` |
| `--proxy-dns remote\|local` | `remote`: the proxy looks up pool names, so no DNS query leaves this machine; `local`: look them up here, connect by address | `remote` |
| `-4`, `--inet4-only` / `-6`, `--inet6-only` | Connect over IPv4 only / IPv6 only | both |
| `--prefer-family IPv4\|IPv6\|none` | Which address family is tried first when the pool has both | `IPv4` |
| `--reconnect-delay MS` | Pause before reconnecting after a dropped or failed connection, in milliseconds | 5000 |
| `--submit-timeout S` | Reconnect if the pool has not answered a share for this long | 30 |
| `--keepalive-timeout S` | Reconnect if the pool has sent nothing at all for this long | 30 |
| `--keepalive-interval S` | How often the system checks that the connection is still alive | 15 |
| `--job-timeout S` | Reconnect if the pool has sent no new job for this long | off |
| `--max-no-share-sent S` | Reconnect if no share has been accepted for this long | off |
| `--max-no-submit-responses N` | Reconnect after N shares in a row got no answer | 8 |
| `--enable-restart-on-rejected` | Reconnect after a run of rejected shares (see the next option) | off |
| `--max-rejected-shares N` | How many rejects in a row trigger that reconnect | 15 |

### GPU

| Option | What it is for | Default / example |
|---|---|---|
| `--tstop C` | Pause a GPU when its core reaches this temperature | off; `--tstop 80` |
| `--tstart C` | Resume it when it has cooled to this temperature | `tstop − 5` |
| `--mtstop C` / `--mtstart C` | The same for the memory temperature | off |
| `--schedule HH:MM-HH:MM` | Mine only inside these time windows; outside them the GPU pauses and stays connected to the pool. Several windows with `/`, past midnight allowed, per GPU with `id,windows` | `--schedule 08:00-20:00/22:00-06:00` |
| `--timezone ±HH:MM` | The clock `--schedule` reads | the system's local time |
| `--watchdog off\|notify\|restart-gpu\|exit` | What to do when a GPU stops producing hashes: only warn, restart that GPU inside the miner, or exit so the launcher / HiveOS restarts the miner | `off` |
| `--watchdog-timeout S` | How long a GPU may stall before the watchdog acts | 60 |
| `--cpu-verify on\|off` | Re-check every share the GPU finds on the CPU before sending it. Turn it on when overclocking or undervolting: a GPU that computes wrong is caught at once (logged as a dropped share) instead of sending invalid shares to the pool. Costs some CPU time and share latency | `off` |

### GPU tuning (needs admin / root)

| Option | What it is for | Default / example |
|---|---|---|
| `--power-limit W` | Set the GPU power limit in watts | unchanged; `--power-limit 220` |
| `--lock-cclock MHz` | Lock the GPU core clock | unchanged |
| `--lock-mclock MHz` | Lock the GPU memory clock | unchanged |
| `--cclock-offset MHz` | GPU core clock offset (P0). Together with `--lock-cclock`, a positive offset is the same clock at a lower voltage -- an undervolt | unchanged; `--lock-cclock 1500 --cclock-offset 150` |
| `--mclock-offset MHz` | GPU memory clock offset (P0) | unchanged; `--mclock-offset 1000` |
| `--auto-uv eco\|hash` | Tune each card's clocks while it mines. `eco` = the most hash per watt: on a card at its power limit (the usual mining case) the miner lowers the power limit step by step while the hashrate stays within `--auto-uv-tol` of the card as found, locks the memory at 810 MHz where the kernel reads almost no memory, then raises the core offset at that limit; on a card below its limit it locks the core at the clock it runs and lowers its voltage step by step. `hash` = the most hashrate at the card's power limit: the clock stays free, so the watts a lower voltage frees become a higher clock at the same power (on Pearl with a kernel that reads almost no memory, RTX 30-series, it first lowers the memory clock and keeps it only if the hashrate holds; an algorithm that reads its data from memory, kawpow's DAG, keeps the memory at stock). A step holds only while every hit passes a CPU re-check, no share is rejected and the hashrate stays within `--auto-uv-tol`; a hashrate counter that stops moving is a failed step at once. The step in flight is written to disk before it is applied (by the card's UUID, in a place that survives a reboot), so a card that hangs or drops off the bus is never tried there again; the next run keeps a margin below it. 10-15 minutes a card; prints the setting to pin. Afterwards the miner keeps re-checking about one hit a second and steps back on any failure. `eco`, `hash` or `off`, or `id,mode` pairs. NEB, Pearl, QPoW, NOID (poseidon2b) and kawpow (other algorithms stop with the reason) | off; `--auto-uv hash` |
| `--auto-uv-tol PCT` | `eco`: the hashrate it may give up for hash per watt; `hash`: what a step may lose before it counts as failed | 10 for `eco` (2 on a card below its power limit), 3 for `hash` |
| `--auto-uv-max MHz` | How far above the starting offset `--auto-uv` may go. Higher can find more and **may hang the card**: a hang or a GPU fault ends the run (the card is put back), and the next run stays below that offset | 150 on RTX 30-series class cards (cc 8.6, probed); 75 on others until one is probed |
| `--auto-uv-reset` | Forget the edges `--auto-uv` recorded for these cards (after a repaste, a new cooler or a driver update) and tune again | |
| `--no-oc-restore` | Do not put back the point an earlier `--auto-uv` run kept. By default the miner re-applies it at start when the driver, algorithm and power limit match the ones it was found under, checks it with one window and the CPU re-check, then mines; a point that no longer holds puts the card back as it was and is forgotten (run `--auto-uv` again). Clocks set by hand this run (`--power-limit`, the offsets, the locks, `--oc-config`) skip the restore | restore on |
| `--fan PCT` | A fixed fan percent; the fans go back to the driver on every exit | unchanged (the driver's curve) |
| `--fan-curve T:P,...` | The miner's own fan curve, temperature:percent points, linear between them (`50:40,70:70,80:100`, or per GPU `0=50:40,80:100;2=...`); never below the card's minimum, 100 above its slowdown temperature, 2 C of hysteresis on the way down | |
| `--fan-target quiet\|balanced\|max\|C[/M]` | Hold each card at a temperature: every 10 s the fans step 3 % (10 % when 5 C over) to keep the core -- and the memory, where the card reports it -- at its target, and hold within 2 C under it. `quiet` = core 72 C, memory 100 C, fans 30..80 %, 0 rpm where the card allows it; `balanced` = 65 / 94, 30..100 %; `max` = 58 / 88, 50..100 %; a core C, or C/M. 100 % above the card's slowdown temperature. `id,value` pairs per GPU | |
| `--fan-min PCT` / `--fan-max PCT` | The fan range `--fan-target` may use (a profile's own by default) | |
| `--oc-config FILE` | Per-card settings from a JSON file keyed by the card's UUID (the bus id as a fallback): `power_w`, `cclock_offset`, `mclock_offset`, `lock_cclock`, `lock_mclock`, `fan`, `fan_curve`. A value on the command line wins over the file; the dashboard's overclock screen (`O`) saves to it | off |
| `--gpu-restore` | Put back the clocks, offsets and power limit that an earlier miner run left changed (when it was killed hard) and exit | |
| `--mem-tweak 1\|2` | GDDR5X memory timings for GTX 1080 / 1080 Ti / Titan Xp, Linux only (needs the kernel booted with `iomem=relaxed`); `1` safe, `2` fast; helps Ravencoin. The timings stay applied after the miner exits (until a driver reload or a reboot) | off |

Clocks, offsets and power limits changed by these options are recorded before the change and restored when the miner exits -- also after a second Ctrl+C, a crash, a GPU fault or a watchdog exit; after a hard kill (`kill -9`, power loss) run `--gpu-restore`. Without admin / root the driver refuses every setting: the miner says so once per card ("overclock needs Administrator") and mines on at stock, with nothing to restore; already running as root in a container or on a rented host that withholds the right, it says that instead. `--cclock-offset`, `--mclock-offset` and `--auto-uv` otherwise stop the miner with the reason when they cannot be applied (not offered by the driver); `--power-limit`, `--lock-cclock` and `--lock-mclock` warn and keep mining, as before. The offsets and `--auto-uv` are tested on Linux; on Windows the driver reads the offsets, setting them is not yet verified. The 1.1.1 names `--eff-tune PCT` (= `--auto-uv eco` with that tolerance), `--eff-tune-cap PCT` (= `--auto-uv hash`) and `--eff-tune-max` (= `--auto-uv-max`) still work.

### Monero on the CPU (RandomX)

| Option | What it is for | Default / example |
|---|---|---|
| `--xmr-pool HOST:PORT` | Also mine Monero on the CPU while the GPUs mine another coin, at this pool | off; `--xmr-pool pool.supportxmr.com:9000` |
| `--xmr-user`, `--xmr-wallet` | Your Monero address for that | |
| `--xmr-pass` | That pool's password | `x` |
| `--cpu-threads N` | How many CPU threads mine RandomX (lower it to keep the PC usable) | all logical cores |
| `--cpu-priority 1-5` | Priority of the mining threads, 1 = idle … 5 = highest | 4 |
| `--cpu-no-affinity` | Do not pin each thread to its own core | pinned |
| `--cpu-no-large-pages` | Do not use large memory pages | used when available |
| `--cpu-1gb-pages` | Try 1 GB pages for the dataset (needs large pages and a free 1 GB chunk of memory) | off |
| `--cpu-no-numa` | One shared dataset on a multi-socket server (by default each socket gets its own copy, which is faster) | per socket |

### Stats API

| Option | What it is for | Default / example |
|---|---|---|
| `--enable-api` | Serve the miner's stats on `127.0.0.1:4068`: JSON over HTTP (`GET /`) and CCMiner-compatible telnet (`summary`, `threads`, `pool`) on the same port | off |
| `-b`, `--api-bind IP:PORT` | Serve them on another address (turns the API on) | `-b 0.0.0.0:4068` |
| `-J`, `--json-response` | Telnet answers in JSON instead of CCMiner text | off |
| `--api-key SECRET` | Close the API: every HTTP request except `GET /health` needs `X-API-Key: SECRET` or `Authorization: Bearer SECRET` (else `401`), and telnet is refused | `--api-key 8f3c…` |
