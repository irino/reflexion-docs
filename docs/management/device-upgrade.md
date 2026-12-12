# Device upgrade

The agent upgrades itself on the backend's instruction. The
host OS is **not** upgraded by this mechanism; that remains an
open item.

The Edge Ansible installs the layout it needs: versioned
binaries under `/usr/local/lib/reflexion-agent/versions/<version>/`,
`current` and `previous` symlinks beside them, and systemd
starting the agent through a launcher copy that upgrades never
replace.

To upgrade devices, post an upgrade schedule carrying the
target version and the edge tarball's SHA-256 from the release's
`SHA256SUMS`:

```sh
curl -X POST "$BACKEND/api/devices/$DEVICE_ID/upgdSched" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"version": "0.2.0", "sha256": "<hex from SHA256SUMS>"}'
```

Add `"date": "2026-12-20T03:00:00Z"` to schedule it; each device
adds up to five minutes of jitter, and a device offline at the
appointed time upgrades when it reconnects. The bulk route
takes the same fields. A schedule with only a date keeps the
historical behaviour: stored, nothing queued.

What happens on the device:

1. The backend queues the original's `upgrade-device-sw` job,
   extended with the checksum. **The checksum arriving over the
   authenticated device channel is the trust anchor**: the agent
   downloads the edge tarball from the release base (the
   project's GitHub Releases by default, overridable) and
   refuses it unless it matches the backend-pinned hash.
2. A target that is not newer than the running version is
   refused unless `"force": true` asks for a deliberate
   downgrade. The staged binary must run and report the target
   version before the `current` symlink swaps atomically.
3. The launcher health-gates the new agent: it must reconnect
   and answer the backend's poll within the health window
   (default 300 s). A crash on startup or a reconnect timeout
   restores `previous` automatically.
4. Every attempt and outcome is recorded in `upgrade.json`,
   shown on the local UI's Home page, and reported to the
   backend.

Fleet order follows the compatibility window: same minor line
freely, one minor apart during a migration (backend first, then
agents), never more. No live device upgrade has run yet; the
first one, and a forced-rollback drill, belong to Phase 6.
