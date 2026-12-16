# PixelArchive Cores

Verified libretro core builds and pinned download manifests for PixelArchive.

This repository contains emulator cores only. It does not contain ROMs, BIOS files,
cover art, screenshots, or game metadata.

## Available development builds

The first development channel targets Apple Silicon Macs running macOS 11 or later.

| Core | Upstream revision | License | Manifest |
| --- | --- | --- | --- |
| FCEUmm | `fb919fb6fa881aaa6279b765d480220579e5c606` | GPL-2.0 | [`manifests/fceumm.json`](manifests/fceumm.json) |
| Nestopia UE | `42058b8d0dd3f1cad84dce3ada9cc42724b57e69` | GPL-2.0 | [`manifests/nestopia.json`](manifests/nestopia.json) |
| Mesen | `db07fcfce64cb09e95b4c61bff39d94c457eeddb` | GPL-3.0 | [`manifests/mesen.json`](manifests/mesen.json) |

Every manifest pins the download URL, byte size, SHA-256 digest, upstream source
revision, and license URL. PixelArchive verifies the size and digest before loading
or installing a downloaded core.

The corresponding source archives are attached to the same GitHub Release as the
binaries. See [BUILDING.md](BUILDING.md) for the exact build commands.

These are development builds, not upstream-endorsed releases. Problems in the
packaging or integration should be reported to PixelArchive, while core-specific
issues should be reproduced with an official upstream build before being reported
upstream.
