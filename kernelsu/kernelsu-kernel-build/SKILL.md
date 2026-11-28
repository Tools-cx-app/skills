---
name: kernelsu-kernel-build
description: Use when building a KernelSU LKM for a target kernel or checking historical GKI and non-GKI integration or x86_64 build compatibility.
---

# KernelSU Kernel Builds

- Establish the target kernel branch, architecture, KMI, and KernelSU release before choosing a build workflow. The upstream build guide recommends `Ylarod/ddk` for LKM builds. Check the output against the target kernel and verify loading on a compatible device when available. [Build guide](https://kernelsu.org/guide/how-to-build.html) · [Releases](https://github.com/tiann/KernelSU/releases)
- Official GKI image mode support ended in v3.0 and official non-GKI support ended in v1.0. Treat the corresponding archived procedures as version-specific. For community or legacy integration, first confirm the device kernel source produces a bootable baseline and then check the target branch's integration and device requirements. [Archived GKI build guide](https://kernelsu.org/guide/how-to-build.html) · [Archived non-GKI guide](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html) · [Unofficially supported devices](https://kernelsu.org/guide/unofficially-support-devices.html)
- For x86_64 dispatcher compatibility, check the kernel and KernelSU build versions. Assess the effect of the documented options on speculative execution mitigations for the target environment. [x86_64 support](https://kernelsu.org/guide/x86_64-support.html)
