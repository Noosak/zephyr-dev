---
name: zephyr-dev
description: "Engineering workflow and MCP lookup guide for Zephyr RTOS development (west builds, Devicetree overlays and bindings, Kconfig resolution, drivers, QEMU/native_sim/twister verification). Use when working on Zephyr RTOS projects, boards, shields, overlays, Kconfig, or Zephyr drivers."
---

# Zephyr RTOS Development Guide

## Use the right reference source first

Before guessing Zephyr APIs, Kconfig names, or Devicetree bindings, ground yourself with the connected MCP servers and generated build outputs:

1. **Official Zephyr documentation (`zephyr_docs` MCP)**: Query Kconfig symbol semantics, Devicetree binding rules, subsystem guides (USB, Bluetooth, Networking, Logging, Drivers, Power Management), and migration notes.
2. **Upstream Zephyr source architecture (`deepwiki` MCP -> `zephyrproject-rtos/zephyr`)**: Trace how upstream subsystems, reference drivers, and board files are wired across C, DTS, and Kconfig.
3. **Build-accurate local symbols (`fw_context` / `serena` MCP, when configured for a build dir)**: Use `compile_commands.json` semantic lookup to trace active `#ifdef` branches, `DT_*` expansions, and callback registrations instead of guessing from raw grep.
4. **Generated build artifacts (ground truth in local workspaces)**:
   - Final resolved Kconfig: `build/zephyr/.config`
   - Final merged Devicetree: `build/zephyr/zephyr.dts`
   - Generated macros: `build/zephyr/include/generated/zephyr/devicetree_generated.h` and `autoconf.h`

Never argue about why a Kconfig option or Devicetree node behaved unexpectedly without checking `build/zephyr/.config` and `build/zephyr/zephyr.dts`.

## Workflow guardrails

### 1. West workspace & clean builds
- Inspect `west.yml` and `west status` before modifying manifests or modules.
- When changing `prj.conf`, `CMakeLists.txt`, or `.overlay` files, use `west build -b <board> -p auto` (or `-p always` after board/overlay path changes) so stale CMake/Kconfig caches do not hide errors.

### 2. Devicetree & YAML bindings
- Put board-specific hardware changes in `boards/<board>.overlay` (or `app.overlay`), not directly inside upstream board DTS files.
- Check the matching YAML binding under `dts/bindings/` before adding or renaming node properties (`compatible`, `reg`, `interrupts`, `pinctrl-0`, `status = "okay"`).
- Verify node status and pinmux conflicts in the merged `build/zephyr/zephyr.dts`.

### 3. Kconfig discipline
- Keep `prj.conf` minimal and explicit; avoid copy-pasting defaults.
- When a symbol is silently dropped or shows `is not set` in `build/zephyr/.config`, inspect its `depends on` chain and parent subsystem enablement rather than forcing unrelated `select` entries.

### 4. Driver & concurrency safety
- Match Zephyr's `DEVICE_DT_INST_DEFINE` / `DT_DRV_COMPAT` pattern for devicetree-driven drivers.
- Respect execution context: never call blocking APIs (`k_mutex_lock`, `k_sleep`, blocking I2C/SPI) from ISR context; defer work via `k_work` / `k_work_q` or message queues.
- Check thread stack sizes (`CONFIG_THREAD_ANALYZER` / `CONFIG_INIT_STACKS`) and heap/slab bounds explicitly.

### 5. Fast verification before flashing
- Prefer `native_sim` or QEMU board targets (`qemu_cortex_m3`, `qemu_x86`, etc.) and `west twister -T <test_path>` for unit/logic/protocol verification before hardware-in-the-loop flashing.

## Boundary & Stop Conditions

- **Out of boundary**: Cannot replace generated `build/zephyr/.config`, `zephyr.dts`, vendor DTS bindings, or hardware validation on non-QEMU peripherals.
- **Forbidden wrong defaults**: Never guess Kconfig `select` chains or Devicetree properties from memory, patch upstream board DTS directly instead of `.overlay`, or call blocking APIs from ISR context.
- **Fail-closed stop**: Emit `[BLOCKED_SPEC_UNANCHORED]` when `west.yml`, target board overlay, or YAML binding is absent, and `[BLOCKED_MISSING_PREREQ]` when `west`/`native_sim`/QEMU toolchains are unavailable.
