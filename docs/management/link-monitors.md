# Link monitors

A link monitor is a reusable organization-level definition —
ICMP or HTTP type, target servers/URLs, timeout, a success-rate
threshold and an attempt count — attached to a WAN interface
through its `monitorInternet` setting. The frontend and API
manage the definitions; the agent receives them as configuration
and converges them through the sync engine like everything else.

On the device, a probing runtime checks each monitored link
once per second, round-robin across its targets, with sliding
success windows and threshold hysteresis. It reports through the
original's own shapes: `wan_monitoring` in the statistics reply
and per-interface `internetAccess` in the device report, which
is what the [connectivity dashboard](dashboards.md) displays
(unknown stays unknown).

Deliberate limits, stated plainly:

- The runtime **observes and reports only**. It never rewrites
  route metrics; failover belongs to multilink and the routing
  protocols, and a second routing writer is not allowed.
- HTTP definitions are carried but not probed; the original's
  WAN monitor likewise reads only the ICMP branch.
- Probes bind no source device, and target lists are IPv4.

The fork this is compatible with never built the bridge that
turns a management definition into a device job — its own
frontend admits the feature has no effect on a real device.
reflexion completes the device side. Probing a real WAN is
Phase 6 validation.
