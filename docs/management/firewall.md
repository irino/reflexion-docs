# Firewall

Firewall policies are stored in the backend and edited in the
frontend through a per-field editor (raw JSON remains available,
and unmodelled fields are preserved on save). The translator
renders them per data plane:

- **VPP planes**: ACL-plugin operations and NAT44 constructs,
  rendered into the plan's `vpp_api` section.
- **Kernel-family planes**: one managed nftables table
  (`ip reflexion`) with forward/input filter chains —
  established traffic first, outbound rules matched on the LAN
  side, inbound on the WAN side, and a terminal drop for
  unmatched WAN-originated traffic, mirroring the original's
  inbound deny-all. Application classification marks traffic in
  a dedicated chain ahead of the filter chain (see
  [Traffic identification](traffic-identification.md)).

Rules that reference applications by `trafficId`/`trafficTags`
are counted in the plan's notes rather than expanded into ACL
rules; that expansion is a separate, unimplemented feature.
Forwarding under real traffic is Phase 6 validation; translation
and applier mechanics are fixture-tested.
