# Quick start

The shortest path from source trees to a registered edge:

```sh
# management side
cd backend && cargo build --release
DATABASE_URL=sqlite://reflexion.db ./target/release/reflexion-backend

# frontend (separate checkout step; see the frontend README)
cd frontend && dx serve --platform web
# log in against http://localhost:3000, create an organization,
# set it as default, create a registration token

# edge side (Ubuntu 26.04 VM)
cd edge/agent && cargo build --release
cd ../../ansible/edge && ansible-playbook -i inventory setup.yml

# on the edge: register, then approve in the frontend
reflexion-agent register --server http://<management>:3000 --token <org token>
systemctl start reflexion-agent
```

The Ansible-installed unit runs the agent through its launcher
with `--target real`, so applied plans drive the selected data
and control planes. Running `reflexion-agent run` by hand defaults
to the file target, which records the converged plan without
programming the host; pass `--target real` only on a host prepared
for the selected planes.

What "working" looks like at each step: the backend answers
`GET /api/version`; the frontend completes register -> verify ->
login; the device appears in the frontend as unapproved, then as
connected once approved and the agent is holding the channel; an
Apply in the frontend raises the device's configuration version
and the agent records the applied configuration in its state
directory.

The honest caveat is validation, not wiring: registration uses
the real interface inventory and the physical applier exists, but
forwarding under real traffic is Phase 6 work. Treat a first
deployment as a validation exercise, especially on baremetal.
