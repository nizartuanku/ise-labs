# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The contractor still reaches a server they should not | The source tag is missing or the destination tag never arrived | Confirm the source tag in the ISE session and the connection events, then confirm the SXP topic subscription and published bindings |
| No source SGT in connection events | Session Directory topic not subscribed or the session is not in ISE | Check the pxGrid subscription and the session in Live Logs |
| The allow rule never matches | A broader rule above it matches first | Check rule order top-down |

---
*Always confirm behavior against the guide for your exact ISE version.*
