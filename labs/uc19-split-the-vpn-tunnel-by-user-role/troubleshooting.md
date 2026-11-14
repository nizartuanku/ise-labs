# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Every user gets the same routes | The mapping is wrong: the attribute value does not match the group policy name exactly | Compare the attribute value with the group policy name character by character |
| Dynamic split breaks the session or is ignored | Wildcard entries, or the client platform does not support dynamic split tunneling | Use plain domain names, check the Secure Client release notes and plan a static split fallback |
| Sales traffic still goes through the tunnel | The sales user landed in the admins policy | Check the assigned group policy in active sessions |

---
*Always confirm behavior against the guide for your exact ISE version.*
