<div align="center">

<img src="assets/jetski-miner.svg" alt="JETSKI" width="800">

<h1>JETSKI-Miner</h1>

<p><strong>State-of-the-art cryptocurrency miner</strong><br>NVIDIA GPUs. Linux, Windows and HiveOS.</p>

<p>
  <a href="https://github.com/jtskxx/JETSKI-Miner/releases"><img src="https://img.shields.io/github/v/release/jtskxx/JETSKI-Miner?style=flat-square&amp;label=version&amp;color=E53935" alt="Latest release version"></a>
  <a href="https://github.com/jtskxx/JETSKI-Miner/releases"><img src="https://img.shields.io/github/downloads/jtskxx/JETSKI-Miner/total?style=flat-square&amp;color=0078D4" alt="Total GitHub release downloads"></a>
  <a href="#automatic-updates"><img src="https://img.shields.io/badge/auto%20updates-enabled-76B900?style=flat-square" alt="Automatic updates enabled by default"></a>
  <img src="https://img.shields.io/badge/GPU-NVIDIA-76B900?style=flat-square" alt="NVIDIA GPUs">
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-0078D4?style=flat-square" alt="Linux and Windows">
  <a href="#hiveos"><img src="https://img.shields.io/badge/HiveOS-custom%20miner-F5A623?style=flat-square" alt="HiveOS custom miner"></a>
</p>

<p>
  <a href="https://github.com/jtskxx/JETSKI-Miner/releases"><strong>Download</strong></a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#supported-algorithms">Algorithms</a> ·
  <a href="#options">Options</a> ·
  <a href="#hiveos">HiveOS</a>
</p>

</div>

## Features

- **Always up to date:** Automatic miner and kernel updates, delivered in place. No action needed
- **Always mining**: Automatic pool failover when pool goes offline and hot-key switch
- **Better data. Better tuning**: Live telemetry overclocks, core/mem clocks, hashrate and efficiency in your pool **HASHRATE** tab
- **Your GPU, tuned:** Auto-OC will benchmark your GPU and tune it for each kernel, within your temperature and/or power limits
- GPU and CPU together: Mine any supported CPU algorithm alongside GPU mining



## Supported algorithms

### GPU algorithms

| Coin | Algorithm | Command-line selection | Developer fee |   
| --- | --- | --- | --- |
| Pearl | PearlHash | `-a pearlhash` | 2% |
| Quantus | Poseidon2 | `-a quantus` | 1% |
| Parano1d | Poseidon2b | `-a parano1d` | 2% |
| NEB | NebHash | `-a neb` | 1% |
| TCASH | TCASH | `-a tcash` | 2% |

### CPU algorithms

| Coin | Algorithm | Command-line selection | Developer fee |
| --- | --- | --- | --- |
| Monero | RandomX | `-a randomx` | 0.5% |
| Zecnero | RandomX v2 | `-a zecnero` | 0.5% |


## Quick start

