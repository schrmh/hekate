# Remote debugging feasibility

## Current architecture

Hekate is a bare-metal Tegra X1 bootloader, not a Linux userspace. Its BDK has
USB device-gadget support for UMS and HID. The XUSB device implementation is
present in `bdk/usb/xusbd.c`, but its USB 3 device-role setup and event handling
still contain explicit `TODO USB3` markers. USB 3 descriptors or clock setup
alone do not establish working SuperSpeed data transfer.

The Nyx launch menu reads boot entries from `bootloader/hekate_ipl.ini`; Hekate
already has configuration and autoboot mechanisms. Launching an entry calls
internal boot code rather than a general-purpose command interpreter.

## Requested features

### USB 3

This is the most plausible bootloader-side feature, but it is a hardware and
controller project, not just a descriptor change. Complete XUSB device-mode
role selection, SuperSpeed PHY/link initialization, endpoint handling,
disconnect/reset behavior, and fallback to USB 2. Test on Switch revisions
including OLED before enabling it by default.

The current BOS descriptor advertises full- and high-speed only
(`wSpeedsSupported = 0x6`). The `XUSB_SUPER_SPEED` enum and dormant endpoint
branches in `xusbd.c` do not mean SuperSpeed is implemented: regulator setup,
USB 3 device-role selection, SuperSpeed descriptors, and parts of endpoint and
port-change handling remain incomplete. Do not set the SuperSpeed speed bit
until the full path is implemented and validated on hardware.

Upstream issue [#644](https://github.com/CTCaer/hekate/issues/644) tracks USB 3
UMS. Pull request
[#1315](https://github.com/CTCaer/hekate/pull/1315) is an opt-in implementation
with a new XUSB PHY path and UMS descriptors; its author reports testing on an
OLED Switch. The PR also adds Windows NAND-backup scripts. As of this review it
is open with no recorded PR reviews or CI checks. Its Hekate/Nyx build succeeds
in an isolated worktree, and both added backup scripts pass syntax checks. That
does not verify USB enumeration, backup behavior on Windows, or safety on other
hardware. Review this work before starting a parallel implementation.

### Wireless storage and SSH

The current bootloader has no Wi-Fi/network stack or SSH service. Adding these
would require substantial driver, protocol, memory-management, and security
work in a privileged pre-OS environment. Use the booted L4T Linux system for
Wi-Fi, network filesystems, and SSH instead.

### Command-driven GUI control

A host command channel that can launch entries or call internal functions is a
remote boot-control interface. Nyx currently polls touch and Joy-Con input from
its LVGL loop; its USB UMS/HID tools run blocking gadget loops and cannot serve
as a concurrent command transport. The UART receive helper is blocking and is
used by Joy-Con handling, not as a host console.

If host control is pursued, start with a non-blocking, USB-tethered channel
pumped from the Nyx loop and a fixed allowlist for navigation and read-only
status/log export. Require visible on-device confirmation for boot, power, and
storage-write actions. Do not dispatch arbitrary function names, pointers, or
boot-entry commands from a host. For unattended boot selection, prefer the
existing `hekate_ipl.ini` and autoboot configuration.

## Source landmarks

- `bdk/usb/xusbd.c`: Tegra XUSB device-mode implementation and USB 3 TODOs.
- `bdk/usb/usbd.c`: USB 2 OTG device-mode path.
- `bdk/usb/usb_descriptors.c`: current UMS and HID gadget descriptors.
- `bootloader/main.c`: boot-entry parsing and dispatch.
- `README.md`: documented `hekate_ipl.ini` entries and autoboot settings.
