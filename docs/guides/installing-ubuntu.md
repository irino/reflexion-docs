# Installing Ubuntu

reflexion's edge target is **Ubuntu 26.04 Server**. This page
is a checklist, not a full OS installation guide:

- Install Ubuntu 26.04 Server (minimized is fine; cloud-init
  is not required) on the VM or host.
- Give the machine at least two network interfaces
  (WAN + LAN); three ports (management, WAN, LAN) is the
  comfortable baremetal shape. virtio-net is the tested NIC
  type in VMs; DPDK on baremetal needs PCIe NICs with a
  poll-mode driver and an IOMMU enabled in firmware.
- Size for 4 vCPUs and 8 GiB RAM if a VPP data plane will run
  (see [System requirements](../installation/system-requirements.md)).
- Configure only the management interface in the installer
  (static address recommended) and enable OpenSSH. Leave
  WAN/LAN unconfigured in netplan — the agent owns their
  addressing, and a netplan address on a port DPDK later binds
  is a confusion source.
- Make sure the management interface keeps a working
  kernel-side path (SSH) that does not depend on VPP. For
  headless baremetal, set up the serial console before first
  boot if the hardware offers one.
- Then run the Edge Ansible
  ([Baremetal / VM installation](baremetal-vm.md)), with
  `edge_target: baremetal` and designated interfaces on real
  hardware.

The original's installer image set the initial interface
layout (management `10.0.0.1/30`, LAN `192.168.1.1/24`);
reflexion installs onto a stock Ubuntu, so the layout is
yours to choose — the local UI's Interfaces page can set the
static addresses afterwards.
