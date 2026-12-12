# Use cases

reflexion's building blocks map onto the original's use-case
catalogue as follows. This page is a capability map, not a
validation report: no use case has been run end to end with
real traffic yet (Phase 6).

- **Site connectivity** (hub-and-spoke, mesh, behind-NAT
  tunnels): tunnels, path labels and path selection are
  implemented as configuration, translation and applier
  mechanics; see [Connectivity](connectivity.md).
- **WAN failover / LTE failover**: priority groups and
  quality-based selection implement the failover model on VPP
  and kernel planes; link monitors report WAN reachability.
  LTE interfaces themselves are kernel-owned by decision, with
  no modem tooling in the agent. Carrier-down failover timing
  is unverified.
- **SaaS / application-based routing**: application
  identification classifies and DSCP-marks traffic for QoS, and
  path selection routes by application, category, service class
  and importance. FQDN rules and `trafficId` expansion remain
  counted limits.
- **High availability deployments**: VRRP groups are modelled,
  edited and translated; no live HA pair has been run.
- **Segmentation**: firewall policies and LAN NAT render per
  plane, including reflexion's own LAN-NAT 1:1 VPP plugin; live
  forwarding is unverified.
- **Remote access**: the `remotevpn` container add-on provides
  remote-worker access to a site LAN; real Docker startup is a
  Phase 6 confirmation.
