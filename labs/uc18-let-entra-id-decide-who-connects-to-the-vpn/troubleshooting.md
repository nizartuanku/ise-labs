# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Login works but everyone lands in the same default group policy | The cisco_group_policy claim is missing, or the user receives more than one value | Send exactly one value per user, or use an authorization server to choose the policy |
| Login fails after the browser step | The IdP certificate or the SAML URLs do not match on both sides | Recheck the certificate and every URL on both sides, character by character |
| The browser never opens | The connection profile is not set to SAML or the change was not deployed | Confirm the authentication method and deploy |

---
*Always confirm behavior against the guide for your exact ISE version.*
