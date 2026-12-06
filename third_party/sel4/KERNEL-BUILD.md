# Rebuilding the seL4 kernel used for the measurements

Earlier versions of this artifact shipped the kernel binary `kernel-x86_64-pc99`.
It is no longer included, because the seL4 kernel is licensed under GPL-2.0-only.
This file instead documents how to rebuild it.

The kernel that was used has

- SHA-256 `6d6a8be8c4dac291eafd617c37c9452c0520c179a278008a68f6377cc2cb7596`
- MD5 `692f7f556c29d32db37a3b64d00d7fb9` (as recorded in the `md5sums.txt` files)
- size 3,313,944 bytes

A rebuild is not guaranteed to be bit-identical, because the build embeds paths
and depends on the toolchain.

## Sources

- seL4 kernel at commit `c406015c389decc4559fd44cb69604ddd24a0ddb`
  (<https://github.com/seL4/seL4>), with the local patch
  `seL4-kernel-c406015c.patch` (GPL-2.0-only, like the files it modifies).
- The other repositories at the revisions pinned in `sel4-manifest.xml`.
  This is the seL4 test project manifest; `repo` can check it out.
- The sel4test top-level `CMakeLists.txt` was replaced to build the EXTp VMM instead of the
  test driver: `sel4test-808ff094.patch` (the original file is BSD-2-Clause, Data61).

## What the kernel patch changes

1. `src/arch/x86/kernel/boot_sys.c`: before the multiboot2 command line is parsed, the
   kernel enables PCI I/O, memory and bus-master access for an ASIX AX99100 PCIe serial card
   at bus 6, device 0, functions 0 and 1. This serves the serial console of the EXTp
   measurement machine, whose firmware leaves the card's I/O space disabled; seL4 does not
   enumerate PCI. On machines without that card the code writes to the PCI command register
   of whatever device, if any, is at that address.
2. `src/arch/x86/object/vcpu.c`: `decodeWriteVMCS` applies the fixed-bit masks to writes of
   `VMX_CONTROL_ENTRY_CONTROLS`, as it already does for the exit controls.

The kernel is therefore a modified, debug, non-verification build of seL4 for x86_64.

## Configuration

Kernel configuration (from the build directory's `CMakeCache.txt`):

```
KernelSel4Arch=x86_64        KernelPlatform=pc99         PLATFORM=x86_64
KernelVTX=ON                 KernelIOMMU=ON              KernelFPU=XSAVE
KernelMaxNumNodes=1          KernelX86MicroArch=generic  KernelBenchmarks=none
KernelDebugBuild=ON          KernelPrinting=ON           KernelVerificationBuild=OFF
KernelMaxNumBootinfoUntypedCaps=230
CMAKE_BUILD_TYPE=Debug       RELEASE=FALSE               SIMULATION=FALSE
```

Toolchain: gcc 11.4.0 (Ubuntu 22.04), CMake 3.22.1, Ninja 1.10.1.

## Steps

The exact `init-build.sh` command line was not recorded. The commands below reproduce the
configuration listed above. After configuring, compare `build/CMakeCache.txt` with that list.

1. Check out the repositories at the revisions in `sel4-manifest.xml`, either with `repo`
   (the file is a manifest of the seL4 test project,
   <https://github.com/seL4/sel4test-manifest>) or by cloning each repository listed there
   and checking out the given revision. Use the directory layout given by the `path`
   attributes, and create the symlinks `init-build.sh`, `griddle` and `easy-settings.cmake`
   as the `linkfile` entries describe.
2. Apply the patches:
   ```
   git -C kernel apply /path/to/third_party/sel4/seL4-kernel-c406015c.patch
   git -C projects/sel4test apply /path/to/third_party/sel4/sel4test-808ff094.patch
   ```
3. Place the EXTp VMM sources under `projects/sel4test/apps/extp-vmm`. They are published
   in the CMD artifact as `vmm/extp-vmm`.
4. Configure and build:
   ```
   mkdir build && cd build
   ../init-build.sh -DPLATFORM=x86_64 -DRELEASE=FALSE -DSIMULATION=FALSE -DKernelVTX=ON
   ninja
   ```
   `KernelIOMMU` is switched on by `projects/sel4test/settings.cmake` for non-simulation
   x86 builds. The kernel is `images/kernel-x86_64-pc99`.

The EXTp-specific `-DEXTP_*` options select the measurement campaign. They affect only the
VMM image, not the kernel; see the campaign build scripts in this artifact.
