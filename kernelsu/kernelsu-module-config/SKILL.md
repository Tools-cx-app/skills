---
name: kernelsu-module-config
description: Use when implementing or troubleshooting KernelSU module settings with ksud module config, persistent and temporary values, description overrides, or managed feature keys.
---

# KernelSU Module Configuration

- Use `ksud module config` to read and write settings. KernelSU sets `KSU_MODULE` in module scripts. For calls outside that context, check how the target CLI takes an explicit module ID. Use the documented standard-input form for multiline or structured values. [Module configuration](https://kernelsu.org/guide/module-config.html)
- Use persistent values for preferences that should survive a reboot. Temporary values take precedence for the same key and are cleared during post-fs-data at boot. Uninstalling the module clears both stores. Verify behavior when a value is missing and when deleting a temporary key reveals a persistent value. [Configuration types](https://kernelsu.org/guide/module-config.html#configuration-types) · [Lifecycle](https://kernelsu.org/guide/module-config.html#lifecycle)
- Check the target version's validation rules. The guide specifies `^[a-zA-Z][a-zA-Z0-9._-]+$` for keys, with limits of 256 bytes per key, 1 MiB per value, and 32 entries per module. Check the documented semantics before using special keys such as `override.description` or declaring a managed feature. [Validation limits](https://kernelsu.org/guide/module-config.html#validation-limits) · [Advanced features](https://kernelsu.org/guide/module-config.html#advanced-features)
