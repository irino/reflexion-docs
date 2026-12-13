# Advanced troubleshooting

The edge is Ubuntu + VPP + a routing daemon, and the standard
tools apply — with the caveat that several of these checks
exercise the live data plane, whose end-to-end validation is
still Phase 6:

- **VPP**: `vppctl show interface`, `show ip fib`, `show
  hardware` inspect the data plane; packet capture is VPP's
  own (`pcap dispatch trace`), since tcpdump does not see
  DPDK-bound traffic. Routes should appear in VPP's FIB via
  linux-cp's mirroring of the kernel FIB — if a route is in
  the daemon but not in the kernel FIB, the problem is above
  VPP; if it is in the kernel FIB but not in VPP's, it is the
  linux-cp mirroring.
- **Routing daemon**: `vtysh -c "show running-config"` (FRR)
  or `vtyctl vtysh` (zebra-rs). Generated FRR text can be
  syntax-checked without a daemon with `vtysh -C`. Do not
  hand-edit daemon configuration as a fix: the agent's sync
  engine owns it and will converge it back.
- **Netplan**: two owners exist — your installer file, and
  the local UI's `/etc/netplan/60-reflexion-ui.yaml`. The
  Edge Ansible does not manage netplan.
- **Tunnels**: the UDP test for tunnel connectivity and the
  loopback addressing rules live with the
  [tunnels page](../management/tunnels.md); IPsec/IKEv2 on the
  kernel-family planes is strongSwan (`swanctl --list-sas`),
  on the VPP planes the VPP ikev2 plugin — check which form the
  selected plane renders before debugging (see
  [IPsec peering](../management/ipsec-peering.md)). VPP packet
  traces and zebra-rs BGP status are implemented device reads
  (bounded trace capture, off unless requested); their live
  re-test is Phase 6 work, so keep the host tools above as the
  cross-check.
- **Plane switching**: re-running the Edge Ansible with a
  different data/control plane converges exclusivity — the
  previously installed VPP (or the other routing daemon) is
  stopped and disabled, so linux-cp and cradle-tee never
  program the edge at the same time. On VPP + zebra-rs, an
  apply warning naming `encap seg6` prefixes means linux-cp
  cannot convert those SRv6 routes into VPP; use the cradle
  plane for SRv6.
