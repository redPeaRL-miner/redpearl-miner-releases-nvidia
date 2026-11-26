# redPeaRL - help

redPeaRL is a GPU miner for the NVIDIA GeForce RTX 5000 series (RTX 5060 to 5090, compute capability 12.0).
Nothing else: no GeForce generations before the RTX 5000 series. This is a public beta for Windows and Linux;
please report what you see to support@redpearlminer.com.

It was tested on RTX 5070 Ti and RTX 5080 machines (self-test, 30 minutes of mining with every share accepted,
178 TH/s on the 5070 Ti at 278 W). The NVIDIA graphics driver must be of the 570 line (CUDA 12.8) or newer;
nothing else from NVIDIA is needed. The GPU kernels are built into the miner - there is no separate kernels
folder to keep.

## Quick start (Windows)

1. Unzip the package anywhere, for example `C:\redPeaRL\`. Keep `cudart64_12.dll` next to `redpearl-miner.exe`.
2. Double-click `Start-redpearl-miner.bat`. On the first start the miner writes `redpearl.toml` next to the exe and
   stops, telling you to fill in your wallet.
3. Open `redpearl.toml` in Notepad. Remove the `#` in front of the `wallet = ` line and paste your PRL wallet address
   between the quotes. Give the machine a `worker` name if you like. Save. (The miner asks you to accept `EULA.md` on
   the next start; you can also set `accept_eula = true` in the file yourself.)
4. Double-click `Start-redpearl-miner.bat` again. The miner runs a self-test on the GPU (about 10 seconds), connects to
   the pool, and prints a status line every 10 seconds (`status_seconds` in `[log]` changes that).

If Windows Defender stops the download or the exe, see "Windows Defender" below.

## The app (redpearl-app.exe)

The package also holds `redpearl-app.exe`, a small window around the miner. Double-click it instead of the batch file:
on the first start it opens Setup, where you paste your wallet, name the worker, pick a pool and accept the EULA; it
writes `redpearl.toml` for you. Then tap the coin to start mining and again to stop. The window shows the live
hashrate, power, temperature, shares, what the pool reports for your wallet, an earnings estimate, and the log with
filters; "Copy for bug report" puts everything support needs on the clipboard with your wallet masked. The app starts
`redpearl-miner.exe` from its own folder, so keep the two exes together. Closing the window stops the miner. The batch
file and the console keep working as before; use whichever you prefer. The app is Windows-only in this beta; on Linux
use the console path (see "Linux").

## What a healthy start looks like

From an RTX 5070 Ti; your numbers depend on the card and its settings.

```
redPeaRL 8.0.0-green x86-64-v2
log: C:\redPeaRL\miner.log (10 MB x 5 files)
GPU 0: NVIDIA GeForce RTX 5070 Ti
config: C:\redPeaRL\redpearl.toml, 3 setting(s)
pool: connecting to stratum+ssl://prl-us.kryptex.network:8048, worker rig1
self-test: PASS (GPU 0, sm_120)
GPU 0: ready
mining started - status every 10 s
Stratum: share accepted (57 ms)
redPeaRL 8.0.0-green | 178.0 TH/s | 177.6 avg 15m | A 92 R 0 | 640 GH/J 278 W 2.80 GHz | 64C 55% fan
```

The status line, left to right: hashrate now and the average since start (up to the last 15 minutes), shares accepted
(A) and rejected (R) - and `RC n` after the pool connection was lost and re-made n times - efficiency in GH per joule,
board power, GPU clock, GPU temperature and fan percent (what the NVIDIA driver reports; there is no hotspot or voltage
reading). The hashrate is pool-equivalent: what the pool credits matches it within normal luck (less the 1 % fee).

## Typical hashrates (untuned)

These are untuned numbers: each card at stock - the factory power limit, no overclock, undervolt or memory
tuning - the hashrate redPeaRL reports out of the box. They are medians measured on our own test machines
over about a month of mining; the "readings" column is how many status-line measurements sit behind each
median. Your card will usually do better with a power-and-clock profile (see "Your GPU settings").

| Card | Untuned median | Readings |
|---|---|---|
| RTX 5090 | 408 TH/s | 13.6k |
| RTX 5080 | 234 TH/s | 1.5k |
| RTX 5070 Ti | 185 TH/s | 193k |
| RTX 5070 | 129 TH/s | 0.5k |
| RTX 5070 Laptop | 122 TH/s | 64k |
| RTX 5060 Ti | 100 TH/s | 163k |
| RTX 5060 | 84 TH/s | 216k |

