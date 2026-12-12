# The app store

The backend serves the app-store surface of the golden master:
the catalogue (`GET /api/appstore`), purchases (records in the
organization scope), purchase actions and status. The frontend
presents the catalogue and installed applications with per-field
editors where the API supports writes; a purchased application's
free-form `configuration` is edited as JSON inside the form.

The edge half exists. Applications are a job-driven lifecycle
beside the sync engine — install, configure, action, remove —
with state persisted on the device and statistics reported to
the backend. Two forms, chosen after an obtainability survey
(the original's catalogue was a database behind its defunct
cloud service, and its two bundled plug-ins break on Ubuntu
26.04 as-is):

- **Host-resident** (`monitorntop` only): ntopng and the PF_RING
  module are host provisioning through the opt-in `edge_ntop`
  Ansible role. The agent manages the ntopng service, its
  configuration and the tap/SPAN mirroring, fails install
  explicitly when the packages are absent, and proxies the
  original's REST actions. Note the reference backend has no
  monitorntop logic, so it never sends the job; the agent half
  is exercised through local injection.
- **Container** (`remotevpn` and general add-ons): Docker,
  provisioned by the opt-in `edge_docker` role and driven
  through the `docker` CLI. The agent generates configuration,
  injects it, and manages the container lifecycle. See
  [Remote Worker VPN](remote-worker-vpn.md).

Real Docker and ntopng startup on a device are Phase 6
confirmations; lifecycle logic is covered by scripted fakes.
`add-application` is not an add-on verb — it is the
traffic-identification verb (see
[Traffic identification](../management/traffic-identification.md)).
