# Device configuration

A device's configuration is the set of resources the frontend
stores for it — interfaces, tunnels, routes, policies — and
**Apply** turns that stored state into a `sync-device` job:
the backend sends the device its request set over the channel,
the agent translates it into an EdgePlan for the selected
control/data planes, the sync engine converges desired vs
applied state through the physical applier, and on success the
backend records the job as completed and bumps the device's
configuration version. A failed delta is rolled back by
re-applying the previous plan; full sync is the escalation.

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
on the maintainer's VM, but forwarding under real traffic is
Phase 6 work. Pages say so where live behaviour is the missing
step.
