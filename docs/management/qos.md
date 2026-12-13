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
- **VPP planes**: classification, DSCP marking, inbound
  policing and per-importance threshold policers are applied.
  Outbound hierarchical scheduling is counted and disclosed in
  the plan notes, not applied: upstream VPP removed HQoS, the
  fork's version is not public, and re-porting the old public
  code was examined and declined. A designed variant — WAN
  interfaces on af-packet (kernel-owned, so tc HTB sees egress)
  with LAN staying on DPDK — exists as a design document
  (open item ED-18); it is not implemented, and its decision
  points are recorded with the design.

Without application identifications, the traffic map and inbound
thresholds have nothing to act on and are counted in the plan
notes instead of applied. As a sizing note, the original's
guidance of 3+ CPU cores for QoS workloads is carried into the
edge [system requirements](../installation/system-requirements.md).
Live QoS behaviour under traffic is Phase 6 validation.
