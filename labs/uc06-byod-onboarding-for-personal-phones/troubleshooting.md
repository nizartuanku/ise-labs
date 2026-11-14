# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The phone onboards and then returns to the onboarding portal | The certificate exists but the policy does not use it yet | Check the authorization rule order: the rule using the certificate authentication profile must be above the redirect rule |
| The portal never appears | The redirect or redirect ACL is missing or wrong | Check the authorization result and the redirect ACL on the controller |
| The certificate is rejected | The policy set does not trust the issuing authority | Check the certificate authentication profile and the trusted certificates |

---
*Always confirm behavior against the guide for your exact ISE version.*
