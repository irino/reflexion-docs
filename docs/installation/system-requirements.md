# System requirements

## Edge host

The edge target is **Ubuntu 26.04**. A VM is the validated shape;
baremetal is supported by design through an explicit opt-in and
management-interface protection checks, but no baremetal run has
been validated yet. Sizing follows the original flexiEdge
guidance, which the agent's local System Checker also enforces:

- CPU: 2 cores minimum; 3 or more for QoS workloads. VPP's
  poll-mode drivers busy-poll, so plan a main core, workers and
  management headroom — 4 vCPUs is the practical floor for a VPP
  data-plane VM.
- Memory: 4 GiB minimum, 8 GiB recommended. The default VPP
  hugepage reservation alone is 1024 x 2 MiB = 2 GiB.
- Disk: 16 GiB minimum.
- Network: at least two interfaces (WAN + LAN); three physical
  ports (management, WAN, LAN) is the comfortable baremetal
  shape. DPDK needs PCIe NICs with a poll-mode driver and an
  IOMMU; USB NICs have no DPDK path. In VMs, virtio-net is the
  tested type and DPDK binding uses vfio-pci
  (`dpdk_mode: vm-nic`); the default `no-pci` mode uses
  tap/af_packet/virtio-user.
- Hugepages: the playbook sets 1024 x 2 MiB by default
  (`vpp_nr_hugepages`).

Optional host provisioning: Docker for container applications
(`edge_docker`), PF_RING/ntopng for `monitorntop` (`edge_ntop`;
Secure Boot may require MOK signing for the DKMS module), and
strongSwan for kernel-family IKEv2 (`edge_strongswan`). All are
opt-in and off by default.

## Management host

The backend is a single binary plus its configuration. It needs
either PostgreSQL or nothing at all — the embedded SQLite form
is the default and creates its file on first boot. Measured
SQLite guidance is: comfortable to 250 devices on the measured
host, saturation onset at 500 under mixed operator-read load,
beyond 500 unmeasured and a PostgreSQL migration threshold; see
[Operations](../guides/operations.md). An SMTP server must be
reachable for account-verification mail (a local capture server
such as mailpit is fine for evaluation). The frontend is a static
web bundle served by your own static server, or the desktop build
(which needs the usual WebKit/GTK libraries and is currently
compile-verified in CI rather than packaged).
