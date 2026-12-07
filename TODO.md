# Remote debugging roadmap

This list records feasibility work for USB and host-controlled diagnostics. It
does not imply that these features are currently implemented.

- [ ] Review and track upstream [USB3 UMS PR #1315](https://github.com/CTCaer/hekate/pull/1315)
  against [feature request #644](https://github.com/CTCaer/hekate/issues/644);
  avoid duplicating the in-progress XUSB PHY and UMS implementation.
- [ ] After review, test SuperSpeed enumeration and sustained UMS transfers,
  reset/disconnect, USB 2 fallback, and both Switch revisions before enabling
  it by default. Keep USB3 opt-in until those tests pass.
- [x] Expose Capture and Home as buttons 13 and 14 in the USB Gamepad HID
  report; Nyx identifies the expanded report. The report size is compile-time
  checked.
- [ ] Test the Capture and Home mappings in USB Gamepad mode against Linux,
  Windows, and Steam before proposing the change upstream
  ([issue #983](https://github.com/CTCaer/hekate/issues/983)).
- [ ] Keep network storage and SSH in the booted Linux environment rather than
  adding a network server to the bootloader.
- [ ] Prototype a non-blocking, USB-tethered Nyx control channel for navigation
  and read-only diagnostics. Pump it from the GUI loop; require visible
  on-device confirmation for boot, power, and storage-write actions. Never
  dispatch arbitrary function names or pointers from host input.
- [ ] Prefer a read-only diagnostic/export interface before adding remote
  actions; document the protocol and its threat model before implementation.

See [Remote debugging feasibility](docs/REMOTE_DEBUGGING.md) for the current
architecture and constraints.
