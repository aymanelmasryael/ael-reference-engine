# AEL Compatibility Matrix

> Version compatibility between Engine, Plugins, and Themes.

## Engine Compatibility

| Engine Version | Status | Release Date |
|---------------|--------|--------------|
| 2.0.0 | ✅ Current | 2026-07-15 |
| 1.1.0 | ⚠️ Legacy | 2026-07-15 |
| 1.0.0 | ❌ End of Life | 2026-07-01 |

## Plugin Compatibility

### Quiz Plugin

| Engine | Plugin Version | Status |
|--------|---------------|--------|
| 2.0.0 | 1.0.0 | ✅ Supported |
| 1.1.0 | 1.0.0 | ✅ Supported |
| 1.0.0 | 1.0.0 | ⚠️ Partial |

### Mermaid Plugin (Planned)

| Engine | Plugin Version | Status |
|--------|---------------|--------|
| 2.0.0 | 1.0.0 | 🔮 Planned |

### KaTeX Plugin (Planned)

| Engine | Plugin Version | Status |
|--------|---------------|--------|
| 2.0.0 | 1.0.0 | 🔮 Planned |

## Theme Compatibility

| Engine | Theme Version | Status |
|--------|--------------|--------|
| 2.0.0 | 1.0.0 | ✅ Supported |
| 1.1.0 | 1.0.0 | ✅ Supported |
| 1.0.0 | 1.0.0 | ✅ Supported |

## SDK Compatibility

| SDK Component | Engine Version | Status |
|--------------|---------------|--------|
| Schema 2.0.0 | 2.0.0 | ✅ Current |
| Compiler 2.0.0 | 2.0.0 | ✅ Current |
| Builder 2.0.0 | 2.0.0 | ✅ Current |
| CLI 2.0.0 | 2.0.0 | ✅ Current |

## Breaking Changes

### Engine 1.0.0 → 1.1.0

- Added Plugin API
- Added Theme System
- Added Event Bus
- Added Lifecycle Hooks
- **No breaking changes**

### Engine 1.1.0 → 2.0.0

- Core API frozen
- Specification published (Plugin v1.0, Theme v1.0)
- Conformance Kit (47 tests across 8 categories)
- Full SDK (Schema, Compiler, Builder, CLI)
- Governance documents

## Support Policy

- **Current Version**: Full support
- **Previous Version**: Security updates only
- **Legacy**: No support

---

**Last Updated:** 2026-07-15
