# Path labels

Path labels are the naming layer of path selection: a tunnel
or a direct-internet-access (DIA) interface carries labels,
and [path selection policies](path-selection.md) route
classified traffic by label.

In the frontend, labels are a fully modelled resource: list,
create, delete. In the agent, label names are mapped to the
data plane's numeric IDs by the label registry — reference
counted, with a vacant-ID pool (a freed ID is reused first) —
and the registry persists inside the agent's applied state, so
assignments are stable across restarts. Labels are also how
tunnel loopbacks present themselves to the multilink plugin:
a tunnel's link is its routing loopback, and the registry
joins management rule IDs to plugin policies for statistics.
