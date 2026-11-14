# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The session is stuck in Unknown | The posture module cannot reach ISE: the redirect ACL on the firewall or the client provisioning policy is wrong | Check the redirect ACL and the client provisioning policy, then reconnect |
| The device is Compliant in ISE but access stays limited | The CoA is not applied | Confirm dynamic authorization is enabled on the RADIUS server group and the firewall receives and applies the CoA |
| The non-compliant laptop gets full access | The authorization rule for NonCompliant is missing or below a broader rule | Review rule order in the VPN policy set |

---
*Always confirm behavior against the guide for your exact ISE version.*
