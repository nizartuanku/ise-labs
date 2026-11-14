# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The visitor arrived and the account was already expired | The clock started at a sponsor-specified date and the duration was short | Check when the clock started; use from first login for walk-in visitors or correct the date and duration |
| The guest is never redirected | Redirect profile or redirect ACL is not applied | Check the authorization rule and the controller redirect ACL |
| Expired accounts are still listed | The guest account purge deletes on its own schedule | Check the purge policy schedule; an expired account stops authenticating even before it is purged |

---
*Always confirm behavior against the guide for your exact ISE version.*
