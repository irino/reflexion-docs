# The agent service and CLI

On an edge installed by the Ansible, the agent runs as the
`reflexion-agent` systemd unit (the local UI is
`reflexion-agent-ui`); `systemctl restart reflexion-agent` is
the service-level reset. The operator CLI mirrors the original
`fwagent` command set:

| Command | Purpose |
|---|---|
| `register` | register with an organization token |
| `run` / `daemon` | the channel loop (reconnect with backoff) |
| `start` / `stop` | connect/disconnect the running daemon via the state-directory stop flag; by default they also start/stop the VPP/FRR services (`-r` keeps the router) |
| `status` | registration state + applied configuration version |
| `show` | `--agent`, `--configuration`, `--networks`, `--database`, `--status`, `--watchdog` views over the persisted state |
| `plan` / `cli` | offline translation of a request set (`cli` adds scripts and per-request reporting) |
| `dump` | the fwdump-equivalent support archive |
| `reset` | `-s` clears the applied configuration; plain clears registration too; `-p` also clears PPPoE entries in the UI's netplan store |
| `rollback` | restore the previous configuration snapshot |
| `simulate` | register and hold N fake devices (load testing) |
| `ui` | serve the local web UI |
| `version` | component version table (agent, protocol, VPP/FRR probed from the host) |

`fwkill` (installed to `/usr/local/sbin`) is the emergency
stop: it records the connection stop, stops the agent/UI/VPP/
FRR services, restores the VPP `startup.conf.baseline`, and
applies netplan; `--clean_cfg` also resets the applied
configuration. The `configure` tree is live where it can be:
interface and span create/delete converge through the sync
engine as local requests (a backend sync takes precedence and
rolls them back); the PPPoE, jobs-update and
connection-recovery-stop branches report why they have no
target. `show --healing status` reports network-healing state,
and the Home page of the local UI shows self-upgrade state.
The full normative mapping lives in the main repository's
internal design document, "fwagent CLI parity".
