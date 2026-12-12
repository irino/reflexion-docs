# Notifications

Notification settings are per-organization (with account and
group scopes in the API): the frontend has a notifications
list (with resolve) and a per-organization settings screen,
and the backend serves the notifications configuration —
including the default settings document and the email/webhook
sub-resources — without depending on a database seed. (The
reference backend's organization creation famously failed
with `reading 'rules'` when its seed document was missing;
the Rust backend deliberately does not reproduce that.)

The device `logs` notification filter resolves catalogue
identifiers through the installed-application lookup, matching
the reference implementation. Organization creation does not
reproduce the fork's notifications seed.
