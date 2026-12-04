# Remote debugging roadmap

This list records feasibility work for USB and host-controlled diagnostics. It
does not imply that these features are currently implemented.

- [ ] Complete and hardware-test USB 3 SuperSpeed device mode in the Tegra XUSB
  gadget path. Preserve USB 2 fallback and verify UMS/HID compatibility.
- [ ] Keep network storage and SSH in the booted Linux environment rather than
  adding a network server to the bootloader.
- [ ] If host-driven menu control is pursued, define a narrow, authenticated
  protocol with on-device confirmation. Do not expose arbitrary Hekate function
  calls or boot-entry launches to unauthenticated USB/network clients.
- [ ] Prefer a read-only diagnostic/export interface before adding remote
  actions; document the protocol and its threat model before implementation.

See [Remote debugging feasibility](docs/REMOTE_DEBUGGING.md) for the current
architecture and constraints.
