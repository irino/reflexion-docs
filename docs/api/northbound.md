# Northbound API

The management API is the golden master contract: 155
operations over 100 paths, versioned `6.5.1-reflexion.1`,
kept in the main repository under `reference/` together with
the record of how each measured difference from the original
backends was resolved.

Essentials for integrators:

- **Auth**: `POST /api/users/login` with
  `{username, password}`; the JWT returns in the
  `Refresh-JWT` response header and may rotate on any later
  response (an empty header value means "no rotation" and
  must be ignored). Send it as `Authorization: Bearer <jwt>`.
  An `APIKEY` header alone does **not** authenticate user
  endpoints (401) — despite the upstream OpenAPI's OR-shaped
  security declaration.
- **Registration validation** follows the reference fork's
  strict form: `companySize`, `serviceType` and the site
  count are required; the site count travels as
  `numberSites` (integer or numeric string; the legacy
  `numSites` name is accepted as an alias).
- **Deletes** may answer with an empty body on success;
  clients must treat an empty 2xx as `null`.
- **Access keys** (account-scoped API tokens with role and
  entity scope) are managed under the accounts API.
- **The device API is not part of the Northbound surface**:
  registration (`POST /api/connect/register`) and the
  WebSocket channel are the agent's contract, described in
  [Architecture](../overview/architecture.md).

The Rust `api-client` crate implements all 155 golden-master
operations as a hand-written client; the frontend is built on
it. There is no generated client — the standard generators were
evaluated against the golden master and failed on it, which is
recorded in the main repository. The backend also serves a
generated OpenAPI document (157 operations: the golden master
plus the two device-channel operations), and every shape
deviation from the golden master is recorded with a reason and
diffed in CI.
