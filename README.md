# redPeaRL for GeForce

**A Pearl (PRL) miner built for the NVIDIA GeForce RTX 5000 series.**

redPeaRL mines one coin on one GPU family and does it well: the kernels are tuned on real Blackwell cards
(RTX 5060 to 5090, compute capability 12.0) and are built into the miner, so it starts hashing in seconds with no
tuning sweep and no kernels folder to keep. It never changes your card's power, clocks, voltage or fans; your NVIDIA app
or Afterburner settings are what it runs with.

**Public beta.** Windows 10/11 and Linux (x86-64). NVIDIA driver 570 or newer. No GeForce generations before the
RTX 5000 series.

Using an AMD Radeon RX 9070 XT or 9060 XT? Get the
[Radeon edition](https://github.com/redPeaRL-miner/redpearl-miner-releases/releases/latest) instead.

Website: https://redpearlminer.com · Support: support@redpearlminer.com

## Download

The current build is on the [Releases](../../releases) page: a Windows zip and a Linux tar.gz, each with its SHA-256
next to it. Compare the hash with the one on the Releases page before you run the file:

```powershell
Get-FileHash .\redpearl-miner-8.0.0-green-win-x64.zip -Algorithm SHA256
```

```sh
sha256sum redpearl-miner-8.0.0-green-linux-x64.tar.gz
```

## Quick start (Windows, the app)

1. Unzip anywhere; keep `redpearl-app.exe` and `redpearl-miner.exe` in the same folder.
2. Double-click `redpearl-app.exe`. On the first start it opens Setup: paste your PRL wallet address, name the worker,
   pick a pool and accept the EULA. It writes `redpearl.toml` for you.
3. Tap the coin to start mining, and again to stop. The window shows hashrate, power, temperature, shares, what the pool
   reports for your wallet and an earnings estimate.

Prefer the console? Run `Start-redpearl-miner.bat` once (it writes `redpearl.toml` and stops), put your wallet and pool
into `redpearl.toml`, and run it again. Linux: see `HELP.md`, section Linux. `HELP.md` covers every setting.

## Pools

| Pool | Preset | Notes |
|---|---|---|
| Kryptex | `kryptex` | Default. TLS, regional endpoints, compressed proofs |
| HeroMiners | `herominers` | TLS, regional endpoints |
| LuckyPool | `luckypool` | Regional endpoints |
| PearlFortune | `pearlfortune` | Plain TCP |
| Rabid Pool | `rabidmining` | PPLNS; SOLO via `stratum+tcp://prl.rabidmining.com:9934` |
| Alpha Pool | `alphapool` | PROP |

Any other Pearl stratum pool works with a `stratum+ssl://` or `stratum+tcp://` URL. `POOL-EXAMPLES.md` has a ready
block for each.

## Fee and stats

- **Developer fee: 1 %** (about 14 minutes a day), mined to our own wallet on Kryptex over its own connection (on your
  pool as a separate worker if Kryptex is unreachable) and logged as it happens.
- **Usage stats** are on by default and pseudonymous: a random install id, card model, settings, hashrate, power,
  temperatures, share counts and error messages (paths, names and wallet removed). No IP is stored. `stats = false` in
  `redpearl.toml` turns them off. Full list: HELP.md and https://redpearlminer.com/privacy.

## Reporting problems

Open an [issue](../../issues) or write to support@redpearlminer.com. For a crash, attach the last 200 lines of
`miner.log` (next to the miner); it contains no wallet or personal data at the default log level.
