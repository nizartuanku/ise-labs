# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The dump is empty | The category mapping is missing, or you captured on a node that did not handle the authentication | Check the category mapping and capture on the node that processed the login |
| Packets leave but nothing is stored | ISE and the collector disagree on transport or port, or the secure syslog certificate is not trusted | Align the transport and port and check certificate trust for secure syslog |
| Messages arrive cut off | The maximum message length is still the default | Raise the message length on the target |

---
*Always confirm behavior against the guide for your exact ISE version.*
