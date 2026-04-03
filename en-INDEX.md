# OpenSynaptic Documentation Index

**Last updated**: 2026-04-02 (local workspace)  
**Language**: [English](en-INDEX) | [中文](zh-INDEX)  
**Language Selector**: [Select Language](index.html)

---

## Quick Start

Read in this order:
- [README.md](README) - Documentation hub.
- [ARCHITECTURE.md](ARCHITECTURE) - System architecture.
- [CONFIG_SCHEMA.md](CONFIG_SCHEMA) - Configuration reference.
- [API.md](API) - API overview.
- [DOCUMENT_ORGANIZATION.md](DOCUMENT_ORGANIZATION) - Documentation layout.

---

## Browse by Category

### Architecture
- [ARCHITECTURE.md](ARCHITECTURE)
- [architecture/CORE_PIPELINE_INTERFACE_EXPOSURE.md](architecture-CORE_PIPELINE_INTERFACE_EXPOSURE)
- [architecture/ARCHITECTURE_EVOLUTION_COMPARISON.md](architecture-ARCHITECTURE_EVOLUTION_COMPARISON)
- [architecture/ARCHITECTURE_FFI_ANALYSIS.md](architecture-ARCHITECTURE_FFI_ANALYSIS)
- [architecture/FFI_VERIFICATION_DIAGRAMS.md](architecture-FFI_VERIFICATION_DIAGRAMS)

### API and Runtime Contracts
- [API.md](API)
- [CORE_API.md](CORE_API)
- [PYCORE_RUST_API.md](PYCORE_RUST_API)
- [RSCORE_API.md](RSCORE_API)
- [TRANSPORTER_PLUGIN.md](TRANSPORTER_PLUGIN)
- [CONFIG_SCHEMA.md](CONFIG_SCHEMA)
- [api/DISPLAY_API_FINAL_REPORT.md](api-DISPLAY_API_FINAL_REPORT)
- [api/DISPLAY_API_IMPLEMENTATION_SUMMARY.md](api-DISPLAY_API_IMPLEMENTATION_SUMMARY)

### Features
- [ID_LEASE_SYSTEM.md](ID_LEASE_SYSTEM)
- [ID_LEASE_CONFIG_REFERENCE.md](ID_LEASE_CONFIG_REFERENCE)
- [features/ENHANCED_PORT_FORWARDER_GUIDE.md](features-ENHANCED_PORT_FORWARDER_GUIDE)
- [features/FEATURE_TOGGLE_GUIDE.md](features-FEATURE_TOGGLE_GUIDE)
- [features/PORT_FORWARDER_COMPLETE_GUIDE.md](features-PORT_FORWARDER_COMPLETE_GUIDE)
- [features/PORT_FORWARDER_ONE_TO_MANY_GUIDE.md](features-PORT_FORWARDER_ONE_TO_MANY_GUIDE)
- [features/IMPLEMENTATION_universal_driver_support.md](features-IMPLEMENTATION_universal_driver_support)

### Plugin Development
- [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION.md](plugins-PLUGIN_DEVELOPMENT_SPECIFICATION)
- [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION_2026.md](plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026)
- [plugins/PLUGIN_STARTER_KIT.md](plugins-PLUGIN_STARTER_KIT)
- [plugins/PLUGIN_STARTER_KIT_2026.md](plugins-PLUGIN_STARTER_KIT_2026)
- [plugins/PLUGIN_QUICK_REFERENCE.md](plugins-PLUGIN_QUICK_REFERENCE)
- [plugins/PLUGIN_QUICK_REFERENCE_2026.md](plugins-PLUGIN_QUICK_REFERENCE_2026)
- [plugins/PLUGIN_HIJACKING_PORT_FORWARDING.md](plugins-PLUGIN_HIJACKING_PORT_FORWARDING)
- [plugins/PLUGIN_HIJACKING_PRACTICAL_CODE.md](plugins-PLUGIN_HIJACKING_PRACTICAL_CODE)
- [plugins/PLUGIN_DOCS_INDEX.md](plugins-PLUGIN_DOCS_INDEX)
- [plugins/PLUGIN_DOCS_REVISION_FINAL.md](plugins-PLUGIN_DOCS_REVISION_FINAL)

