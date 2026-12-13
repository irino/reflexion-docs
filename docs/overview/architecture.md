# Architecture

reflexion keeps the original three-part shape and replaces the
implementations:

| Part | reflexion component | Notes |
|---|---|---|
| Management service | `reflexion-backend` (Rust, axum) | Northbound REST API per the golden master (155 operations, 100 paths); device registration and the WebSocket device channel; PostgreSQL + JSONB or embedded SQLite |
| Management UI | Dioxus frontend | One codebase for the web build and the desktop (WebView) build; built first, against the original Node backends, as the compatibility reference client |
| Edge agent | `reflexion-agent` (Rust, single binary) | Registration, channel loop, translator, sync engine, local web UI, fwagent-compatible CLI |
| Routing control plane | FRR 10.5 **or** zebra-rs 26.12.1 (selectable) | FRR is configured as vtysh text; zebra-rs as YANG-shaped YAML applied with `vtyctl apply` |
| Data plane | VPP 27.02 (DPDK, AF_XDP, or hybrid DPDK-LAN/af-packet-WAN), Linux kernel, or cradle-rs 1.1.10 (selectable) | Routes are programmed on the routing daemon and reach VPP through the kernel FIB and linux-cp; the agent never writes routes into VPP directly |

## Contracts that define the system

- **Northbound API.** One OpenAPI document, the *golden master*,
  derived from the reference fork's API and corrected item by
  item against measured behaviour of both original backends.
  Login is `POST /api/users/login`; the JWT travels in the
  `Refresh-JWT` response header; an `APIKEY` header alone does
  not authenticate.
- **Device protocol.** Registration is
  `POST /api/connect/register` with the organization token. The
  channel is a plain WebSocket to
  `wss://<broker>/<machineId>?token=<deviceToken>` with an
  `Origin` header set to the broker's own origin. Frames are
  JSON envelopes; success is the integer `ok: 1`. Agent
  responses are zlib-compressed and base64-encoded
  (`compressed: 1`), split into `chunk`/`lastChunk` frames past
  8192 characters — the original agent's format, one-way.
- **Sync model.** Configuration travels as request sets (verb
  arrays such as `add-interface`, `add-tunnel`). The agent's
  translator turns a set into a deterministic *EdgePlan*; the
  sync engine diffs desired vs applied state (smart sync),
  escalates to full sync when needed, and rolls back a failed
  delta by re-applying the previous plan. An unknown verb fails
  the whole translation rather than applying half a set.
- **Multilink.** Path selection is implemented as an open Rust
  VPP plugin (`reflexion-fwabf`) plus a VPP-independent decision
  engine shared with the kernel plane's route-level steering
  and the cradle plane's zebra-rs static-route steering.
  Quality selection is threshold eligibility against ITU-T
  G.1010-derived profiles — documented numbers instead of the
  original's unpublished formula — with ICMP/ICMPv6 probing,
  IPv6 support and per-policy overrides as reflexion extensions.
- **Single applier.** The sync engine is the only configuration
  writer. The local `configure` tree, connection-recovery
  watchdog, network healing and kernel multilink steering are
  generators/triggers that converge through it; applications
  are the one job-driven lifecycle beside it, as in the
  original. Link monitors observe and report only.
- **Upgrade.** Agent self-upgrade is backend-directed with a
  checksum pinned through the authenticated channel and a
  launcher that rolls back a new binary that crashes or cannot
  reconnect. Host-OS upgrade does not exist yet.
