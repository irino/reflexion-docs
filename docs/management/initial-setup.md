# Initial setup

Getting one device from bare host to managed:

1. **Install the edge** with the Edge Ansible
   ([guide](../guides/baremetal-vm.md)). The agent units are
   enabled, but registration is an operator step, not part of
   the playbook. Baremetal is an explicit opt-in
   (`edge_target: baremetal`) and is not yet validated on real
   hardware.
2. **Run the System Checker** in the local UI
   ([flexiEdge UI](../flexiedge-ui/overview.md)) and fix what
   fails — most often hugepages, NIC count, or backend
   reachability. Safe lines offer a confirmed Fix action.
3. **Configure interfaces** in the local UI if the host needs a
   static address before it can reach the management side.
4. **Register**: in the local UI's Settings page (or
   `reflexion-agent register --server <url> --token <token>`)
   enter the organization registration token created in the
   frontend. The agent reports the host's real kernel-visible
   interface inventory, each entry carrying the `devId` derived
   from its sysfs path; entries the backend does not accept
   (PCI / USB / VLAN forms are valid) are filtered server-side.
   The issued identity is persisted in the state directory
   (`identity.json`, mode 0600).
5. **Approve the device** in the frontend's device list. Only
   registered *and approved* devices are accepted on the
   channel.
6. **Start the agent** (the systemd unit, which runs it through
   the launcher with the real target). It holds the WebSocket
   channel open, reconnecting with exponential backoff (1 s
   doubling to 60 s), applies pushed configuration and answers
   statistics polls.

LTE/WiFi interfaces are kernel-owned by decision: the agent
carries no modem tooling (no ModemManager/QMI/AT, no SIM/APN
control), and `add-lte` is answered with that policy. A
NetworkManager channel is permitted as a future candidate when a
concrete bring-up need appears.