### Guides
- [guides/DISPLAY_API_GUIDE.md](guides-DISPLAY_API_GUIDE)
- [guides/DISPLAY_API_QUICKSTART.md](guides-DISPLAY_API_QUICKSTART)
- [guides/DISPLAY_API_README.md](guides-DISPLAY_API_README)
- [guides/DISPLAY_API_INDEX.md](guides-DISPLAY_API_INDEX)
- [guides/RESTART_COMMAND_GUIDE.md](guides-RESTART_COMMAND_GUIDE)
- [guides/QUICK_REFERENCE.md](guides-QUICK_REFERENCE)
- [guides/WEB_COMMANDS_REFERENCE.md](guides-WEB_COMMANDS_REFERENCE)
- [guides/TUI_QUICK_REFERENCE.md](guides-TUI_QUICK_REFERENCE)
- [guides/REFACTORING_QUICK_REFERENCE.md](guides-REFACTORING_QUICK_REFERENCE)
- [guides/README_TUI_REFACTOR_ZH.md](guides-README_TUI_REFACTOR_ZH)

### Reports and Logs
- [reports/CHANGELOG.md](reports-CHANGELOG)
- [reports/CHANGELOG_2026M03_24.md](reports-CHANGELOG_2026M03_24)
- [reports/DOC_FRESHNESS_AUDIT_2026-04-02.md](reports-DOC_FRESHNESS_AUDIT_2026-04-02)
- [reports/root/BUILD_FIX_SUMMARY.md](reports-root-BUILD_FIX_SUMMARY)
- [reports/root/CFFI_FINAL_FIX.md](reports-root-CFFI_FINAL_FIX)
- [reports/root/FINAL_COMPLETION_REPORT.md](reports-root-FINAL_COMPLETION_REPORT)
- [reports/root/FIX_CFFI_MISMATCH.md](reports-root-FIX_CFFI_MISMATCH)
- [reports/FINAL_PERFORMANCE_REPORT.md](reports-FINAL_PERFORMANCE_REPORT)
- [reports/PERFORMANCE_OPTIMIZATION_REPORT.md](reports-PERFORMANCE_OPTIMIZATION_REPORT)
- [reports/BUG_FIX_REPORT.md](reports-BUG_FIX_REPORT)
- [reports/CODE_CHANGES_SUMMARY.md](reports-CODE_CHANGES_SUMMARY)
- [reports/COMPREHENSIVE_COMPLETION_SUMMARY.md](reports-COMPREHENSIVE_COMPLETION_SUMMARY)
- [reports/IMPLEMENTATION_COMPLETE.md](reports-IMPLEMENTATION_COMPLETE)

### Releases
- [releases/RELEASE_CHECKLIST.md](releases-RELEASE_CHECKLIST)
- [releases/RELEASE_1_1_0_RC1_COMPLETE.md](releases-RELEASE_1_1_0_RC1_COMPLETE)
- [releases/v1.1.0.md](releases-v1.1.0)

### Internal
- [internal/AGENTS.md](internal-AGENTS)
- [internal/FIX_ModuleNotFoundError.md](internal-FIX_ModuleNotFoundError)
- [internal/WEB_COMMAND_FIX.md](internal-WEB_COMMAND_FIX)

---

## By Role

| Role | Main Goal | Start Here |
|---|---|---|
| New developer | Fast onboarding | [plugins/PLUGIN_STARTER_KIT.md](plugins-PLUGIN_STARTER_KIT) |
| Plugin developer | Build services/plugins | [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION.md](plugins-PLUGIN_DEVELOPMENT_SPECIFICATION) |
| API consumer | Integrate APIs | [API.md](API) |
| Operator | Configure runtime | [CONFIG_SCHEMA.md](CONFIG_SCHEMA) |
| Performance engineer | Tune throughput/tail latency | [reports/PERFORMANCE_OPTIMIZATION_REPORT.md](reports-PERFORMANCE_OPTIMIZATION_REPORT) |
| Architect | Understand system design | [ARCHITECTURE.md](ARCHITECTURE) |
| Maintainer | Track changes | [reports/CHANGELOG.md](reports-CHANGELOG) |

---

## Stats (Local Workspace)

| Category | Count |
|---|---:|
| `docs/architecture/` | 4 |
| `docs/api/` | 2 |
| `docs/features/` | 5 |
| `docs/plugins/` | 10 |
| `docs/guides/` | 11 |
| `docs/reports/` | 36 |
| `docs/internal/` | 12 |
| `docs/releases/` | 11 |

Total markdown files in `docs/`: **107**

---

## Other Resources

- Project README: [../README.md](README)
- Releases: [releases/](releases-)
- Assets: [assets/](assets-)

