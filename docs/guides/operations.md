# Operations

## Token secrets and rotation

`USER_SECRET_KEY` and `DEVICE_SECRET_KEY` sign the user and
device tokens. They resolve at startup, before anything binds,
in this order: environment variable, JSON overlay value,
generated-secrets file, and — only under the explicit
development flag — the placeholder.

- **Provided.** Set real random values. This is the management
  Ansible route: the playbook asserts real values and renders
  them into a mode-0600 environment file, and the backend then
  never touches a secrets file.
- **Generated.** Leave a secret unset (or empty) and the backend
  generates 32 random bytes from the OS RNG on first boot and
  persists it to `reflexion-secrets.json` (mode **0600**) next
  to the SQLite database, or in the working directory for the
  PostgreSQL form. `REFLEXION_SECRETS_FILE` overrides the path.
  Back the file up with the database: losing it means a fresh
  secret is generated and every token signed with the old one
  stops verifying.
- **Refusals.** Explicitly configuring the public placeholder
  `CHANGE_ME_IN_PRODUCTION` — in a main slot or a rotation slot —
  fails startup with the variable named. The only bypass is
  `ALLOW_DEVELOPMENT_SECRETS=true`, for local development only.
  A secrets file readable by group/other also refuses startup
  rather than being silently tightened: it may already have
  been exposed, so `chmod 600` versus rotation is the operator's
  decision.

**Rotation.** Each secret has a previous-key slot,
`USER_SECRET_KEY_PREVIOUS` / `DEVICE_SECRET_KEY_PREVIOUS`.
While a slot is set, tokens signed with the previous secret
still verify and new tokens are signed with the current secret:

1. Set the `*_PREVIOUS` variable to the outgoing value and the
   main variable to a fresh random value; restart.
2. Wait out outstanding tokens. User refresh tokens live 7 days
   by default. Device registration tokens do not expire: wait
   until every outstanding one has been used, or reissue/delete
   them. Already-registered devices are unaffected — the device
   channel compares the stored device token.
3. Unset the `*_PREVIOUS` variable and restart.

On the generated route, copy the current value out of the
secrets file into the `*_PREVIOUS` environment variable through
a mode-0600 environment file (not a command line), delete that
entry from the secrets file, and restart — the backend
generates the new current secret while the old one verifies
from the slot. If a secret is believed compromised, skip the
waiting step and accept that outstanding tokens of that family
stop verifying.

## Device-token rotation

Each registered device holds a device token for the channel.
Rotate it after any suspected exposure (a token in a log, a
screenshot, a support bundle) from the device screen or with
`POST /api/devices/{id}/rotate-token`. Semantics are
overlap-until-confirmed: the backend generates a pending
token and delivers it only over the authenticated device
channel (immediately when connected, on next connect when
offline); the agent persists it atomically at mode 0600,
confirms, and reconnects with it, at which point the old
token is invalidated. The management response carries metadata
only, never the token, and device documents no longer contain
the token at all. Until rotation completes the old token
remains usable — if that is not acceptable, revoke approval
or delete the device for immediate cut-off, then re-register.
A failed delivery leaves the old token valid with the reason
recorded, so a rotation attempt cannot brick a device.

## SQLite standalone form: measured limits

The embedded SQLite store is the single-binary deployment form.
It was load-measured with a rerunnable harness: synchronized
30-second statistics rounds, each device carrying 4 interfaces,
2 tunnels and a statistics document already at the 1000-entry
retention cap, on a 4-vCPU development VM with the load
generator co-located.

- **Up to 250 devices**: comfortable. Median ingest round
  9.7 s of the 30 s period; 15.8 s with four aggressive operator
  readers. No errors or lost entries.
- **500 devices**: ingest alone fits (16.0 s), but the mixed
  round took 31.1 s — past the period. That is the measured
  saturation onset.
- **Beyond 500**: unmeasured. Do not extrapolate; migrate to
  PostgreSQL or rerun the harness on the target hardware.

Plan the PostgreSQL migration as the fleet approaches 500, or
earlier with larger per-device shapes, a shorter statistics
period, or continuous dashboard read load. Retention is about
8.3 hours of history at the 30 s cadence, and steady-state size
measured about 0.74 MiB per device plus WAL. No PostgreSQL
comparison numbers are claimed; the harness supports measuring
it where a server is available.

## Backing up and restoring the SQLite store

A backup is the database **plus the token secrets** (the
generated secrets file, or the environment file / vault on the
provided route). Treat the whole set as secret material:
mode-0700 directory, checksums, owner-only files.

The database runs in WAL mode, so never copy a live database
with plain `cp`. Take a consistent online copy through SQLite
itself:

```sh
DB=/var/lib/reflexion/reflexion.db
BACKUP=/var/backups/reflexion/reflexion-$(date +%Y%m%d%H%M%S).db
install -d -m 0700 "$(dirname "$BACKUP")"
sqlite3 "$DB" ".timeout 30000" "VACUUM INTO '$BACKUP';"
chmod 600 "$BACKUP"
sqlite3 "$BACKUP" "PRAGMA integrity_check;"   # must print: ok
cp -p /var/lib/reflexion/reflexion-secrets.json "$(dirname "$BACKUP")/"
sha256sum "$BACKUP" > "$BACKUP.sha256"
```

Restore drill — practise it before you need it:

1. Verify the backup: `sha256sum -c`, then
   `PRAGMA integrity_check;` on the backup file.
2. Stop the backend. Nothing may hold the database open.
3. Move the current database **and its `-wal`/`-shm` side
   files** aside; do not delete them yet. A leftover `-wal`
   must never be paired with the restored file.
4. Install the backup as the database (service-user ownership,
   mode 0600) and restore the secrets file beside it at mode
   0600.
5. Start the backend and verify: it binds, an operator login
   succeeds, the device list loads, and a connected device
   reports statistics again. Only then delete the set-aside
   files.

Restoring an older backup also restores older device tokens and
configuration versions: devices registered after the backup
must register again, and later configuration is re-pushed from
the restored state. That is point-in-time restore semantics,
not corruption. The PostgreSQL form uses PostgreSQL's own
backup tooling; the secrets scope above applies to both.
