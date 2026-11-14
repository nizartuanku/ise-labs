# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The source tag is present but the firewall has no destination tag | The management center is not subscribed to the SXP topic, bindings are not published, the ISE version is not supported or ISE-PIC is used | Check the SXP topic subscription, Publish SXP bindings on pxGrid and the supported version |
| The wrong team is blocked | A tag or mapping is wrong and enforcement started first | Prove the mappings before enforcing |
| The switch does not enforce the SGACL | The device never learned the bindings | Check the SXP connection and the sgt-map |

---
*Always confirm behavior against the guide for your exact ISE version.*
