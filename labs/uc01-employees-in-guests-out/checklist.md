# Verification checklist

Work through this after the test steps. Do not assume it works: confirm each item.

- [ ] Each client matched the expected authorization rule in RADIUS Live Logs.
- [ ] The switch or wireless session shows the VLAN or dACL that ISE returned.
- [ ] The guest test client cannot reach an internal application; the employee test client can.
- [ ] The guest dACL was tested, not assumed.
- [ ] Allow AAA Override is enabled on the 9800 policy profile.