The hashrate is pool-equivalent - what the pool credits, less the 1 % fee.

## redpearl.toml

All settings live in one file next to the exe. Command-line flags override it; `RP_*` environment variables (used in
containers) sit in between.

| key | meaning |
|---|---|
| `wallet` | your PRL address (required) |
| `worker` | the name shown at the pool for this machine |
| `pool` | `kryptex`, `herominers`, `luckypool`, `pearlfortune`, `rabidmining`, `alphapool`, or a URL such as `"stratum+ssl://host"` |
| `region` | region of the preset (`us`, `eu`, ...) or `auto` = the fastest from here (default) |
| `port`, `password` | only for a URL pool, or a pool that asks for a password |
| `device` | GPU index or list (`0,2`) to mine on; default: every supported GPU in the PC - see "Several GPUs" below |
| `[log] level` | `quiet`, `normal`, `verbose`, `debug` |
| `[log] file`, `file_size_mb`, `file_count` | the log file ring (default `miner.log` next to the miner, 10 MB x 5; `file = "off"` turns it off) |
| `[log] status_seconds` | seconds between the status lines in the console, 5-600 (default 10) |
| `stats` | anonymous usage stats, `true` (default) or `false` - see below |
| `accept_eula` | `true` once you have read EULA.md and agree; the miner does not run until then |
| `[advanced] stall_seconds` | exit (code 4, the launcher restarts the miner) when no GPU batch finishes for this long, 30-600; 0 = off (default 90) |

A wrong key or value stops the miner at start with a message naming the key and the allowed values.

## Several GPUs

One redPeaRL mines on every supported card in the PC: one worker per card inside one process, one pool connection,
one worker name at the pool, the shares of all cards added up. The status line shows the total; with more than one
card a row per GPU follows it (rate, power, clock, temperature, shares), and `/api/status` lists them under `gpus`.

- `device = 0,2` limits the miner to those cards (the GPUs are numbered in the log at start, from 0); a card that is
  not an RTX 5000 series card is refused when named and skipped with a line when not.
- Each card runs the start-up self-test. A card that fails it is left out with its reason on the console; the others
  mine. With one card, a failed self-test stops the miner as before.
- A card that stops with a GPU error while mining is signed off with a line; the others carry on. Restart redPeaRL to
  bring it back. The stall watchdog (`[advanced] stall_seconds`) watches each card.
- Two copies of redPeaRL never mine on the same card: a card another copy holds is skipped (or refused when named).

## Pools

- **Kryptex** - fully supported: TLS, every region, worker names, and Kryptex's compressed-proof protocol.
- **HeroMiners**, **LuckyPool**, **PearlFortune**, **Rabid Pool** (`pool = "rabidmining"`, PPLNS; SOLO via
  `pool = "stratum+tcp://prl.rabidmining.com:9934"`), **Alpha Pool** (`pool = "alphapool"`, PROP) - presets; the login
  form each pool wants is handled for you.
- The log shows the share difficulty the pool sets (`pool: share difficulty ...`, once per change). On a pool that
  adjusts it per worker (vardiff) the shares per minute change with it; a higher difficulty means fewer, bigger shares,
  not less pay.
- Ready-to-paste config blocks for every pool are in `POOL-EXAMPLES.md` in this folder.
- Any other Pearl stratum pool: `pool = "stratum+ssl://host"` (or `stratum+tcp://`) and `port = ...`. Tell us which
  one, and we will add it as a preset.

`redpearl-miner.exe --pool-test` times every region of every preset from your connection and exits.

## The fee

redPeaRL charges a 1 % developer fee: about 14 minutes in every 24 hours, your GPU mines to the developer's wallet.
The fee is written into the log as it happens. It connects to Kryptex; if Kryptex cannot be reached three times in a
row, the fee mines on your own pool as a separate developer worker and tries Kryptex again an hour later. Your mining
never waits for the fee. There is no subscription and no hidden switching; the anonymous usage stats are described in
the next section and switched off with one line.

## Usage stats (pseudonymous)

On by default; `stats = false` in `redpearl.toml` (or `RP_STATS=false`) turns them off, and the start-up line says
which it is. They are pseudonymous, not anonymous: a random install id lets records from one installation be grouped,
but nothing in them identifies you. Every 5 minutes while mining, one small HTTPS record goes to
`https://redpearlminer.com/api/stats` with:

