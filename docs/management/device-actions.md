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
- **Rotate device token**: issues a pending token delivered
  only over the authenticated device channel; the old token
  stops working once the agent confirms and reconnects with
  the new one (see [Operations](../guides/operations.md)).
  Use it after any suspected token exposure; immediate
  cut-off remains approval revocation or deletion.
- **Send command / recovery info / interface actions** exist
  as API routes; the host-collectable live reads are
  implemented, including VPP packet traces (bounded capture,
  off unless requested) and zebra-rs BGP status (see
  [Device settings](device-settings.md)). Their live re-test
  is Phase 6 work.
