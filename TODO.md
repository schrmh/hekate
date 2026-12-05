# Remote debugging roadmap

This list records feasibility work for USB and host-controlled diagnostics. It
does not imply that these features are currently implemented.

- [ ] Complete Tegra XUSB SuperSpeed device mode: regulator/PHY setup, device
  port role, per-speed descriptors and endpoint contexts, and reset/disconnect
  handling. Keep the SuperSpeed capability unadvertised until this is complete.
- [ ] Hardware-test SuperSpeed enumeration and sustained UMS/HID transfers,
  plus suspend/resume, reset, disconnect, USB 2 fallback, and both Switch
  revisions before enabling it by default.
- [ ] Keep network storage and SSH in the booted Linux environment rather than
  adding a network server to the bootloader.
- [ ] If host-driven menu control is pursued, define a narrow, authenticated
  protocol with on-device confirmation. Do not expose arbitrary Hekate function
  calls or boot-entry launches to unauthenticated USB/network clients.
- [ ] Prefer a read-only diagnostic/export interface before adding remote
  actions; document the protocol and its threat model before implementation.

See [Remote debugging feasibility](docs/REMOTE_DEBUGGING.md) for the current
architecture and constraints.
