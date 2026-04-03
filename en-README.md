# OpenSynaptic Documentation Hub

Use this page as the main entry point for repository documentation.

> **🌐 Multi-Language Support**: [English](en-README) | [简体中文](zh-README) | [完整索引](index.html)

**Snapshot date**: 2026-04-02 (local workspace)  
**Total docs under `docs/`**: rolling; see [INDEX.md](en-INDEX) for current inventory

---

## Quick Navigation

### Runtime Quick Start (validated)
1. Install: `pip install -e .`
2. Windows direct-start: `./run-main.cmd run --once --quiet`
3. Generic entrypoint: `os-node run --once --quiet`
4. First-run native recovery behavior: [../README.md#first-run-native-auto-repair](README#first-run-native-auto-repair)

### Start Here
1. [../README.md](en-README) - Project overview and installation.
2. [ARCHITECTURE.md](en-ARCHITECTURE) - System architecture and pipeline.
3. [plugins/PLUGIN_STARTER_KIT.md](en-plugins-PLUGIN_STARTER_KIT) - Plugin starter workflow.

### Core References

**Architecture and Design**
- [ARCHITECTURE.md](en-ARCHITECTURE)
- [architecture/](en-architecture-)

**API and Configuration**
- [API.md](en-API)
- [CORE_API.md](en-CORE_API)
- [CONFIG_SCHEMA.md](en-CONFIG_SCHEMA)
- [api/](en-api-)

**Python and Rust Integration**
- [PYCORE_RUST_API.md](en-PYCORE_RUST_API)
- [RSCORE_API.md](en-RSCORE_API)

### Plugins and Features

**Plugin Development**
- [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION.md](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION)
- [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION_2026.md](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026)
- [plugins/PLUGIN_QUICK_REFERENCE.md](en-plugins-PLUGIN_QUICK_REFERENCE)
- [plugins/](en-plugins-)

**Feature References**
- [TRANSPORTER_PLUGIN.md](en-TRANSPORTER_PLUGIN)
- [ID_LEASE_SYSTEM.md](en-ID_LEASE_SYSTEM)
- [ID_LEASE_CONFIG_REFERENCE.md](en-ID_LEASE_CONFIG_REFERENCE)
- [features/](en-features-)

### Guides and Tutorials
- [guides/DISPLAY_API_GUIDE.md](en-guides-DISPLAY_API_GUIDE)
- [guides/DISPLAY_API_QUICKSTART.md](en-guides-DISPLAY_API_QUICKSTART)
- [guides/QUICK_REFERENCE.md](en-guides-QUICK_REFERENCE)
- [guides/WEB_COMMANDS_REFERENCE.md](en-guides-WEB_COMMANDS_REFERENCE)
- [guides/TUI_QUICK_REFERENCE.md](en-guides-TUI_QUICK_REFERENCE)
- [guides/](en-guides-)

### Reports and Change Tracking
- [reports/CHANGELOG.md](reports-CHANGELOG)
- [reports/CHANGELOG_2026M03_24.md](en-reports-CHANGELOG_2026M03_24)
- [reports/DOC_FRESHNESS_AUDIT_2026-04-02.md](en-reports-DOC_FRESHNESS_AUDIT_2026-04-02)
- [reports/root/](reports-root-)
- [reports/IMPLEMENTATION_COMPLETE.md](en-reports-IMPLEMENTATION_COMPLETE)
- [reports/COMPREHENSIVE_COMPLETION_SUMMARY.md](en-reports-COMPREHENSIVE_COMPLETION_SUMMARY)
- [reports/](en-reports-)

### Release Operations
- [releases/RELEASE_CHECKLIST.md](en-releases-RELEASE_CHECKLIST)
- [releases/RELEASE_1_1_0_RC1_COMPLETE.md](en-releases-RELEASE_1_1_0_RC1_COMPLETE)

### Internal Documentation
- [internal/AGENTS.md](en-internal-AGENTS)
- [internal/](en-internal-)

---

## Browse by Category

| Category | Path | File Count |
|---|---|---:|
| Architecture | [architecture/](en-architecture-) | 4 |
| API | [api/](en-api-) | 2 |
| Features | [features/](en-features-) | 5 |
| Plugins | [plugins/](en-plugins-) | 10 |
| Guides | [guides/](en-guides-) | 11 |
| Reports | [reports/](en-reports-) | 36 |
| Internal | [internal/](en-internal-) | 12 |
| Releases | [releases/](en-releases-) | 11 |

---

## Common Tasks

- Build a plugin: [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION.md](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION)
- Understand architecture: [ARCHITECTURE.md](en-ARCHITECTURE)
- Integrate API: [API.md](en-API)
- Configure runtime: [CONFIG_SCHEMA.md](en-CONFIG_SCHEMA)
- Tune performance: [reports/PERFORMANCE_OPTIMIZATION_REPORT.md](en-reports-PERFORMANCE_OPTIMIZATION_REPORT)
- Review bug fixes: [reports/BUG_FIX_REPORT.md](en-reports-BUG_FIX_REPORT)

---

## Maintenance Rules

- Keep English as the canonical language for maintained docs.
- Keep topic docs in `docs/`; keep snapshots in `docs/releases/`.
- Keep process/status notes in `docs/internal/`.
- Prefer linking to canonical pages instead of duplicating content.
- Keep command examples executable and tagged as `powershell`.

For full navigation, see [INDEX.md](en-INDEX).

