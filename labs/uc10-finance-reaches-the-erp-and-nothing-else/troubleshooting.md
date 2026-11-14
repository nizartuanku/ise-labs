# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The finance tag is present but the user still reaches another server | An earlier, broader allow rule wins | Look at the rules above yours and move the SGT rules above the general allow rules |
| No source SGT in connection events | Mappings are not published or the topics are not subscribed | Check publishing on pxGrid and the subscriptions |
| The ERP is blocked for finance too | The destination has no tag | Check the static mapping of the ERP IP address |

---
*Always confirm behavior against the guide for your exact ISE version.*
