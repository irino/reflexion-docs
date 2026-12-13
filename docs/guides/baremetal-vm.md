# Baremetal / VM installation

The Edge Ansible (`ansible/edge/` in the main repository)
installs an Ubuntu 26.04 edge. A VM is the validated shape;
baremetal is an explicit opt-in, supported by design and not yet
validated on real hardware.

```sh
cargo build --release            # in edge/agent/, or take the
                                 # agent from the edge tarball
cd ansible/edge
ansible-playbook -i inventory setup.yml
```

The playbook installs, in boot order, VPP (for the VPP data
planes), the routing control plane, the versioned agent layout
with its launcher, and the agent units. Two variables choose the
stack: `edge_control_plane` (`frr` default, or `zebrars`) and
`edge_dataplane` (`vpp-dpdk` default, `vpp-af-xdp`,
`vpp-dpdk-afpacket-wan`, `kernel`, `cradle`; cradle requires
zebra-rs). The hybrid `vpp-dpdk-afpacket-wan` plane (ED-18a)
keeps LAN on DPDK and lists every WAN netdev in
`edge_af_packet_wan_interfaces` (kernel-owned, attached to VPP
via af-packet with qdisc bypass disabled, so tc HTB schedules
WAN egress); `edge_af_packet_wan_mtu` sizes both sides of the
hop and `edge_af_packet_wan_offloads` records the offload
choice explicitly (default `"on"`, performance priority — GSO
superpackets then distort HTB accounting; `"off"` for honest
accounting at higher CPU cost). Refusals name the offender: the
management interface listed as WAN, a device both vfio-bound and
listed, an empty WAN list, `dpdk_mode: no-pci`, an unlisted
type-WAN interface, or a listed netdev absent, admin-down or
carrying a global IP address. The plane is implemented but not
yet live-verified. Re-running with a
different plane converges exclusivity: the previously
installed VPP and the other routing daemon are stopped and
disabled. On VPP planes the playbook deploys the reflexion
VPP plugins from the edge tarball after checking their
manifest against the VPP pin, and verifies they load; DPDK
vfio-pci binding is persistent — a bind unit ordered before
VPP rebinds the configured PCI devices at boot (never the
management interface) and VPP fails by name if a configured
device is absent. Opt-in host provisioning covers Docker
(`edge_docker`), PF_RING/ntopng (`edge_ntop`), strongSwan
(`edge_strongswan`) and NetworkManager for LTE/WiFi
(`edge_networkmanager`). Registration is an operator step
([Initial setup](../management/initial-setup.md)); the local UI
unit is enabled and started.

The reference VM layout (from the project's Phase 6 rig):
NIC 1 NAT for management (kept on the kernel; SSH arrives over
Tailscale), NIC 2 bridged as WAN, NIC 3 on an internal network
as LAN, all virtio-net, promiscuous mode allowed on the VPP
interfaces, and 4 vCPUs so VPP's polling does not starve the
management path. Its first live run converged with the pinned
VPP daily and FRR running, and the agent registered and applied
configuration against the backend on the same VM. Real-traffic
verification is still outstanding.

## Baremetal

> **Status:** supported by design, not yet by validation. No
> baremetal run has happened; the first one is part of Phase 6.
> Treat the first host as a validation exercise with console
> access, not as a production install.

Set `edge_target: baremetal` (the default `vm` changes
nothing). Before installing anything, the playbook runs
pre-install checks, above all management-access protection: the
designated management interface (`edge_mgmt_interface`) must
exist, carry a global IPv4 address, not be down, and appear in
no WAN/LAN list, no AF_XDP list and no DPDK PCI list (PCI
devices are resolved through `/sys` to the kernel interface they
currently are). A configuration in which VPP/DPDK would seize
the interface you manage the host through is refused. vfio
noiommu mode is refused on baremetal unless
`edge_baremetal_allow_unsafe_noiommu: true` explicitly accepts
unrestricted device DMA on IOMMU-less hardware. Sizing, a
missing LAN designation, hugepage state and invisible IOMMU
groups produce warnings.

Plan three physical ports where possible: management
(kernel-owned forever, static address, SSH), WAN and LAN.
Record each data-plane port's PCI address (`lspci -D`,
`ethtool -i`); interface designations are kernel names and the
checks cross-verify the two. Install Ubuntu Server 26.04,
configure only the management interface in the installer, enable
OpenSSH, and leave WAN/LAN unconfigured in netplan — the agent
owns their addressing. For headless hosts, set up the serial
console before first boot if the hardware offers one.

```sh
ansible-playbook -i inventory setup.yml \
    -e edge_target=baremetal \
    -e edge_mgmt_interface=eno1 \
    -e '{"edge_wan_interfaces": ["eno2"],
         "edge_lan_interfaces": ["eno3"],
         "vpp_pci_devices": ["0000:03:00.0", "0000:04:00.0"]}' \
    -e dpdk_mode=vm-nic -e vpp_vfio_noiommu=false
```

(`dpdk_mode=vm-nic` is the historical name for binding the
listed PCI NICs to vfio-pci; it is the same mechanism on
baremetal. With AF_XDP or kernel-family planes no PCI binding
happens.)

After the run — and again after a reboot — verify: management
SSH still answers; `systemctl status vpp frr reflexion-agent`
(or `zebra-rs`); hugepages are reserved; `lspci -k` shows
data-plane NICs on `vfio-pci` and the management NIC on its
kernel driver; and the local UI System Checker is green. Only
then register the device.

Recovery: from the serial console or a local keyboard,
`systemctl stop vpp reflexion-agent` stops the data plane,
`fwkill` returns the host to plain netplan, and `teardown.yml`
with the same `vpp_pci_devices` list unbinds NICs from vfio-pci
back to their kernel drivers.

Differences from the original's guide: there is no ISO
installer, no recovery partition, and no `admin/flexiwan`
image account — the host is a stock Ubuntu 26.04 you install
yourself ([Installing Ubuntu](installing-ubuntu.md)).
