# Device settings

The device detail screen is the per-device workbench:

- **Fully modelled**: approval, configuration apply, deletion,
  static routes (list / add / delete), and the Edge loopbacks
  section (list / add / delete; see
  [Edge Loopback](edge-loopback.md)).
- **JSON views**: configuration, status, health, statistics,
  tunnels and logs are shown as the documents the API returns.
  The backend's live-read routes (routes, logs, traces, tunnel
  stats, BGP status, recovery info, interface status) exist,
  and the agent reads behind them are implemented, including
  VPP packet traces (bounded capture via the original's
  procedure, off unless requested, named error when no trace
  node accepts) and zebra-rs BGP status (summary shape read
  through `vtyctl vtysh`). Kernel/cradle planes answer traces
  with the documented empty list. Live re-test on hardware —
  traces per VPP attachment form, BGP with a session
  Established — is Phase 6 work.
- **Per-field editors**: the loosely typed collections (policies,
  peers, application identifications, VRRP groups, jobs, app
  store, invoices) edit through golden-master-derived field
  specs. Unmodelled fields survive an edit round-trip verbatim,
  free-form subtrees are JSON inside the form, and collections
  with no write endpoint are read-only. Hardware settings, CPU
  optimization and upgrade schedules remain stored device
  documents; upgrade schedules additionally drive agent
  self-upgrade when they carry a version and checksum (see
  [Device upgrade](device-upgrade.md)).

![Device list with fictional demo data](../assets/images/frontend-devices.png)

*Devices: approval and connection state per device.*

The authoritative shapes for every device resource are the
golden master's.
