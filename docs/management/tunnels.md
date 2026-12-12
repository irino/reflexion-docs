# Tunnels

Tunnels between edges are IPsec-over-VXLAN constructions in
the original's recipe, and the translator reproduces that
recipe: a routing loopback (mirrored to Linux, OSPF
point-to-point), then — depending on the tunnel's encryption
mode — a direct VXLAN binding (no encryption), or GRE
protected by static IPsec SAs (PSK), with an internal loopback
pair and a two-stage bridge; IKEv2 tunnels render as VPP IKEv2
profiles on the VPP planes.

On the kernel-family planes the same tunnel collapses to native
devices: a VXLAN device carrying the routing address directly,
or a GRE device plus static xfrm SAs. IKEv2 there is rendered
for strongSwan (see [IPsec peering](ipsec-peering.md)).

Tunnel records (including the active-tunnels view of the
default organization) are managed in the frontend; tunnel
statistics are among the device live reads (see
[Device settings](device-settings.md) for their current
depth). End-to-end tunnel traffic has not been observed yet —
that is the core of the Phase 6 validation list.
