# Verification checklist

Work through this after the test steps. Do not assume it works: confirm each item.

- [ ] Duo Authentication Proxy log: the request arrived. An empty proxy log means the problem is before Duo (firewall to proxy).
- [ ] Duo authentication log shows the user and the result.
- [ ] Management center shows the VPN session under Analysis > Users > Active Sessions.
- [ ] A test with a wrong second factor is denied explicitly, which proves the communication path works.
