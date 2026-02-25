# 🚀 How to Run the DPI Packet Analyzer — Step-by-Step Guide

---

## Prerequisites (One-Time Setup)

Before running the project, make sure you have:

### ✅ Check 1: C++ Compiler

```bash
g++ --version
```

- If you see a version number → ✅ You're good!
- If you get "command not found" → Install it:

```bash
xcode-select --install
```

### ✅ Check 2: Python 3 (Only needed for generating test data)

```bash
python3 --version
```

- If you see `Python 3.x.x` → ✅ You're good!

---

## Step 1: Open Terminal

Open the **Terminal** app on your Mac.

You can find it in:
- `Applications → Utilities → Terminal`
- Or press `Cmd + Space`, type "Terminal", and hit Enter

---

## Step 2: Navigate to the Project Folder

```bash
cd /Users/abhinavmishra/Desktop/Packet_analyzer
```

**What this does:** Moves your terminal into the project directory where all the code files are.

**Verify you're in the right place:**

```bash
ls
```

You should see files like `CMakeLists.txt`, `README.md`, `src/`, `include/`, etc.

---

## Step 3: Compile the Project

You have **two versions**. Pick one:

### Option A: Multi-Threaded Version (Recommended)

```bash
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine \
    src/dpi_mt.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

### Option B: Simple Version (Single-Threaded, for learning)

```bash
g++ -std=c++17 -O2 -I include -o dpi_simple \
    src/main_working.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

### What each flag means:

| Flag | Meaning |
|------|---------|
| `g++` | The C++ compiler |
| `-std=c++17` | Use C++17 standard |
| `-pthread` | Enable multi-threading support (only needed for Option A) |
| `-O2` | Optimize the code for better performance |
| `-I include` | Look for header files (`.h`) in the `include/` folder |
| `-o dpi_engine` | Name the output executable `dpi_engine` |
| `src/...` | The source code files to compile |

### Expected Output:

You may see 2 warnings about `ntohs` macro redefined — **these are harmless, ignore them**.

```
src/packet_parser.cpp:12:9: warning: 'ntohs' macro redefined [-Wmacro-redefined]
src/packet_parser.cpp:13:9: warning: 'ntohl' macro redefined [-Wmacro-redefined]
2 warnings generated.
```

### Verify Compilation:

```bash
ls -l dpi_engine
```

You should see the `dpi_engine` file listed. ✅

---

## Step 4: Generate Test Data (Optional)

A test file (`test_dpi.pcap`) already exists. But if you want to regenerate it:

```bash
python3 generate_test_pcap.py
```

### Expected Output:

```
Created test_dpi.pcap with test traffic
  - 16 TLS connections with SNI
  - 2 HTTP connections
  - 4 DNS queries
  - 5 packets from blocked IP 192.168.1.50
```

---

## Step 5: Run the DPI Engine

### 5a. Basic Run (No Blocking — just analyze traffic)

```bash
./dpi_engine test_dpi.pcap output.pcap
```

| Argument | Meaning |
|----------|---------|
| `./dpi_engine` | Run the compiled program |
| `test_dpi.pcap` | Input file (network traffic to analyze) |
| `output.pcap` | Output file (filtered/allowed traffic is saved here) |

**Result:** All 77 packets are forwarded (0 dropped), and you get a full traffic report.

---

### 5b. Run with Blocking Rules

```bash
./dpi_engine test_dpi.pcap output.pcap \
    --block-app YouTube \
    --block-app TikTok \
    --block-ip 192.168.1.50 \
    --block-domain facebook
```

| Flag | What It Does |
|------|-------------|
| `--block-app YouTube` | Blocks all YouTube traffic |
| `--block-app TikTok` | Blocks all TikTok traffic |
| `--block-ip 192.168.1.50` | Blocks all traffic from this IP address |
| `--block-domain facebook` | Blocks any domain containing "facebook" |

**Result:** 8 packets are dropped, 69 are forwarded.

---

### 5c. Run with Custom Thread Configuration

```bash
./dpi_engine test_dpi.pcap output.pcap --lbs 4 --fps 4
```

