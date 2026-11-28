---
name: kernelsu-one-shot-script
description: Use when packaging or debugging a KernelSU one-shot script ZIP that Manager runs on demand, including oneshot metadata, action.sh, params.json, and compatibility with older Manager versions.
---

# KernelSU One-shot Scripts

- Put `module.prop` with `oneshot=true`, `action.sh`, and optional `params.json` at the ZIP root. Use a regular module for tasks that need boot hooks or systemless mounts. Manager cleans up the extraction directory after the run. Account for any device changes made by the script. [One-shot script guide](https://kernelsu.org/guide/module-script.html)
- Validate the ZIP layout and parameter schema. Read form values from `KSU_PARAM_<KEY>`, with `MODPATH` referring to the extracted package. Standard input is `/dev/null`. Return `0` for success and `2` when the script is inapplicable to the device. [Parameters](https://kernelsu.org/guide/module-script.html#params-json) · [Exit codes](https://kernelsu.org/guide/module-script.html#exit-codes)
- If supporting older Manager versions, test the regular module Action path as well. Use defaults when `KSU_ONESHOT`, `MODPATH`, or `KSU_PARAM_*` is absent. For registry entries, check the `kind: script` requirement. [Older Manager compatibility](https://kernelsu.org/guide/module-script.html#compatibility-with-older-managers) · [Publishing](https://kernelsu.org/guide/module-script.html#publishing)
