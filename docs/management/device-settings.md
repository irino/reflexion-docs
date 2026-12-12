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
  and the host-collectable agent reads are implemented. Two
  remain open: VPP packet traces and zebra-rs BGP status still
  answer without live depth, so those views can be empty even on
  a healthy device — a known open item, not an error.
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
