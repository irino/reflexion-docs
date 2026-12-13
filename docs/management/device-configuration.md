# Device configuration

A device's configuration is the set of resources the frontend
stores for it — interfaces, tunnels, routes, policies — and
**Apply** turns that stored state into a `sync-device` job:
the backend generates the full data-plane request set from the
stored configuration (device configuration, tunnels, multilink,
firewall, LAN NAT, QoS, traffic identification, applications,
VRRP, healing) and sends it over the channel; anything it
cannot translate fails the apply explicitly before the device
is contacted, and shapes with no agent verb are counted in the
apply notes rather than dropped. The agent translates the set
into an EdgePlan for the selected control/data planes, the
sync engine converges desired vs applied state through the
physical applier, and on success the backend records the job
as completed and bumps the device's configuration version. A
failed delta is rolled back by re-applying the previous plan;
full sync replaces the old plan and retracts state only the
old plan had. Retraction is idempotent and in reverse order,
and a route that would resolve via the management interface
is refused — data-plane routes never leak onto the management
path. On the kernel-family planes a routed configuration
enables IPv4/IPv6 forwarding (the agent owns the runtime
sysctl values while the plan requires them and restores the
prior values on retraction; the Edge Ansible renders the
persistent baseline), interface `addr6` is applied, and LAN
subnets are masqueraded out of NAT-enabled WAN interfaces.

Configuration areas, each with its own page in this section:
[Routing](routing.md), [Tunnels](tunnels.md),
[Firewall](firewall.md), [LAN NAT](lan-nat.md),
[Link monitors](link-monitors.md),
[Edge Loopback](edge-loopback.md),
[Path labels](path-labels.md),
[Path selection](path-selection.md), [QoS](qos.md),
[IPsec peering](ipsec-peering.md) and
[High availability](high-availability.md). DHCP server
settings are part of this flow (the translator renders
`add-dhcp-config` into the plan's host configuration).

Editing model: path-selection, QoS and firewall policies, IPsec
peers, application identifications, VRRP groups, jobs, the app
store and invoices are presented as named collections with a
per-field editor (create / edit / delete where the API supports
it; read-only detail for jobs, the app-store catalog — which
also offers purchase — and invoices). Modelled fields come from
the golden master. Editing works on a draft of the fetched
document, so fields the editor does not model are preserved
verbatim on save; free-form subtrees (for example a QoS policy's
outbound/inbound objects) are edited as JSON inside the form,
and the raw-JSON document view remains available.

![Path selection policy editor](../assets/images/frontend-policy-editor.png)

*The per-field editor for a path selection policy, with its
rules; the raw-JSON view remains one click away (fictional demo
data).*

The validation boundary applies to the whole section: model,
translation, sync and applier mechanics are implemented and
tested, and the agent has registered and applied configuration
on the maintainer's VM. The first Phase 6 tranche nevertheless
passed zero sub-entries — management apply at that point
generated no requests at all — and although that and the other
tranche findings are fixed in code, the re-validation tranche
has not run. Forwarding under real traffic remains unproven;
pages say so where live behaviour is the missing step.
