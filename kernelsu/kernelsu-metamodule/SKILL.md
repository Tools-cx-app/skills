---
name: kernelsu-metamodule
description: Use when choosing, switching, developing, or troubleshooting a KernelSU metamodule, including meta-overlayfs, systemless mounts, and meta install, mount, or uninstall hooks.
---

# KernelSU Metamodules

- Determine whether the task needs systemless file mounts. Regular scripts, `system.prop`, and `sepolicy.rule` can operate without a metamodule. KernelSU allows one active metamodule. Identify it in Manager or through `/data/adb/metamodule`. Follow the documented switching sequence and account for the effect on regular module mounts. [Metamodule guide](https://kernelsu.org/guide/metamodule.html)
- Declare `metamodule=1` in `module.prop` and implement the hooks needed by the chosen mount design. `metamount.sh` handles enabled modules and honors `skip_mount`. Set the mount source to `KSU` so KernelSU can identify the mounts. Check when the hook runs relative to module scripts and property loading, including late-load if supported. [Metamodule guide](https://kernelsu.org/guide/metamodule.html) · [Execution order](https://kernelsu.org/guide/metamodule.html#execution-order) · [Late-load mode](https://kernelsu.org/guide/module.html#late-load-mode)
- The installer sources `metainstall.sh` for regular module installs. Reuse the documented installer variables and functions. KernelSU handles supported hot-install requests after the hook returns. If maintaining custom hot install logic, check `KSU_HAS_HOT_INSTALL` to avoid applying the update twice. `metauninstall.sh` runs before a regular module's directory is removed. Keep its cleanup scoped to resources belonging to that module. [Metamodule guide](https://kernelsu.org/guide/metamodule.html) · [Hot install](https://kernelsu.org/guide/module.html#hot-install)

When changing hook behavior, verify mount ordering, enable and disable transitions, update behavior, and uninstall cleanup for a regular test module on the target kernel and KernelSU version.
