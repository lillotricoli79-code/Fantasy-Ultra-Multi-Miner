## 👉 ⬇️ Download Latest Release (Windows x64 & Linux x86_64)
https://github.com/lillotricoli79-code/Fantasy-Ultra-Multi-Miner/releases/tag/v5.0.0-ultra

![Fantasy Ultra Multi-Miner Live Telemetry](https://github.com/user-attachments/assets/a91ae569-c5b8-4ddb-942a-8d983713f122)

![Fantasy Ultra Multi-Miner Cybernetic GUI](docs/fantasyminer_cyber_gui.png)

---

# 🚀 Fantasy Ultra Multi-Miner v5.0.0-ULTRA (Windows x64 & Linux x86_64)

**Fantasy Ultra Multi-Miner v5.0.0-ULTRA** is a high-performance hybrid miner for **Windows x64** and **Linux x86_64** (CPU + NVIDIA CUDA / OpenCL) featuring a **Cybernetic Web GUI (`:8075`)** with live configuration, real-time split-panel telemetry (`5,000`-line scrollback), hardware monitoring (NVML), ResMLP Neural AI, and support for 59+ Proof-of-Work algorithms in a single executable.

---

## ✨ Key Features

- **Simultaneous Dual Engine (CPU + GPU):** Mine with all CPU threads (AVX2 / AES-NI) and NVIDIA GPUs (`xmrig-cuda.dll` + NVML) / AMD OpenCL at the same time.
- **Cybernetic Web GUI (`:8075`) & Live Config:** Launch `1_START_FANTASYMINER_CYBER_GUI.bat` (Windows) or `./1_start_cyber_gui.sh` (Linux) for 3D Holo-Core, ResMLP-6-16-8-1 Neural Engine visualizer, scrollable ANSI TrueColor logs, and **Live Miner Config** (Pool, Wallet, Algorithm, Worker, CPU Threads, and CUDA GPU).
- **No Forced UAC (`asInvoker`):** Starts directly in standard user mode for instant CPU + CUDA mining; optionally run as Administrator for 2MB / 1GB Huge Pages & `WinRing0x64.sys` CPU MSR boost.
- **Live Split-Panel Telemetry Console:** Color-coded real-time hashrate, power draw (`W`), efficiency (`H/W`), GPU temps/fan/clocks, strong-share highlights, and live pool job stream.
- **Neural Auto-Tuner & Dual-Stream CUDA:** Built-in adaptive auto-tuner and non-blocking dual-stream GPU execution.
- **Stratum, TLS & HTTP API:** Full TLS/SSL pool support (`--tls`, `--tls-fingerprint`) and local JSON telemetry API (`127.0.0.1:21550`).
- **Dev Fee:** Fixed 1% (1 minute every 30 minutes).

---

## 📦 Package Contents

- `fantasyminer.exe` / `fantasyminer` — Main Windows x64 / Linux x86_64 miner executable
- `cyber_gui/fantasy_miner_gui.py` — Cybernetic Neural Telemetry & Live Config Web GUI (`:8075`)
- `1_START_FANTASYMINER_CYBER_GUI.bat` / `1_start_cyber_gui.sh` — One-click Cybernetic GUI launcher
- `2_START_FANTASYMINER_RX0.bat` & `3_START_FANTASYMINER_KAWPOW.bat` (and Linux `.sh` scripts) — Ready-to-edit launchers (`user_wallet`)
- `xmrig-cuda.dll` + NVRTC & OpenSSL DLLs — Native NVIDIA CUDA & TLS runtime (included in Win64 zip)
- `WinRing0x64.sys`, `neural_brain.cfg`, `README.txt`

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

Verify the downloaded archives (`SHA256SUMS.txt`):

```text
3f5da47a9d4d155182af74e0ccacc83f43c350ee51f16c3e505c1db1efd2d33e  FantasyMiner-5.0.0-ULTRA-win64.zip
0abb42f26fe6a812ad81439720847298b1e4b87ff451e497dbd8af08912a3ada  FantasyMiner-5.0.0-ULTRA-linux-x86_64.tar.gz
```

---

## 🏷️ Supported Coins & Search Tags (50)

`zecnero`, `zmr`, `monero`, `xmr`, `zephyr`, `salvium`, `tari`, `xtm`, `scash`, `wownero`, `arqma`, `safex`, `epic-cash`, `veil`, `scala`, `kevacoin`, `yadacoin`, `blockzero`, `core-blockchain`, `veruscoin`, `verushash`, `raptoreum`, `fewbit`, `ghostrider`, `ravencoin`, `kawpow`, `neoxa`, `neurai`, `quai`, `satoxcoin`, `karlsenhashv2`, `pearlhash`, `kheavyhash`, `pyrinhashv2`, `radiant`, `blake3`, `digibyte`, `odocrypt`, `kylacoin`, `flex`, `cascoin`, `avian`, `minotaurx`, `yenten`, `tidecoin`, `fennec`, `luckypepe`, `kryptokrona`, `hacash`, `randomx`
