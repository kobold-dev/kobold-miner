# kobold-miner — all options

Every command-line option of `km`, what it is for, and its default. `km --help` prints the same list.
Back to the [README](README.md).

Options that take a value per GPU accept one value for every card (`--tstop 80`) or `id,value` pairs
(`--tstop 0,80,2,75`), where `id` is the card number from `km -d LIST`.

### General

| Option | What it is for | Default / example |
|---|---|---|
| `-a`, `--algo` | The algorithm to mine: `pearlhash`, `kawpow`, `poseidon2b`, `qpow`, `randomx`, or an alias (`prl`, `rvn`, `noid`, `qtc`, `xmr`, `zeph`) | required |
| `-d`, `--devices` | Which GPUs to use; `-d LIST` prints the cards the miner sees and exits | all GPUs; `-d 0,2` |
| `--bench N` | Measure the hashrate for N seconds without a pool, then exit | `--bench 60 -a pearlhash` |
| `--list-algos` | Print the algorithms this build mines and exit | |
| `-V`, `--version` | Print the version and exit | |
| `-h`, `--help` | Print every option and exit | |
| `--log-file FILE` | Also write the console output to a file (appends) | off |
| `--report-interval S` | How often the hashrate table is printed, in seconds | 10 |
| `-m`, `--no-color` | Plain console output without colours | colours on |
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
| `--tls auto\|on\|off` | TLS for an address without a scheme | `auto` |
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
| `--eff-tune PCT` | Find the best hash per watt while mining: the miner locks the core at the clock it runs and lowers its voltage step by step while its hashrate stays within PCT %, every hit it finds passes a CPU re-check and no share is rejected (10-15 minutes), keeps a safety margin below the first step that fails and prints the `--lock-cclock` / `--cclock-offset` to pin. Afterwards one hit in 8 is re-checked (Pearl, QPoW, NOID, kawpow: every hit) and the offset steps back on any failure. NEB, Pearl, QPoW, NOID (poseidon2b) and kawpow (other algorithms stop with the reason) | off; `--eff-tune 1` |
| `--eff-tune-cap PCT` | The same probe for a card that mines at its power limit: the core clock is left free, so the watts a lower voltage frees become a higher clock at the same power -- more hashrate, not only more hash per watt. On Pearl with a kernel that reads almost no memory (RTX 30-series) it first lowers the memory clock and keeps it only if the hashrate holds. Every hit found during the probe and afterwards passes a CPU re-check; only real shares are submitted. An algorithm that reads its data from memory (kawpow's DAG) keeps the memory at stock and takes a higher core offset only where the hashrate rises with it. Prints the `--cclock-offset` (and `--lock-mclock`) to pin. Not together with `--eff-tune` on one GPU. NEB, Pearl, QPoW, NOID (poseidon2b) and kawpow | off; `--eff-tune-cap 3` |
| `--eff-tune-max MHz` | How far above the starting offset `--eff-tune` may go. Higher can find more and **may hang the card**: a hang or a GPU fault ends the run (the card is put back), and the next run stays below that offset | 150 on RTX 30-series class cards (cc 8.6, probed); 75 on others until one is probed |
| `--gpu-restore` | Put back the clocks, offsets and power limit that an earlier miner run left changed (when it was killed hard) and exit | |
| `--mem-tweak 1\|2` | GDDR5X memory timings for GTX 1080 / 1080 Ti / Titan Xp, Linux only (needs the kernel booted with `iomem=relaxed`); `1` safe, `2` fast; helps Ravencoin. The timings stay applied after the miner exits (until a driver reload or a reboot) | off |

Clocks, offsets and power limits changed by these options are recorded before the change and restored when the miner exits -- also after a second Ctrl+C, a crash, a GPU fault or a watchdog exit; after a hard kill (`kill -9`, power loss) run `--gpu-restore`. `--cclock-offset`, `--mclock-offset`, `--eff-tune` and `--eff-tune-cap` stop the miner with the reason when they cannot be applied (no admin / root, not offered by the driver); `--power-limit`, `--lock-cclock` and `--lock-mclock` warn and keep mining, as before. The offsets, `--eff-tune` and `--eff-tune-cap` are tested on Linux; on Windows the driver reads the offsets, setting them is not yet verified.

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
