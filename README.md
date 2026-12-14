# TGBS Demo

Yocto-based demonstration of the **Task Group Bandwidth Server (TGBS)** on
QEMU ARM and the Digilent Zybo Z7. The image combines temporal CPU isolation,
mixed real-time workloads, live terminal monitoring, and a graphical Doom
workload in a compact, reproducible environment.

![TGBS demo overview](docs/images/tgbs-demo-overview.png)

The screenshot shows the complete QEMU demonstration:

- `tgbs-top` reports per-CPU occupation, TGBS domain budgets, and tasks;
- `tgbs-demo-mixed-timeline` plots RT response times against their deadlines;
- `tgbs-fetch` provides a compact summary of the target system;
- Chocolate Doom runs through Xvfb and is exposed over VNC.

## Demo Components

The generated image includes the following commands:

| Command | Purpose |
| --- | --- |
| `tgbsctl` | Create, inspect, update, freeze, and stop TGBS-managed cgroups through `libtgbs`. |
| `tgbs-demo-comm` | Run two TGBS domains exchanging messages over two unidirectional channels. |
| `tgbs-demo-doom` | Run Doom inside the `doom` domain with a configurable temporal CPU contract. |
| `tgbs-demo-mixed` | Run the JSON-configured `mixed` domain containing FIFO RT tasks and FAIR background tasks. |
| `tgbs-demo-self` | Open an interactive shell as PID 1 inside a namespaced TGBS domain. |
| `tgbs-top` | Display CPU usage for TGBS domains and their internal tasks. |
| `tgbs-demo-mixed-timeline` | Plot RT response times on a shared time window with terminal Braille graphics and automatic vertical scales. |
| `tgbs-fetch` | Display target, kernel, CPU, memory, uptime, and TGBS information. |

## Targets

Currently supported:

* QEMU ARM (`qemuarm32`)
* Digilent Zybo Z7 / Zynq-7000 (`zybo-z7`)

The QEMU configuration matches the Zynq-7000 SoC: an ARMv7 (Cortex-A9) target with 2 virtual CPUs and 1 GiB of RAM, sharing the same CPU tune as the Zybo Z7 so both machines build with a single toolchain. QEMU deliberately runs without a graphical display to mirror the Zybo Z7 setup: the graphical workload runs in Xvfb and is exposed through x11vnc.

## Project Structure

```text
.
├── docs/
│   └── images/
├── kas/
│   ├── local.yml
│   ├── qemu.yml
│   ├── tgbs-demo.yml
│   ├── volatile.yml
│   └── zybo-z7.yml
├── src/
    ├── meta-bsp/
    ├── meta-openembedded/
    ├── meta-kdebug/
    ├── meta-tgbs/
    ├── meta-tgbs-demo/
    └── poky/
└── tools/
```

The kas configuration is split by responsibility:

* `kas/tgbs-demo.yml` — common demo and image configuration
* `kas/qemu.yml` — QEMU target configuration
* `kas/zybo-z7.yml` — Zybo Z7 target configuration
* `kas/local.yml` — local build host configuration
* `kas/volatile.yml` — optional tmpfs system/container storage profile

The container engine is available as `libtgbs`, with C headers
`<tgbs/domain.h>` and `<tgbs/channel.h>` and pkg-config
module `tgbs`. The process that calls `tgbs_domain_run()` acts as the domain
runner. The call blocks through cleanup while the runner holds the storage
lock. Initialize launch settings with `TGBS_DOMAIN_SPEC_INIT`; functions
return `0` on success or `-1`
with `errno` on failure, while the command's exit status is returned separately.
The runtime does not install signal handlers. Launch/exec currently require a
single-threaded calling process. `tgbsctl` and `tgbs-top` use this library;
`libtgbscomm` retains its separate channel I/O API. All five components keep
their own recipes under `src/meta-tgbs/recipes-support`.

