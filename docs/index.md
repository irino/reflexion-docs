# reflexion documentation

reflexion is a Rust reimplementation of the flexiWAN-compatible
management and edge stack: a management backend with the same
Northbound REST contract, a Dioxus management frontend, and a
single-binary edge agent that speaks the original device protocol
(registration plus the WebSocket device channel, protocol version
6.5.1).

This site documents what reflexion actually implements today.
Where the original flexiWAN documentation describes a feature
reflexion does not have yet, this site says so and the gap is
tracked in the project's open-items register instead of being
documented as if it existed.

## The system in one paragraph

Operators work in the management frontend (web or desktop). The
backend stores accounts, organizations, devices and configuration
in PostgreSQL + JSONB or in an embedded SQLite database. An edge
host runs `reflexion-agent`: it registers with an organization
token, waits for approval, then holds the device channel open and
converges the host towards the configuration the backend sends,
using a selectable routing control plane (FRR or zebra-rs) and a
selectable data plane (VPP with DPDK, VPP with AF_XDP, the
hybrid DPDK-LAN/af-packet-WAN plane, the Linux kernel, or
cradle-rs eBPF).

![Organization summary with fictional demo data](assets/images/frontend-summary.png)

*The management frontend, captured against a local demo stack
with fictional data. Screenshots on this site show the screens as
built; they are not a production deployment.*

## Where to start

- New to the system: [Getting started](overview/getting-started.md)
  and the [quick start](overview/quick-start.md).
- Installing: [System requirements](installation/system-requirements.md),
  [Getting and installing](installation/getting-and-installing.md),
  then the [Baremetal / VM installation guide](guides/baremetal-vm.md).
- Day to day: [Initial setup](management/initial-setup.md),
  [Device configuration](management/device-configuration.md), and
  [Dashboards](management/dashboards.md).
- Operating it: [Operations](guides/operations.md) covers token
  secrets, rotation, SQLite limits, backup and restore.
- On the device itself: the [local edge UI](flexiedge-ui/overview.md)
  and the [agent CLI](troubleshoot/agent-service.md).

## Project status in brief

reflexion is **pre-release**: the tree carries version `0.1.0`,
and no release has been tagged yet. The release machinery exists
(tag-triggered tarballs, checksums and provenance attestations),
but the workflow has not yet run on GitHub, so there is not yet a
downloadable release.

The management side (backend, frontend, API client), the agent's
protocol, translation, sync and physical applier machinery, the
dashboards and field editors, applications, link monitors, Edge
Loopback, network healing and agent self-upgrade are implemented
and tested within the development environment. The first Phase 6
validation tranche (single-VM, 2026-12-13) passed **zero**
sub-entries: it found real defects — management apply generated
no data-plane requests, sync retraction could leave routes
resolving via the management path, the kernel plane lacked
forwarding/IPv6 addressing/WAN NAT generation, the VPP plugins
were not distributed, and DPDK vfio binding did not survive
reboot. Those defects and the follow-on findings (tunnel
creation, peer+PSK generation, name-book safety, device-token
rotation, tunnel statistics, packet traces, cradle multilink
steering, the NetworkManager channel, an SRv6 conversion guard)
are fixed in code with tests, but the re-validation tranche has
not run yet, so **no Phase 6 sub-entry is claimed as passed**
and edge forwarding under real traffic is still unobserved.
DPDK on physical NICs, tunnel and NAT traffic, multilink
failover timing, a live baremetal install, real Docker/ntopng
and strongSwan negotiation, and the first live agent upgrade
all remain Phase 6 work. Pages state that boundary wherever
it applies.
