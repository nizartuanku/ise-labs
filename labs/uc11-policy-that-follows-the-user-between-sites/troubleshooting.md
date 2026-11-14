# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The old IP still has her rights or the firewall enforces the old address | Session updates are not reaching the management center over pxGrid | Check that the pxGrid client is approved and the Session Directory topic is subscribed, then retest |
| SGT conditions never match | SXP bindings are not published | Enable Publish SXP bindings on pxGrid |
| The new address never appears in Active Sessions | The client did not re-authenticate | Check the session in ISE Live Logs |

---
*Always confirm behavior against the guide for your exact ISE version.*
