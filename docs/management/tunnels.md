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

Tunnels are created the original's way — there is no
`POST /api/tunnels` in the original either; creation is an
apply with `method: "tunnels"`, covering site-to-site
full-mesh and hub-and-spoke (with path-label matching) and
peers. Peers default to IKEv2 as in the original; peer+PSK
(plain-peer GRE protected by static IPsec) is also generated,
with the /31 addressing, SPIs and keys derived by the
original's formulas, so a plain peer is configured from the
derived values read back after apply. The frontend's tunnels
screen carries a minimal creation form (device to peer, or
between two devices; path-label selection and hub-and-spoke
are API-only). There is no tunnel update endpoint, as in the
original: delete and re-create.

Tunnel statistics are real counters now: the agent reads VPP
interface counters or kernel sysfs statistics per plane and
reports period deltas, the backend preserves tunnel status
and healing state through its statistics conversion, and the
dashboards show them (see [Dashboards](dashboards.md)).
End-to-end tunnel traffic has still not been observed — the
first Phase 6 tranche passed zero sub-entries and
re-validation is pending.
