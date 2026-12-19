## 👉 ⬇️ Download Latest Release (Windows x64)
https://github.com/lillotricoli79-code/Fantasy-Ultra-Multi-Miner/releases/tag/v5.0.0-ultra

![Fantasy Ultra Multi-Miner Live Telemetry](https://github.com/user-attachments/assets/a91ae569-c5b8-4ddb-942a-8d983713f122)

![Fantasy Ultra Multi-Miner Cybernetic GUI](docs/fantasyminer_cyber_gui.png)

---

# 🚀 Fantasy Ultra Multi-Miner v5.0.0-ULTRA (Windows x64)

**Fantasy Ultra Multi-Miner v5.0.0-ULTRA** is a high-performance hybrid miner for Windows x64 (CPU + NVIDIA CUDA / OpenCL) featuring real-time split-panel telemetry, hardware monitoring (NVML), and support for 59+ Proof-of-Work algorithms in a single executable.

---

## ✨ Key Features

- **Simultaneous Dual Engine (CPU + GPU):** Mine with all CPU threads (AVX2 / AES-NI) and NVIDIA GPUs (`xmrig-cuda.dll` + NVML) / AMD OpenCL at the same time.
- **Automatic Memory & MSR Tuning:** `WinRing0x64.sys` kernel MSR preset (`intel` / `ryzen`) + automatic 2MB / 1GB Huge Pages support.
- **Live Split-Panel Telemetry Console:** Color-coded real-time hashrate, power draw (`W`), efficiency (`H/W`), GPU temps/fan/clocks, strong-share highlights, and live pool job stream.
- **Neural Auto-Tuner & Dual-Stream CUDA:** Built-in adaptive auto-tuner and non-blocking dual-stream GPU execution.
- **Stratum, TLS & HTTP API:** Full TLS/SSL pool support (`--tls`, `--tls-fingerprint`) and local JSON telemetry API (`127.0.0.1:21550`).
- **Dev Fee:** Fixed 1% (1 minute every 30 minutes).

---

## 📦 Package Contents

- `fantasyminer.exe` — Main Windows x64 miner executable
- `xmrig-cuda.dll` — Native NVIDIA CUDA backend plugin (keep in the same folder)
- `WinRing0x64.sys` — Kernel driver for CPU MSR register tuning (keep in the same folder)
- `config.json` — Optional JSON configuration file
- `start.bat` — Quick-launch batch file
- `README.txt` — Included quick-reference guide

---

## 🛠️ Supported Algorithms (59+ Built-in)

- **RandomX Family (CPU & NVIDIA GPU):** `rx/0` (Monero), `rx/2`, `rx/zecnero`, `rx/zecnero2` (ZecNero), `rx/wow` (Wownero), `rx/arq` (Arqma), `rx/graft`, `rx/sfx` (Safex), `rx/epic` (Epic Cash), `rx/veil` (Veil), `rx/vtx` (Vexta), `rx/scash` (Satoshi Cash), `rx/pp` (PoolPayCoin), `rx/xla` (Scala/Panthera), `rx/c64` (C64 Chain), `rx/keva` (Kevacoin), `rx/yada` (YadaCoin), `rx/blockzero`, `rx/xcb` (Core Blockchain / RandomY)
- **Yescrypt & Yespower (CPU):** `yescrypt`, `yescryptr8`, `yescryptr16` (Fennec), `yescryptr32` (LuckyPepe), `yespower-r16` (Yenten), `yespowertide` (Tidecoin), `yespower-advc` (AdventureCoin)
- **GhostRider, MinotaurX, Verus & Multi-Hash (CPU):** `ghostrider` (Raptoreum, FewBit), `verushash` (VerusCoin), `minotaurx` (Cascoin, Avian), `fortunehash` (FortuneBlock), `flex` (Kylacoin), `flex-lcn` (Lyncoin), `x16rs` (Hacash), `odocrypt` (DigiByte)
- **ProgPoW, GPU & High-Speed Hash:** `kawpow` (Ravencoin, Neoxa, Quai, Neurai, SatoxCoin), `pearlhash`, `karlsenhashv2`, `kheavyhash`, `blake3`, `pyrinhashv2`, `radiant`, `sha256d`, `scrypt`
- **CryptoNight & Argon2 (CPU & GPU):** `cn/0`, `cn/1`, `cn/2`, `cn/r`, `cn/fast`, `cn/half`, `cn/xao`, `cn/rto`, `cn/rwz`, `cn/zls`, `cn/double`, `cn/ccx`, `cn/gpu`, `cn-lite/0`, `cn-lite/1`, `cn-heavy/0`, `cn-heavy/tube`, `cn-heavy/xhv`, `cn-pico`, `cn-pico/tlo`, `cn/upx2`, `kryptokrona`, `argon2/chukwa`, `argon2/chukwav2`, `argon2/ninja`

---

## ⚡ Quick Start (Windows)

1. Extract all files into a dedicated folder (keeping `fantasyminer.exe`, `xmrig-cuda.dll`, and `WinRing0x64.sys` together).
2. Right-click Command Prompt / your `.bat` file → **Run as Administrator** (required for Huge Pages & CPU MSR boost):

```bat
fantasyminer.exe -a rx/0 -o stratum+tcp://POOL_ADDRESS:PORT -u YOUR_WALLET.Worker1 -p x --huge-pages --cuda
```

---

## 🔒 Checksum (SHA-256)

Verify the downloaded archive (`Fantasy-Ultra-Multi-Miner-v5.0.0-win64.zip`):

```text
c376e89e43f742b0911281ef97cbccd975aba563177d0b77915112f7dc2055ea  Fantasy-Ultra-Multi-Miner-v5.0.0-win64.zip
```

---

## 🏷️ Supported Coins & Search Tags (50)

`zecnero`, `zmr`, `monero`, `xmr`, `zephyr`, `salvium`, `tari`, `xtm`, `scash`, `wownero`, `arqma`, `safex`, `epic-cash`, `veil`, `scala`, `kevacoin`, `yadacoin`, `blockzero`, `core-blockchain`, `veruscoin`, `verushash`, `raptoreum`, `fewbit`, `ghostrider`, `ravencoin`, `kawpow`, `neoxa`, `neurai`, `quai`, `satoxcoin`, `karlsenhashv2`, `pearlhash`, `kheavyhash`, `pyrinhashv2`, `radiant`, `blake3`, `digibyte`, `odocrypt`, `kylacoin`, `flex`, `cascoin`, `avian`, `minotaurx`, `yenten`, `tidecoin`, `fennec`, `luckypepe`, `kryptokrona`, `hacash`, `randomx`
