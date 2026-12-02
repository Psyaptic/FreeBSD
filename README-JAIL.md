# devfs ruleset 9: GPU access for the gaming jail

The jail sets `devfs_ruleset = 9` because FreeBSD's default jail ruleset hides
the GPU. Ruleset 9 starts from the same locked-down view of `/dev` and unhides
only the GPU, sound and controller devices that Linux games and engines need.

Tested on FreeBSD 15-CURRENT, NVIDIA driver 595.104.02, RTX 3090 Ti, with a Debian
userland running under the Linux compatibility layer (Linuxulator).

## The problem

A jail with `mount.devfs` gets its own `/dev`. If `jail.conf` doesn't name a
ruleset, jail(8) applies ruleset 4, `devfsrules_jail`. Ruleset 4 hides every
device except a short list of basics: `null`, `zero`, `random`, the terminal
devices, `fd`, `fuse` and `zfs`.

So inside the jail there is no `/dev/nvidiactl`, no `/dev/nvidia0` and no
`/dev/dri`. Everything that talks to the GPU fails:

- `vulkaninfo` finds no devices
- OpenGL programs fail or fall back to software rendering
- Unreal Engine and Unity editors refuse to start or crawl
- CUDA reports no device

## The ruleset

Add this to `/etc/devfs.rules` on the host:

```
[devfsrules_jail_gpu=9]
# Same starting point as FreeBSD's own jail rulesets: hide everything,
# then unhide the basics. See "Why four includes" below.
add include $devfsrules_hide_all
add include $devfsrules_unhide_basic
add include $devfsrules_unhide_login
add include $devfsrules_jail

# NVIDIA driver nodes (nvidiactl, nvidia0, nvidia-modeset)
add path 'nvidia*' unhide

# DRM nodes (card0, renderD128). A directory and its contents are
# separate rules: files in a hidden directory stay unreachable.
add path 'dri' unhide
add path 'dri/*' unhide
add path 'drm' unhide
add path 'drm/*' unhide

# Sound (OSS)
add path 'dsp*' unhide
add path 'mixer*' unhide

# Game controllers (evdev)
add path 'input' unhide
add path 'input/*' unhide
```

Leave out any group you don't need. Every device you unhide is one more thing
the jail can reach.

## Why four includes, not one

An `include` in a devfs ruleset does not follow the includes inside the
ruleset it pulls in. Ruleset 4 is itself built from includes of rulesets 1, 2
and 3.

If ruleset 9 only said `add include $devfsrules_jail`, it would pick up
ruleset 4's own two lines (`fuse` and `zfs`) and nothing else. The "hide
everything" rule from ruleset 1 would never run, and the jail would see every
device on the host, including raw disks.

Listing rulesets 1, 2 and 3 explicitly is the same pattern FreeBSD uses for
its own ruleset 5, `devfsrules_jail_vnet`, in `/etc/defaults/devfs.rules`.

## Why the number 9

The number itself isn't special. Rulesets are identified by number, and
FreeBSD ships rulesets 1 to 5 in `/etc/defaults/devfs.rules`. A ruleset in
`/etc/devfs.rules` with one of those numbers replaces the default one, so a
custom ruleset needs a free number. 9 is free and leaves room for more.

What matters is that the two numbers match: the `=9` in the
`[devfsrules_jail_gpu=9]` header and `devfs_ruleset = 9` in `jail.conf`.

## jail.conf

```
debian {
    path = "/usr/local/jails/debian";   # adjust to your jail's root
    host.hostname = "debian";
    persist;

    mount.devfs;           # give the jail its own /dev ...
    devfs_ruleset = 9;     # ... filtered through the GPU ruleset

    # Vulkan also needs linsysfs inside the jail to enumerate the GPU.
    # Without it, vulkaninfo finds zero devices even when /dev looks right.
    allow.mount.linprocfs;
    allow.mount.linsysfs;
}
```

## Load and check

On the host:

```sh
# Load the new rules and confirm ruleset 9 exists
service devfs restart
devfs rule -s 9 show

# Start the jail
service jail start debian

# Or apply ruleset 9 to a running jail without restarting it
devfs -m /usr/local/jails/debian/dev rule -s 9 applyset

# Confirm the jail is using ruleset 9 and can see the GPU
jls -j debian devfs_ruleset
jexec debian ls -l /dev/nvidiactl /dev/nvidia0 /dev/dri
```

Inside the jail:

```sh
vulkaninfo --summary

# If it finds no devices, ask the Vulkan loader why
VK_LOADER_DEBUG=driver,error vulkaninfo --summary
```

If a non-root user gets "Permission denied" on `/dev/dri/*`, add them to the
`video` group. FreeBSD and Debian both use GID 44 for it, so the group lines
up inside and outside the jail.

## Troubleshooting

| Symptom | Likely cause | Check |
| --- | --- | --- |
| No `/dev/nvidia*` in the jail | Jail is still on ruleset 4, or ruleset 9 isn't loaded | `jls -j debian devfs_ruleset`, then `devfs rule -s 9 show` |
| `/dev/dri` exists but is empty | `dri` is unhidden but `dri/*` isn't | Both rules must be in the ruleset |
| GPU nodes visible, but Vulkan finds zero devices | linsysfs isn't mounted in the jail | `jexec debian mount`, look for linsysfs |
| Every host device is visible in the jail | Ruleset 9 only includes `$devfsrules_jail` | Add the three includes shown above |

## Security note

Unhiding the GPU nodes gives processes in the jail direct access to the GPU
driver. A driver bug reachable from the jail can affect the host. This setup
suits a single-user workstation, not a shared or multi-tenant server.

## References

- [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8): `mount.devfs` and `devfs_ruleset`
- [devfs(8)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=8): rules, `include`, `applyset`
- `/etc/defaults/devfs.rules` on any FreeBSD system: the stock rulesets 1 to 5
