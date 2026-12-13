# Compatibility

reflexion is pre-release (`0.1.0`, unreleased). Its own version
is one lockstep number for backend, frontend, api-client, agent
and plugins. While the version is `0.MINOR.PATCH`, MINOR may carry
features and breaking changes and PATCH carries fixes only.
`1.0.0` is reserved for Phase 6 real-traffic validation plus a
deployed-device upgrade path. The presented flexiWAN protocol/API
version remains `6.5.1`; it is not the reflexion version.

| Surface | Pin / status |
|---|---|
| Device protocol version presented by the agent | 6.5.1 |
| Northbound API contract | golden master `6.5.1-reflexion.1` (155 operations / 100 paths / 171 schemas) |
| Reference implementation | aikonlee fleximanage v6.5.1 (commit `0fc7616`), a strict superset of upstream v6.3.37 |
| VPP | `27.02-rc0~975-g84d995637` (FD.io master daily, pinned + held; switch to fdio/2702 when 27.02 ships) |
| FRR | 10.5.x from the Ubuntu 26.04 archive |
| zebra-rs / cradle-rs | 26.12.1 / 1.1.10 from the zebra-rs apt repository |
| Edge OS | Ubuntu 26.04 (the Edge Ansible asserts it) |
| Release artifacts | management and edge tarballs for `x86_64-unknown-linux-gnu`, glibc 2.39 floor, `SHA256SUMS`, build-provenance attestations; no tag has been cut yet |

Agent/backend upgrade compatibility is stated in lockstep terms:
same `0.MINOR` line freely; one minor apart only during a
migration (backend first, then agents, or agents first for an
urgent device fix); more than one minor apart is unsupported.
After 1.0.0 the same shape reads in major-version terms.

Interoperability exercised so far: the Rust agent against the
original Node backend (registration, approval, channel, sync,
statistics polling), and the Rust backend against the Rust agent
on the maintainer's VM (registration, connection, apply). The
original flexiEdge agent against the reflexion backend has not
been run and is not claimed.

Plane asymmetries matter:

- Multilink is full-form on VPP, route-level steering on kernel,
  and zebra-rs static-route steering on cradle (ECMP for
  load-balancing; wan-rx is a counted degradation there).
- QoS is tc HTB on kernel/cradle; on `vpp-dpdk`/`vpp-af-xdp`,
  classification, DSCP marking and inbound policing apply, while
  outbound hierarchical scheduling is counted and disclosed
  rather than applied. The hybrid `vpp-dpdk-afpacket-wan` plane
  (ED-18a) renders the HTB tree on the physical WAN netdev, so
  scheduling applies there; it is implemented but not yet
  live-verified (Phase 6 legs ED-18a.3-a.5).
- IKEv2 uses VPP on VPP planes and strongSwan on kernel-family
  planes. VPP IKE lifetime is peer-driven and PFS cannot be
  initiator-enforced there.
- The multilink CLI transport cannot create ACLs or reset stats
  on the pinned VPP build; the binary API is the full path.
- SRv6 `encap seg6` routes cannot be converted by the pinned
  VPP's linux-cp (no seg6 handling in the plugin, verified
  against the pinned build); on VPP + zebra-rs the agent warns
  by prefix instead of dropping them silently. SRv6 belongs on
  the cradle data plane, where it is native.
- The edge release tarball carries the reflexion VPP plugins
  (multilink, LAN NAT) with a manifest naming the VPP build
  they were compiled against; CI builds them against the
  pinned VPP packages. The Edge Ansible refuses a plugin/VPP
  version mismatch before restarting VPP.

The full matrix, verification boundary and known limitations are
maintained in the main repository's `docs/compatibility.md`.