- a random install id (`redpearl-stats-id.txt` next to the exe; delete it to get a new one),
- miner version, operating system version,
- GPU model, architecture, VRAM size, the NVIDIA driver version,
- your settings: pool preset, batch, shape, log level, which pool the fee is on, whether the EULA is accepted,
- the status-line numbers: hashrate, 15-minute average, accepted and rejected shares, GH/J, power, clock,
  temperature, fan, uptime,
- the card's tuning settings read from the driver: memory clock, the enforced power limit, and the core and memory
  clock offsets (so we can see which settings run well),
- health: self-test result, number of error lines since start, the last error message, pool reconnect count,
- on a fatal error: one crash record with the error and the last log lines.

Never sent: your wallet address, worker name, pool password, computer name, user name, files, or anything you typed.
Before any error text or log lines leave the machine, the wallet, worker name, password, your user name, file and
folder paths and host names are removed from them. The receiving end discards the IP address; nothing is logged with
it. We keep the records for 180 days, then they are deleted automatically; we cannot delete single records earlier,
but with `stats = false` no new records are created and the old ones expire. Deleting `redpearl-stats-id.txt` gives
your installation a new id. Privacy and data requests: admin@redpearlminer.com. The stats tell us which cards and
settings work and where it breaks, which is what a beta is for.

## Update check

At start and then every hour the miner asks GitHub for the latest redPeaRL release (one plain request to
api.github.com; no install id, wallet or other data is sent) and, when it is newer than yours, prints one line such as
`update: redPeaRL 8.0.1-green is available (this is 8.0.0-green) - <download page>`; the app shows a green
Update badge in its header that opens the download page. It never downloads or installs anything. `RP_UPDATE_CHECK=0`
in the environment turns the check off.

## Licence

redPeaRL is proprietary software licensed under the agreement in `EULA.md` (in this folder). On the first start in a
console the miner shows where the agreement is and asks you to type `I agree`; that writes `accept_eula = true` into
`redpearl.toml`. Headless starts set the line (or `RP_ACCEPT_EULA=true`) themselves. The miner does not mine until it
is accepted.

## Your GPU settings

redPeaRL never changes power limit, clocks, voltage, fan curve or memory timing. Set the card up in the NVIDIA app or
MSI Afterburner exactly as you want it and the miner works with that. The miner only reads the sensors it shows.

A note from our own testing: a modest power limit with the memory clock raised gave us the best efficiency; stock
power gave a little more hashrate for much more heat. Your card will differ. Change one thing at a time and watch the
status line for a few minutes.

**An example tuning table (one reference point).** On one of our RTX 5080 Laptop cards, held to a 175 W board limit,
we swept the core-clock offset across a range of core-clock locks (the memory kept at a fixed clock for the test).
Under a fixed power limit a larger positive core offset acts like an undervolt - the card holds the same clock at a
lower voltage - so it lifts both hashrate and efficiency until the power limit is reached. Hashrate in TH/s:

| Core lock | +100 | +200 | +300 | +400 |
|---|---|---|---|---|
| 2200 MHz | 134.0 | 134.7 | 132.0 | 134.7 |
| 2300 MHz | 140.6 | 140.6 | 135.3 | 140.7 |
| 2400 MHz | 146.6 | 146.5 | 146.5 | 146.4 |
| 2500 MHz | 152.0 | 152.9 | 152.9 | 153.0 |
| 2610 MHz | 151.1 | 155.1 | 159.3 | 159.4 |
| 2650 MHz | - | - | 159.6 | 161.9 |
| 2700 MHz | - | - | 160.0 | 157.8 |
| 2750 MHz | - | - | 159.9 | 162.2 |
| 2800 MHz | - | - | 159.0 | 163.5 |
| 2900 MHz | - | - | 158.9 | 163.1 |
| 3000 MHz | - | - | 155.5 | 160.5 |

A dash means that offset was not swept at that lock - the 2650-3000 MHz locks were run at +300 and +400 only. Above
about 2800 MHz the 175 W limit is reached, so a higher lock no longer adds hashrate; small cell-to-cell differences
of a point or two are measurement noise.

Two useful points from that card: the most efficient was a 2200 MHz lock with a +400 MHz offset - 134.7 TH/s at 115 W
(1177 GH/J); the fastest was a 2800 MHz lock with the same +400 offset - 163.5 TH/s at ~174 W. This is one card at
one power limit; yours will differ. Change one setting at a time and watch the status line.

## Windows Defender

Defender may flag mining software (for example as "Bearfoos"). If the SHA-256 of `redpearl-miner.exe` matches the
release page, it is a false positive. To run it:

1. Windows Security > Virus & threat protection > Manage settings > Exclusions > Add an exclusion > Folder, and
   choose the folder you unzipped redPeaRL into.
