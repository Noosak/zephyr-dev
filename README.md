# Zephyr RTOS Development Plugin

Portable AI coding agent plugin focused solely on Zephyr RTOS firmware development.

## Bundled Components

- `skills/zephyr-dev`: `west` builds, Devicetree overlays and YAML bindings, Kconfig resolution (`build/zephyr/.config`), driver context safety, and QEMU/`native_sim`/`twister` verification.

## Optional Local MCP Setup

Local `mcp_config.json` and `venvs/` are intentionally gitignored. Configure `zephyr_docs` (`https://zephyrproject.mcp.kapa.ai`) locally without committing host-specific paths or credentials.

## Verification

```sh
python -B scripts/verify_plugin.py --install-hooks
python -B scripts/verify_plugin.py
```
