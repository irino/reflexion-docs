# Manual installation

Installing the pieces by hand, without the playbooks. Release
tarballs (once a release is tagged) and source builds feed the
same routes; see
[Getting and installing](../installation/getting-and-installing.md).

## Management side

1. Build: `cargo build --release` in `backend/`, or unpack the
   management tarball.
2. Configure by environment (or a `REFLEXION_CONFIG` JSON
   overlay with the Node-style key names): `DATABASE_URL`
   (PostgreSQL URL, or the default embedded SQLite), the mailer
   settings (`MAILER_PROVIDER`, `MAILER_HOST`, `MAILER_PORT`,
   ...) so verification mail flows, and optionally the TLS pair
   (`HTTPS_CERT` / `HTTPS_CERT_KEY`). For token secrets, set real
   `USER_SECRET_KEY` / `DEVICE_SECRET_KEY` values or leave them
   unset for first-boot generation; explicitly configuring the
   development placeholders refuses startup. See
   [Operations](operations.md).
3. Run the binary; it creates its schema (and the SQLite file,
   when missing) and listens on `httpPort` (default 3000). With
   a TLS pair configured it also serves HTTPS on `httpsPort`
   (default 3443) and redirects HTTP to it by default.
4. Serve the frontend bundle with your own static server (or
   build/serve it with the Dioxus CLI), add that origin to the
   backend's `CORS_WHITELIST`, and point the login screen at the
   backend URL. The backend does not serve the frontend itself.

The repeatable route is the management Ansible
(`ansible/management/`): systemd service under a dedicated user,
mode-0600 environment file, placeholder-secret refusal, optional
TLS pair and frontend dist placement. Its first live run is
still outstanding.

## Edge side

The Edge Ansible is the manual route's checklist as code.
What it does, in order: plane-exclusivity convergence (a
previously installed VPP or the other routing daemon is
stopped and disabled); target checks (baremetal mode);
installs the pinned VPP from the FD.io repository (keyring file
+ `signed-by`, apt pin + hold) with hugepages and the rendered
`startup.conf` (plus a `.baseline` copy), deploys the
reflexion VPP plugins from the edge tarball after a manifest
version check, and installs the persistent vfio-pci bind unit
for DPDK; installs FRR from the Ubuntu archive *or* zebra-rs
(+ cradle-rs) from the zebra-rs apt repository, pinned;
optionally provisions Docker, PF_RING/ntopng, strongSwan or
NetworkManager; installs the versioned agent layout and
launcher used by self-upgrade; installs the `reflexion-agent`
and `reflexion-agent-ui` units and `fwkill` to
`/usr/local/sbin`.
Doing the same by hand is possible — the playbook under
`ansible/edge/` is the exact record — and `teardown.yml`
reverses it, including unbinding vfio-pci NICs.
