# Troubleshooting overview

Start from the surface that owns the symptom:

- **Device state**: the frontend's device detail (status,
  health, statistics, jobs) and `reflexion-agent status` on
  the edge.
- **Host fitness**: the local UI's System Checker — it names
  the failing requirement (hugepages, NIC count, services,
  backend reachability).
- **Logs**: the local UI's Troubleshoot page (agent and UI
  journals), or a full support archive:
  `reflexion-agent dump` (or Download all logs in the UI)
  produces `fwdump-<host>-<time>.tar.gz` with journals,
  checker results, the interface inventory and versions —
  never identity or token material. `--full` adds the applied
  configuration documents.
- **Configuration**: `reflexion-agent show --configuration
  all` prints what the agent believes is applied, and
  `reflexion-agent plan <file>` shows what a request set
  *would* translate to, without touching the system.

Common shapes: a device that registers but never connects is
usually unapproved; a device that will not register at all is
usually failing the backend's `devId` validation or the
version gate; an edge whose management path dies after VPP
starts is usually CPU starvation on a small VM (see
[System requirements](../installation/system-requirements.md)).
