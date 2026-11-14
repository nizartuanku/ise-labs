# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Devices disappeared after closed mode | They were failing during monitor mode and nobody checked the logs | Revert the port to low-impact, fix the credentials, verify success in Live Logs, then retry |
| A dACL is not applied | The switch has not learned the endpoint IP address | Check device tracking and the switch guide for your release |
| Everything passes in closed mode | `authentication open` is still configured on the port | Check the running configuration of the interface |

---
*Always confirm behavior against the guide for your exact ISE version.*
