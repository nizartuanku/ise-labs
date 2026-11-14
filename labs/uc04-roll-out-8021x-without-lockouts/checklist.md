# Verification checklist

Work through this after the test steps. Do not assume it works: confirm each item.

- [ ] ISE Live Logs show successful authentications for every device class before enforcement.
- [ ] The session output shows the method (dot1x or mab), the status and, in low-impact, the expected dACL.
- [ ] A test device that fails authentication is limited, not blocked, in low-impact.
- [ ] You can name the phase at which each client was passing, limited or blocked.
