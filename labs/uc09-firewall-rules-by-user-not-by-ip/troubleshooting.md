# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The rule names the right group but never matches | No user-to-IP mapping, so traffic falls to the default action | Check that the identity policy is attached to the access control policy and that the management center is subscribed to the Session Directory topic |
| The integration stays pending | The pxGrid client was not approved in ISE | Approve it under Administration > pxGrid Services > Client Management > Clients |
| No user and group objects to pick | No Active Directory realm on the management center | Add and sync the realm first |

---
*Always confirm behavior against the guide for your exact ISE version.*
