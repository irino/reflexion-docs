# The local edge UI

`reflexion-agent ui` serves the edge's local setup UI — the
counterpart of the original flexiEdge's :8080 interface — as a
mode of the agent binary, so it works before the device is
registered. The Edge Ansible installs it as the
`reflexion-agent-ui` unit (enabled by default;
`edge_agent_ui: false` disables it). Its presentation follows
the original's design language — dark sidebar, white topbar,
white cards, pill status badges — with reflexion's own
branding.

## Pages

- **Home** — device information: hostname, OS/kernel, agent and
  protocol versions, device ID, registration state and broker,
  applied configuration version, self-upgrade state, and the
  agent / VPP / FRR service states as running/stopped pills.
- **System Checker** — the host against the flexiWAN system
  requirements (OS, CPU, memory, disk, hugepages, service
  states, NIC count, backend reachability), each line a Passed /
  Warning / Failed pill. Lines with a safe fix offer a **Fix**
  button behind a confirmation page: raising `vm.nr_hugepages`
  at runtime (not while VPP is running) or starting a stopped
  vpp / routing / agent service. The checker never installs
  packages, changes network configuration or binds interfaces.
- **Interfaces** — the host's real interface inventory (MAC,
  MTU, carrier, driver, addresses). Running as root, an admin
  can set a static IPv4 address, gateway and DNS per interface;
  saving writes the UI-owned netplan file
  (`/etc/netplan/60-reflexion-ui.yaml`, timestamped backup
  kept), validates with `netplan generate`, and restores the
  previous file on failure.
- **Settings** — registration state, and the registration form:
  entering the organization token performs exactly the CLI
  `register` request. Approve the device in the frontend
  afterwards.
- **Troubleshoot** — the `reflexion-agent` and
  `reflexion-agent-ui` journals (line count, substring filter),
  plus **Download all logs**: a `.tar.gz` of journals, checker
  results, interface inventory and versions. Identity, UI
  password and tokens are never included.
- **Advanced** — a System Services table with per-service
  restart (whitelisted units only), **Clear Device
  Configuration** (applied configuration deleted, registration
  kept) and **Reset Device** (identity + applied configuration
  deleted; delete the device in the frontend first). Both
  danger actions sit behind a confirmation page.

## Access control

Set an admin password with `REFLEXION_UI_PASSWORD` or a
`ui-password` file in the state directory. The UI then serves a
login form at `/login` (user `admin`) and holds a 12-hour
server-side session. With no password set, the UI binds
loopback only and skips the login — it is never served
unauthenticated on a LAN address. By default it speaks plain
HTTP; configure `--https-cert` / `--https-cert-key` (or the
matching environment variables / Edge Ansible variables) and the
same port serves HTTPS only. A half-configured or unreadable
certificate pair refuses startup. Treat even the HTTPS form as a
setup tool on a trusted management segment, not an
internet-facing service.

![Local edge UI home page with fictional demo data](../assets/images/agent-home.png)

*Home: device information, registration state and service pills
(demo capture; the systemd units are not installed on that host,
which the pills report as such).*

![Local edge UI system checker](../assets/images/agent-system-checker.png)

*System Checker: Passed / Warning / Failed lines, with Fix on
the lines that offer a safe fix.*

![Local edge UI troubleshoot page](../assets/images/agent-troubleshoot.png)

*Troubleshoot: unit journals and the all-logs download.*

![Local edge UI advanced page](../assets/images/agent-advanced.png)

*Advanced: service table and the clear/reset danger zone.*

![Local edge UI login page](../assets/images/agent-login.png)

*Login (user `admin`, the configured admin password).*
