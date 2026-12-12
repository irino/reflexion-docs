# Open source components and licensing

reflexion is not under a single license; each component follows
its provenance, preferring permissive licensing where
defensible:

| Component | License |
|---|---|
| backend, frontend, api-client, Ansible, documentation | Apache-2.0 |
| edge agent, ml-core, VPP plugins | AGPL-3.0-or-later |
| vendored `vpp-plugin` / `vpp-plugin-api-gen` crates | Apache-2.0 (upstream), with small documented local patches |
| reference material in the main repository | original licenses retained (AGPL-3.0 for flexiWAN-derived material); not part of the reflexion work |

Upstream facts that shape this: flexiWAN itself is AGPL-3.0;
zebra-rs is AGPL and FRR is GPL, but reflexion contains none of
their code — the agent only generates configuration those
daemons consume, which is not derivation. VPP is Apache-2.0.

The licensing judgement is recorded as decided in the main
repository's `LICENSING.md`: code re-created in Rust against the
API contract without referencing or copying the original source
remains Apache-2.0 where the table above says so. Reference
material retains its original licences and is labelled by
provenance.
