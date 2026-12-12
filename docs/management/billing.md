# Billing

The billing surface is document storage, not a payment
system: the backend serves invoice documents (read-only in
the frontend's collection view) and accepts coupon posts,
following the golden master's shapes. There is no payment
method handling, no charging, and no subscription engine in
reflexion — the original's "adding a payment method" flow has
no counterpart. Account subscription *status* is readable
through the accounts API (see [Accounts](accounts.md)).
