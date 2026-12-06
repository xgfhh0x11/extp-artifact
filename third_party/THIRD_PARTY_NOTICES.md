# Third-party notices

This artifact contains boot images (`*-image-x86_64-pc99`, the EXTp VMM root task)
that were linked against third-party libraries. Those libraries are distributed under
the permissive licences listed below, whose texts are in `third_party/licenses/`.
The EXTp VMM code itself is the author's and is covered by the artifact's `LICENSE`.

The seL4 microkernel binary (`kernel-x86_64-pc99`, GPL-2.0-only) is **not** included.
Instructions for rebuilding it are in `third_party/sel4/KERNEL-BUILD.md`.

All components come from the seL4 project manifest in `third_party/sel4/sel4-manifest.xml`.
The licences were read from the `SPDX-License-Identifier` headers of the source files
named in the images' debug information.

| Component | Revision | Licence | Copyright |
|---|---|---|---|
| libsel4 (from the seL4 kernel repository) | `c406015c389decc4559fd44cb69604ddd24a0ddb` | BSD-2-Clause | Data61, CSIRO (ABN 41 687 119 230) |
| seL4_libs | `4ce71fca2adbf1c2add7eabf5670633a70177a2f` | BSD-2-Clause | Data61, CSIRO (ABN 41 687 119 230) |
| sel4runtime | `86489cf6efab9f314964e79468c036e9035394c7` | BSD-2-Clause; some files MIT | Data61, CSIRO (ABN 41 687 119 230); Rich Felker, et al. |
| util_libs | `c8f9ea7c0ea390e3d82049de4125fe553a76ed1e` | BSD-2-Clause; one file MIT (zf_log) | Data61, CSIRO (ABN 41 687 119 230); wonder-mice |
| sel4test (project skeleton and build files) | `808ff09469cfac9dfa84e329164473e323d142c2` | BSD-2-Clause | Data61, CSIRO (ABN 41 687 119 230) |
| musllibc (seL4 fork of musl) | `b0005f86fecbd6d0257b15363a5b013446914265` | MIT | Rich Felker, et al. (see `licenses/musl-COPYRIGHT.txt`) |

Copyright lines found in the linked sources:

- Copyright 2014, 2017, 2018, 2019, 2020, Data61, CSIRO (ABN 41 687 119 230)
- Copyright © 2005-2014 Rich Felker, et al.
- Copyright (c) 2017 wonder-mice

## Licence texts

- `licenses/BSD-2-Clause.txt`: BSD 2-Clause licence (seL4_libs, sel4runtime, util_libs, sel4test, libsel4)
- `licenses/MIT.txt`: MIT licence (parts of sel4runtime and util_libs)
- `licenses/musl-COPYRIGHT.txt`: musl copyright file (MIT)
- `licenses/GPL-2.0-only.txt`: GNU GPL version 2 (applies to `sel4/seL4-kernel-c406015c.patch`)
