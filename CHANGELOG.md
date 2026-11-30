# Changelog

## [1.0.1] - 2026-12-01

### Fixed
- **Blank card when `agy` omits a window.** `agy` sends no bucket for a window it has no figure for — an untouched Gemini 5-hour window is simply absent. The parser required all four windows and threw `Incomplete quota output from agy`, so the card showed "Could not read Antigravity quota" while the CLI worked fine. It now reports the known windows that were sent, in the fixed order, and only fails when it has none.
- Unknown buckets are skipped instead of failing the whole read, so a new `agy` window cannot blank the card.

## [1.0.0] - 2026-11-26

### Added
- OpenChamber quota provider service reading `agy -p /usage --output-format json` with two-decimal precision (`5-Hour`, `Weekly`, `Claude/GPT | 5-Hour`, `Claude/GPT | Weekly`).
- Stable bucket `id` matching with group/window/name fallback and invalid `1970` epoch reset handling (`null`).
- Constant-time Bearer token auth (`timingSafeEqual`), allowlisted child environment (`execFile` without shell), concurrent `/quota` request coalescing, and `18s` CLI timeout.
- Verification suite (`scripts/verify.sh`), unit & HTTP handler tests (`scripts/quota-test.mjs`), secret scanner, and GitHub release helper.
