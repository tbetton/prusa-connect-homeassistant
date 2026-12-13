## Codebase Overview
Home Assistant custom integration (`prusa_connect_ce`, community edition) for a self-hosted Prusa Connect server, which it can also install and run itself. It bundles a standalone async client library from `lib/`; edit `lib/src` only and run `scripts/vendor_lib.py sync` (`_vendor/` is generated).

**Stack**: Python 3.13 (library 3.12+), Home Assistant 2025.8+, aiohttp, SSE, pytest, ruff, mypy strict, GitHub Actions.
**Structure**: `custom_components/prusa_connect_ce/` integration, `lib/` client, `tests/`, `scripts/`, `dev/` Docker environment.

For detailed architecture, see [docs/CODEBASE_MAP.md](docs/CODEBASE_MAP.md).
