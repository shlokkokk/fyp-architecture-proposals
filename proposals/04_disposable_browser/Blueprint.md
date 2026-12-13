# Disposable, Pixel-Streamed "Zero-Trust" Browser — Complete Blueprint

> **System Mission:** A Remote Browser Isolation (RBI) platform where every browser tab executes inside a **locked, ephemeral Firecracker MicroVM / rootless container** and streams only harmless WebRTC video pixels to the user—meaning phishing links, poisoned PDFs, and zero-day browser exploits never touch the user's real machine.

---

## 1. Stage 1 — Ephemeral Tab Orchestrator & Memory Optimization

### 1.1 Shared-Base Sandbox Pool (Solving Per-Tab Memory Overhead)
* **What it does:** Isolates every single tab in its own sandbox without needing 4 GB of RAM per tab.
* **How it works:**
  1. **Copy-on-Write Base (`OverlayFS` + KSM):** All tabs share **one read-only base OS + Chromium memory footprint** in RAM via Kernel Samepage Merging (KSM)—each extra tab only consumes **~150–250 MB** of delta RAM.
  2. **Unified Sandbox Driver:** Supports **Firecracker MicroVMs** (~125 ms boot, ~5 MB VM overhead, separate kernel per tab) for KVM production, and **Rootless Docker / gVisor (`runsc`)** for local dev/Windows/WSL.
  3. **Auto-Hibernation:** Tabs idle for >60s are frozen (`SIGSTOP` / compressed to `zram`), dropping CPU to **0%** and freeing RAM until clicked.
* **Example:** Opening 10 isolated tabs takes ~2 GB total RAM instead of 40 GB; closing Tab 4 wipes its entire rootfs and memory in <50 ms.

---

## 2. Stage 2 — Sub-20ms WebRTC Pixel Streaming & Input Airlock

### 2.1 Hardware-Accelerated Pixel & Audio Stream
* **What it does:** Turns the user's local browser into a harmless "dumb screen" showing live video of the remote tab.
* **How it works:** Inside each tab sandbox, headless Chromium renders to a virtual framebuffer (`Xvfb` / Wayland), encoded via VP9/H.264 over **WebRTC** to the client browser. Mouse, scroll, and keyboard events travel back over a WebRTC DataChannel.
* **Example:** You open a rigged zero-day browser exploit page. The exploit executes inside the remote sandbox, crashes *that* throwaway container, and your real laptop never executes a single byte of its JavaScript.

### 2.2 Clipboard Sanitizer & Client-Side Encrypted Cookie Vault
* **What it does:** Prevents malware in a tab from stealing your saved passwords, session cookies, or injecting malicious clipboard payloads.
* **How it works:**
  * **Clipboard Airlock:** Strips HTML/scripts/files from copy-paste, passing **plain UTF-8 text only**.
  * **Zero-Trust Cookie Vault:** Cookies/credentials live encrypted on the user's local device and are injected *only* into exact TLS-verified domains, wiped when the tab closes.
* **Example:** Even if a malicious ad script runs on `evil-site.com` in Tab 2, it cannot read your Gmail cookie from Tab 1 because Tab 1 and Tab 2 are physically separate sandboxes.

---

## 3. Stage 3 — Content Disarm & Reconstruction (CDR) File Airlock + Honeypot Mode

### 3.1 CDR Download Sanitizer
* **What it does:** Stops poisoned PDFs, Word docs, and images from infecting your laptop when downloaded.
* **How it works:** Downloads are intercepted inside the sandbox, sent to a separate **CDR Airlock container** that strips all macros, embedded JavaScript, and metadata, re-renders pages into clean flattened PDFs/PNGs, and delivers only the safe output.
* **Example:** You download `invoice_2026.pdf` containing a hidden PowerShell exploit payload. The CDR airlock strips the active objects and delivers a visually identical, 100% inert PDF.

### 3.2 Behavioral 0-Day Honeypot Mode *(Peak Feature)*
* **What it does:** Lets security analysts deliberately detonate a suspicious URL inside the isolated tab while recording every syscall, DNS lookup, and file drop into an instant threat report.
* **Example:** Open a suspected phishing URL in **Honeypot Mode** → watch it attempt to download a dropper binary and beacon to `185.x.x.x`, then export the full IOC/threat report when you close the tab.

---

## 4. Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Per-tab VM memory explosion** | **Copy-on-Write (`OverlayFS` + KSM) + Firecracker/Rootless Containers + `SIGSTOP`/`zram` Auto-Hibernation** reduces per-tab delta RAM to ~150–250 MB and idle tabs to 0% CPU. |
| **Browser exploit attempts kernel/container escape** | Firecracker gives each tab its own hardware-virtualized kernel via KVM; container fallback enforces rootless user namespaces, `--cap-drop=ALL`, and strict `seccomp-bpf` allowlists. |
| **Slow Wi-Fi causes blurry or laggy pixel stream** | WebRTC adaptive bitrate + dynamic FPS scaling (60 FPS during active scrolling/video, 5 FPS on static reading pages). |
| **Malware persists across browsing sessions** | Every tab uses an ephemeral CoW overlay destroyed on close—zero persistent disk state survives between tabs. |
| **Tab crash or OOM inside remote Chromium** | Watchdog restarts only that isolated tab's sandbox in <200 ms without affecting any other open tab. |

---

## 5. Tech Stack & Phased Build Roadmap

| Layer | Stack |
| :--- | :--- |
| **Tab Orchestrator** | **Go** or **Python (FastAPI)** + Sandbox Driver (`Docker`/`gVisor` + `Firecracker`) |
| **Browser & Streaming** | Headless **Chromium** + **GStreamer / Pion WebRTC** (VP9/H.264) |
| **CDR Airlock** | Isolated Python/Poppler/LibreOffice PDF-to-Image-to-PDF flattener |
| **Client UI** | **Next.js / React** (Tabbed WebRTC viewer, Honeypot IOC drawer, Vault) |

* **Phase 1 (Weeks 1–3):** Build single-tab Dockerized Chromium → WebRTC pixel/input streamer with sub-30ms local latency.
* **Phase 2 (Weeks 4–6):** Add multi-tab orchestrator, `OverlayFS` CoW + idle tab `SIGSTOP` hibernation, plain-text clipboard scrub, and CDR PDF airlock.
* **Phase 3 (Weeks 7–9):** Add Firecracker KVM driver support, Behavioral 0-Day Honeypot Mode IOC logger, and memory/latency benchmarks vs. VirtualBox.
