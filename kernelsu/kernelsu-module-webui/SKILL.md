---
name: kernelsu-module-webui
description: Use when building or troubleshooting a KernelSU module WebUI, including webroot assets, the Manager WebView, and the kernelsu JavaScript bridge.
---

# KernelSU Module WebUI

- Package the UI at `webroot/index.html` and keep runtime assets in `webroot/`. Let the module installer set directory permissions and SELinux context. Verify asset URLs against the packaged archive. [Module WebUI](https://kernelsu.org/guide/module-webui.html)
- Check bridge signatures and return values for the JavaScript package and Manager versions in use. Keep shell commands bounded to the UI action, pass user input as data, and handle command failure in the interface. Verify bridge calls in Manager's WebView on a compatible device when available. [Module WebUI](https://kernelsu.org/guide/module-webui.html) · [Upstream JavaScript API](https://github.com/tiann/KernelSU/tree/main/js)
- Use `localStorage` for settings that can be lost when Manager is uninstalled. For settings also consumed by module scripts, use the module configuration interface and verify the module ID in the command's execution context. [Module WebUI](https://kernelsu.org/guide/module-webui.html) · [Module configuration](https://kernelsu.org/guide/module-config.html)
