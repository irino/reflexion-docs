# Accounts

An account holds organizations, and through them the devices
and tokens. Account operations in the frontend and API:

- list accounts the user belongs to, select the active
  account, and read its subscription status;
- create organizations under the account (the create form
  requires a `group` name), select the default organization,
  delete organizations;
- manage API **access tokens** (account-scoped keys with a
  role and an entity scope) from the Access Tokens screen —
  distinct from device *registration tokens*, which are
  organization-scoped (see
  [Initial setup](initial-setup.md)).

Securing an account: passwords are stored PBKDF2-hashed;
members can have MFA reset by an administrator through the
member options endpoint; captcha can be enforced on login and
registration at the backend (see
[Security posture](../overview/security.md)).
