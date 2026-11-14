# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The portal never shows for HTTPS sites | The traffic is not decrypted | Apply a decrypt-resign rule to it |
| The portal never shows at all | The interface is not routed or the identity rule does not use Active Authentication | Confirm the interface mode and the rule action |
| Non-web traffic from the laptop is not handled as expected | No fallback rule for unidentified hosts | Write the rule and choose allow or block deliberately |

---
*Always confirm behavior against the guide for your exact ISE version.*