See [permissions by caller](src/meta-tgbs/README.md#permissions-by-caller) for
what the host, a privileged container, and a standard container can do.

The Yocto layers are organized as follows:

* `meta-kdebug` — optional kernel configuration and GDB helpers
* `meta-tgbs` — reusable Yocto integration for TGBS and generic rootfs overlay support
* `meta-bsp` — optional QEMU/Zybo BSP, tracked by this demo repository
* `meta-tgbs-demo` — components and configuration specific to the demonstration
* `poky` and `meta-openembedded` — upstream Yocto/OpenEmbedded layers

## Build Host Configuration

The default local configuration uses shared Yocto download and sstate directories:

```text
/opt/yocto/downloads
/opt/yocto/sstate-cache
```

These paths are defined in `kas/local.yml` and may be adapted to the build host.

The demo keeps system and container uppers on its persistent data partition.
For tmpfs uppers that are discarded at reboot, append `kas/volatile.yml` to the
kas configuration, for example:

```sh
kas build kas/tgbs-demo.yml:kas/qemu.yml:kas/local.yml:kas/volatile.yml
```

This profile does not generate or require a base fingerprint. Named domains
still reuse their upper during one boot; `--ephemeral` gives each instance a
fresh private upper. The runtime package and generic early init use the same
storage settings; no C changes are needed between these profiles.

## Build

Build the QEMU image with:

```sh
kas build kas/tgbs-demo.yml:kas/qemu.yml:kas/local.yml
```

Build the Zybo Z7 image and its kernel device tree with:

```sh
kas build kas/tgbs-demo.yml:kas/zybo-z7.yml:kas/local.yml
```

The Zybo build deploys `boot.bin`, `u-boot.img`, `zImage`,
`zynq-zybo-z7.dtb`, and a ready-to-write `.wic` SD-card image.

### Zybo Z7 WIC layout

The `.wic` is a complete SD-card disk image containing three partitions:

| Partition on the target | Label | Filesystem | Initial size | Contents and purpose |
| --- | --- | --- | --- | --- |
| `/dev/mmcblk0p1` | `boot` | FAT | 32 MiB | Bootloader, kernel, device tree and boot configuration. |
| `/dev/mmcblk0p2` | `root` | ext4 | Calculated from the built rootfs | Static rootfs shared by the system and containers, mounted read-only. |
| `/dev/mmcblk0p3` | `tgbs-state` | ext4 | 16 MiB by default (`TGBS_STATE_SIZE`) | Initially empty overlay store, mounted at `/var/lib/tgbs` during pre-init. |

The boot partition contains:

```text
boot.bin
u-boot.img
zImage
system.dtb                 # deployed from zynq-zybo-z7.dtb
extlinux/
└── extlinux.conf           # selects the kernel, DTB and root partition
```

At first boot, pre-init creates `rootfs-id` and `overlays/` on `tgbs-state`.
The system and each container get their own persistent `upper/` and `work/`
directories there; see [the runtime filesystem layout](src/meta-tgbs/README.md#shared-static-root-filesystem).
The running system's `/` is an OverlayFS mount combining the static rootfs
with the system upper, and the shared base remains available at
`/run/system/rootfs/base`.

`tools/upload-sdcard.sh` writes the image, then expands partition 3 and its
ext4 filesystem to fill the remaining SD-card space. The boot and static root
partitions keep their original sizes. The partition layout is defined in
[`zybo-z7.wks.in`](src/meta-bsp/wic/zybo-z7.wks.in), and the boot files in
[`zybo-z7.conf`](src/meta-bsp/conf/machine/zybo-z7.conf).

## Release bundles

After building both targets and creating a local version tag, run:

```sh
./tools/do-release.sh
```

The script checks the required Yocto artifacts and creates two folders and
their `.tar.gz` archives under `build/release/`, named
`tgbs-demo-qemu-<version>` and `tgbs-demo-zybo-z7-<version>`. Each archive
contains the image files, helper scripts, and a short launch README. The
script uses the highest local numeric version tag (for example `v1.0`)
and does not start a build. It stops if bundles for that version already
exist.

## Run

Enter the configured Yocto build environment:

```sh
kas shell kas/tgbs-demo.yml:kas/qemu.yml:kas/local.yml
```

Then boot the image with:

```sh
runqemu qemuarm32 slirp nographic
```

The demo image allows direct root login without a password.

The original rootfs is available read-only at `/run/system/rootfs/base`. An early
init installs an OverlayFS root for the system, and `tgbsctl` gives each
container a separate overlay over that same static image. The WIC disk has a
dedicated ext4 data partition, mounted at `/var/lib/tgbs`, containing all
persistent uppers. Host and container changes survive reboot and domain exit;
host changes are not inherited by containers. `/run`, `/tmp` and `/var/volatile`
remain volatile. `tgbsctl run --ephemeral` selects a private tmpfs upper.
`tgbsctl run --bind SOURCE:DESTINATION[:ro|rw]` explicitly shares host files or
directories with a container, independently of its overlay.
See [the runtime filesystem layout](src/meta-tgbs/README.md#shared-static-root-filesystem).

Persistent uppers are associated with the built base through
`/etc/rootfs-base-id` and `/var/lib/tgbs/rootfs-id`. Changing the base while
keeping its data partition blocks boot if the identifiers differ; there is no
automatic migration. See [base identity and image updates](src/meta-tgbs/README.md#base-identity-and-image-updates)
before reusing persistent state with a new image.

### Running the demonstration

The `tgbs-demo-self`, `tgbs-demo-doom`, `tgbs-demo-mixed` and `tgbs-demo-comm`
commands default to `start` when called without arguments. Use `--help` to
display their usage.

To enter an interactive container and inspect its PID, cgroup and namespaces,
run:

```sh
tgbs-demo-self
```

The shell remains attached to the current terminal. Type `exit` or press
Ctrl-D to leave it and remove the `self` domain.
The host directory `/home/root/shared` is shared at `/mnt/shared` in the
container. You can create or edit shared files manually; they remain available
on the host after exit.

At boot, the `tgbs-demo` init service calls `tgbs-launcher` with
`/etc/tgbs-demo/launcher.json`. It starts `doom`, `mixed`, `comm-a`, `comm-b`,
and `comm-c` in the background. The interactive `self` domain remains manual.
To restart the configured demonstration:

```sh
/etc/init.d/tgbs-demo restart
```

Open two additional SSH sessions for the live monitors:

```sh
tgbs-top
```

```sh
tgbs-demo-mixed-timeline
```

The default configuration places both workloads on CPU 1. Doom reserves 65%
of one CPU, while the mixed workload reserves 30%. The three communication
domains each reserve 10% of CPU 0, leaving its remaining bandwidth available
to the base system and control tools. Run the system summary at any time with:

```sh
tgbs-fetch
```

To view Doom, connect a VNC client to `localhost:5900` for QEMU or to
`192.168.10.2:5900` for the default Zybo Z7 configuration. The VNC endpoint
has no password and is intended only for the isolated demonstration network.

The communication domains also start automatically. Follow their queuing and
sampling exchanges and related errors with:

```sh
tgbs-demo-comm logs
```

This follows communication messages from the existing per-node logs and
`/var/log/tgbs-demo/launcher.log`, covering both manual and automatic startup.

The configuration creates two queuing channels (`comm-a-to-b`, `comm-b-to-a`)
and the sampling channel `comm-c-to-ab`, published by `comm-c` for both peers.

The contracts can be changed while the workloads are running. For example:

```sh
tgbs-demo-doom set runtime_us 50000
tgbs-demo-mixed set runtime_us 4000
tgbsctl list
tgbsctl inspect doom
```

Pause and resume either workload without stopping its domain:

```sh
tgbs-demo-doom pause
tgbs-demo-mixed pause
tgbs-demo-doom resume
tgbs-demo-mixed resume
```

Stop the workloads with:

```sh
/etc/init.d/tgbs-demo stop
```

The service waits for domain cleanup, then deletes the configured channels.
The existing commands can also stop individual demonstrations:

```sh
tgbs-demo-doom stop
tgbs-demo-mixed stop
tgbs-demo-comm stop
```

### SSH access

#### QEMU

With QEMU running in SLIRP mode, connect to the guest with:

```sh
./tools/ssh-qemu.sh
```

TCP port `2222` on the host is forwarded to SSH port `22` in the guest. Using
`2222` avoids conflicting with an SSH server already listening on port `22` of
the build host and does not require binding a privileged port.

QEMU images can generate a new SSH host key when a fresh root filesystem is
booted. `StrictHostKeyChecking=no` accepts that changing key, while
`UserKnownHostsFile=/dev/null` prevents ephemeral keys from being recorded in
the user's `known_hosts` file. These options disable SSH host authentication
and must therefore only be used for this local demonstration VM, not for a
remote or production target.

The script is equivalent to:

```sh
ssh -p 2222 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@localhost
```

#### Zybo Z7

The Zybo Z7 uses the static address `192.168.10.2/24`. For a direct Ethernet
connection, configure the host interface and open an SSH session with:

```sh
./tools/ssh-zybo.sh <network-interface>
```

For example:

```sh
./tools/ssh-zybo.sh enp89s0
```

The interface name is an argument and is therefore not fixed by the project.
Use `nmcli device status` to find it. The script creates or updates a dedicated
NetworkManager connection named `tgbs-zybo-<network-interface>`, assigns
`192.168.10.1/24` to the host, and connects to `root@192.168.10.2`. The
connection is marked as never providing the host's default route.

As with the QEMU command above, SSH host key checking is disabled because a
newly flashed image can have a different host key. This is suitable for the
direct demonstration link only.

Alternative addresses and the SSH user can be selected without modifying the
script:

```sh
ZYBO_HOST_ADDRESS=192.168.20.1/24 \
ZYBO_TARGET_ADDRESS=192.168.20.2 \
ZYBO_TARGET_USER=root \
tools/ssh-zybo.sh enp89s0
```

The address configured in the Zybo Z7 image must use the same subnet. To remove
the host connection afterwards, run:

```sh
sudo nmcli connection delete tgbs-zybo-<network-interface>
```

## Kernel Debugging

The `meta-kdebug` layer enables the kernel debug information and GDB scripts
when the `kdebug` distribution feature is present. The `tgbs-demo`
distribution enables it by default.

Install the following host tools before starting a debug session:

* `gdb-multiarch`
* OpenOCD for the Zybo Z7 target
* the Cortex-Debug VS Code extension (`marus25.cortex-debug`)

The two ready-to-use configurations are provided in `.vscode/launch.json`.
Both use Cortex-Debug, with a different server mode for each backend. QEMU
already exposes a GDB remote stub, so Cortex-Debug connects to it as an
external server. The physical target is accessed through an OpenOCD instance
started and managed by Cortex-Debug.

### QEMU

Build the QEMU image, enter its build environment and start it:

```sh
kas build kas/tgbs-demo.yml:kas/qemu.yml:kas/local.yml
kas shell kas/tgbs-demo.yml:kas/qemu.yml:kas/local.yml
runqemu qemuarm32 nographic
```

When `kdebug` is enabled, `meta-kdebug` adds `-s` to the QEMU command line.
The GDB remote stub therefore listens on TCP port 1234. The **Attach QEMU**
configuration uses Cortex-Debug with `servertype: "external"` and connects to
this endpoint through `gdbTarget`. Select it in the VS Code Run and Debug view
to attach to the running kernel.

By default, `-s` does not stop the virtual CPU and the kernel starts before GDB
connects. To debug the earliest kernel code, add the following setting to a
`local_conf_header` block in `kas/tgbs-demo.yml`, then rebuild the image:

```yaml
local_conf_header:
  kernel-debug-stop: |
    KDEBUG_QEMU_ARGS = "-s -S"
```

QEMU will then wait for GDB before executing the first instruction. Continue
the target from the debugger after setting the required breakpoints.

### Zybo Z7

Build and boot the Zybo Z7 image, connect the Digilent JTAG adapter, then
select **Attach Zynq** in VS Code. The Cortex-Debug configuration starts
OpenOCD with these configuration files:

```text
interface/ftdi/digilent-hs1.cfg
target/zynq_7000.cfg
```

OpenOCD must therefore be available in `PATH`, and the current user must have
permission to access the JTAG adapter.

Cortex-Debug can also attach to an OpenOCD instance managed outside VS Code,
using the same external-server mode as the QEMU configuration. For that use
case, replace the managed OpenOCD settings with, for example:

```json
"servertype": "external",
"gdbTarget": "localhost:3333"
```

In external mode, Cortex-Debug connects to the supplied GDB endpoint and does
not start or configure OpenOCD itself.

### Linux GDB helpers

Both launch configurations load the generated `vmlinux` symbol file and
`vmlinux-gdb.py`. This Python script is produced by the Linux kernel build when
`CONFIG_GDB_SCRIPTS=y` and adds commands and convenience functions that
understand kernel data structures. The target normally needs to be stopped
while these commands inspect its memory.

Some useful commands are:

```gdb
(gdb) lx-dmesg
(gdb) lx-ps
(gdb) lx-lsmod
(gdb) lx-symbols
```

`lx-dmesg` prints the kernel log buffer directly from target memory, even when
no userspace shell or serial console is available. `lx-ps` walks the kernel
task list and displays the address, PID and name of each task. `lx-lsmod` lists
loaded modules, while `lx-symbols` loads or refreshes their symbols.

Use GDB itself to discover every helper supported by the kernel version being
debugged:

```gdb
(gdb) apropos lx
(gdb) help lx-dmesg
(gdb) help function lx_task_by_pid
```

The paths in `.vscode/launch.json` include the kernel recipe version and its
Yocto work directory. Update them if the kernel version, recipe name or target
machine changes.

## License

This project is licensed under the MIT License. See `LICENSE`.
