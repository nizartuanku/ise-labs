# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The identity source never activates | Unsupported ISE version, missing Advantage license or an ISE-PIC deployment | Check the version, the Advantage license and that this is a full ISE deployment |
| Registration or activation stalls | No outbound port 443 from ISE, or the proxy is not configured | Check outbound 443 and the proxy settings |
| Activation fails with a rejected code | The OTP expired or the registration was wrong | Repeat the registration from the start and use the new OTP immediately |

---
*Always confirm behavior against the guide for your exact ISE version.*
