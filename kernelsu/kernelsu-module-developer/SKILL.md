---
name: kernelsu-module-developer
description: Use when packaging, updating, reviewing, or porting a regular KernelSU module, including module.prop, customize.sh, boot scripts, systemless files, hot install, and Magisk migration.
---

# KernelSU Module Development

- Put `module.prop` and module files at the install ZIP root. Check required fields, the module ID format, integer `versionCode`, and LF endings. Preserve the published ID across updates. Regular KernelSU module ZIPs are installed through Manager. For Magisk ports, check installer assumptions, file replacement and removal rules, and mount dependencies. [Module guide](https://kernelsu.org/guide/module.html) · [Magisk differences](https://kernelsu.org/guide/difference-with-magisk.html)
- Write scripts for BusyBox ash standalone mode and resolve bundled resources relative to the module directory. The installer sources `customize.sh` and supplies `MODPATH`. Use `service.sh` for most background work, `post-mount.sh` for work that needs the mounts, and `boot-completed.sh` for work that needs Android to finish booting. Reserve blocking `post-fs-data.sh` for work required before mounting. Use `resetprop -n` in that stage because `setprop` can deadlock boot. For late-load, check `late-load.sh`, `KSU_LATE_LOAD`, and the unavailable early boot stages. [Boot scripts](https://kernelsu.org/guide/module.html#boot-scripts) · [Late-load mode](https://kernelsu.org/guide/module.html#late-load-mode)
- Identify which effects require a reboot. Mounting the module's `system/` tree requires a compatible metamodule. Scripts, `system.prop`, and `sepolicy.rule` can work without one. For hot install, check support in the target version and keep work that requires boot stages on the normal reboot path. When replacing a running daemon through a hot-install script, stop the old instance before starting the new one. [Metamodules](https://kernelsu.org/guide/metamodule.html) · [Hot install](https://kernelsu.org/guide/module.html#hot-install)

Inspect the archive layout, shell syntax, and bundled files. Verify the affected install, update, boot, or uninstall behavior on a compatible device when available. For mount changes, verify file visibility after reboot with the target metamodule. Report which checks ran and which behaviors still need device verification.
