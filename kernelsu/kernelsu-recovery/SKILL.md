---
name: kernelsu-recovery
description: Use when diagnosing a KernelSU bootloop or failed boot after a flash, OTA, or module install, including safe mode, stock image restoration, and ADB or Recovery rescue paths.
---

# KernelSU Recovery

- Start with the last change and the device's current boot state. After a flash or OTA, identify the modified partition and slot. Use the stock image matching the firmware of the affected slot. Confirm whether the installed LKM patched `boot` or `init_boot` before giving restoration steps. [Bootloop recovery](https://kernelsu.org/guide/rescue-from-bootloop.html) · [Installation](https://kernelsu.org/guide/installation.html)
- After a module install or update, try safe mode to disable modules, then remove the suspect module through Manager. Check whether the target can detect the volume-key sequence. Late-load skips volume-key safe mode detection, and injected initrc directives can still run in safe mode. [Volume-key recovery](https://kernelsu.org/guide/rescue-from-bootloop.html#volume-down) · [Late-load mode](https://kernelsu.org/guide/module.html#late-load-mode)
- If safe mode is unavailable or the device still fails to boot, choose the documented manual recovery path for the available ADB or Recovery access. Confirm which partition and module state the procedure changes. [Manual recovery](https://kernelsu.org/guide/rescue-from-bootloop.html#manual-rescue)
