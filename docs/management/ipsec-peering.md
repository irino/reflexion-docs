# IPsec peering

IPsec peers — connections to third-party routers or cloud
gateways, as opposed to edge-to-edge tunnels — are stored
resources in the backend and edited in the frontend through a
per-field editor. Peer connections ride on the tunnel machinery.

IKEv2 forms by data plane:

- **VPP planes**: VPP IKEv2 profiles. Replay checking is always
  on upstream (default window 64); reflexion sets the window to
  512 because the original's 448 is not a power of two. IKE SA
  lifetime has no upstream concept, so it is peer-driven, and
  PFS cannot be initiator-enforced — recorded residual
  limitations. Certificate files are provisioned onto the host
  by the applier as plan file items.
- **Kernel-family planes**: strongSwan, rendered as swanctl
  configuration (opt-in host provisioning, `edge_strongswan`).
  No DPD parameter exists in the management model, so
  strongSwan's default governs; removed connection definitions
  stay in charon until it restarts because swanctl has no
  unload.

Deployment templates and the original's peering
troubleshooting flow have no reflexion-specific equivalent
beyond the [troubleshooting](../troubleshoot/advanced.md)
pages. Live IKE negotiation is Phase 6 validation.
