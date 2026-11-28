---
name: kernelsu-app-profile
description: Use when configuring KernelSU App Profiles, scoping per-app su privileges, or troubleshooting module mount visibility for non-root apps.
---

# KernelSU App Profiles

- Identify whether the task concerns privileges granted through `su` or the module mounts visible to an ordinary app. For a Root Profile, determine the app's required operations and scope UID, GID, supplementary groups, capabilities, and SELinux permissions to those operations. Verify that intended operations succeed with the profile applied. [App Profile](https://kernelsu.org/guide/app-profile.html)
- For a non-root profile, check the Manager-wide `Umount modules by default` setting and the per-app override. Verify whether the target kernel and active module configuration support the intended unmount behavior. On legacy kernels, check the guide's `path_umount` compatibility notes when the setting has no effect. [Non-root profiles](https://kernelsu.org/guide/app-profile.html#non-root-profile)
- For shell initialization questions, check the `ksurc` behavior separately from the App Profile settings. [Hidden features](https://kernelsu.org/guide/hidden-features.html)
