# Logging in to the management UI

The frontend's login screen takes a **backend base URL** plus
your account credentials. The default shown is
`https://localhost:3443`, the original backend's HTTPS address.
The Rust backend serves plain HTTP on port 3000 by default and,
when a TLS certificate pair is configured, HTTPS on port 3443
with the device channel as WSS; it terminates TLS itself, so no
reverse proxy is required. Enter the address that matches your
backend configuration.

![Management frontend login screen with fictional demo data](../assets/images/frontend-login.png)

*The login screen (local demo stack, fictional data).*

Accounts are created from the same screen: register, follow the
verification link sent by mail, then log in. Login is
`POST /api/users/login`; the session JWT comes back in the
`Refresh-JWT` response header (the body carries only name and
status), later responses may rotate it in the same header, and
the web build persists the session in browser local storage.
Any 401 drops the session back to the login form. If captcha
is enforced on the backend, the login and registration forms
show the Turnstile widget; see
[Getting started](../overview/getting-started.md) for the
fail-closed behaviour when no captcha key is configured.
