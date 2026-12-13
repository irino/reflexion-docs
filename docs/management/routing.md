# Routing

Routing configuration is owned by the routing daemon, never
written into the data plane by the agent directly: the daemon
installs routes into the kernel FIB, and on the VPP planes
linux-cp mirrors the kernel FIB into VPP.

- **Static routes** are managed per device in the frontend
  (list / add / delete) and translate to daemon configuration;
  redistribution into OSPF/BGP follows the routing
  configuration.
- **OSPF**: the translator renders router-id, redistribution,
  areas and per-interface settings (including point-to-point
  tunnel loopbacks) — as FRR text, or as zebra-rs YAML when
  the zebra-rs control plane is selected.
- **BGP**: global settings, neighbours and the IPv4 unicast
  address family, with prefix-sets/policies rendered from the
  routing filters. Filters are grouped and ordered the way the
  original agent grouped them (priority order, consecutive
  same-condition groups, generated prefix-lists and
  route-maps).
- **Unmappable knobs are not silently dropped**: where a
  zebra-rs rendering cannot express an FRR knob (for example
  send-community, keepalive, multipath-relax, custom lines),
  the plan records it in its notes.
- **SRv6**: native on the kernel/cradle planes through
  zebra-rs's own model. On VPP planes the pinned linux-cp
  cannot convert `encap seg6` routes (no seg6 handling in the
  plugin); the agent checks the kernel FIB on every apply and
  warns, naming each unconvertible prefix, instead of letting
  it drop silently. No configuration verb carries locator/SID
  fields, so verb-level SRv6 design waits for a requirement.

Validation status: generated FRR text has passed `vtysh -C`
syntax acceptance; zebra-rs YAML for a static route has been
applied and read back live. Full live application and readback
of OSPF/BGP configuration on a running daemon is Phase 6 work.
