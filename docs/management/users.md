# Account and users management

The model matches the original's terminology:

- An **account** is the top-level identity container a user
  logs into.
- **Organizations** belong to accounts; a user account selects
  one *default organization*, and several device/token views
  operate on it. Until a default organization exists, some
  organization-scoped endpoints return empty results rather
  than the original build's 500s (a deliberate, recorded
  non-reproduction of an upstream defect).
- **Members** join organizations by invitation, with the
  original's role model (owner-level roles are account-scoped;
  the invitation flow carries the same preconditions as the
  reference implementation).

In the frontend: the Accounts screen handles account
selection; the Members screen lists, invites and removes
organization members; per-organization notification settings
live with the organization (see
[Notifications](notifications.md)).