2. If Defender already removed the exe, restore it from Protection history, then add the exclusion.

## Troubleshooting

- **"self-test: FAIL"** or **"Pearl device qualification failed"** - the GPU did not reproduce the reference result.
  Usually another program is using the GPU heavily (close other miners and benchmarks), or an unstable overclock or
  undervolt. Put the card at stock and try again; if it still fails, send us `miner.log`.
- **"GPU 0: ..." names a card that is not an RTX 5000 series card** - redPeaRL will not run on it.
- **"no supported GPU is visible"** - the NVIDIA driver is older than the 570 line, or missing, or the card is
  disabled in Device Manager; update the driver (the miner looks for `nvcuda.dll`, which the driver installs) and
  check `cudart64_12.dll` is next to the exe.
- **No shares after several minutes** - check the pool and region in `redpearl.toml`; `--pool-test` shows what is
  reachable from your connection. A share arrives on average every minute or two.
- **Rate is well below what you expect** - look at the board power and clock in the status line. A card running far
  under its power limit or at a low clock is usually a tuning profile that did not apply; open the NVIDIA app or MSI
  Afterburner and re-apply it.
- **"CONFIG ERROR"** at start - the message names the key and the allowed values; fix the line it points to.
- **"Licence not accepted yet"** - set `accept_eula = true` in `redpearl.toml` after reading EULA.md.
- **"GPU stall: no batch finished in 90 s"** and the miner exits with code 4 - the card stopped answering (a hung
  driver, an unstable overclock). `Start-redpearl-miner.bat` restarts the miner after 10 seconds, up to 50 times;
  if it keeps happening, put the card at stock. `stall_seconds` in `[advanced]` changes the limit, 0 switches it off.
- **Exit codes** the launcher reacts to: 0 stopped by you, 2 a configuration message (the launcher stops so you
  can read it), 4 GPU stall, 5 no usable GPU found (the launcher retries - a driver reset looks like this),
  6 a GPU error at start (self-test or qualification failed, out of GPU memory; retried as well), 7 a GPU error
  while mining (retried), 3 forced shutdown.
- **The window closed before you could read it** - start the miner through `Start-redpearl-miner.bat`, which keeps
  the window open; the exe itself also waits for Enter when it stops with an error and was started by a double-click.
- **The taskbar shows the Windows Terminal icon, not the pearl** - the launcher opens the classic console window so
  the icon and title are redPeaRL's; a terminal you opened yourself keeps its own icon.

## Logs and reporting

`miner.log` next to the miner (the exe on Windows, the binary on Linux) holds everything the console shows (10 MB x 5
files by default). When you report a problem, attach the log or its last 200 lines, your card model, your power/clock
settings, and what you expected. support@redpearlminer.com.

## Linux

The Linux package (`redpearl-miner-<version>-linux-x64.tar.gz`) holds the same files as the Windows one: the binary,
`start-redpearl-miner.sh`, `redpearl.toml` and these documents, plus `lib/` with the CUDA runtime library. The GPU
kernels are built into the binary.

Requirements:

- x86-64, glibc 2.38 or newer: Ubuntu 24.04, Debian 13, Fedora 40 or newer. (Ubuntu 22.04 and HiveOS are too old.)
- The NVIDIA driver, 570 or newer (`nvidia-smi` shows the version). No CUDA toolkit is needed: the CUDA runtime
  library is in `lib/`. In a container, the NVIDIA Container Toolkit (`--gpus all`).

Run it:

```
tar xzf redpearl-miner-<version>-linux-x64.tar.gz
cd redpearl-miner-<version>-linux-x64
./start-redpearl-miner.sh
```

The first start writes `redpearl.toml` and stops; fill in your wallet as on Windows, then start again. The script
restarts the miner after an error exit the same way the Windows launcher does and stops on Ctrl+C. As on Windows, the
miner writes `miner.log` next to the binary. Power, clock, temperature and fan come from the NVIDIA driver's NVML
library on every platform (bare metal, WSL2, containers).

Container image: the same binary also ships as a container image; ask us.

## Credits and licence

redPeaRL is proprietary software; see EULA.md and LICENSE. It is built on tnn-miner (MIT); see THIRD_PARTY_NOTICES.md.
The CUDA runtime library (`cudart64_12.dll` / `lib/libcudart.so.12`) is NVIDIA's, redistributed under the CUDA Toolkit
EULA (`LICENSE-cuda-runtime.txt`). NVIDIA and GeForce are trademarks of NVIDIA Corporation.
