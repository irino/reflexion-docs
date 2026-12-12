# High availability

High availability is VRRP-based, as in the original: VRRP
groups are stored resources, the frontend edits them through a
per-field editor, and the translator renders `add-vrrp-group`
into the plan, including the set of interfaces the group
tracks.

What has not happened: a live two-device failover. No HA pair
has been deployed with reflexion, and live tracking/failover
behaviour belongs to Phase 6. Treat HA as model, translation
and applier mechanics implemented, deployment unproven.
