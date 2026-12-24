# kobold-miner

[![release](https://img.shields.io/github/v/release/kobold-dev/kobold-miner?label=release)](https://github.com/kobold-dev/kobold-miner/releases/latest)
[![site](https://img.shields.io/badge/site-kobold--miner.dev-7c5cff)](https://kobold-miner.dev/)
[![HiveOS](https://img.shields.io/badge/HiveOS-supported-f5a623)](https://github.com/kobold-dev/kobold-miner#-get-mining)
[![bitcointalk](https://img.shields.io/badge/bitcointalk-ANN-f7931a?logo=bitcoin&logoColor=white)](https://bitcointalk.org/index.php?topic=5599870.0)
[![Announcements](https://img.shields.io/badge/Announcements-Telegram-26A5E4?logo=telegram&logoColor=white)](https://t.me/kobold_updates)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/KZpkP2UFyf)
[![X](https://img.shields.io/badge/X-@kobold__miner-000000?logo=x&logoColor=white)](https://x.com/kobold_miner)
[![license](https://img.shields.io/badge/license-proprietary-lightgrey)](https://github.com/kobold-dev/kobold-miner/blob/main/LICENSE)

<img src="https://github.com/kobold-dev/kobold-miner/raw/main/logo.png" width="128" alt="kobold-miner — NVIDIA GPU miner for Pearl (PRL), Ravencoin (RVN, KawPow), Parano1d (NOID), Quantus (QTC) and Neural Engine Byte (NEB), and x86 CPU miner for Monero (XMR) and Zephyr (ZEPH), RandomX">

A no-frills **multi-algorithm** miner for NVIDIA GPUs and x86 CPUs, with GPU kernels
written for each generation from Pascal (GTX 10xx) to Blackwell (RTX 50xx, B200 / B300).

Supported algorithms:

| Algorithm      | Coin                        | Device |
|----------------|-----------------------------|--------|
| **pearlhash**  | Pearl (PRL)                 | GPU    |
| **kawpow**     | Ravencoin (RVN)             | GPU    |
| **poseidon2b** | Parano1d (NOID)             | GPU    |
| **qpow**       | Quantus (QTC)               | GPU    |
| **nebhash**    | Neural Engine Byte (NEB)    | GPU    |
| **randomx**    | Monero (XMR), Zephyr (ZEPH) | CPU    |

A GPU algorithm and RandomX can run together in the same process.

Official builds for Windows, Linux and HiveOS, every binary GPG-signed.

**[⬇ Grab the latest release](https://github.com/kobold-dev/kobold-miner/releases)** &nbsp;|&nbsp; [All options explained](OPTIONS.md) &nbsp;|&nbsp; [kobold-miner.dev](https://kobold-miner.dev/)

## 💸 Dev fee

| Algorithm                          | Dev fee |
|------------------------------------|---------|
| pearlhash — Pearl (PRL)            | 1%      |
| kawpow — Ravencoin (RVN)           | 0.85%   |
| poseidon2b — Parano1d (NOID)       | 1%      |
| qpow — Quantus (QTC)               | 1%      |
| nebhash — Neural Engine Byte (NEB) | 1%      |
| randomx — Monero (XMR) / Zephyr    | 1%      |

The fee is per-algorithm and is shown when the miner starts (e.g.
`Dev fee 1.00% enabled for pearlhash`). It is taken transparently while mining and keeps
development going.

## 🧩 Features

- **Multi-algorithm engine.** One code base drives every algorithm: Pearl, Ravencoin,
  Parano1d, Quantus and NEB on the GPU, Monero / Zephyr (RandomX) on the CPU.
- **Single self-contained binary.** The GPU kernels for every architecture are
  embedded and the right one is selected at launch — no CUDA install, no DLLs, no
  config files, just the driver.
- **Kernels per GPU generation.** Pascal, Volta, Turing, Ampere (RTX 30xx / RTX A, A100), Ada,
  Hopper and Blackwell (RTX 50xx / RTX PRO, B200, B300) each get code of their own.
- **GPU + CPU at once.** Mine a GPU coin and RandomX on the idle CPU cores in the same
  process, each with its own pool.
- **Resilient networking.** TLS auto-detected, several pools with ordered failover,
  automatic reconnect. Pool names are looked up over DNS over HTTPS first; `--dns-over-https strict`
  never sends a plaintext DNS query, and `--doh-url` picks your own DoH server.
- **Mining schedule.** `--schedule 08:00-20:00` (several windows with `/`, per GPU with
  `id,windows`) mines only inside the windows; outside them the GPU pauses and the pool
  connection stays. `--timezone +03:00` sets the clock it reads.
- **Liveness checks.** Reconnect when the pool goes quiet or rejects in a row
  (`--submit-timeout`, 30 s by default, `--job-timeout`, `--max-no-share-sent`,
  `--enable-restart-on-rejected`), and a GPU
  stall watchdog that reports, restarts the GPU or exits (`--watchdog`). The
  launchers relaunch the miner if it exits on an error; a stop you asked for (Q Q,
  Ctrl+C) stays stopped.
- **Hardware safety & tuning.** Core- and memory-temperature cutoffs (`--tstop`,
  `--mtstop`), core / memory clock locks, power limit, and a GDDR5X memory-timing
  tweak for GTX 1080 / 1080 Ti / Titan Xp on Linux (`--mem-tweak`).
- **RandomX done right.** AVX2 / AVX-512 paths, huge-page support, and automatic
  thread sizing that respects cgroup CPU quotas — correct on shared/rented boxes,
  not just bare metal.
- **Monitoring built in.** Local JSON + CCMiner-compatible telnet stats API, and a
  `--bench` mode that needs no pool.
- **Signed, private.** Every build is GPG-signed; no telemetry, no data collection.

## 🖥 Dashboard

| | |
|---|---|
| <img src="https://github.com/kobold-dev/kobold-miner/raw/main/screen-dashboard.png" width="420" alt="kobold-miner dashboard: every card's hashrate, shares, power, temperature and overclock, with the log below"> | <img src="https://github.com/kobold-dev/kobold-miner/raw/main/screen-autotune.png" width="420" alt="kobold-miner overclock screen: per-card controls, live charts and the auto-tune steps"> |
| The dashboard: every card at a glance, the log below | Overclock screen (`O`) with auto-tune (`U`) |
| <img src="https://github.com/kobold-dev/kobold-miner/raw/main/screen-card.png" width="420" alt="kobold-miner card page: hashrate, power and temperature charts, shares and events"> | <img src="https://github.com/kobold-dev/kobold-miner/raw/main/screen-fans.png" width="420" alt="kobold-miner fan curve editor on the overclock screen"> |
| A card's page: charts, shares, events | Fan curve, drawn with the mouse |

## 🎮 Hardware

NVIDIA GPUs from Pascal (GeForce GTX 10xx, compute 6.1) to Blackwell (GeForce RTX 50xx, RTX PRO,
B200, B300), for every GPU algorithm.

- **OS:** Windows 10 or 11 (64-bit, any build from 1809 on, updates not required; nothing else to install -- no Visual
  C++ runtime), or Linux x86-64 with glibc 2.27+ (Ubuntu 18.04 and newer, HiveOS).
- **Driver:** a CUDA 12 driver or newer. Tested on r535 and later; r525–r530 are supported through CUDA
  minor-version compatibility but untested. Blackwell needs the first driver that knows it: r570+ for
  RTX 50 / RTX PRO / B200, r575+ for B300. A CUDA 13 driver works too (on Pascal and Volta, r580 is the
  last branch).
- **Ravencoin (KawPow)** needs room for the DAG: from RVN epoch 615 it no longer fits a 6 GB card,
  in any miner.

CPU side (Monero / Zephyr): any x86-64 CPU; AVX2 / AVX-512 are used when present.
Builds ship for **Windows x64** and **Linux x64**.

## 📊 Performance

| Algorithm | Coin | Device | Unit |
|-----------|------|--------|------|
| pearlhash | Pearl (PRL) | GPU | TH/s |
| kawpow | Ravencoin (RVN) | GPU | MH/s |
| poseidon2b | Parano1d (NOID) | GPU | MH/s |
| qpow | Quantus (QTC) | GPU | MH/s |
| randomx | Monero (XMR), Zephyr (ZEPH) | CPU | kH/s |

Every number below is kobold-miner's own rate, measured live against a mining pool at **stock clocks
(no overclock)**, with the pool accepting its shares. Most cards were rented: each ran at its host's
power limit, which is sometimes below the card's default. One row per card, latest measurement;
`—` = not measured yet, `~` = a reading from a run that was cut short.

### GPU

<!-- PERF-TABLE:BEGIN -->

| GPU | **Power**<br><sub>W</sub> | **PRL**<br><sub>TH/s</sub> | **RVN**<br><sub>MH/s</sub> | **NOID**<br><sub>MH/s</sub> | **QTC**<br><sub>MH/s</sub> | **NEB**<br><sub>MH/s</sub> |
|:----|-------:|-------:|-------:|-------:|-------:|-------:|
| **Blackwell — GeForce RTX 50xx / RTX PRO** | | | | | | |
| RTX PRO 6000 WS 96G | 600 | 488 | 103 | 291 | 2082 | 371 |
| RTX 5090 32G | 575 | 451 | 105 | 283 | 1933 | 368 |
| RTX PRO 6000 Server 96G | 600 | 440 | 96 | 278 | 1842 | 384 |
| RTX PRO 6000 Max-Q 96G | 300 | 319 | 86 | 202 | 1414 | — |
| RTX PRO 5000 48G | 300 | 251 | 77 | 163 | 1132 | 164 |
| RTX 5080 16G | 360 | 230 | 56 | 142 | 1059 | 204 |
| RTX PRO 4500 32G | 200 | 197 | 51 | 120 | 844 | 164 |
| RTX 5070 Ti 16G | 300 | 192 | 52 | 119 | 873 | 161 |
| RTX PRO 4000 24G | 145 | 136 | 37 | 83 | 570 | 113 |
| RTX 5070 12G | 250 | 134 | 39 | 84 | 610 | 119 |
| RTX 5060 Ti 16G | 180 | 100 | 26 | 61 | 442 | 90 |
| RTX 5060 Ti 8G | 180 | 99 | 26 | 58 | 430 | 85 |
| RTX 5060 8G | 145 | 84 | 22 | 51 | 374 | 73 |
| RTX PRO 6000D 84G | 600 | — | 83 | 232 | — | — |
| **Blackwell datacenter — B200 / B300** | | | | | | |
| B200 180G | 1000 | 1424 | 189 | 734 | 1240 | 205 |
| B300 288G | 1100 | 823 | 192 | 177 | 1190 | 211 |
| **Hopper — H100 / H200** | | | | | | |
| H100 SXM 80G | 700 | 757 | 154 | 666 | 1130 | 193 |
| H200 141G | 700 | 743 | 155 | 660 | 1130 | 186 |
| H200 NVL 141G | 600 | 680 | 148 | 594 | 1010 | 168 |
| H100 NVL 94G | 400 | 487 | 111 | 569 | 1010 | 165 |
| H100 PCIe 80G | 350 | 483 | 98 | 499 | 866 | 146 |
| **Ada Lovelace — GeForce RTX 40xx / RTX Ada / L-series** | | | | | | |
| RTX 4090 24G | 450 | 340 | 61 | 203 | 1444 | 270 |
| L40S 48G | 350 | 315 | 45 | 183 | 1313 | 236 |
| RTX 6000 Ada 48G | 300 | 284 | 55 | 152 | 1038 | 186 |
| RTX 5880 Ada 48G | 285 | 254 | 53 | 140 | 924 | 160 |
| RTX 5000 Ada 32G | 250 | 235 | 33 | 137 | 936 | 140 |
| RTX 4080 Super 16G | 320 | 212 | 43 | 130 | 952 | 152 |
| RTX 4080 16G | 320 | 204 | 41 | 127 | 921 | 186 |
| L40 48G | 300 | 176 | 45 | 149 | 983 | 176 |
| RTX 4070 Ti Super 16G | 285 | 174 | 39 | 107 | 768 | 126 |
| RTX 4070 Ti 12G | 285 | 163 | 29 | 101 | 711 | 118 |
| RTX 4500 Ada 24G | 210 | 153 | 25 | 93 | 651 | 111 |
| RTX 4070 Super 12G | 220 | 151 | 29 | 89 | 637 | 105 |
| RTX 4070 12G | 200 | 126 | 29 | 77 | 550 | 88 |
| RTX 4000 Ada 20G | 130 | 108 | 21 | 63 | 443 | 72 |
| RTX 4060 Ti 16G | 165 | 94 | 17 | 57 | 410 | 66 |
| L4 24G | 72 | 89 | 16 | 52 | 362 | 56 |
| RTX 4060 8G | 115 | 64 | 16 | 40 | 291 | 40 |
| RTX 2000 Ada 16G | 70 | 52 | 13 | 31 | 215 | 30 |
| **Ampere — GeForce RTX 30xx / RTX A-series / A10** | | | | | | |
| RTX 3090 Ti 24G | 450 | 156 | 60 | 97 | 730 | 102 |
| RTX 3090 24G | 350 | 146 | 52 | 81 | 609 | 128 |
| A40 48G | 300 | 143 | 36 | 84 | 617 | 125 |
| RTX 3080 Ti 12G | 350 | 140 | 53 | 84 | 614 | 122 |
| RTX A6000 48G | 300 | 131 | 46 | 82 | 620 | 120 |
| RTX 3080 10G | 320 | 120 | 44 | 71 | 525 | 103 |
| RTX A5000 24G | 230 | 101 | 35 | 60 | 437 | 91 |
| A10 24G | 150 | 99 | 29 | 58 | 421 | 79 |
| RTX 3070 Ti 8G | 290 | 91 | 35 | 54 | 409 | 79 |
| RTX 3070 8G | 220 | 85 | 26 | 50 | 375 | 71 |
| CMP 90HX 10G (unlocked) | 200 | 83 | 32 | 49 | 361 | 62 |
| RTX 3060 Ti 8G | 200 | 73 | 26 | 43 | 318 | 60 |
| RTX A4000 16G | 140 | 70 | 23 | 42 | 308 | 60 |
| RTX 3060 12G | 170 | 55 | 21 | 32 | 240 | 44 |
| RTX A2000 12G | 70 | 38 | 12 | 22 | 158 | 27 |
| RTX A2000 6G | 70 | 33 | n/a | 21 | 163 | 21 |
| **Ampere datacenter — A100** | | | | | | |
| A100 SXM4 40G | 400 | 251 | 85 | 374 | 648 | 148 |
| A100 PCIe 40G | 250 | 211 | 72 | 333 | 598 | 142 |
| CMP 170HX 8G | 250 | 159 | 56 | 249 | 438 | 60 |
| **Turing — GeForce RTX 20xx / GTX 16xx / Quadro RTX / Tesla T4** | | | | | | |
| Titan RTX 24G | 280 | 101 | 37 | 27 | 491 | — |
| Quadro RTX 6000 24G | 260 | 100 | 37 | 27 | 482 | 54 |
| RTX 2080 Ti 22G | 250 | 97 | 36 | 25 | 465 | 67 |
| Quadro RTX 8000 48G | 260 | 92 | 29 | 27 | 490 | 47 |
| Quadro RTX 5000 16G | 230 | 77 | 25 | 20 | 360 | 38 |
| CMP 50HX 10G (unlocked) | 160 / 200 | 71 | 28 | 21 | 375 | 52 |
| RTX 2070 Super 8G | 215 | 62 | 25 | 17 | 320 | — |
| RTX 2060 12G | 184 | 55 | 19 | 14 | 262 | 35 |
| RTX 2060 Super 8G | 175 | 52 | 20 | 14 | 252 | 35 |
| Tesla T4 16G | 70 | 38 | 10 | 12 | 198 | 25 |
| GTX 1660 Ti 6G | 120 | 6.3 | n/a | 10 | 191 | 22 |
| GTX 1660 Super 6G | 125 | 5.6 | n/a | 9.4 | 176 | 21 |
| GTX 1650 Super 4G | 100 | 5.2 | n/a | — | — | — |
| **Volta — Tesla V100** | | | | | | |
| Tesla V100 32G | 300 | 52 | 51 | 27 | 517 | 49 |
| Tesla V100 16G | 300 | 40 | 53 | 27 | 537 | 38 |
| **Pascal — GeForce GTX 10xx / Tesla P40 / Quadro P4000** | | | | | | |
| GTX 1080 Ti 11G | 250 | 18 | 22 | 13 | 131 | 20 |
| Tesla P40 24G | 250 | 17 | 15 | 13 | 129 | 18 |
| Quadro P4000 8G | 105 | — | 11 | — | — | — |

<sub>Power — the card's reference board power (NVIDIA's reference / Founders design; data-center cards: their spec TDP). Every number in a row, except CMP 50HX / 90HX, was measured on a card whose power limit was that power (within 1 %); a cell with no measurement at that power is empty.</sub>

<sub>CMP 50HX / 90HX: unlocked cards, running at full compute speed, measured at the mining rig's own power limit, shown in the Power column.</sub>

<sub>n/a — the Ravencoin DAG no longer fits the card's memory (6 GB cards, RVN epoch 615 on).</sub>
<!-- PERF-TABLE:END -->

### CPU

#### RandomX — Monero (XMR) / Zephyr (ZEPH)

| CPU | **RandomX**<br><sub>XMR / ZEPH · kH/s</sub> |
|:----|-------:|
| Ryzen 9 9950X3D (16C/32T, huge pages) | 16.60 |
| Ryzen 9 7950X (16C/32T) | 16.61 |
| Ryzen 9 9900X (12C/24T) | 15.32 |
| Ryzen 9 7900X (12C/24T) | 15.20 |
| Ryzen 9 5950X (16C/32T) | 11.89 |
| Ryzen 9 3900X (12C/24T) | 11.10 |
| Ryzen 9 5900X (12C/24T) | 10.39 |
| Core i7-14700KF (20C/28T) | 9.97 |
| Ryzen 7 7800X3D (8C/16T) | 9.34 |
| Core i7-6700 (4C/8T) | 1.43 |
| EPYC 7742 (64C/128T) | 38.38 |
| EPYC 7763 (64C/128T) | 37.98 |
| Threadripper 9960X (24C/48T) | 30.57 |
| EPYC 7532 (32C/64T) | 21.67 |
| Xeon E5-2686 v4 (18C/36T) | 7.38 |

Except the 9950X3D, these are CPUs of rented servers, run on transparent huge pages; with full
huge pages enabled the same model can be faster. RandomX speed depends on core count, cache,
RAM channels / speed and huge pages.

Your own numbers vary with silicon, cooling, driver and pool. Measure yours with
`km --bench 60 -a <algorithm>`.

## 🚀 Get mining

**Windows / Linux.** Unpack the archive, open the launcher for your coin
(`mine_pearl`, `mine_rvn`, `mine_noid`, `mine_qtc`, `mine_neb`, `mine_monero`, `mine_zephyr`, or the
combined `mine_pearl+xmr`), drop in your wallet, and start it — it relaunches itself if it
ever stops. Prefer the command line?

```
km -a pearlhash  -o prl.2miners.com:1818       -u YOUR_WALLET.rig0
km -a kawpow     -o rvn.2miners.com:6060       -u YOUR_WALLET.rig0
km -a poseidon2b -o noid.suprnova.cc:3337      -u YOUR_WALLET.rig0
km -a qpow       -o qtc.2miners.com:3636       -u YOUR_WALLET.rig0
km -a nebhash    -o neb.2miners.com:9494       -u YOUR_WALLET.rig0
km -a randomx    -o pool.supportxmr.com:9000   -u YOUR_WALLET
```

**Docker.** Each release ships as an image with the same signed Linux binary. You need the
[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
on the host; the arguments are the same as on the command line:

```
docker pull ghcr.io/kobold-dev/kobold-miner:1.2.1
docker run --rm -t --gpus all ghcr.io/kobold-dev/kobold-miner:1.2.1 -a qpow -o qtc.2miners.com:3636 -u YOUR_WALLET.rig0
```

`:latest` is the newest stable release.

**HiveOS.** The quickest way: download the ready flight sheet for your coin, import it (*Flight Sheets →
Import from file*), set your wallet and apply —
[Pearl](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_pearl.json) ·
[Ravencoin](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_rvn.json) ·
[Parano1d](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_noid.json) ·
[Quantus](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_qtc.json) ·
[NEB](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_neb.json) ·
[Monero](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_monero.json) ·
[Zephyr](https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos_zephyr.json).

Or add a **Custom** miner flight sheet by hand:

| Field            | Value                                                                 |
|------------------|-----------------------------------------------------------------------|
| Installation URL | `https://github.com/kobold-dev/kobold-miner/releases/download/v1.2.1/kobold-miner-1.2.1_hiveos.tar.gz` |
| Miner            | Custom → `kobold-miner`                                                |
| Hash algorithm   | `pearlhash`, `kawpow`, `poseidon2b`, `quantus`, `nebhash` or `randomx` (required) |
| Wallet           | your address for that coin                                             |
| Pool URL         | the pool's stratum host and port, e.g. `prl.2miners.com:1818`          |
| Template         | `%WAL%.%WORKER_NAME%`                                                  |
| Pass             | leave blank (defaults to `x`)                                          |

Apply it and HiveOS pulls, installs and starts the miner. If your HiveOS does not offer the
algorithm in the *Hash algorithm* list, leave the field empty and put `-a <algorithm>` (e.g.
`-a pearlhash`) in *Setup Miner Config* instead; aliases such as `pearl`, `qtc` or `noid` work too.
With neither set the flight sheet is refused with the list of algorithms this build mines. For Quantus
pick `quantus`: HiveOS files the ticker QTC under another coin's algorithm (`qhash`).

**Also mine Monero on the CPU.** HiveOS has no dual field for custom miners, so add the
second coin in *Setup Miner Config*:

```
--xmr-pool pool.supportxmr.com:9000 --xmr-user YOUR_XMR_ADDRESS
```

The GPU coin keeps running while RandomX works the idle CPU cores.

## 🌊 Pools

Any standard pool works, with your wallet address as the login.

**GPU**

| Coin            | Pool                                 | Dashboard                     |
|-----------------|--------------------------------------|-------------------------------|
| Pearl (PRL)     | [2Miners](https://2miners.com)       | https://prl.2miners.com/      |
| Pearl (PRL)     | [HeroMiners](https://herominers.com) | https://pearl.herominers.com/ |
| Pearl (PRL)     | [K1Pool](https://k1pool.com)         | https://k1pool.com/pool/pearl |
| Pearl (PRL)     | [Kryptex](https://pool.kryptex.com)  | https://pool.kryptex.com/prl  |
| Ravencoin (RVN) | [2Miners](https://2miners.com)       | https://rvn.2miners.com/      |
| Parano1d (NOID) | [Suprnova](https://suprnova.cc)      | https://noid.suprnova.cc/     |
| Quantus (QTC)   | [2Miners](https://2miners.com)       | https://qtc.2miners.com/      |
| Quantus (QTC)   | [HeroMiners](https://herominers.com) | https://quantus.herominers.com/ |
| Quantus (QTC)   | [Kryptex](https://pool.kryptex.com)  | https://pool.kryptex.com/qtc  |
| Quantus (QTC)   | [LuckyPool](https://luckypool.io)    | https://quantus.luckypool.io/ |
| Quantus (QTC)   | [Suprnova](https://suprnova.cc)      | https://quantus.suprnova.cc/  |
| NEB             | [2Miners](https://2miners.com)       | https://neb.2miners.com/      |
| NEB             | [HeroMiners](https://herominers.com) | https://neb.herominers.com/   |
| NEB             | [K1Pool](https://k1pool.com)         | https://k1pool.com/pool/neb   |
| NEB             | [Suprnova](https://suprnova.cc)      | https://neb.suprnova.cc/      |

**RandomX — CPU (Monero & Zephyr)**

| Pool                                 | Monero (XMR)                     | Zephyr (ZEPH)                   |
|--------------------------------------|----------------------------------|---------------------------------|
| [2Miners](https://2miners.com)       | —                                | https://zeph.2miners.com/       |
| [HeroMiners](https://herominers.com) | https://monero.herominers.com/   | https://zephyr.herominers.com/  |
| [K1Pool](https://k1pool.com)         | —                                | https://k1pool.com/pool/zeph    |
| [Kryptex](https://pool.kryptex.com)  | https://pool.kryptex.com/xmr     | —                               |
| [SupportXMR](https://supportxmr.com) | https://supportxmr.com/          | —                               |

Each dashboard lists the stratum host, ports and regional servers to use. You can
pass several hosts, comma-separated, for failover. 2Miners runs North American and Asian servers on the same
ports: put `us-` or `asia-` in front of the host, e.g. `us-rvn.2miners.com:6060` or `asia-prl.2miners.com:1818`.
NEB on 2Miners: `neb.2miners.com:9494`, `neb.2miners.ru:9494`, `us-neb.2miners.com:9494`, `asia-neb.2miners.com:9494`.
In Russia use the `.ru` host (`neb.2miners.ru:9494`, `rvn.2miners.ru`, ...): some providers block stratum to foreign
pools right after the first share.

## 🔌 Connecting

A pool URL may carry a scheme, or none at all:

- bare `host:port` or `stratum+auto://` — try TLS, fall back to plain (the default)
- `stratum+ssl://` — always TLS
- `stratum+tcp://` — always plaintext

Credentials go either inline or as separate flags:

```
-o stratum+auto://host:port -u WALLET.WORKER
-o host:port -u WALLET -w WORKER -p x
```

`km --help` lists everything. **Full option reference, every option explained: [OPTIONS.md](https://github.com/kobold-dev/kobold-miner/blob/main/OPTIONS.md).**

## 🔐 Verifying a download

The signing key is `Kobold Miner <releases@kobold-miner.dev>`
(`884C 54E5 3D72 177F 79C4  0B68 B29D A194 49E2 7AFC`). Check a build with:

```
gpg --import public.gpg
gpg --verify km.exe.sig km.exe     # Windows
gpg --verify km.sig km             # Linux
```

A "Good signature" line is what you want to see.

## 🛠 Troubleshooting

**A "GPU kernel load failed" / "GPU driver too old" error, or the GPU isn't used.** Update the
NVIDIA driver: a CUDA 12 driver or newer (tested on r535 and later; r570+ on RTX 50 / RTX PRO / B200,
r575+ on B300), and the miner loads its kernels in the form your driver accepts. List what the miner sees with `km -a pearlhash -d LIST`.

**Ravencoin exits on a 6 GB card.** The KawPow DAG has outgrown 6 GB (RVN epoch 615); the miner
says how much memory it needs and stops instead of mining with a broken DAG.

**Pool rejects every share (“low difficulty” / invalid).** First make sure `-a` is the algorithm
that pool port mines. An overclock or undervolt that is too far makes the GPU compute wrong: the
miner checks the GPU against known answers at start and after every change on the overclock
screen, and `--cpu-verify on` re-checks every share on the CPU. If the card is at stock and `-a` is
right, that is our bug — open an issue with the log. A few stale rejects right after a new job are
normal.

**The miner stops on one card, or out of memory.** The miner sizes its work to the card's memory, but VRAM
already taken by a game or another program can leave too little. A card that cannot run stops the miner,
and the message names it (index and bus) — close the program, or leave that card out with `-d`.

**No dashboard, only the scrolling log.** The dashboard opens only on an interactive console. A pipe,
a file, HiveOS, Docker (its image passes `--no-tui`), `--bench`, a miner started in the background
(`km ... &`, `nohup`, systemd, ssh without `-t`) and `TERM=dumb` always get the plain log. Add `--tui`
to force it where the console is interactive but not detected (`docker run -t ... --tui`).

**Squares or broken frames instead of symbols on the dashboard.** The miner picks its set of symbols
from your console. The classic Windows console with its default font (Consolas) lacks some of them.
Run the miner in Windows Terminal: Windows 11 has it, on Windows 10 install it free from the
Microsoft Store. So that the `mine_*.bat` launchers open in it on a double click, make it the default:
in Windows Terminal, Settings → Startup → Default terminal application → Windows Terminal. Or start the
miner with `--tui-glyphs basic`. Press `H` on the dashboard to see which set is on and why. On Linux
or over SSH, use a UTF-8 locale and a modern terminal font.

**Few or dull colours on the dashboard.** Colours follow the terminal. Under tmux or screen the
terminal reports itself as `screen` and the miner falls back to 16 colours: let tmux pass true colour
(`set -as terminal-features ',*:RGB'`) and set `COLORTERM=truecolor`. `--no-color` or the `NO_COLOR`
variable turns colours off.

**“window too small”, or you want the old scrolling console.** The dashboard needs a minimum window
size: make the window bigger or the font smaller, or press `L` to see the log. Start the miner with
`--no-tui` to keep the plain scrolling console.

**Does the miner update itself?** No. Once a day it asks api.github.com for the latest release's version (one
HTTPS request, User-Agent `kobold-miner/<version>`, nothing else sent) and, if a newer one exists, says so in the
log, on the dashboard and in the API's `update` field. It never downloads or replaces anything. `--no-update-check`
turns it off.

## 💬 Help & license

Site [kobold-miner.dev](https://kobold-miner.dev/). Mirror with the same releases and files:
[gitlab.com/kobold-dev/kobold-miner](https://gitlab.com/kobold-dev/kobold-miner). Release announcements in the Telegram channel
[Kobold Miner Updates — @kobold_updates](https://t.me/kobold_updates) and on X
[@kobold_miner](https://x.com/kobold_miner); chat on [Discord](https://discord.gg/KZpkP2UFyf); questions and reports go to the
[issue tracker](https://github.com/kobold-dev/kobold-miner/issues). Licensed under the terms in [LICENSE](https://github.com/kobold-dev/kobold-miner/blob/main/LICENSE);
© 2026 kobold-miner.
