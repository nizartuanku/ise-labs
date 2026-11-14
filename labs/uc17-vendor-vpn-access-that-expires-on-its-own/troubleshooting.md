# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The vendor session stays up all night | The group policy maximum connection time is still unlimited | Set an explicit value in minutes and deploy |
| An off-hours login still works | The RADIUS server does not return the access-hours attribute, or the named time range does not exist on the firewall | Check the attribute in the authorization result and the time range on the firewall |
| Shared vendor credentials work from two places | No simultaneous login limit in the group policy | Set simultaneous login per user |

---
*Always confirm behavior against the guide for your exact ISE version.*
