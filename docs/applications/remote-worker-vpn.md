# Remote Worker VPN

`remotevpn` is the remote-access VPN server add-on: it lets
remote workers reach a site LAN through the edge. In reflexion
it runs in the container form of the applications subsystem.

The agent generates the configuration directory from the job
parameters — OpenVPN server configuration, certificate files
(key material at mode 0600), authentication and up/down hooks,
and a client-routes snapshot — then runs OpenVPN in a
host-network Docker container with tap + tc-mirror wiring into
the edge. User authentication calls back to the management
backend's token verification endpoint with the device
information merged in, following the original hook's semantics.

Requirements and limits, stated plainly:

- Docker must be provisioned on the host (`edge_docker` opt-in
  Ansible role); the agent does not install it.
- Client routes are a configure/start-time snapshot; routes
  learned later through OSPF/BGP are not pushed per connection.
- The default container image is unverified, and no real Docker
  start has run yet — that is a Phase 6 confirmation. Lifecycle
  logic (install, configure, start, statistics, stop, remove)
  is covered by scripted fakes.
