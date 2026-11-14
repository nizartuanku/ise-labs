# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The phone still shows a plain approve button | The policy that requires Verified Duo Push does not apply to this application or user | Check which policy applies to the application and the user group |
| A reported flood but no log entries are found | The log filter is too narrow | Search by user and widen the time range |
| A user approved one push during the flood | A valid password plus one tap was enough | Treat the password as compromised, reset it and review every session from that approval onward |

---
*Always confirm behavior against the guide for your exact ISE version.*
