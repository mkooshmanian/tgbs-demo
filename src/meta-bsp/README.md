# TGBS reference BSP

Optional machine integration for `qemuarm32` and `zybo-z7`, tracked by the
demo repository, alongside the `meta-tgbs` submodule. No separate BSP Git
repository is required. Enable `src/meta-tgbs` and `src/meta-bsp` in
`BBLAYERS`. The demo kas configuration does this.

This layer contains machine definitions, hardware defconfigs, bootloader
configuration and WIC layouts. The core layer does not depend on this BSP.
Other platforms can use their own BSP and kernel provider with the core
runtime; applying the TGBS patch and enabling its kernel requirements remain
the responsibility of that platform's kernel integration.

The reference machines select `/sbin/rootfs-overlay-init` as early init. Their
images must inherit `rootfs-overlay` (or supply an equivalent boot setup).
The demo distro selects persistent ext4 uppers on `LABEL=tgbs-state`; the
generic early init defaults to tmpfs. The WIC layouts reserve the data
partition used by the demo and use `TGBS_STATE_SIZE` for its capacity.

An external BSP using the provided `linux-tgbs` kernel can supply
`TGBS_MACHINE_DEFCONFIG` and add its files to that recipe's `FILESEXTRAPATHS`
in a `.bbappend`, as this layer does. The recipe is skipped until a defconfig
is supplied; it has no built-in list of supported machine names.
