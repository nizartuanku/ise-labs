# Lab: Lose the primary PAN and keep the network running

Module 6 · Lesson 6.8 · Use case UC58

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Prove that you can recover administration before you need to. You schedule both backup types, export the internal CA store separately, take the primary PAN offline, confirm authentication continues through a PSN, promote the secondary PAN and rejoin the original node as secondary.

![Lab topology](topology.svg)

## Background

- When the primary Administration Node fails, users still log in because the Policy Service Nodes keep handling authentications, but administration is locked out until a PAN is back.
- Two backup types go to a repository (an external storage server): configuration (policies and configuration) and operational (monitoring and log data).
- The internal CA is not in the configuration backup. Export the Internal CA Store separately from the CLI, or certificates issued by the ISE internal CA stop being trusted after a recovery.
- The secondary PAN can be promoted manually from its deployment page, or automatically by a health check node, which must be a non-administration node such as a PSN. Failover period = polling interval x number of failed polls, so plan for minutes of admin outage, not seconds. There is no automatic fallback: bring the original back as secondary, let it sync and promote it manually if you want it as primary again.

## Prerequisites

- A lab ISE deployment with a primary PAN, a secondary PAN and one PSN, plus a test endpoint (never production).
- A reachable repository (an external storage server) for backups.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<REPOSITORY_NAME>` | the lab backup repository |
| `<BACKUP_NAME>` | name of the configuration backup |
| `<ENCRYPTION_KEY>` | backup encryption key, recorded safely and never reused from production |
| `<HEALTH_CHECK_NODE>` | the non-admin node that polls the primary PAN |
| `<POLL_INTERVAL>` | polling interval in seconds (30 to 300) |
| `<FAILURE_POLLS>` | number of failed polls (2 to 60) |

## Steps

### Part 1: Back up

1. Create and test the remote repository `<REPOSITORY_NAME>` under Administration > System > Maintenance > Repository.
2. Under Administration > System > Backup and Restore, schedule a configuration backup and an operational backup to the repository and record `<ENCRYPTION_KEY>`. The CLI equivalent for a configuration backup is `backup <BACKUP_NAME> repository <REPOSITORY_NAME> ise-config encryption-key plain <ENCRYPTION_KEY>`.
3. On the primary PAN CLI run `application configure ise` and choose Export Internal CA Store, then give the repository and an encryption key. Repeat after any change to the internal CA.
4. Decide failover: for manual promotion, document who promotes and how. For automatic failover, enable it under Administration > System > Deployment > PAN Failover on the primary PAN, choose `<HEALTH_CHECK_NODE>` and set `<POLL_INTERVAL>` and `<FAILURE_POLLS>`.

### Part 2: Fail and recover

5. Run both backups and confirm them in the backup history.
6. Shut down the primary PAN. Confirm the test endpoint still authenticates through the PSN.
7. Promote the secondary PAN manually, or wait for automatic failover and time how long it takes.
8. Make a small policy change on the promoted node to prove administration works.
9. Bring the original primary back as secondary, let it sync and decide whether to promote it again.

## Where this lab follows the documentation

The Problem episode says the health check node triggers the failover "instantly." It does not. The health check node polls the primary PAN at a set interval and promotes the secondary PAN only after a set number of failed polls (failover period = polling interval × number of failure polls). Cisco's deployment guide describes the default configuration as taking about 10 minutes to detect the failure, plus more time for the promotion itself. Plan for minutes of admin outage, not seconds.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Restore the original PAN roles, delete the lab backups and the repository test data, and disable lab failover settings if you do not want them.

## References

- [ISE 3.4 Administrator Guide — Maintain and Monitor (backup and restore)](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_maintain_monitor.html)
- [ISE 3.4 Administrator Guide — Deployment (PAN failover)](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_deployment.html)
- [How to take configuration and operational backups in ISE](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/215355-how-to-take-configuration-and-operation.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
