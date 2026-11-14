# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Registration stays in a pending setup state | Outbound 443 or 8305 from the device is blocked | Check the network path first, then paste the CLI registration command again |
| Onboarding is rejected | The FTDv version is not supported for management by the cloud-delivered management center | Check the supported versions in Cisco's documentation |
| The pasted command fails | The command was edited or truncated | Paste the entire generated command unchanged |

---
*Always confirm behavior against the guide for your exact ISE version.*
