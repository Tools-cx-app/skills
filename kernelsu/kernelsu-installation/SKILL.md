---
name: kernelsu-installation
description: Use when checking KernelSU device compatibility or planning LKM installation, updates, or OTA slot handling, including Manager status, KMI, boot.img, and init_boot.img.
---

# KernelSU Installation

- Check Manager status, the actual kernel release string, and whether the bootloader is unlocked. Derive KMI from the kernel major and minor version, Android kernel branch, and KMI generation. For example, `5.10.101-android12-9-g30979850fc20` has KMI `5.10-android12-9`. Check security patch level and rollback protection before selecting a replacement kernel image. [Installation](https://kernelsu.org/guide/installation.html) · [FAQ](https://kernelsu.org/guide/faq.html)
- Use LKM for current supported installations. LKM preserves the existing kernel and patches the image containing the generic ramdisk. Back up the matching stock image and determine the target from the device's partition layout. Use `init_boot.img` with a separate `init_boot` partition and `boot.img` otherwise. Official GKI image mode support and release distribution ended in v3.0. The GKI image instructions apply to legacy releases or self-maintained images. [Installation](https://kernelsu.org/guide/installation.html) · [Releases](https://github.com/tiann/KernelSU/releases)
- Use Manager's file patching workflow on an unrooted device. Direct install requires existing or temporary root. For inactive-slot installation after an OTA, confirm A/B support, the update state, and the target slot. Check the Manager version and whether a matching stock image backup exists before relying on its restore option. [LKM installation](https://kernelsu.org/guide/installation.html#lkm-installation)