Download and extract the **[latest release](https://github.com/jtskxx/JETSKI-Miner/releases/latest)**, then launch the setup wizard:

- **Windows:** Double-click `JETSKI-Miner.exe`
- **Linux:** Run `./JETSKI-Miner` in the extracted folder

For command-line setup, see [Options](#options); for HiveOS, see [HiveOS setup](#hiveos)

Join **JETSKI Pool** at **[pool.jetskipool.ai](https://pool.jetskipool.ai/)**
## Options

**All command-line options**

```text
./JETSKI-Miner -a <algorithm> -u <wallet> -p <pool> -w <worker>
```


### Pool

| Option | Purpose |
| --- | --- |
| `-a, --algorithm NAME` | Algorithm |
| `-u, --user ADDRESS` | Payout wallet address |
| `-p, --pool HOST:PORT` | Primary pool, explicit transport URLs are also accepted |
| `-w, --worker NAME` |  Worker name |
| `--pool2 HOST:PORT` | Backup pool: add `--pool3`, `--pool4`, etc... |
| `--proxy URL` | Proxy server URL, e.g. `socks5://PROXY_HOST:1080` |

### GPU

| Option | Purpose |
| --- | --- |
| `--gpus LIST` | `auto`, `all` or indexes such as `0,2`; default: all visible GPUs |
| `--kernel auto\|0\|1\|2\|3` | Kernel choice; default `auto` |
| `--auto-tuner [MODE]` | Auto-tune GPU clocks, see [Auto-tune](#auto-tune) |
| `--auto-tuner-new` | Start a fresh search instead of checking the saved result |
| `--power-limit W` | Board power limit in watts, e.g. `200` |
| `--lock-core MHZ` | Cap the core clock while mining: one value, or one per GPU such as `1800,0,1500` |
| `--lock-memory MHZ` | Lock the memory clock while mining, e.g. `7001` |

| `--core-offset MHZ` | Core clock offset in MHz, e.g. `150` |
| `--memory-offset MHZ` | Memory clock offset in MHz, e.g. `1000` |
| `--xbar-offset MHZ` | XBAR (crossbar) clock offset in MHz, e.g. `-150` |
| `--xbar-ratio RATIO` | XBAR clock divided by core clock on RTX 50 series GPUs, e.g. `0.8` |
| `--core-voltage-floor MV` | Adjust the minimum core voltage in mV, e.g. `-50` on Linux |
| `--xbar-voltage-floor MV` | Adjust the minimum XBAR supply voltage in mV  |

### CPU mining

| Option | Purpose |
| --- | --- |
| `--cpu-algorithm NAME` | Enable CPU mining alongside GPU mining |
| `--cpu-pool HOST:PORT` | CPU mining pool, repeat for backup pools |
| `--cpu-user WALLET` | Payout wallet address |
| `--cpu-threads N` | Thread count; default: automatic |
| `--cpu-1gb-pages` | RandomX: use reserved 1 GiB huge pages (Linux) |
| `--no-cpu-msr` | RandomX: leave the CPU prefetcher settings as they are  |

### General

| Option | Purpose |
| --- | --- |
| `--hashski KEY` | Link and manage this rig from your hashski account |
| `--log LEVEL` | `0`: compact - `1`: UTC timestamps and uptime - `2`: also GPU details |
| `--no-auto-update` | Disable automatic updates |
| `--no-telemetry` | Disable publisher telemetry |

### Info

| Option | Purpose |
| --- | --- |
| `--list-gpus` | List GPUs and exit |
| `--list-algorithms` | List supported algorithms and exit |
| `-h, --help` | Show help |
<details>
<summary><strong>Keyboard controls</strong></summary>

These controls work in an interactive terminal. Lowercase keys also work

| Key | Action |
| --- | --- |
| **S** | Pause mining |
| **R** | Resume mining |
| **P** | Switch to the next configured user pool |
| **O** | Switch to the previous configured user pool |
| **Ctrl+C** | Stop the miner |

Pool switching requires at least two configured pools

</details>

## HiveOS

In your Flight Sheet, select **Custom** miner and enter:

| Setting | Value |
| --- | --- |
| Miner name | `jetski-miner` |
| Installation URL | `https://dl2.jetskipool.ai/miner/hiveos/jetski-miner-latest.tar.gz` |
| Hash algorithm | `pearlhash`,`quantus`,`parano1d`,`neb`,`randomx`,`tcash`,`zecnero`|
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Pool server |
| Extra config arguments | Optional, for example `--log 2` or `--gpus 0,2` |

- **Missing from HiveOS?** Set new algorithms and miner options directly in **Extra config arguments**. No need to wait for HiveOS to update its lists. Use `-a ALGORITHM` to override the algorithm field, e.g. `-a pearlhash`
- **Backup pools:** Add one pool per line in **Pool URL**, or use `--pool2 HOST:PORT` in **Extra config arguments**
- **Overclocking**: `--auto-tuner` tries core and memory clocks while mining and keeps a setting only if it beats your starting point. Power limit, offsets and fans stay with Hive

## Docker


```bash
docker run -d --name jetski --gpus all --restart unless-stopped --stop-timeout 60 --log-opt max-size=10m --log-opt max-file=3 -v jetski-install:/opt/jetski jetskipool/jetski-miner:latest -a <algo> -u <wallet> -p <pool> -w <workername>
```

| Argument | Description |
|---|---|
| `-a` | Algorithm |
| `-u` | Wallet address |
| `-p` | Pool URL |
| `-w` | Worker name |

All standard miner arguments are supported. Keep the `jetski-install` volume to preserve signed automatic updates and miner state

| Platform | Setup |
|---|---|
| Vast.ai | **Entrypoint** mode, then enter the miner arguments |
| Clore.ai | SSH/command mode: `exec /usr/local/bin/jetski-start <miner arguments>` |



## Automatic updates

**Latest optimizations. Automatic delivery:** Miner and kernel updates download in the background. Miner upgrades install in place and restart with your settings preserved

Download any release and run it, automatically upgrades to the latest version. No need to download new version again

**Enabled by default.** Disable with **`--no-auto-update`**


## Telemetry and privacy

Telemetry lets miners compare GPU overclocks, live clocks, hashrate and efficiency in their **[JETSKI pool](https://pool.jetskipool.ai/)** **HASHRATE** tab. 
The same data helps push miner and kernel optimizations further

**Enabled by default.** Disable with **`--no-telemetry`**

<details>
<summary><strong>Privacy details</strong></summary>

**Collects:** GPU model, algorithm, OC settings, live clocks, hashrate, power/energy/efficiency reading and driver info

**Does not collect:** wallet addresses, worker names, user-pool addresses or GPU UUIDs

</details>

## Auto-tune

**Auto-tuner** uses advanced algorithms to tune each GPU independently while you mine. On supported cards, it adjusts core/memory offsets, core/memory clock locks, XBAR and voltage. It keeps only changes that improve your results within your power, temperature and stability limits

  **Off by default.** Enable with **`--auto-tuner`** 

  | Argument | Purpose |
  | --- | --- |
  | `--auto-tuner` | **Performance:** highest hashrate |
  | `--auto-tuner efficiency` | **Efficiency:** best hashrate per watt, at most 10% slower |
  | `--auto-tuner-max-temp C` | Temperature ceiling, 50–95 °C (default 90) |

  - **Clocks only:** never touches power limit, offsets or fans, and stays within your power limit and temperature ceiling
  - **Time:** up to 30 min after each start. Mining continues, but hashrate can dip during trials
  - **Permissions:** root on Linux or Administrator on Windows, otherwise it mines untuned
  - **On exit:** clocks return to your HiveOS settings or driver defaults

## Licence

Copyright © 2026 **JETSKI**. All rights reserved.

Proprietary software under the **[JETSKI Proprietary Licence](LICENSE)**
