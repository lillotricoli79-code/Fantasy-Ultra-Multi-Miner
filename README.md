👉 ## ⬇️ Download Latest Release (Windows x64)
👉 https://github.com/lillotricoli79-code/Fantasy-Ultra-Multi-Miner/releases/tag/v5.0.0-ultra

## 🚀 Fantasy Ultra Multi-Miner v5.0.0-ULTRA (Windows x64)

High-performance hybrid miner for **Windows x64**, engineered for multi-core CPUs (`AVX2` / `AVX-512` / `VAES` / `SHA-NI` / `AES-NI` / `Huge Pages` / `MSR Boost`), **NVIDIA GPUs** via native CUDA engine (`xmrig-cuda.dll` + NVML telemetry), and **AMD GPUs** via OpenCL.

### ✨ Key Features
- **56 Supported Algorithms** in a single unified binary.
- **Native Multi-GPU Support:** NVIDIA CUDA (`xmrig-cuda.dll`) + NVML hardware health monitoring and AMD OpenCL + ADL.
- **Automatic CPU MSR Optimization:** Built-in `WinRing0x64.sys` driver support and `2MB / 1GB` Huge Pages for maximum hashrate on RandomX and CPU algorithms.
- **Full Stratum & TLS Support:** Native encrypted SSL/TLS connections with certificate fingerprint pinning.
- **Dev Fee:** Fixed 1% (1 minute every 30 minutes).

---

### 📦 Package Contents
- `fantasyminer.exe` — Main Windows x64 executable (standalone, statically linked)
- `xmrig-cuda.dll` — NVIDIA CUDA plugin
- `WinRing0x64.sys` — Kernel driver for CPU MSR registers
- `config.json` — Ready-to-edit configuration template
- `start.bat` — Quick-start batch script
- `README.txt` — Complete user manual

---

### 🛠️ Supported Algorithms (56 Total)

* **RandomX Family (16):** `rx/0`, `rx/2`, `rx/wow`, `rx/arq`, `rx/graft`, `rx/sfx`, `rx/yada`, `rx/epic`, `rx/veil`, `rx/vtx`, `rx/c64`, `rx/scash`, `rx/pp`, `rx/xla`, `rx/keva`, `rx/xcb`
* **Yescrypt & Yespower (6):** `yescryptr8`, `yescryptr16`, `yescryptr32`, `yespower-r16`, `yespowertide`, `yespower-advc`
* **GhostRider, MinotaurX & Multi-Hash (7):** `ghostrider`, `fortunehash`, `minotaurx`, `flex`, `flex-lcn`, `verushash`, `odocrypt`
* **ProgPoW & GPU-Heavy (4):** `kawpow`, `x16rs`, `kryptokrona`, `cn/gpu`
* **CryptoNight & Argon2 (23):** `cn/0`, `cn/1`, `cn/2`, `cn/r`, `cn/fast`, `cn/half`, `cn/xao`, `cn/rto`, `cn/rwz`, `cn/zls`, `cn/double`, `cn/ccx`, `cn-lite/0`, `cn-lite/1`, `cn-heavy/0`, `cn-heavy/tube`, `cn-heavy/xhv`, `cn-pico`, `cn-pico/tlo`, `cn/upx2`, `argon2/chukwa`, `argon2/chukwav2`, `argon2/wrkz`

---

### ⚡ Quick Start
1. Extract the archive into a folder (add the folder to Windows Defender exclusions if needed).
2. Run `fantasyminer.exe` **as Administrator** to enable MSR boost and Huge Pages:
```cmd
fantasyminer.exe -a rx/0 -o stratum+tcp://POOL_ADDRESS:PORT -u YOUR_WALLET.Worker1 -p x --cuda
```

### 🔒 Checksum (SHA-256)
`E9CFB5E3D3E8AB970F0A61154047B2C9BB63557AF1E6B8171D87E3FBF5F6D737`
