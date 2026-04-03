# 📑 OpenSynaptic Complete Documentation Index

<div align="center">

**All Pages in One Place** — 110+ English Documents

[![](https://img.shields.io/badge/language-English-blue?style=flat-square)]()
[![](https://img.shields.io/badge/total%20docs-110%2B-brightgreen?style=flat-square)]()
[![](https://img.shields.io/badge/last%20updated-2026--04--04-blueviolet?style=flat-square)]()

[🇨🇳 中文索引](zh-INDEX) • [🏠 Home](Home) • [📖 Navigation-EN](Navigation-EN)

</div>

---

## 🚀 Quick Start (Read in Order)

| Step | Document | Purpose |
|------|----------|---------|
| 1️⃣ | [README](en-README) | Installation & overview |
| 2️⃣ | [Architecture](en-ARCHITECTURE) | System design |
| 3️⃣ | [Config Schema](en-CONFIG_SCHEMA) | Configuration guide |
| 4️⃣ | [API Overview](en-API) | Public APIs |

---

## 🏗️ By Category

### Architecture (4 docs)
| Document | Purpose |
|----------|---------|
| [Core Architecture](en-ARCHITECTURE) | Main system design |
| [Core Pipeline Interface](en-architecture-CORE_PIPELINE_INTERFACE_EXPOSURE) | Pipeline internals |
| [Architecture Evolution](en-architecture-ARCHITECTURE_EVOLUTION_COMPARISON) | Design changes |
| [FFI Analysis](en-architecture-ARCHITECTURE_FFI_ANALYSIS) | Foreign function interface |

### APIs & Contracts (8 docs)
| Document | Purpose |
|----------|---------|
| [API Overview](en-API) | All public APIs |
| [Core API](en-CORE_API) | Python core interface |
| [Pycore/Rust API](en-PYCORE_RUST_API) | Python/Rust bindings |
| [Rscore API](en-RSCORE_API) | Rust core interface |
| [Transporter Plugin](en-TRANSPORTER_PLUGIN) | Transport layer |
| [Config Schema](en-CONFIG_SCHEMA) | Configuration reference |
| [Display API Report](en-api-DISPLAY_API_FINAL_REPORT) | Display system |
| [Display Implementation](en-api-DISPLAY_API_IMPLEMENTATION_SUMMARY) | Implementation guide |

### Features & Management (7 docs)
| Document | Purpose |
|----------|---------|
| [ID Lease System](en-ID_LEASE_SYSTEM) | Device ID management |
| [ID Lease Config](en-ID_LEASE_CONFIG_REFERENCE) | ID quick reference |
| [Enhanced Port Forwarder](en-features-ENHANCED_PORT_FORWARDER_GUIDE) | Advanced routing |
| [Feature Toggles](en-features-FEATURE_TOGGLE_GUIDE) | Enable/disable features |
| [Port Forwarder](en-features-PORT_FORWARDER_COMPLETE_GUIDE) | Port forwarding guide |
| [Port Forwarder 1-to-N](en-features-PORT_FORWARDER_ONE_TO_MANY_GUIDE) | Multi-hop forwarding |
| [Universal Driver](en-features-IMPLEMENTATION_universal_driver_support) | Custom drivers |

### Plugin Development (10 docs)
| Document | Purpose |
|----------|---------|
| [Plugin Spec 2026](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026) | Latest specification |
| [Plugin Starter Kit](en-plugins-PLUGIN_STARTER_KIT) | Template code |
| [Plugin Quick Ref](en-plugins-PLUGIN_QUICK_REFERENCE) | API cheat sheet |
| [Plugin Hijacking](en-plugins-PLUGIN_HIJACKING_PORT_FORWARDING) | Advanced pattern |
| [Plugin Code Patterns](en-plugins-PLUGIN_HIJACKING_PRACTICAL_CODE) | Code examples |
| [Plugin Docs Index](en-plugins-PLUGIN_DOCS_INDEX) | All plugin docs |
| [Plugin Spec (Legacy)](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION) | Old specification |
| [Plugin Quick Ref 2026](en-plugins-PLUGIN_QUICK_REFERENCE_2026) | 2026 API summary |
| [Plugin Starter 2026](en-plugins-PLUGIN_STARTER_KIT_2026) | 2026 template |
| [Plugin Docs Revision](en-plugins-PLUGIN_DOCS_REVISION_FINAL) | Documentation |

### Guides & Tutorials (11 docs)
| Document | Purpose |
|----------|---------|
| [Display API Guide](en-guides-DISPLAY_API_GUIDE) | UI system tutorial |
| [Display Quickstart](en-guides-DISPLAY_API_QUICKSTART) | Quick start |
| [Display README](en-guides-DISPLAY_API_README) | Readme |
| [Display Index](en-guides-DISPLAY_API_INDEX) | Topic index |
| [Restart Command](en-guides-RESTART_COMMAND_GUIDE) | Graceful restarts |
| [Quick Reference](en-guides-QUICK_REFERENCE) | Main cheat sheet |
| [Web Commands](en-guides-WEB_COMMANDS_REFERENCE) | Web API commands |
| [TUI Reference](en-guides-TUI_QUICK_REFERENCE) | Terminal UI commands |
| [Refactoring Ref](en-guides-REFACTORING_QUICK_REFERENCE) | Code refactoring |
| [Upgrade v0.3.0](en-guides-upgrade-v0.3.0) | Version upgrade guide |
| [TUI Refactor](en-guides-README_TUI_REFACTOR_ZH) | TUI redesign info |

### Reports (30+ docs)
| Category | Documents |
|----------|-----------|
| **Logs** | [Changelog](en-reports-CHANGELOG_2026M03_24) • [Audit](en-reports-DOC_FRESHNESS_AUDIT_2026-04-02) |
| **Performance** | [Final Report](en-reports-FINAL_PERFORMANCE_REPORT) • [Optimization](en-reports-PERFORMANCE_OPTIMIZATION_REPORT) |
| **Completeness** | [Implementation](en-reports-IMPLEMENTATION_COMPLETE) • [Summary](en-reports-COMPREHENSIVE_COMPLETION_SUMMARY) |
| **Fixes** | [Bug Report](en-reports-BUG_FIX_REPORT) • [Code Changes](en-reports-CODE_CHANGES_SUMMARY) |
| **Build** | [Build Fix](en-reports-root-BUILD_FIX_SUMMARY) • [CFFI Final](en-reports-root-CFFI_FINAL_FIX) • [Completion](en-reports-root-FINAL_COMPLETION_REPORT) • [CFFI Match](en-reports-root-FIX_CFFI_MISMATCH) |
| **Display API** | [Refactoring](en-reports-DISPLAY_API_REFACTORING_REPORT) • [Complete](en-reports-DISPLAY_API_REFACTORING_COMPLETE) • [Final Report](en-reports-DISPLAY_API_FINAL_REPORT) |
| **Infrastructure** | [TUI Refactor](en-reports-TUI_REFACTOR_COMPLETION_SUMMARY) • [TUI Project](en-reports-TUI_REFACTOR_PROJECT_REPORT) |
| **Drivers** | [Final Audit](en-reports-drivers-final-capability-audit) • [Bidirectional](en-reports-drivers-bidirectional-capability) |
| **Releases** | [v1.1.0](en-releases-v1.1.0) • [v1.0.0-rc1](en-releases-v1.0.0-rc1) • [v0.3.0](en-releases-v0.3.0_announcement_en) • [v0.2.0](en-releases-v0.2.0_announcement) |

### Internal & Advanced (15+ docs)
| Document | Purpose |
|----------|---------|
| [Agents](en-internal-AGENTS) | Automation framework |
| [Pycore Internals](en-internal-PYCORE_INTERNALS) | Python implementation |
| [Phase 1 Playbook](en-internal-PHASE1_PERF_PLAYBOOK) | Performance optimization |
| [Phase 2 Playbook](en-internal-PHASE2_PERF_PLAYBOOK) | Phase 2 optimization |
| [Optimization](en-internal-OPTIMIZATION_REPORT) | Optimization report |
| [Module Fix](en-internal-FIX_ModuleNotFoundError) | Import issues |
| [Web Fix](en-internal-WEB_COMMAND_FIX) | Web command fixes |
| [Readme](en-internal-README) | Internal docs readme |
| [Work Summary](en-internal-WORK_SUMMARY) | Work overview |
| [Dedup Execution](en-internal-DEDUP_EXECUTION_2026M03) | Deduplication |
| [Driver Bidirectional](en-internal-DRIVER_BIDIRECTIONAL_REPORT) | Driver capability |
| [Zero Copy](en-internal-ZERO_COPY_CLOSEOUT) | Zero-copy optimization |

---

## 👥 By Role

| Role | Goal | Start Here |
|------|------|-----------|
| **New User** | Get started | [README](en-README) |
| **Developer** | Build services | [Plugin Spec](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026) |
| **API Consumer** | Use APIs | [API Overview](en-API) |
| **Operator** | Configure system | [Config Schema](en-CONFIG_SCHEMA) |
| **Performance Engineer** | Tune performance | [Performance Report](en-reports-FINAL_PERFORMANCE_REPORT) |
| **Architect** | Understand design | [Architecture](en-ARCHITECTURE) |
| **Maintainer** | Track changes | [Changelog](en-reports-CHANGELOG_2026M03_24) |

---

## 📊 Documentation Statistics

**Total: 110+ Documents**

| Category | Count |
|----------|------:|
| Core Docs | 5 |
| Architecture | 4 |
| APIs | 8 |
| Features | 7 |
| Plugins | 10 |
| Guides | 11 |
| Reports | 30+ |
| Internal | 15+ |
| Releases | 5 |

---

## 🔍 Find by Document Type

### Quick References
- [ID Lease Config](en-ID_LEASE_CONFIG_REFERENCE)
- [Config Schema](en-CONFIG_SCHEMA)
- [Quick Ref](en-guides-QUICK_REFERENCE)

### Deep Dives
- [Architecture](en-ARCHITECTURE)
- [ID Lease System](en-ID_LEASE_SYSTEM)
- [Plugin Spec 2026](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026)

### API References
- [API Overview](en-API)
- [Core API](en-CORE_API)
- [Pycore/Rust](en-PYCORE_RUST_API)
- [Rscore](en-RSCORE_API)

---

## 🌐 Languages & Navigation

<div align="center">

[🇨🇳 **中文索引**](zh-INDEX) | [🏠 **Home**](Home) | [📖 **Navigation-EN**](Navigation-EN)

---

**Last Updated:** 2026-04-04 | **Status:** ✅ Complete | **Total Docs:** 110+

[⬆ Back to top](#-opensynaptic-complete-documentation-index)

</div>

