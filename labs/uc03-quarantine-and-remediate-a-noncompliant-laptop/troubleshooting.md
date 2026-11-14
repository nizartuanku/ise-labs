# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The laptop stays Unknown | Pre-posture access blocks traffic the agent needs | Check that the pre-posture authorization allows the ISE PSNs, DNS and DHCP |
| Compliant but still limited | No CoA after the verdict or the Compliant rule does not match | Check Live Logs for the CoA and the rule order |
| The requirement never runs | The posture policy does not apply to the endpoint | Check the policy conditions and the agent provisioning |

---
*Always confirm behavior against the guide for your exact ISE version.*
