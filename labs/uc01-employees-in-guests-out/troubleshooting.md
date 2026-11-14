# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The guest received an internal address | The VLAN override is not being accepted | Check Allow AAA Override on the 9800 policy profile, reconnect the client and recheck the session |
| The guest matches the employee rule | Rule order or an overly broad condition | Compare the matched rule in Live Logs and move the specific rule above the broad one |
| No VLAN change at all | The profile does not return the three tunnel attributes | Open the profile and confirm the VLAN is set in common tasks |

---
*Always confirm behavior against the guide for your exact ISE version.*
