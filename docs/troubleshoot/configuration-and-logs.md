# Configuration and logs

**What the agent believes is configured** is all in its state
directory (default `/var/lib/reflexion-agent`):

| File | Contents |
|---|---|
| `machine-id`, `identity.json` (0600) | the device identity |
| `applied.json` (+ staging) | last applied request set, its plan, failed flag, multilink label registry |
| `current.json` / `previous.json` / `staging.json` | transactional snapshots behind `status` / `rollback` |
| `plan-current.txt` | the currently converged plan text (file target) |
| `ui-interfaces.json` | the local UI's interface edit set |
| `ui-password` | optional local-UI admin password |
| `applications.json` | installed-application registry |
| `link-monitor-state.json` | link-monitor runtime state |
| `healing-state.json` | network-healing audit record |
| `upgrade.json` | self-upgrade phase, target and attempt history |

`reflexion-agent show` renders these as the original's views
(configuration, signature — a SHA-256 over the canonical
applied request set — networks, database slices, daemon/router
status, watchdog state).

**Logs** are the systemd journals of `reflexion-agent` and
`reflexion-agent-ui` (`journalctl -u reflexion-agent`), the
local UI's Troubleshoot page, or a `dump` archive (see the
[overview](overview.md)), which reproduces the original's probe
set with unavailable probes recorded with reasons. The
host-collectable device live reads are implemented; VPP packet
traces and zebra-rs BGP status remain the open pair.
