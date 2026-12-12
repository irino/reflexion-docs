# Connectivity

The connectivity patterns are compositions of three
implemented pieces:

- **Tunnels** ([page](../management/tunnels.md)) between
  edges, in hub-and-spoke, mesh or custom topologies as the
  backend's tunnel records describe them, including the
  NAT-traversal shapes of the original's recipe.
- **Path labels** ([page](../management/path-labels.md)) on
  tunnels and DIA interfaces.
- **Path selection** ([page](../management/path-selection.md))
  to steer classes of traffic over labelled paths — for
  example, routing branch traffic via the main site by
  labelling the hub tunnel and writing a priority policy for
  it.

The honest status line for all of them: configuration,
translation, sync, applier mechanics and control-plane
verification have been exercised, and an agent has registered
and applied configuration on the maintainer's VM; packet-level
behaviour (tunnel traffic, failover timing, steering under
load) has not been observed. That is the Phase 6 programme,
for which a validation runbook now exists in the main
repository. The open-items register carries the full list.
