# Final Year Project — Complete Architecture, Simple Walkthroughs & Security/Runtime Defense

> **System Architecture & Threat Model:** End-to-end execution flow, core engineering stack, and security/runtime fault tolerance for each proposed system.

---

## 1. Fault-Tolerant Distributed GPU, RAM & Disk Mesh

### How GPU, RAM & Storage Sharing Works
Think of a heavy 3D Blender animation (500 frames) or an AI training job like a 500-piece jigsaw puzzle.
1. **You submit the job once** from your laptop. Your laptop encrypts the project and slices it into small pieces (e.g., 10 frames per piece).
2. **A central Coordinator** (the traffic controller) checks which teammates' laptops are idle, how fast their GPUs are, and how much RAM/VRAM they have.
3. **Work-Stealing:** An RTX 4060 laptop grabs 10 frames, finishes in 20 seconds, and immediately grabs 10 more. A weaker GTX 1650 grabs 2 frames at a time. Nobody waits on the slowest laptop.
4. **If a laptop needs more RAM** than it physically has, it borrows spare RAM from another laptop on the network over a fast encrypted tunnel.
5. **When all 500 pieces finish**, they are stitched back into the final video/model and saved across multiple disks using erasure coding—so even if your own laptop was closed the whole time, you open it later and download the finished result.

### Technical Architecture
* **Workload Runners:** Headless **Blender Cycles** (frame/tile splitting), **FFmpeg NVENC / Real-ESRGAN** (GOP chunking), and **PyTorch / vLLM** (pipeline/micro-batch sharding).
* **Control Plane:** **Raft-replicated Coordinator** + sub-second gRPC heartbeats + **MinIO/S3** with **Reed-Solomon Erasure Coding** across peer SSDs.
* **Networking:** **WireGuard / QUIC** P2P mesh with STUN/TURN NAT hole-punching so laptops on different home/college Wi-Fi networks connect without port-forwarding.
* **RAM Paging:** Distributed swap/KV-cache tier over QUIC when a job's memory footprint exceeds a single node's local RAM.
* **Optional Dual-Mode Ledger:** Switchable between **Free Lab Commune** and **Credit/Escrow Marketplace**.

### Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Worker Data Exposure & Mid-Transit Interception** | **4-Layer Zero-Trust Defense:**<br>1. **In-Transit:** End-to-end **WireGuard + mTLS** encrypts all network traffic.<br>2. **Before Leaving Requester:** Files are encrypted client-side with a per-job **AES-256-GCM** key.<br>3. **RAM-Only Execution + Blind Chunking:** Each worker receives *only* a tiny fragment (e.g., 5 of 500 frames) decrypted inside an isolated **RAM-only `tmpfs`** container with **zero outbound internet** (cannot exfiltrate data).<br>4. **Hardware TEEs (Production Path):** For ultra-sensitive jobs, run on **Intel TDX / AMD SEV-SNP / NVIDIA Confidential Computing**, where even the host machine's root admin cannot read GPU/RAM memory. *(On consumer hardware without a hardware TEE, a physical owner with root could inspect local RAM—which is why blind chunking + RAM-only execution + TEE routing for sensitive jobs is used.)* |
| **Worker fakes results or returns garbage to farm credits** | **Proof-of-Compute Spot-Checks:** Coordinator randomly assigns ~5% duplicate verification chunks to two independent workers and compares output hashes; mismatches slash the cheater's escrow/reputation. |
| **Requester's laptop closes lid / crashes mid-job** | Job state & chunks live on the **Raft Coordinator + Erasure-Coded Store**, never in the requester's RAM. Mesh finishes the job and requester re-attaches via Job ID from any device. |
| **Worker laptop dies or loses Wi-Fi mid-frame** | 2-second heartbeat timeout triggers instant lease revocation and re-queues only the unfinished chunk to another healthy GPU. |
| **Disconnected "zombie" worker reconnects and overwrites newer work** | **Fencing Tokens:** Every task lease carries a monotonically increasing token; storage rejects stale tokens from old workers. |
| **VRAM Out-of-Memory (OOM) crash on a weak laptop** | Pre-flight VRAM profiler assigns smaller tile/batch sizes to low-VRAM nodes; if OOM still occurs, container gracefully checkpoints and migrates the shard. |

