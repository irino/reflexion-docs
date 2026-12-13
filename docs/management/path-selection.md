# Path selection (multilink)

A path selection policy is a list of rules, edited through a
per-field editor. Each rule classifies traffic (application,
category/service class/importance, or address/port) and assigns
path labels in groups, each group with its own selection order:

- **priority** — failover: labels are tried in order;
- **load-balancing** — traffic spreads across the group;
- **link-quality** — labels are chosen by measured link
  quality.

A rule also carries a fallback (route by destination, or drop)
and, by default, overrides the default route. Policies attach to
interfaces and are evaluated in attach-priority order.

## Forms by data plane

- **VPP planes**: the `reflexion-fwabf` plugin decides per
  packet (ACL match, FIB lookup for the default-route gate, then
  the decision engine). IPv4 and IPv6 rules are both supported;
  IPv6 multilink is a reflexion extension beyond the IPv4-only
  original.
- **Kernel plane**: route-level steering. For each rule the
  agent owns an `ip rule` and routing table (priorities 20000+,
  tables 200+, per address family) and steers the rule's prefix
  to the selected link, re-evaluating with the same quality
  eligibility. Load balancing renders as ECMP multipath (flow
  hashing, not per-packet selection), and wan-rx attach cannot
  be expressed at route level — it is counted in the plan notes.
- **Cradle**: cradle's eBPF forwarding does not consult kernel
  policy routes, but it consults zebra-rs's RIB, so the agent
  merges the selected nexthops into the zebra-rs configuration
  document as static routes (IPv4 and IPv6; ECMP for
  load-balancing; `blackhole` discard for fallback drop),
  reusing the kernel form's eligibility, quality monitor and
  fail-safe discipline, and re-applies the derived document
  when a selection changes. Limits: wan-rx attach is counted
  in the plan notes, a link without a known gateway cannot
  steer, and with a single FIB the longest match wins (same
  prefix: first rule in evaluation order). Live cradle
  forwarding under steering is Phase 6 verification.

## Quality-based routing

There is nothing to tune in the UI by default — this matches the
original's documented QBR behaviour. The agent probes each link
with ICMP echo (ICMPv6 for IPv6 links) once per second, keeps
sliding loss windows and EWMA RTT, estimates jitter with the
RFC 3550 estimator, and feeds quality values to the decision
engine. A rule resolves to a service-class profile, and a link
is eligible while its loss / RTT / jitter stay under the
profile's ceilings. The shipped defaults derive from ITU-T
G.1010 (telephony 300 ms/3%/10 ms; multimedia-conferencing
300/1/10; real-time 400/1/20; signalling, network-control and
OAM 500/1; low-latency 400/1 by delay; streaming, broadcast
video, high-throughput and default loss-only at 1%). When no
link is eligible, the best link by the profile's metric is used
anyway — quality selection never blackholes a group by itself.
Eligibility flips only after 3 consecutive evaluations, so brief
spikes do not reroute traffic.

Two extensions sit on top of that model: the requirement table
is replaceable at runtime (`fwabf quality-requirements`), and a
policy may carry a **per-policy quality-requirement override** —
a partial profile merged field by field over its class profile,
where each ceiling may inherit, replace, or be explicitly
non-binding. Neither the fork's policy model nor the original
agent carries per-policy thresholds, so the override surface is
reflexion's own.

## Current limits

The multilink CLI transport cannot create ACLs or reset stats
on the pinned VPP build; the binary API is the full path. That
limitation is kept visible by maintainer decision. Packet-level
verification under traffic — counters, enforcement,
quality-driven re-selection, carrier-down failover, and plugin
throughput under its single global mutex — is Phase 6 work.
