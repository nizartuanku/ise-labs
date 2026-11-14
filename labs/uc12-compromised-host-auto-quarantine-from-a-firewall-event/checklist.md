# Verification checklist

Work through this after the test steps. Do not assume it works: confirm each item.

- [ ] ISE: the endpoint appears under the ANC policy (Operations > Adaptive Network Control > Endpoint Assignment).
- [ ] ISE RADIUS Live Logs show a CoA and the authorization result changed to the restricted profile.
- [ ] Switch: `show access-session interface <INTERFACE> details` shows the restricted dACL or VLAN after the CoA.
- [ ] Management center: the correlation policy fired and the remediation status is successful.
