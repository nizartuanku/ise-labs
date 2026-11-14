# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Certificates from the internal CA stop being trusted after a restore | The configuration backup excludes the internal CA keys | Import the separately exported Internal CA Store (Import Internal CA Store in the same CLI menu) |
| A restore fails | The encryption key differs from the one used when the backup was taken | Use the same encryption key that was set at backup time |
| Automatic failover took far longer than expected | Failover period is the polling interval times the failure polls, plus the promotion time | Recalculate the failover period and plan for minutes, not seconds |

---
*Always confirm behavior against the guide for your exact ISE version.*
