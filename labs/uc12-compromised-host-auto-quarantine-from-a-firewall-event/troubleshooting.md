# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| ISE shows the ANC policy but the host still connects normally | No authorization rule matches the ANC policy, or it sits below the rule that normally matches the endpoint | Check that a rule actually matches the ANC policy and sits above the normal rule |
| The remediation fails or never reaches ISE | The deployment is ISE-PIC (cannot enforce quarantine) or the pxGrid client is not approved | Use full ISE and approve the client under Administration > pxGrid Services > Client Management > Clients |
| The correlation policy never fires | The policy is not activated or the rule does not match the test traffic | Check that the policy is active and review the event |

---
*Always confirm behavior against the guide for your exact ISE version.*
