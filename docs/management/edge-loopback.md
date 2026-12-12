# Edge Loopback

An Edge Loopback is a per-device stable local address,
independent of the LAN subnets and always up, so the device
itself stays reachable from other edges when its LAN interface
is down. The device detail screen has an **Edge loopbacks**
section: list, add (name + IP) and delete.

On the wire it is an ordinary interface request whose device ID
is `loopback:<n>` (at most ten, indices 0–9). Rendering by
plane:

- **VPP planes**: a VPP loopback interface in the reserved
  instance range, addressed and mirrored to Linux through
  linux-cp.
- **Kernel-family planes**: a dummy device of the same name,
  created and addressed with host `ip` commands.

A bare IP becomes a host prefix (/32, or /128 for IPv6). When
the loopback's routing names OSPF, the address is advertised
the original's way — a `network` statement in FRR's
`router ospf` block, or the per-interface area entry in
zebra-rs. Removal is symmetric on every plane.

The reference fork carries the management shape but not the
bridge that delivers it to a device; reflexion implements the
whole path. Live OSPF advertisement and inter-edge
reachability are Phase 6 validation.
