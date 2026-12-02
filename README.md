# GPU-accelerated Linux software on FreeBSD

This repository is how I run Linux applications with full NVIDIA GPU
acceleration inside a Debian jail on FreeBSD, using FreeBSD's Linux
compatibility layer (the Linuxulator). It covers the jail setup, three kernel
patches and the userland shims that got the **Unreal Engine 5.8 editor**,
**Steam with Proton titles**, Discord and Minecraft running.

## What works

| Application | Status |
| --- | --- |
| Unreal Engine 5.8 editor | Works |
| Steam client and Proton titles | Works |
| Minecraft (PrismLauncher) | Works |
| Discord | Works |
| OBS Studio | Partly: screen capture via portal |
| Roblox (Sober) | Partly: needs `linprocfs` status field work |

## Start here

| Read this | It covers |
| --- | --- |
| [README-JAIL-GAMING.md](README-JAIL-GAMING.md) | The jail itself: jail.conf, mounts, NVIDIA userland, audio, D-Bus |
| [README-JAIL.md](README-JAIL.md) | Why the jail uses devfs ruleset 9, and how to check it |
| [README-PATCHES.md](README-PATCHES.md) | Three kernel patches where FreeBSD's Linux layer differs from Linux |
| [README-SHIMS.md](README-SHIMS.md) | `LD_PRELOAD` shims and the `bwrap` stub |

## Files

| Path | What it is |
| --- | --- |
| `devfs.rules` | devfs ruleset 9: GPU, sound and controller devices for the jail |
| `patches/` | The three kernel patches, as unified diffs against FreeBSD 15.0 |
| `steamfix.c` | The `steamfix` shim from [linuxulator-steam-utils](https://github.com/shkhln/linuxulator-steam-utils) by shkhln |

## Tested on

<!-- Confirm the FreeBSD version with `freebsd-version -k` before publishing. -->
- FreeBSD 15.0, custom kernel config `NERVE`, ZFS root
- Intel i9-10980XE (36 threads), 32 GB RAM, ASUS ROG RAMPAGE VI APEX
- NVIDIA RTX 3090 Ti, driver 595.104.02
- Debian Trixie jail

## Work with me

I take on FreeBSD and Linux systems work: kernel and Linux compatibility
fixes, ports and Poudriere builds, jails, and getting Linux software running
on FreeBSD. Hire me through [Upwork](https://www.upwork.com/freelancers/~019484031a170e89fc?mp_source=share).

## Licence

- `patches/`: the same terms as the files they change (BSD-3-Clause for
  `linux_misc.c`, BSD-2-Clause for `linux_file.c`)
- `steamfix.c`: MIT, Copyright (c) 2019 shkhln (full notice in the file)
- Everything else: BSD-2-Clause
