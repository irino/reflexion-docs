# LAN NAT

LAN NAT policies (1:1 mappings and port forwards) are stored
per organization and translated with the rest of the device
configuration:

- **VPP planes**: 1:1 mappings run in reflexion's own
  `vpp-plugin-lannat`, which reproduces the original semantics
  with an internal (source, destination) prefix-pair table —
  the upstream ACL plugin has no `user_value` field to reuse.
  Port forwards use NAT44 static mappings. The plugin builds
  and loads on both pinned VPP trees.
- **Kernel-family planes**: the NAT chains of the managed
  nftables table (`ip reflexion`) — prerouting/postrouting for
  1:1 mappings, DNAT plus a forward allowance for port forwards.

The frontend presents LAN NAT policies with the device
configuration flow (see
[Device configuration](device-configuration.md)). Live
forwarding of NATed traffic is part of the Phase 6
real-traffic validation.
