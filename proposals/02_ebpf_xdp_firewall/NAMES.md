# Project Naming Ideas — Line-Rate eBPF/XDP Kernel Packet Firewall

> Curated to be clean, non-corny, CLI-friendly, and free of major GitHub eBPF/XDP clashes (`Katran`, `RingDrop`, and `WireGate` were excluded because existing projects use them).

---

## 1. Minimal & CLI-Ready
*(Short, sharp names for a Linux daemon / CLI)*

* **`nicguard`** — `nicguard attach eth0`
  * *Why it fits:* Literal and clear—guards traffic right at the NIC driver layer.
* **`linewall`** — `linewall status`
  * *Why it fits:* Short for line-rate kernel firewall.
* **`dropwire`** — `dropwire watch`
  * *Why it fits:* Punchy, network-focused, hints at dropping bad traffic on the wire.
* **`rxfilter`** — `rxfilter rules`
  * *Why it fits:* Refers directly to the NIC RX ring buffer where XDP hooks attach.

---

## 2. Technical & Kernel-Focused
*(Best for systems/networking reviewers and Linux internals credibility)*

* **`DriverDrop`**
  * *Why it fits:* Explains the entire architecture in two words—dropping packets at the driver.
* **`PacketEdge`**
  * *Why it fits:* Filtering at the earliest possible edge of the OS network stack.
* **`RingGate`**
  * *Why it fits:* References both the NIC RX ring and BPF ring-buffer telemetry.
* **`WireSieve`**
  * *Why it fits:* Sifting malicious floods from legitimate traffic at wire speed.

---

## 3. Product / Security-Focused
*(Clean, professional names for dashboards & reports)*

* **`XDP-Baseline`** — Emphasizes the self-learning baseline differentiator over static XDP filters.
* **`IngressZero`** — Zero OS-overhead packet filtering at ingress.