---

## 2. Line-Rate Kernel Packet Blocker & Autonomous Traffic Firewall (eBPF/XDP)

### How Packet Filtering Works at the Driver Layer
Normally, when data packets hit a server, the operating system (Linux) does a ton of heavy paperwork for every single packet—allocating memory, creating internal structures, and passing it up through 5 layers—*before* a normal firewall (`iptables`) even decides to drop it. During a DDoS flood, the CPU dies just doing that paperwork.

Our firewall uses **eBPF/XDP**, which attaches **directly inside the Linux Network Card (NIC) driver**—the very front door of the computer. The instant a packet arrives at the network card, our tiny verified program checks it in **nanoseconds** and drops malicious packets *before* Linux even allocates memory for them.

### Technical Architecture
* **Fast Path (Rust `aya` + eBPF/XDP):** Attaches at `XDP_DRV` (NIC driver ring) with `XDP_GENERIC` fallback. Parses L2/L3/L4 headers and drops blacklisted/malformed packets with zero `sk_buff` allocation.
* **Lock-Free Telemetry:** Uses **Per-CPU BPF Hash Maps & Ring Buffers** to track SYN/ACK ratios, packet entropy, and connection velocity across CPU cores with zero lock contention.
* **Adaptive Control Plane (Go):** Reads ring-buffer metrics, learns normal traffic baselines, detects anomalies (SYN floods, JA3/TLS fingerprint drift, burst spikes), and hot-updates BPF block maps in microseconds.
* **Attack Replay Library:** Every blocked attack is captured into a replayable `.pcap` regression suite.

### Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Execution Layer (Software NIC Driver vs. Custom Hardware)** | **100% pure software—no custom hardware required.** It attaches to the **NIC driver's RX ring inside the Linux kernel (`XDP_DRV`)** on any standard Linux machine/VM. It runs right at the hardware-software boundary before the OS network stack allocates `sk_buff` memory (the same architecture Cloudflare and Meta use). |
| **False-positive blocks locking out real users** | **Shadow / Canary Mode + Token Bucket:** New auto-detected rules run in *shadow-log mode* first, and rate-limiters use per-IP token buckets instead of blind permanent bans. |
| **User-space Go control daemon crashes** | **Fail-Open Kernel Safety:** The kernel XDP fast-path runs independently of user-space; if the Go daemon dies, a watchdog TTL expires temporary dynamic rules so legitimate traffic is never blackholed. |
| **eBPF Kernel Verifier rejects complex loops/code** | All packet parsing uses **bounded loops** and fixed-offset pointer arithmetic verified at compile/load time by `aya` + `llvm-bpf`. |
| **Spoofed IP / SYN-flood exhausting hash map memory** | Uses **LRU (Least Recently Used) Per-CPU Hash Maps** (`BPF_MAP_TYPE_LRU_PERCPU_HASH`) with fixed memory caps so an attacker can never OOM the kernel. |

---

## 3. Full-Spectrum Autonomous Red-Team & Self-Verifying Exploit Engine

### How Autonomous Chaining & Verification Works
Normal scanners (`Nuclei`, `Burp`) just throw 5,000 pre-written payloads at URLs and dump a huge report full of false alarms.
1. **Explore like a human:** A headless browser clicks through multi-step flows (login, OTP, checkout, GraphQL, WebSockets) while a code analyzer reads source/containers if available.
2. **Connect the dots (Attack Graph):** It maps every endpoint, user role, and token into a graph and uses **Monte Carlo Tree Search (MCTS)** to chain small bugs into a real attack (e.g., *IDOR leaks internal token → SSRF hits internal admin API*).
3. **Prove it safely:** Before reporting anything, it spins up an **isolated Docker copy ("target twin")**, runs the full exploit chain, records a **100% reproducible PoC**, and auto-generates + tests a code/Semgrep patch.

