# Coverage — flexiWAN 6.5.1 documentation vs reflexion documentation

Compiled 2026-12-05; refreshed 2026-12-12 against the main repository at patch #81; refreshed again 2026-12-13 against patch #100 (Phase 6 tranche 1 passed zero sub-entries; patches 84-100 fix its findings in code, re-validation pending); refreshed 2026-12-14 against patch #105 (ED-18a hybrid plane implemented in patches 101-105, live legs pending). This file is **not** part of the published site.

The site is bilingual: the English pages under `docs/` are the
source of truth for this coverage table, and `docs-ja/` carries a
page-for-page Japanese translation published under `/ja/`
(second MkDocs config `mkdocs.ja.yml`). Coverage statuses below
apply to both languages; a page counts as documented only when
both trees carry it.

Method and honesty notes:

- The walk enumerated the flexiWAN documentation navigation for
  version 6.5.1 in order (65 rows). The archived snapshot root the
  walk started from could not be fetched directly in this run, so
  the navigation was reconstructed from the live site's
  search-indexed 6.5.1 copies (the 6.5.1 home page's toctree gives
  Management and Guides in definitive order; other sections'
  internal order is verified, their relative top-level position is
  inferred from older versions). Rows whose 6.5.1 existence could
  not be verified are marked in the table (rows 6, 40, 41, 51, 52).
- No flexiWAN prose was copied. The flexiWAN pages are the
  outline/coverage reference only; every reflexion page is written
  from the implementation (repository code and docs; the refreshes
  re-checked every row against the main repository).
- Statuses: `documented` = a reflexion page covers the topic for
  what reflexion implements; `partial` = a page exists but part of
  the topic is unimplemented or unvalidated (the gap is named);
  `gap-recorded` = no reflexion page — the gap is an entry in the
  main project's open-items register (`docs/open-items.md` there);
  `excluded-cloud-guide` = per-cloud deployment guide, excluded by
  the project owner's decision.
- No Microsoft Azure deployment guide exists in the flexiWAN
  6.5.1 navigation (verified by search); nothing was excluded for
  Azure because there was nothing to exclude.

