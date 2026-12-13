# Security posture and reporting

What the implementation does today:

- User passwords are stored as PBKDF2 hash + salt; sessions are
  HS256 JWTs issued in the `Refresh-JWT` header.
- Token secrets are fail-closed. `USER_SECRET_KEY` and
  `DEVICE_SECRET_KEY` may be provided through the environment or
  configuration overlay, or left unset for first-boot generation
  into a mode-0600 secrets file. Explicitly configuring the
  public development placeholder refuses startup unless the
  explicit development-secrets flag is set. Each secret has a
  previous-key slot for rotation; see
  [Operations](../guides/operations.md).
- Device identity material (`identity.json`) is stored mode
  0600; support archives (`dump`, the local UI's log download)
  never include the device identity, UI password, or
  registration tokens — by construction, and covered by tests.
- Device tokens can be rotated from the management side
  (`POST /api/devices/{id}/rotate-token`): the new token is
  delivered only over the authenticated device channel, the
  agent persists it atomically (0600) and confirms, and the
  old token stops working once the agent reconnects with the
  new one. Device documents returned by the API no longer
  contain the device token, and generic device updates cannot
  set credential fields. Until rotation completes the old
  token remains usable; immediate cut-off is approval
  revocation or device deletion. See
  [Operations](../guides/operations.md).
- The local edge UI is never served unauthenticated on a
  non-loopback address: with no admin password it binds
  loopback only; with one, it requires a form login and holds a
  server-side session. A configured certificate pair switches
  the same port to HTTPS only.
- Agent self-upgrade trusts the SHA-256 pinned through the
  authenticated backend channel, never a checksum fetched from
  the download source. A new binary that crashes or cannot
  reconnect is rolled back by the launcher.
- Captcha (Cloudflare Turnstile), when enforced, fails closed
  if no key is configured. Live verification with real keys is
  still outstanding.

## Reporting a vulnerability

Report vulnerabilities privately through GitHub's private
vulnerability reporting / Security Advisories on the main
repository: <https://github.com/irino/reflexion/security/advisories/new>.
Do not open a public issue for a vulnerability. There is no
security contact e-mail address. Security fixes are applied to
the latest `main` branch only; there are no maintained release
branches.
