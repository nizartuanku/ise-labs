# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Password accepted and push arrives, but the login times out | The RADIUS timeout is too short for the push approval | Edit the RADIUS server group for the proxy, set at least 60 seconds, deploy and retest |
| The proxy log is empty | The request never reached the proxy: wrong address, shared secret or port between firewall and proxy | Check the server group settings and reachability from the firewall to the proxy |
| The password is rejected before any push | The proxy cannot validate the primary credentials against the directory or ISE | Check the proxy client block and test the directory account directly |

---
*Always confirm behavior against the guide for your exact ISE version.*
