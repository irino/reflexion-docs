# Getting and installing reflexion

reflexion is pre-release and no release has been tagged yet, so
today the route is building from source. The distribution
machinery is in place: a `vX.Y.Z` tag publishes two tarballs plus
`SHA256SUMS` to GitHub Releases, with build-provenance
attestations.

- `reflexion-management-<version>-x86_64-unknown-linux-gnu.tar.gz`
  — `bin/reflexion-backend` plus the static `frontend/` bundle.
- `reflexion-edge-<version>-x86_64-unknown-linux-gnu.tar.gz`
  — `bin/reflexion-agent` plus the reflexion VPP plugins
  (multilink, LAN NAT) under `vpp-plugins/` with a
  `manifest.json` naming the pinned VPP build they were
  compiled against; CI builds them against the pinned VPP
  packages, and a tarball built without them declares the
  omission in the manifest instead of hiding it. The rest of
  the edge stack comes from the Edge Ansible, which checks
  the manifest against the installed VPP pin before deploying
  the plugins and verifies they load.

Verify a download before unpacking:

```sh
sha256sum -c SHA256SUMS
tar xzf reflexion-management-<version>-x86_64-unknown-linux-gnu.tar.gz
reflexion-management-<version>/bin/reflexion-backend --version
```

The binaries need glibc 2.39 or newer. The tarballs feed the same
manual and Ansible routes below; they change where binaries come
from, not how they are configured.

## Source / Ansible routes

- **Backend**: `cargo build --release` in `backend/`, or the
  management Ansible in `ansible/management/`, which installs the
  binary as a systemd service under a dedicated user, renders a
  mode-0600 environment file, refuses placeholder secrets, and
  can place the TLS pair and a frontend dist. The backend creates
  its schema on first start and can terminate TLS itself.
- **Frontend**: build with the Dioxus CLI 0.7
  (`dx serve --platform web`, or the desktop build with
  `--features desktop`), or host the release tarball's static
  bundle. Prerequisites for building: a stable Rust toolchain and
  the `wasm32-unknown-unknown` target. The backend does not serve
  the frontend; add the static server's origin to the backend's
  CORS whitelist.
- **Edge**: build the agent in `edge/agent/` or take it from the
  edge tarball, then run the Edge Ansible against Ubuntu 26.04;
  see the [installation guide](../guides/baremetal-vm.md).
  Pinned third-party versions (VPP, FRR, zebra-rs, cradle-rs) are
  listed in [Compatibility](../overview/compatibility.md).

The original's ISO/virtual-appliance download flow has no
reflexion equivalent yet; installation media and appliance
images remain an open item, not a documented procedure.
