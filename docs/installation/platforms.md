# Supported platforms

Supported today, in the sense of "the install tooling targets
and checks for it":

- **Edge**: Ubuntu 26.04. The reference Phase 6 rig is a
  VirtualBox VM with a NAT management interface (kept on the
  kernel, reached over Tailscale SSH), a bridged WAN interface
  and an internal-network LAN interface, all virtio-net.
  Baremetal uses the same Ubuntu 26.04 + Ansible route with
  `edge_target: baremetal`, designated management/WAN/LAN
  interfaces and pre-install refusal checks; it is supported by
  design, with validation pending the first real host.
- **Management**: Linux hosts that run the backend binary and,
  optionally, PostgreSQL; the frontend runs in a browser or as a
  desktop build on Linux. Release tarballs target
  `x86_64-unknown-linux-gnu` with a glibc 2.39 floor once a
  release is tagged.
- **Data planes**: VPP+DPDK (default), VPP+AF_XDP, Linux kernel,
  and cradle-rs (which requires zebra-rs). Control planes are FRR
  or zebra-rs. See [Compatibility](../overview/compatibility.md)
  for the combination matrix and asymmetries.

Not provided: pre-built virtual appliances, an ISO installer,
partner hardware images, and cloud images. Cloud deployment
guides are out of scope for this documentation set. A mobile
frontend target is deferred.