| Flag | What It Does |
|------|-------------|
| `--lbs 4` | Use 4 Load Balancer threads (default: 2) |
| `--fps 4` | Use 4 Fast Path threads per LB (default: 2) |

**Total processing threads = lbs × fps** → `4 × 4 = 16` threads

---

### 5d. Full Command with All Options

```bash
./dpi_engine test_dpi.pcap output.pcap \
    --lbs 2 \
    --fps 4 \
    --block-app YouTube \
    --block-app Netflix \
    --block-app TikTok \
    --block-ip 192.168.1.50 \
    --block-domain facebook \
    --block-domain instagram
```

---

## Step 6: View the Output (Optional)

### Option A: Open in Wireshark (if installed)

```bash
open output.pcap
```

This opens the filtered traffic in Wireshark where you can inspect each packet.

### Option B: Compare File Sizes

```bash
ls -lh test_dpi.pcap output.pcap
```

The `output.pcap` should be **smaller** than `test_dpi.pcap` because blocked packets were removed.

---

## 📊 Understanding the Output

When you run the engine, you'll see a report like this:

```
╔══════════════════════════════════════════════════════════════╗
║                      PROCESSING REPORT                        ║
╠══════════════════════════════════════════════════════════════╣
║ Total Packets:                77                           ║ ← Total packets read
║ Forwarded:                    69                           ║ ← Packets allowed through
║ Dropped:                       8                           ║ ← Packets blocked
╠══════════════════════════════════════════════════════════════╣
║ THREAD STATISTICS                                             ║
║   LB0 dispatched:             43                           ║ ← Load Balancer 0 handled 43 packets
║   FP0 processed:              43                           ║ ← Fast Path 0 processed 43 packets
╠══════════════════════════════════════════════════════════════╣
║                   APPLICATION BREAKDOWN                       ║
║ HTTPS                39  50.6% ##########                  ║ ← 50.6% of traffic was HTTPS
║ YouTube               1   1.3% (BLOCKED)                   ║ ← YouTube was detected and blocked
╚══════════════════════════════════════════════════════════════╝
```

---

## 🔁 Quick Reference

```bash
# Step 1: Go to project folder
cd /Users/abhinavmishra/Desktop/Packet_analyzer

# Step 2: Compile
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine src/dpi_mt.cpp src/pcap_reader.cpp src/packet_parser.cpp src/sni_extractor.cpp src/types.cpp

# Step 3: Generate test data (optional)
python3 generate_test_pcap.py

# Step 4: Run (basic)
./dpi_engine test_dpi.pcap output.pcap

# Step 4: Run (with blocking)
./dpi_engine test_dpi.pcap output.pcap --block-app YouTube --block-domain facebook --block-ip 192.168.1.50
```

---

## ⚡ Available Apps You Can Block

| App Name (use with `--block-app`) | Detected via SNI |
|-----------------------------------|------------------|
| `YouTube` | `*youtube*` |
| `Facebook` | `*facebook*` |
| `Instagram` | `*instagram*` |
| `TikTok` | `*tiktok*` |
| `Twitter` | `*twitter*` |
| `Netflix` | `*netflix*` |
| `Google` | `*google*` |
| `Amazon` | `*amazon*` |
| `GitHub` | `*github*` |
| `Discord` | `*discord*` |
| `Zoom` | `*zoom*` |
| `Spotify` | `*spotify*` |
| `Telegram` | `*telegram*` |
| `WhatsApp` | `*whatsapp*` |
| `Microsoft` | `*microsoft*` |
| `Apple` | `*apple*` |
| `Cloudflare` | `*cloudflare*` |

---

## ❓ Troubleshooting

| Problem | Solution |
|---------|----------|
| `command not found: g++` | Run `xcode-select --install` |
| `No such file or directory` | Make sure you ran `cd` to the project folder first |
| `Permission denied` | Run `chmod +x dpi_engine` to make it executable |
| `ntohs macro redefined` warning | Harmless — ignore it |
| `Segmentation fault` | Make sure the input `.pcap` file is valid |

---

Happy analyzing! 🎉