### Technical Architecture
* **Hybrid Surface + Code Engine:** Playwright headless crawler (SPAs, WebSockets, JWT/OAuth) + AST/taint analysis (`Semgrep`/CodeQL) + fuzzing/`angr` for binary/C targets.
* **Planner:** **Neo4j Attack Graph** + **MCTS** planner for multi-hop exploit chaining across classic OWASP, HTTP/2 single-packet race conditions, SSTI, and LLM prompt/tool-injection flaws.
* **Self-Patching Loop:** Generates a code diff + custom Semgrep CI rule, verifies the PoC fails and functional tests pass inside the Docker twin, and opens a PR.

### Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Engine accidentally DDoSes or corrupts a live production target** | **Strict Scope & Twin Isolation:** Destructive payloads (RCE, `DROP TABLE`, race-condition floods) are **blocked against external targets** and executed *only* inside the isolated local Docker target twin, enforced by an outbound proxy allowlist + rate limiter. |
| **Infinite crawling / MCTS state explosion on large SPAs** | **DOM-Hash Deduplication + Token Budget:** Normalizes dynamic URLs/DOM trees so identical templates aren't re-crawled, and caps MCTS depth/iterations per attack surface. |
| **LLM hallucinates fake vulnerabilities** | **Zero-False-Positive Gate:** A finding is **never reported** unless the deterministic PoC script successfully reproduces the exploit inside the sandboxed twin and passes an oracle check. |
| **Auto-generated patch breaks real app functionality** | **Regression Test Gate:** Patches must pass both (1) PoC exploit-blocked check and (2) the target repo's existing unit/integration test suite before being marked verified. |

---

## 4. Disposable, Pixel-Streamed "Zero-Trust" Browser

### How Per-Tab Isolation Works
When you open a sketchy link or PDF in Chrome, your laptop downloads and runs that website's JavaScript/PDF code *directly on your own CPU*. If it's a zero-day exploit, you're infected.
Here, **your local browser is just a dumb TV screen**:
1. When you open a tab, a **locked disposable container/microVM** on the server opens the real website.
2. It streams **only harmless video pixels (WebRTC)** to your screen and sends your mouse clicks back.
3. Downloaded PDFs go through an **airlock** that strips scripts and re-renders clean pages.
4. When you close the tab, **that disposable environment is wiped to zero in milliseconds**.

### Technical Architecture
* **Isolation Layer:** Pre-warmed pool of **Firecracker MicroVMs** (or rootless locked **gVisor/Docker** containers with strict `seccomp-bpf` + read-only rootfs) running headless Chromium.
* **Streaming:** Hardware-accelerated **WebRTC (VP9/H.264)** pixel & audio stream with bi-directional input forwarding (<25ms LAN / <50ms WAN latency).
* **CDR Airlock:** Intercepts all file downloads, strips active content/macros/JS, re-renders PDFs/images, and delivers only sanitized artifacts.

### Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Per-Tab Memory Overhead & Scalability** | **3-Tier Memory Optimization (No Heavy Full VMs):**<br>1. **Shared Memory Pages (Copy-on-Write + KSM):** Instead of booting full 4 GB OS VMs like VirtualBox, all tabs share one read-only base OS/Chromium memory footprint via **OverlayFS + Kernel Samepage Merging (KSM)**—each extra tab uses only **~150–250 MB** delta RAM.<br>2. **Firecracker MicroVMs / Rootless Containers:** Firecracker boots in **~125 ms** with **~5 MB** VM overhead (what AWS Lambda uses); rootless Docker/gVisor containers can be swapped in via a unified sandbox driver.<br>3. **Auto-Hibernation (Freeze Inactive Tabs):** Any tab idle for >60 seconds is paused (`SIGSTOP` / memory swapped to `zram`), dropping CPU to **0%** and freeing RAM until re-focused. |
| **Malware tries to escape the browser container to the host** | **Defense-in-Depth Jail:** Rootless user namespaces + strict `seccomp-bpf` syscall allowlist + no host filesystem mounts + dropped Linux capabilities (`--cap-drop=ALL`). |
| **Malware steals your saved passwords or session cookies** | **Client-Side Encrypted Cookie Vault:** Credentials/cookies live encrypted on the user's device and are injected *only* into exact matching TLS-verified domains, wiped immediately when the tab closes. |
| **Clipboard malware / poisoned file download** | Clipboard is scrubbed to **plain text only** (no rich HTML/executable objects); downloads are forced through the **CDR Airlock** (re-rendered clean PDF/PNG). |
| **Slow Wi-Fi causes blurry/laggy pixel stream** | WebRTC adaptive bitrate + dynamic FPS scaling (60 FPS during scrolling, 5 FPS when reading static text). |

