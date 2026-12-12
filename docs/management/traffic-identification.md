# Traffic and application identification

Application identifications are stored resources in the backend
(installed, custom and imported sets) with a per-field editor in
the frontend. Each identification carries destination/source IP
rules, a category, a service class (0–15 in the original's
vocabulary) and an importance (high / medium / low). Policies
classify traffic by these identifications — by application, or
by category / service class / importance — and the multilink
quality model resolves a rule's service class to its requirement
profile.

This is not deep packet inspection. The original tags traffic
through fork-VPP-internal attributes; reflexion closes the loop
inside its own machinery instead:

1. classify traffic by the application's IP rules (upstream VPP
   classify tables/sessions on the VPP planes; an nftables
   classification chain on the kernel-family planes);
2. derive a DSCP mark from service class + importance through
   the QoS traffic map and queue rewrites;
3. let the existing QoS consume the mark (VPP egress marking and
   policers; the kernel HTB's DSCP-keyed classification and
   colour ladder).

Counted, disclosed limits remain: FQDN rules are not expanded
(there is no resolver subsystem); firewall/multilink
`trafficId`/`trafficTags` references are not expanded into
ACL/ABF rules — classification marks for QoS; identifications
with unknown service-class/importance vocabulary are counted per
application; VPP classification is not attached on tunnel
interfaces (inner traffic is classified before encapsulation);
and identification rules are IPv4-only. Live classification
under traffic is Phase 6 validation.
