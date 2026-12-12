# Getting started

A reflexion deployment has two halves, and the getting-started
path follows them in order:

1. **Run the management side.** Use a release tarball once one is
   tagged, build from source, or run the management Ansible; see
   [Getting and installing](../installation/getting-and-installing.md)
   and [Manual installation](../guides/manual-installation.md).
   The backend creates its schema on first start. Point it at
   PostgreSQL with `DATABASE_URL`, or leave the default embedded
   SQLite file (`sqlite://reflexion.db`). Configure an SMTP route
   for account-verification mail. For token secrets, either set
   real `USER_SECRET_KEY` / `DEVICE_SECRET_KEY` values or leave
   them unset and let the backend generate and persist strong
   values on first boot; explicitly configuring the public
   development placeholders makes startup fail. See
   [Operations](../guides/operations.md).
2. **Create your account and organization.** Open the frontend,
   register, follow the verification link from the mail, log in,
   create an organization and mark it as the default
   organization, then create a registration token under it.
   Keep the token value shown once at creation time.
3. **Install an edge.** On Ubuntu 26.04, run the Edge Ansible
   (see [Baremetal / VM installation](../guides/baremetal-vm.md)).
   A VM is the validated shape; baremetal is an explicit opt-in
   with management-interface protection checks and is not yet
   validated on real hardware. The playbook installs the data
   and control planes and enables the agent units, but it does
   not register the device.
4. **Register and approve.** Use the agent's local UI
   ([flexiEdge UI](../flexiedge-ui/overview.md)) or the CLI
   (`reflexion-agent register`) with the organization token,
   then approve the device in the frontend. Registration reports
   the host's real kernel-visible interface inventory.
5. **Configure.** Build the device configuration in the frontend
   and apply it; see
   [Device configuration](../management/device-configuration.md).
   Policy collections have per-field editors, and the
   [dashboards](../management/dashboards.md) show connectivity,
   device locations and aggregate traffic rates.

Captcha note: if captcha is enforced (production profile or
`captchaEnforced`) while no Turnstile key is configured, the
backend fails closed and rejects every login and registration,
matching the reference backend's behaviour. For a private
install, either configure a key pair or set
`CAPTCHA_ENFORCED=false`. Live verification with real Turnstile
keys is still outstanding.
