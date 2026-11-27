# SukiSU 0.3 for Galaxy S24 Snapdragon

This fork adds a dedicated `sukisu` build variant for `s24_sm8650`. It builds
from Kokuban's clean `main` source and does not use BakaSU hooks.

Pinned components:

- Kernel source base: `e022ae12f5cf5acbd0fa0214a14c6e4992384ea9`
- SukiSU Nova built-in: `5a3ec4145059ed2c4f22c70a16a28a616e104c33`
- SukiSU KernelPatch: `0.14.0`
- SUSFS: the revision and S24 adaptation already pinned in `configs/projects.json`

The BakaSU manual-hook patch is reversed from this base before the SukiSU
root source is integrated. The 0.3 image enables:

```text
CONFIG_KSU=y
CONFIG_KPM=y
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y
CONFIG_KSU_SUSFS=y
```

Hybrid Mount and BBG are disabled. The SukiSU manager is supplied separately and
must match the pinned SukiSU kernel commit. The resulting AnyKernel3 package
only writes the `boot` partition; `init_boot` is not modified.

The workflow verifies the KernelPatch executable and image hashes, checks the
SukiSU checkout commit, enables KPM in the final `.config`, injects the pinned
`kpimg` into `Image`, and packages the patched image into AnyKernel3.
