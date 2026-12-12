# Enabling multi-core

VPP's worker configuration is a host-level setting in
reflexion: the Edge Ansible renders the VPP startup
configuration, and `vpp_main_core` / `vpp_workers` in
`ansible/edge/group_vars/all.yml` control core placement
(hugepages via `vpp_nr_hugepages`). The original's preconditions
carry over: more than one vRouter core pays off for tunnel
throughput, wants RSS-capable NICs, and wants 3+ cores — on
small VMs, remember that VPP poll-mode threads busy-poll, so
cores given to VPP are not idle capacity (a 2-vCPU VM can
starve its own management path; see
[System requirements](../installation/system-requirements.md)).

What does not exist: the original's per-device *Hardware
Configuration* flow in the management UI. Hardware settings
are stored device documents in reflexion, but no management
action reconfigures a running edge's cores; changing workers
is a playbook re-run plus a re-sync.
