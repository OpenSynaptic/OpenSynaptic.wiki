# OpenSynaptic

**2-N-2 high-performance IoT protocol stack** — standardises sensor readings into UCUM units, compresses them via Base62 encoding, wraps them in a binary packet, and dispatches over pluggable transporters (TCP / UDP / UART / LoRa / MQTT / CAN).

[![GitHub](https://img.shields.io/badge/github-OpenSynaptic-181717.svg)](https://github.com/OpenSynaptic/OpenSynaptic)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Version](https://img.shields.io/badge/version-0.3.0-orange.svg)](https://github.com/OpenSynaptic/OpenSynaptic/releases)

---

## Quick Start

| If you want to... | Start here |
| :--- | :--- |
| **Install and run** | [Installation](Installation) |
| **Send your first data** | [Minimal Usage](Minimal-Usage) |
| **See all CLI commands** | [CLI Reference](CLI-Reference) |

---

## 📖 Key Features

- **2-N-2 Protocol Stack** — Standardize → Compress → Fuse → Dispatch
- **Dual Core** — Python (pycore) + Rust (rscore), switch at runtime
- **10 Pluggable Transporters** — UDP, TCP, MQTT, LoRa, CAN, UART, RS485, QUIC, IWIP, UIP
- **ID Lease System** — Adaptive device lifecycle management
- **Performance Tuning** — Multi-process, auto-profiling, 1M+ pps

---

## Documentation by Role

| Role | Recommended Reading |
| :--- | :--- |
| **User / Operator** | [Configuration](Configuration) → [ID Lease System](ID-Lease-System) → [Transporters](Transporters) |
| **Developer** | [Architecture](Architecture) → [API Reference](API-Reference) → [Adding a Transporter](Adding-a-Transporter) |
| **Performance Engineer** | [Performance Tuning](Performance-Tuning) → [Rust Core](Rust-Core) |

---

## Latest Release: v0.3.0

- 10/10 drivers bidirectional
- ID lease system with adaptive shortening
- Protocol layer cleanup (0 duplicates)
- 880+ lines of production documentation

[Release Notes](Release-Notes) | [Upgrade Guide](Upgrade-Guide)

---

## Need Help?

- [GitHub Issues](https://github.com/OpenSynaptic/OpenSynaptic/issues) — Bug reports
- [GitHub Discussions](https://github.com/OpenSynaptic/OpenSynaptic/discussions) — Questions & ideas