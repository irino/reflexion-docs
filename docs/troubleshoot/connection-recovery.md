# Connection recovery

What reflexion does when the management connection drops:

- The channel loop reconnects with exponential backoff
  (1 s, doubling to 60 s) indefinitely; statistics are polled
  by the backend, so a reconnecting device simply resumes.
- A connection-recovery watchdog watches for sustained
  disconnection after a configuration change and rolls back to
  the previous applied configuration through the sync engine,
  with persisted state. It is deliberately one rung: the
  original's further ladder (netplan rewrite, autosense,
  reboot) is not reproduced, and that deviation is recorded.
- `reflexion-agent stop` / `start` give the operator the
  deliberate version of the same thing (see
  [Agent service](agent-service.md)).
- A device whose identity was reset exits its loop; the
  operator re-registers and restarts the service.

The other safety nets are the sync engine's rollback ladder (a
failed delta re-applies the previous plan), the VPP-restart
watchdog (a restarted/empty VPP is re-converged by full sync),
opt-in [network healing](../management/network-healing.md) for
sustained bad tunnel quality, and `fwkill`'s baseline restore.
