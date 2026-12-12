# Network healing

The original's "AI Based Network Healing" is, in its shipped
code, management-backend threshold automation — STUN
public-address churn suppression, pending tunnels and a
drift-reconciliation loop — with no learning anywhere.
reflexion does not replicate that mechanism: it has no STUN
subsystem and no pending-tunnel state, and drift reconciliation
is inherent in the sync engine's continuous convergence.

What reflexion implements instead is an **opt-in, policy-driven
agent-side counterpart**:

- **Signals**: measured tunnel quality (loss/RTT/jitter from the
  multilink monitor) and link-monitor state. Stale or absent
  quality is reported as `no-signal`, never as healthy.
- **Actions**: `report` records the event only; `restart-tunnel`
  re-establishes a tunnel by re-converging the applied
  configuration without and then with that tunnel, through the
  sync engine — healing is a trigger, never a second writer.
  Link targets may only report; there is no safe executor for a
  monitored link.
- **Guardrails**: a trigger must hold for several consecutive
  evaluations, actions cool down (default 900 s), and after a
  bounded number of attempts (default 3) the policy stands down
  until the target is seen healthy again.
- **Audit**: every trigger, action and outcome is recorded on
  the device and surfaced in statistics and
  `show --healing status`. Healing state does not appear in the
  connectivity dashboard because the backend's statistics
  transform does not retain it.

Policies arrive as configuration and converge like everything
else. Remediation on real tunnels is Phase 6 validation; the
decision loop and re-convergence mechanics are test-verified.
