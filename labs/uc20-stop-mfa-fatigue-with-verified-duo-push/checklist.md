# Verification checklist

Work through this after the test steps. Do not assume it works: confirm each item.

- [ ] The Authentication Log shows the string of denied pushes for one user, with their source IP and location.
- [ ] Events where the user marked the login as suspicious (user marked fraud) appear and are reviewed.
- [ ] Risk-based authentication flags repeated push requests as push harassment.
- [ ] A test login now requires the verified code.
- [ ] An approved push during a real flood is treated as a compromise: the breach timeline starts at that approval.
