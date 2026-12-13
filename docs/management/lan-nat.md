# LAN NAT

LAN NAT policies (1:1 mappings and port forwards) are stored
per organization and translated with the rest of the device
configuration:

- **VPP planes**: 1:1 mappings run in reflexion's own
  `vpp-plugin-lannat`, which reproduces the original semantics
  with an internal (source, destination) prefix-pair table —
  the upstream ACL plugin has no `user_value` field to reuse.
  Port forwards use NAT44 static mappings; NAT-enabled WAN
  interfaces get the NAT44 feature and their addresses enter
  the NAT pool. The plugin ships in the edge release tarball
  (with a VPP-version manifest) and is deployed by the Edge
  Ansible with load verification; if a configuration needs a
  plugin the running VPP does not have, the agent fails the
  apply cleanly in pre-flight, naming the missing plugin,
  instead of stopping part-way. Configurations that use no
  plugin features never touch plugin APIs.
- **Kernel-family planes**: the NAT chains of the managed
  nftables table (`ip reflexion`) — prerouting/postrouting for
  1:1 mappings, DNAT plus a forward allowance for port forwards.

The frontend presents LAN NAT policies with the device
configuration flow (see
[Device configuration](device-configuration.md)). Live
forwarding of NATed traffic is part of the Phase 6
real-traffic validation.
