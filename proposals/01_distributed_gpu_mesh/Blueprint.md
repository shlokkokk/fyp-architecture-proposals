# Fault-Tolerant Distributed GPU, RAM & Erasure-Coded Disk Mesh — Complete Blueprint

> **System Mission:** Pool idle GPUs, spare RAM, and SSD storage across disparate laptops and lab PCs into one unified, fault-tolerant virtual supercomputer—supporting **3D Blender rendering**, **4K video transcoding/upscaling**, and **AI training/inference** with zero data loss even if workers or the requester's own laptop crash mid-job.

---

## 1. Stage 1 — P2P Mesh Discovery, Profiling & NAT Traversal

### 1.1 Zero-Config NAT Hole-Punching & Encrypted Mesh (`WireGuard` + `QUIC`)
* **What it does:** Connects laptops sitting behind completely different home routers, college Wi-Fi NATs, or mobile hotspots into one private encrypted network without manual port-forwarding.
* **How it works:** Each node runs a lightweight daemon that registers with a lightweight STUN/coordination relay, performs UDP hole-punching, and establishes direct peer-to-peer **WireGuard/QUIC** tunnels (falling back to encrypted relay only on symmetric NATs).
* **Example:** Teammate A on hostel Wi-Fi, Teammate B on home fiber, and Teammate C on 5G hotspot run `mesh join <pool-token>`—within 3 seconds all three see each other on a private `10.99.0.x` mesh with mTLS.

### 1.2 Real-Time Hardware Telemetry & Capability Profiler
* **What it does:** Continuously benchmarks each machine's GPU TFLOPs, free VRAM, available system RAM, NVMe speed, thermal state, and network bandwidth.
* **How it works:** Runs a 2-second micro-benchmark on join and streams heartbeats every 500ms to the Coordinator so the scheduler never overloads a weak or thermal-throttling laptop.
* **Example:** Profiles Laptop 1 (`RTX 4060, 8GB VRAM, 100% power`), Laptop 2 (`GTX 1650, 4GB VRAM, battery 40%`), and Laptop 3 (`Mac M2, 16GB unified RAM`), weighting task sizes automatically.

---

## 2. Stage 2 — Unified Compute, RAM & Disk Fabric

### 2.1 Pluggable Workload Runners (3D, Video, AI)
* **Blender Cycles 3D Runner:**
  * *How:* Splits animations by frame ranges (or splits a single ultra-heavy 4K frame into spatial tiles) inside a headless Blender container.
  * *Example:* A 600-frame `.blend` animation is sliced into 10-frame micro-chunks; `RTX 4060` renders 10 frames in 25s while `GTX 1650` renders 2 frames in 20s.
* **FFmpeg NVENC / Real-ESRGAN Video Runner:**
  * *How:* Splits input video at keyframe (GOP) boundaries into independent `.mp4` segments, encodes/upscales in parallel across peers, and losslessly concatenates them.
  * *Example:* A 20-minute 1080p video is AI-upscaled to 4K across 4 laptops in 4 minutes instead of 18 minutes.
* **PyTorch / vLLM AI Runner:**
  * *How:* Partitions model layers (Pipeline Parallelism) or micro-batches across nodes, streaming activations/gradients over QUIC.

### 2.2 Heterogeneous Work-Stealing Scheduler
* **What it does:** Prevents fast GPUs from sitting idle waiting for slow laptops.
* **How it works:** Maintains a central priority queue of micro-chunks. Fast nodes pull new chunks immediately upon completion ("work-stealing"), while the final 5% of tasks trigger **speculative duplicate execution** so a slow straggler never delays completion.
* **Example:** Frame chunk `490–500` is stuck on a slow laptop; the coordinator dispatches a duplicate copy to the idle `RTX 4060`, which finishes in 8s and wins the commit.

### 2.3 Distributed RAM Paging (Over-QUIC Memory Tier)
* **What it does:** Lets a job that needs 28 GB RAM run on a laptop that only has 8 GB physical RAM without crashing.
* **How it works:** Excess tensors, scene geometry, or KV-cache pages are compressed (`LZ4`) and paged to peers' idle RAM over QUIC rather than hitting slow local swap.
* **Example:** A 24 GB LLM inference shard runs on an 8 GB host by keeping active layers local and streaming cold KV-cache pages from two idle 16 GB peers.

### 2.4 Reed-Solomon Erasure-Coded Disk Pool
* **What it does:** Ensures input projects and finished frames survive even if multiple laptops permanently vanish.
* **How it works:** Splits files into $k$ data shards + $m$ parity shards (e.g., $k=3, m=2$) distributed across peer SSDs—any 3 of 5 laptops can mathematically reconstruct 100% of the data.
* **Example:** Laptop 2's SSD dies and Laptop 4 loses Wi-Fi permanently mid-render; the remaining 3 nodes reconstruct every input asset and finished frame with zero corruption.

