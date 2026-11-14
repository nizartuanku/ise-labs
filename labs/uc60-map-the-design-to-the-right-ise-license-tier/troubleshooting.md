# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The license page looks fine but the feature fails | A tier mismatch: for example posture needs Premier, not Essentials or Advantage | Map the feature to its tier again and compare with the active tiers |
| TACACS+ does not work on one PSN | No Device Administration license for that PSN, or the Device Admin Service is not enabled | Match the license count to the PSNs and enable the service |
| A virtual node reports a license problem | The VM license is independent of the feature tiers and is missing | Add the VM license for that node |

---
*Always confirm behavior against the guide for your exact ISE version.*
