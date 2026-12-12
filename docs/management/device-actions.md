# Device actions

Actions available on a device, from the frontend or the API:

- **Approve** a registered device (a prerequisite for the
  channel; done via the device update's `isApproved`).
- **Apply** the stored configuration (see
  [Device configuration](device-configuration.md)); a bulk
  apply endpoint exists for applying to many devices at once.
- **Delete** the device. On the edge itself, the matching
  operation is `reflexion-agent reset` — delete the device in
  the frontend first, as the original requires.
- **Start/stop the router**: the backend can send
  `start-router` / `stop-router` jobs; in the agent these are
  lifecycle notes for the applier, and the operator-level
  equivalents are the CLI's `start` / `stop` commands, which
  also drive the VPP/FRR services (see
  [Agent service](../troubleshoot/agent-service.md)).
- **Upgrade agent software** through an upgrade schedule with a
  backend-pinned checksum (see [Device upgrade](device-upgrade.md)).
- **Send command / recovery info / interface actions** exist
  as API routes; the host-collectable live reads are implemented,
  while VPP packet traces and zebra-rs BGP status remain open
  (see [Device settings](device-settings.md)).
