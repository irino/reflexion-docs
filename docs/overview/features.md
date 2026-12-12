# Feature overview

Implemented today:

- **Management**: accounts, organizations, members and roles,
  registration tokens and API access tokens, device inventory
  with approval, configuration apply with version tracking,
  notifications, and the full golden-master resource surface
  (policies, tunnels, labels, peers, VRRP, jobs, app store
  documents, invoices).
- **Frontend**: modelled screens for devices, organizations,
  tokens, members, tunnels, path labels, accounts and
  notifications; per-field editors for path-selection, QoS and
  firewall policies, IPsec peers, application identifications,
  VRRP groups and the other loosely typed collections; and the
  connectivity, world-map and traffic dashboards. Fields an
  editor does not model are preserved verbatim on save, free-form
  subtrees are edited as JSON inside the form, and collections
  without a write endpoint are read-only detail.
- **Edge agent**: real interface discovery at registration,
  channel, translator, sync engine and generic physical applier;
  interfaces, tunnels including IKEv2, OSPF/BGP/filters, firewall,
  LAN NAT, QoS, multilink, DHCP, VRRP, switches and VXLAN; four
  data planes and two control planes; response compression; a
  local web UI with login and optional HTTPS; an
  fwagent-compatible CLI including `configure`, `show`, `dump`,
  `reset`, `simulate` and `fwkill`; connection-recovery rollback;
  and backend-directed self-upgrade with automatic rollback.
- **Traffic features**: application identification closes a
  classify -> DSCP-mark -> QoS loop inside reflexion's own
  machinery; link monitors probe WAN reachability and report
  internet access; Edge Loopback provides a stable per-device
  address; opt-in network healing can report or restart a tunnel
  under sustained bad quality/link signals.
- **Multilink**: fwabf-compatible VPP plugin, ICMP quality
  monitoring, priority / load-balancing / link-quality groups,
  SLA-threshold eligibility with hysteresis and best-effort
  fallback, kernel-plane route-level steering, IPv6 multilink
  and per-policy quality-requirement overrides. IPv6 multilink
  and the overrides are reflexion extensions beyond the original.
  Cradle has no multilink steering form.
- **Applications**: the app-store surface plus an edge lifecycle.
  `monitorntop` is host-resident (host packages are provisioned
  by an opt-in Ansible role; the agent manages service, config
  and tap/SPAN wiring), while `remotevpn` and general add-ons run
  as Docker containers managed by the agent.
- **Operations**: fail-closed token secrets with first-boot
  generation and previous-key rotation; measured SQLite
  standalone limits with online backup/restore procedures;
  release tarballs with checksums and provenance attestations
  once a release is tagged.

Known limits are stated rather than hidden: no tagged release or
ISO/virtual-appliance image yet; baremetal and host-OS upgrade
are not validated/implemented respectively; mobile frontend is
deferred; VPP packet traces and zebra-rs BGP live reads remain;
and real-traffic data-plane validation (Phase 6) gates any
production claim for forwarding.
