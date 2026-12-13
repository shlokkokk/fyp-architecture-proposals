# Line-Rate eBPF/XDP Kernel Packet Firewall — Complete Blueprint

> **System Mission:** A **100% pure-software**, line-rate Linux kernel firewall written in Rust (`aya` eBPF/XDP) that drops millions of malicious packets per second inside the NIC driver layer *before* the OS allocates memory—paired with a self-learning Go control plane and automated attack-replay regression suite.

---

## 1. Stage 1 — NIC Driver Fast Path (`eBPF / XDP` in Rust `aya`)

### 1.1 Zero-Allocation Packet Parsing (`XDP_DRV` / `XDP_GENERIC`)
* **What it does:** Inspects and drops malicious traffic the instant it arrives at the network interface driver—before Linux allocates `sk_buff` kernel structures or invokes `iptables`.
* **How it works:** A verified Rust `aya` eBPF program attaches to the interface RX ring. It parses raw Ethernet → IPv4/IPv6/VLAN → TCP/UDP headers directly from the packet's DMA ring buffer and returns `XDP_DROP`, `XDP_PASS`, or `XDP_TX`.
* **Example:** During a 5-million-PPS SYN flood, standard `iptables` spends ~100% CPU allocating `sk_buff` objects before dropping them. Your XDP hook drops invalid SYN packets in ~40 nanoseconds at the driver, keeping host CPU under 5%.

### 1.2 Lock-Free Per-CPU Telemetry (`BPF Maps` & `RingBuf`)
* **What it does:** Tracks packet rates, SYN/ACK ratios, and connection velocity across all CPU cores with zero lock contention.
* **How it works:** Uses `BPF_MAP_TYPE_PERCPU_HASH` and `BPF_MAP_TYPE_LRU_PERCPU_HASH` so each CPU core updates its own local counters without waiting on mutexes, streaming aggregated anomaly events via a BPF Ring Buffer.
* **Example:** Tracks per-source-IP token buckets across 8 CPU cores simultaneously; if an IP exceeds 500 SYNs/sec with 0 ACKs, it is dropped in-kernel immediately.

---

## 2. Stage 2 — Adaptive User-Space Control Plane (Go)

### 2.1 Self-Learning Traffic Baseline
* **What it does:** Learns a service's normal traffic profile automatically instead of forcing admins to guess static PPS thresholds.
* **How it works:** Watches normal traffic windows (requests/sec, packet size distribution, TCP flag ratios, TLS `ClientHello` / `JA3` fingerprints) using sliding-window EWMA/z-score models, and auto-tunes anomaly sensitivity.
* **Example:** A game server normally receives 120-byte UDP packets at 60 Hz per client. When a botnet sends 1,400-byte UDP amplification junk, the baseline detector flags the distribution shift in <1s and pushes a BPF filter rule.

### 2.2 TLS / JA3 Fingerprint & L7 Burst Mitigation
* **What it does:** Catches smart botnets that stay under raw PPS limits by mimicking normal HTTP/TLS connections.
* **How it works:** Extracts `JA3` TLS handshake signatures and HTTP/2 burst patterns; flags mismatched User-Agent vs. TLS fingerprints and hot-updates eBPF block maps in microseconds without dropping valid sessions.
* **Example:** A headless Python scraper claims to be Chrome 130 in `User-Agent`, but its TLS cipher suite order (`JA3`) matches Python `urllib`—the Go control plane flags the mismatch and rate-limits that IP in-kernel.

---

## 3. Stage 3 — Attack Replay Library & Canary Safety Nets

* **Shadow / Canary Mode:** Newly generated anomaly rules run in `LOG_ONLY` shadow mode for 30 seconds before switching to `XDP_DROP`, preventing false-positive lockouts.
* **Automatic Attack Replay Library:** Every mitigated attack is automatically saved as a `.pcap` test case. Whenever you update firewall rules, a CI runner replays every past attack against your XDP binary to prove zero regressions.

---

## 4. Security & Runtime Fault Tolerance

| Threat / Runtime Failure | Engineering Mitigation |
| :--- | :--- |
| **Execution layer confusion (hardware vs. software)** | **100% pure software.** Runs on any standard Linux machine/VM by attaching to the Linux NIC driver software (`XDP_DRV`, with `XDP_GENERIC` fallback on virtual NICs)—zero custom hardware needed. |
| **User-space Go daemon crashes during an attack** | **Fail-Open Kernel Independence:** The eBPF/XDP fast path lives inside the kernel and keeps running even if user-space dies; dynamic auto-ban entries carry a kernel-side TTL so temporary blocks expire safely instead of permanently blackholing users. |
| **Spoofed IP flood exhausts kernel map memory** | Uses fixed-size **LRU Per-CPU Hash Maps** (`BPF_MAP_TYPE_LRU_PERCPU_HASH`) that automatically evict oldest entries—making kernel OOM impossible. |
| **eBPF kernel verifier rejects unsafe code** | Written in memory-safe **Rust (`aya`)** with bounded loops and explicit pointer-bounds checks verified at load time. |
| **False-positive blocks on legitimate traffic spikes** | Shadow-mode validation + per-IP token-bucket shaping (soft rate-limit before hard drop) + static admin/office IP allowlist. |

---

## 5. Tech Stack & Phased Build Roadmap

| Layer | Stack |
| :--- | :--- |
| **Kernel Fast Path** | **Rust (`aya`)** + eBPF/XDP |
| **Control Plane & Baseline Engine** | **Go** (`cilium/ebpf` or `aya` IPC, EWMA/JA3 analyzer) |
| **Attack Generator & Replay** | `hping3`, `pktgen`, `tcpreplay`, `.pcap` regression runner |
| **Live NOC Dashboard** | **Next.js / React** + WebSockets (PPS dropped, CPU saved, live JA3/SYN telemetry) |

* **Phase 1 (Weeks 1–3):** Set up Linux VM testbed + write Rust `aya` XDP packet parser (`XDP_DROP` IP blocklist + SYN token-bucket) and benchmark PPS vs. `iptables`.
* **Phase 2 (Weeks 4–6):** Build Go control plane reading BPF ring buffers, add Shadow/Canary mode, fail-open TTL watchdog, and JA3/EWMA baseline detector.
* **Phase 3 (Weeks 7–9):** Build automated `.pcap` Attack Replay Library + live NOC dashboard + full `hping3`/`pktgen` benchmark suite.
