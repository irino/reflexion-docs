# Quality of Service

QoS policies classify by the same application identifications
as path selection and map service class + importance to the
edge's queues. They are edited through a per-field editor;
free-form outbound/inbound subtrees are JSON inside the form.

Forms by data plane:

- **Kernel and cradle**: tc HTB is the designated equivalent of
  the original's HQoS — an egress HTB tree per WAN interface
  (port class at TX rate, five queue leaf classes, realtime
  capped, data queues weighted), DSCP classification and egress
  marking, and an ingress policer at RX rate. With application
  identifications present, classified traffic is marked and the
  per-importance inbound thresholds act through an nftables
  colour ladder.
- **VPP planes** (`vpp-dpdk`, `vpp-af-xdp`): classification,
  DSCP marking, inbound policing and per-importance threshold
  policers are applied. Outbound hierarchical scheduling is
  counted and disclosed in the plan notes, not applied:
  upstream VPP removed HQoS, the fork's version is not public,
  and re-porting the old public code was examined and declined.
- **Hybrid plane** (`vpp-dpdk-afpacket-wan`, ED-18a): LAN stays
  on DPDK and tunnels, NAT, firewall and multilink stay in VPP,
  while each WAN netdev stays kernel-owned and VPP attaches via
  af-packet with `qdisc-bypass-disable`, so WAN egress crosses
  the kernel transmit path and a QoS policy bound to a WAN
  interface renders the same tc HTB tree on the physical netdev,
  keyed on the DSCP marks VPP writes. Scheduling rows are
  applied, not counted as dropped; inbound policing stays in
  VPP. Choose it when WAN egress scheduling is a hard
  requirement and the circuit rate is comfortably below what
  the kernel path sustains — af-packet is a copy-based socket
  path, so the WAN pps ceiling drops to kernel-stack rates. It
  is implemented but not yet live-verified: live shaping,
  retraction/persistence and performance measurement are Phase 6
  legs (ED-18a.3-a.5), and the fallback variant ED-18b is
  disposed of at validation time. Multilink quality probes carry
  CS6 marking so they are not queued behind bulk data in the
  HTB tree.

Without application identifications, the traffic map and inbound
thresholds have nothing to act on and are counted in the plan
notes instead of applied. As a sizing note, the original's
guidance of 3+ CPU cores for QoS workloads is carried into the
edge [system requirements](../installation/system-requirements.md).
Live QoS behaviour under traffic is Phase 6 validation.
