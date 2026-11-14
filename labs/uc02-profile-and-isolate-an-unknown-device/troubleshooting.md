# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The device stays Unknown | The profiling data never reached ISE | Check the probes first, then the DHCP helper or span configuration |
| The profile is right but access is unchanged | ISE updated its database but never told the switch | Check the global CoA type and CoA settings on the switch |
| The wrong profile is assigned | Weak or conflicting signals | Look at the endpoint attributes and the certainty factor of the matching policies |

---
*Always confirm behavior against the guide for your exact ISE version.*