| # | Section | flexiWAN page | flexiWAN path | Status | reflexion page / open item |
|---|---|---|---|---|---|
| 1 | Home | Welcome to flexiWAN Documentation | /index.html | documented | docs/index.md |
| 2 | Overview | About flexiWAN | /overview/about.html | documented | docs/index.md |
| 3 | Overview | Getting Started | /6.4.1/overview/getting-started.html | documented | docs/overview/getting-started.md |
| 4 | Overview | Quick start guide | path unknown (older: /4.2.2/overview/quick-start.html) | documented | docs/overview/quick-start.md |
| 5 | Overview | How flexiWAN works / Architecture | /6.5.1/overview/architecture.html | documented | docs/overview/architecture.md |
| 6 | Overview | flexiWAN Release 6.5.1 | path unknown — not verified to exist | partial | docs/overview/compatibility.md + docs/installation/getting-and-installing.md (versioning and release machinery documented; no release tagged yet) |
| 7 | Overview | Features Overview and Roadmap | /overview/feature-desc.html | partial | docs/overview/features.md (implemented features only; no roadmap published) |
| 8 | Overview | Compatibility Matrix | /overview/compatibility-matrix.html | documented | docs/overview/compatibility.md |
| 9 | Overview | Vulnerability reporting | /overview/security.html | documented | docs/overview/security.md (private GitHub Security Advisories) |
| 10 | Overview | Open Source (components) | path unknown | documented | docs/overview/open-source.md |
| 11 | Installation | System Requirements | /installation/system-requirements.html | documented | docs/installation/system-requirements.md |
| 12 | Installation | Supported platforms | /6.4.1/installation/platforms.html | partial | docs/installation/platforms.md (VM validated; baremetal by design, validation pending OP-08; no appliances/images OP-07) |
| 13 | Installation | Getting & Installing flexiWAN | path unknown for 6.5.1 | partial | docs/installation/getting-and-installing.md (release tarballs incl. VPP plugins built in CI against the pinned VPP + source/Ansible; no tagged release or ISO yet, OP-07) |
| 14 | Installation | Installing flexiWAN (ISO installer) | /6.4.1/installation/installing.html | gap-recorded | open item OP-07 (no ISO installer) |
| 15 | flexiEdge UI | flexiEdge UI (Overview) | /6.2.1/flexiEdgeUI/overview.html | documented | docs/flexiedge-ui/overview.md |
| 16 | Management | flexiManage Login | path unknown | documented | docs/management/login.md |
| 17 | Management | Account and Users Management | /management/users.html | documented | docs/management/users.md |
| 18 | Management | Accounts | /management/accounts.html | documented | docs/management/accounts.md |
| 19 | Management | Initial Setup | /management/device-setup.html | partial | docs/management/initial-setup.md (real interface inventory merged on connect/apply, NetworkManager LTE/WiFi channel; live traffic/hardware Phase 6) |
| 20 | Management | Device Configuration | /management/device-config/index.html | partial | docs/management/device-configuration.md (apply generates the full request set; physical applier implemented; forwarding validation Phase 6, tranche 1 zero passes) |
| 21 | Management | Device Configuration > Device settings | /management/device-config/device-settings.html | partial | docs/management/device-settings.md (per-field editors; VPP traces / zebra-rs BGP reads implemented, live re-test AG-09) |
| 22 | Management | Device Actions | /management/device-management.html | partial | docs/management/device-actions.md |
| 23 | Management | Routing | /6.5.1/management/routing.html | partial | docs/management/routing.md (live apply/readback pending, ED-02/ED-04/ED-14) |
| 24 | Management | Tunnels | /management/tunnels.html | partial | docs/management/tunnels.md (creation via apply method tunnels incl. peer+PSK; strongSwan kernel-family IKEv2; real tunnel statistics; traffic unverified, ED-02) |
| 25 | Management | Traffic & Application Identifications | path unknown | partial | docs/management/traffic-identification.md (classify/mark/QoS loop implemented; FQDN and trafficId expansion counted; live traffic Phase 6) |
| 26 | Management | Firewall | /management/firewall.html | partial | docs/management/firewall.md (per-field editor; live forwarding Phase 6) |
| 27 | Management | LAN NAT | /management/lan-nat.html | partial | docs/management/lan-nat.md (live forwarding ED-02) |
| 28 | Management | Link Monitors | path unknown | partial | docs/management/link-monitors.md (ICMP runtime + reporting; HTTP carried not probed; live WAN Phase 6) |
| 29 | Management | Edge Loopback | /6.5.1/management/edge-loopback.html | partial | docs/management/edge-loopback.md (all planes + OSPF advertisement; live reachability Phase 6) |
| 30 | Management | Path Labels | /management/path-labels.html | documented | docs/management/path-labels.md |
| 31 | Management | Path Selection Policy | /management/path-selection-policy.html | partial | docs/management/path-selection.md (ICMP quality feeder, kernel steering, cradle zebra-rs static-route steering, IPv6 + per-policy overrides; live traffic ML-01/ED-08) |
| 32 | Management | Quality of Service | /management/qos.html | partial | docs/management/qos.md (tc HTB kernel/cradle; VPP outbound scheduling disclosed not applied, ED-18a hybrid af-packet plane implemented, live legs a.3-a.5 Phase 6) |
| 33 | Management | IPsec Peering | path unknown | partial | docs/management/ipsec-peering.md (strongSwan kernel-family; VPP residual limits; live negotiation Phase 6) |
| 34 | Management | AI Based Network Healing | path unknown | partial | docs/management/network-healing.md (opt-in agent-side counterpart, not the original backend automation; live remediation Phase 6) |
| 35 | Management | High Availability | path unknown | partial | docs/management/high-availability.md (model+translation only; no live failover, ED-02) |
| 36 | Management | Notifications | path unknown | documented | docs/management/notifications.md |
| 37 | Management | Billing System | path unknown | partial | docs/management/billing.md (document storage only; no payment system) |
| 38 | Management | Dashboards | path unknown | documented | docs/management/dashboards.md (connectivity with healing column, coordinate-plot world map, traffic PPS/BPS + tunnel charts from real counters) |
| 39 | Management | Device Upgrade | path unknown | partial | docs/management/device-upgrade.md (agent self-upgrade implemented; host-OS upgrade absent and first live run pending, OP-09) |
| 40 | Management (older) | DHCP Server | path unknown — absent from 6.5.1 nav (merged) | partial | covered inside docs/management/device-configuration.md (DHCP is part of the device configuration flow) |
| 41 | Management (older) | Device Management (single page, pre-split) | /management/device-management.html | documented | superseded in 6.5.1 by rows 19-22 and their reflexion pages |
| 42 | Guides | Baremetal / VM installation | /guides/vm-bm-installation.html | partial | docs/guides/baremetal-vm.md (VM validated; baremetal opt-in checks + guide, validation pending OP-08) |
| 43 | Guides | AWS EC2 Installation | /guides/aws-installation.html | excluded-cloud-guide | — |
| 44 | Guides | Google Cloud Platform | /guides/gcp.html | excluded-cloud-guide | — |
| 45 | Guides | Hetzner Cloud | /guides/hetzner.html | excluded-cloud-guide | — |
| 46 | Guides | Oracle Cloud Infrastructure | /guides/oracle.html | excluded-cloud-guide | — |
| 47 | Guides | DigitalOcean | /guides/digitalocean.html | excluded-cloud-guide | — |
| 48 | Guides | Enabling multi-core | /guides/multicore.html | partial | docs/guides/multicore.md (host-level only; no management hardware flow) |
| 49 | Guides | Manual Installation | path unknown | partial | docs/guides/manual-installation.md (manual + management/edge Ansible; management Ansible first live run pending) |
| 50 | Guides | Installing Ubuntu | path unknown | partial | docs/guides/installing-ubuntu.md (checklist, not a full OS guide) |
| 51 | Guides (older) | VMware ESXi | /guides/vmware-esxi.html | gap-recorded | not in the 6.5.1 Guides list; no reflexion page (VM route is hypervisor-neutral, OP-08) |
| 52 | Guides (older) | Virtualization | /6.1.1/guides/virtualization.html | gap-recorded | not in the 6.5.1 Guides list; no reflexion page (OP-08) |
| 53 | Use Cases | Use Cases overview | /6.5.1/usecases/overview.html | partial | docs/usecases/overview.md (capability map; no use case validated end to end, ED-02) |
| 54 | Use Cases | Connectivity | /6.5.1/usecases/connectivity.html | partial | docs/usecases/connectivity.md |
| 55 | Applications | flexiWAN App Store | /applications/store.html | partial | docs/applications/app-store.md (catalogue/purchase + edge lifecycle; real Docker/ntopng startup Phase 6) |
| 56 | Applications | Remote Worker VPN | /applications/remoteworkervpn.html | partial | docs/applications/remote-worker-vpn.md (container form implemented; default image and real Docker start unverified) |
| 57 | API | North Bound API | /api/nbapi.html | documented | docs/api/northbound.md |
| 58 | Troubleshoot | Overview | /troubleshoot/overview.html | documented | docs/troubleshoot/overview.md |
| 59 | Troubleshoot | Advanced | /troubleshoot/advanced.html | partial | docs/troubleshoot/advanced.md (live data-plane validation pending, ED-02) |
| 60 | Troubleshoot | flexiWAN Agent (agent service) | /troubleshoot/agent-service.html | documented | docs/troubleshoot/agent-service.md |
| 61 | Troubleshoot | Configuration and Logs | /troubleshoot/device-logs.html | partial | docs/troubleshoot/configuration-and-logs.md (live reads implemented incl. VPP traces / zebra-rs BGP; live re-test AG-09) |
| 62 | Troubleshoot | Connection Recovery | /6.5.1/troubleshoot/connection-recovery.html | partial | docs/troubleshoot/connection-recovery.md (rollback watchdog implemented; original netplan/autosense/reboot rungs deliberately absent) |
| 63 | Videos | flexiWAN Academy | /videos/academy.html | gap-recorded | no reflexion videos (closed as not planned; no page) |
| 64 | Utility | Search | /search.html | documented | MkDocs Material provides site search |
| 65 | Utility | Index (genindex) | /genindex.html | documented | the site home page (docs/index.md) serves as the index |

Counts after the 2026-12-13 refresh: documented 22, excluded-cloud-guide 5, gap-recorded 4, partial 34 (total 65 rows). No row changed category: implemented-but-unvalidated topics stay partial until Phase 6 re-validation passes.
