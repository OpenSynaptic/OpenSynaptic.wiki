# Quick Documentation Finder

Use this page to quickly jump to the right document set.

---

## Runtime First Start

Use one of the following commands to start `main` directly:

```powershell
# Windows shortcut (no Activate.ps1 required)
.\run-main.cmd run --once --quiet

# Installed entrypoint
os-node run --once --quiet
```

If native runtime libraries are missing on first run, startup will auto-attempt native build once and retry node creation.
Manual fallback:

```powershell
os-node native-check
os-node native-build
```

---

## I am..., I want...

### New Developer
- Fast onboarding -> [plugins/PLUGIN_STARTER_KIT.md](en-plugins-PLUGIN_STARTER_KIT)
- Understand architecture -> [ARCHITECTURE.md](en-ARCHITECTURE)
- Build first plugin -> [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION.md](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION)

### Plugin Developer
- Development spec -> [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION_2026.md](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026)
- Quick reference -> [plugins/PLUGIN_QUICK_REFERENCE_2026.md](en-plugins-PLUGIN_QUICK_REFERENCE_2026)
- Transporter integration -> [TRANSPORTER_PLUGIN.md](en-TRANSPORTER_PLUGIN)
- Practical code samples -> [plugins/PLUGIN_HIJACKING_PRACTICAL_CODE.md](en-plugins-PLUGIN_HIJACKING_PRACTICAL_CODE)

### API Integrator
- API overview -> [API.md](en-API)
- Display API guide -> [guides/DISPLAY_API_GUIDE.md](en-guides-DISPLAY_API_GUIDE)
- Display API quickstart -> [guides/DISPLAY_API_QUICKSTART.md](en-guides-DISPLAY_API_QUICKSTART)
- Config schema -> [CONFIG_SCHEMA.md](en-CONFIG_SCHEMA)

### System Operator
- Runtime configuration -> [CONFIG_SCHEMA.md](en-CONFIG_SCHEMA)
- ID lease system -> [ID_LEASE_SYSTEM.md](en-ID_LEASE_SYSTEM)
- ID lease config reference -> [ID_LEASE_CONFIG_REFERENCE.md](en-ID_LEASE_CONFIG_REFERENCE)
- Web command reference -> [guides/WEB_COMMANDS_REFERENCE.md](en-guides-WEB_COMMANDS_REFERENCE)
- TUI quick reference -> [guides/TUI_QUICK_REFERENCE.md](en-guides-TUI_QUICK_REFERENCE)

### Performance Engineer
- Optimization report -> [reports/PERFORMANCE_OPTIMIZATION_REPORT.md](en-reports-PERFORMANCE_OPTIMIZATION_REPORT)
- Final performance summary -> [reports/FINAL_PERFORMANCE_REPORT.md](en-reports-FINAL_PERFORMANCE_REPORT)
- Architecture evolution analysis -> [architecture/ARCHITECTURE_EVOLUTION_COMPARISON.md](en-architecture-ARCHITECTURE_EVOLUTION_COMPARISON)

### Troubleshooting
- Bug fix notes -> [reports/BUG_FIX_REPORT.md](en-reports-BUG_FIX_REPORT)
- Module import fix -> [internal/FIX_ModuleNotFoundError.md](en-internal-FIX_ModuleNotFoundError)
- Web command fix -> [internal/WEB_COMMAND_FIX.md](en-internal-WEB_COMMAND_FIX)
- All reports -> [reports/](en-reports-)

### Architect / Maintainer
- Architecture -> [ARCHITECTURE.md](en-ARCHITECTURE)
- Core API -> [CORE_API.md](en-CORE_API)
- FFI analysis -> [architecture/ARCHITECTURE_FFI_ANALYSIS.md](en-architecture-ARCHITECTURE_FFI_ANALYSIS)
- Documentation structure -> [DOCUMENT_ORGANIZATION.md](en-DOCUMENT_ORGANIZATION)

---

## Category Overview

- Architecture and design -> `docs/architecture/`
- API references -> root docs + `docs/api/`
- Feature guides -> `docs/features/`
- Plugin development -> `docs/plugins/`
- User/developer guides -> `docs/guides/`
- Reports and logs -> `docs/reports/`
- Internal notes -> `docs/internal/`

---

## Typical Workflows

1. Start plugin development:
   - [plugins/PLUGIN_STARTER_KIT.md](en-plugins-PLUGIN_STARTER_KIT)
   - [plugins/PLUGIN_DEVELOPMENT_SPECIFICATION_2026.md](en-plugins-PLUGIN_DEVELOPMENT_SPECIFICATION_2026)
   - [plugins/PLUGIN_QUICK_REFERENCE_2026.md](en-plugins-PLUGIN_QUICK_REFERENCE_2026)
2. Understand system internals:
   - [README.md](en-README)
   - [ARCHITECTURE.md](en-ARCHITECTURE)
   - [CORE_API.md](en-CORE_API)
3. Integrate APIs:
   - [API.md](en-API)
   - [guides/DISPLAY_API_GUIDE.md](en-guides-DISPLAY_API_GUIDE)
   - [CONFIG_SCHEMA.md](en-CONFIG_SCHEMA)
4. Track changes:
   - [reports/CHANGELOG.md](reports-CHANGELOG)
   - [reports/CODE_CHANGES_SUMMARY.md](en-reports-CODE_CHANGES_SUMMARY)

---

## Need Help?

- Full index: [INDEX.md](en-INDEX)
- Documentation hub: [README.md](en-README)
- Project root readme: [../README.md](en-README)

_Last updated: 2026-04-02 (local workspace)_