---

## 3. Stage 3 — Raft Control Plane, Dual-Mode Ledger & Peak Features

* **Raft-Replicated Coordinator (Survives Requester & Coordinator Crashes):** Job manifests and chunk states live in a Raft cluster—never in the requester's laptop RAM. If you close your laptop lid mid-render, the mesh finishes and you re-attach from any device using the Job ID.
* **Dual-Mode Architecture (Free Commune vs. Credit Marketplace):** A single toggle lets an admin run the pool as a **Free Campus Commune** or a **Credit/Escrow Marketplace** (credits lock at job start and release per verified chunk).
* **Federated Trust Scoring & Carbon/Energy Dashboard:** Nodes earn reputation for honest, fast completions (low-reputation nodes get throttled automatically) while a live dashboard tracks **GPU-hours & kWh saved** by using already-on idle hardware.

---

## 4. Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Worker inspects requester's data or steals files mid-transit** | **2-Tier Trust + 4-Layer Zero-Trust Defense:** (1) WireGuard + mTLS in transit, (2) client-side per-job AES-256-GCM encryption, (3) blind chunking (`chunk_9a4f.bin`, no project metadata) decrypted strictly inside **RAM-only `tmpfs`** containers with **auto-wipe on lease end** and **zero outbound internet** (zero SSD residue), and (4) **2-Tier Trust Policy:** confidential/sensitive IP is gated to **Hardware TEE nodes (Intel TDX / AMD SEV-SNP / NVIDIA Confidential Computing)** because non-TEE consumer laptops cannot block a malicious physical owner with `root` from dumping raw RAM. |
| **Malicious requester hides exploit/miner inside `.blend`, video, or `.pt` file** | **5-Layer Worker Host Protection:** (1) **Format Lock:** Blender runs with `--disable-autoexec` (blocks embedded Python scripts/drivers), AI runner enforces **`safetensors` only** (bans `pickle`/`.pt` code execution), and video headers are pre-validated in an isolated parser; (2) **Zero Host FS:** rootless, `--read-only` container/microVM with zero host mounts; (3) **Zero Network:** `--network=none` blocks reverse shells & C2 beacons; (4) **Dropped Privs:** `--cap-drop=ALL` + `seccomp` syscall filter; (5) **`cgroups` Quotas & Kill-Timer:** caps CPU/RAM/VRAM and kills runaway miners or fork-bombs automatically. |
| **Cheating worker returns fake/corrupted frames to farm credits** | **Proof-of-Compute Spot-Checks:** Coordinator randomly assigns ~5% duplicate verification chunks to two independent workers, compares perceptual/SHA-256 hashes, and slashes the cheater's escrow & reputation. |
| **Requester's laptop crashes or closes lid mid-job** | Job state lives in the Raft Coordinator + Erasure-Coded store; mesh completes the render autonomously and requester resumes/downloads via Job ID from any device. |
| **Disconnected "zombie" worker reconnects and overwrites newer work** | **Fencing Tokens:** Every task lease carries a monotonically increasing token; storage rejects stale tokens from old workers. |
| **VRAM Out-of-Memory (OOM) on weak GPUs** | Pre-flight VRAM profiler caps tile/batch sizes per node; on OOM, container gracefully checkpoints and migrates the shard. |

---

## 5. Tech Stack & Phased Build Roadmap

| Layer | Stack |
| :--- | :--- |
| **Coordinator & Scheduler** | **Go** (`hashicorp/raft`, gRPC, Work-Stealing Queue) |
| **Mesh & Transport** | **WireGuard / QUIC** (`quic-go`, STUN/TURN NAT traversal) |
| **Storage & Erasure Coding** | **MinIO / S3** + Reed-Solomon (`klauspost/reedsolomon`) |
| **Worker Runners & Sandbox** | **Docker** (`--network=none`, `--tmpfs`, NVIDIA Container Toolkit) + Blender/FFmpeg/PyTorch |
| **Dashboard UI** | **Next.js / React** + WebSockets (Live node telemetry, chunk map, carbon/credit ledger) |

* **Phase 1 (Weeks 1–3):** Build Go Coordinator + gRPC Worker + Work-Stealing queue running headless Blender frames across 2 local Docker nodes.
* **Phase 2 (Weeks 4–6):** Add WireGuard/QUIC NAT traversal, Raft replication, Reed-Solomon erasure coding, and requester-crash reconnect.
* **Phase 3 (Weeks 7–9):** Add FFmpeg/PyTorch runners, Proof-of-Compute spot-checks, Dual-Mode Credit/Trust ledger, and live React telemetry dashboard.
