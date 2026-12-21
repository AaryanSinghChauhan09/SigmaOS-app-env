# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `ac708bd`)
- Add SECURITY.md (2026-12-02, `d8b38f6`)
- Add docs directory (2026-12-02, `1157dd3`)
- Add CHANGELOG.md (2026-12-02, `eeec259`)
- Add profile store/launch-spec tests (0 -> 5 tests) (2026-11-26, `e147048`)
- Implement app environment manager: profiles, mounts, env vars, launch specs (2026-11-24, `0ac1bbb`)
- Add Wiki documentation link to README (2026-11-24, `0ffbe79`)
- Add AGENTS.md and COMPONENT.tomL for SigmaOS standards (2026-11-23, `1340833`)
- Add COMPONENT.toml manifest and sigmaos interconnect helper (2026-11-22, `c884b23`)

### Fixed

- Fix state paths per XDG/FHS: .local/state for mutable state, expand ~ paths (2026-12-07, `25f0dc8`)

### Changed

- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `aff1912`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `ee82e64`)
- Initial SigmaOS component scaffold: app-env (2026-11-22, `bf993ce`)