---

## 5. Autonomous Binary/Malware Decompiler & Behavior Twin

### How Automated Decompilation & Unpacking Works
When analysts find an unknown `.exe` or Linux binary, it's usually scrambled ("packed") and full of ugly assembly (`FUN_00401a20`), taking days to reverse-engineer.
1. **Static Scan:** Disassembles the binary and **skips 70–85% of standard library code** right away.
2. **Dynamic RAM Unpack:** Runs the binary in a locked emulator with fake internet (`INetSim`). The second it unpacks its hidden code into memory, **Frida** grabs the clean unpacked code straight from RAM—and fast-forwards any `sleep()` delays.
3. **Targeted Puzzle Solver:** If the malware hides behind a secret password/date check, `angr` solves *just that one branch* mathematically.
4. **AI Cleanup:** Turns the ugly assembly + runtime behavior into **clean, readable C/Python code + a YARA detection rule**.

### Technical Architecture
* **Stage 1 (Static):** **Ghidra Headless / Radare2** with **FLIRT/FIDB library fingerprinting** to skip standard compiler boilerplate.
* **Stage 2 (Dynamic):** **QEMU** sandbox + **INetSim** (simulated DNS/HTTP) + **Frida** hooking `VirtualAlloc`/`mmap`/`mprotect` (to dump unpacked payloads) and `connect`/`CryptDecrypt` (to log C2 & keys).
* **Stage 3 (Targeted Symbolic):** **`angr`** scoped strictly to flagged suspicious branches (15s timeout).
* **Stage 4 (Parallel LLM Lift):** Async per-function IR + syscall trace summarization → readable pseudocode + **YARA/Sigma** rules + **Cross-Sample Family Fingerprinting**.

### Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Analysis Latency & Symbolic Execution Bottlenecks** | **4-Part Speed Pipeline (Seconds/Minutes, Not Days):**<br>1. **Skip 80% Library Boilerplate:** FLIRT/FIDB signatures immediately ignore standard `libc`/STL/runtime code and analyze *only* the ~15–20% custom payload.<br>2. **Sleep-Skipping (Time Compression):** Malware often calls `sleep(600)` to wait out sandboxes. Frida hooks `sleep`/`nanosleep`/`WaitForSingleObject` and returns in **0 ms**.<br>3. **Scoped `angr` (No Path Explosion):** Never run `angr` on a whole binary. Run it *only* on the exact 1–2 suspicious conditional branches with a hard **15-second solver timeout**.<br>4. **Parallel Async LLM Lifting:** Functions are cleaned up concurrently in parallel batches rather than sequentially. *(Target benchmark: 30–120 seconds per binary—comparable to commercial sandboxes like Any.Run, vs. hours/days manually).* |
| **Malware detects the VM/debugger and refuses to run** | **Frida Evasion Patcher:** Automatically spoofs `IsDebuggerPresent`, `ptrace`, CPUID hypervisor bits, and `rdtsc` timing deltas so the malware thinks it's on a real victim PC. |
| **Malware escapes sandbox or attacks real internet** | **Air-Gapped QEMU Snapshot:** Zero real internet access (`INetSim` intercepts all DNS/HTTP locally); VM disk reverts to a clean immutable snapshot after every run. |
| **Huge binary overflows LLM context window** | **Call-Graph Slicing:** Feeds only the target function + its immediate 1-hop callees + its dynamic Frida syscall trace per request. |
