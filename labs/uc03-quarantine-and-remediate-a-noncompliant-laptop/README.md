# Lab: Quarantine a non-compliant laptop and release it

Module 1 · Lesson 1.3 · Use case UC03

Video series: [Problem](https://youtu.be/xVqQ2lJer3A) · [Design](https://youtu.be/tLrWI591KsA) · [Configure](https://youtu.be/V4GARvfdjzM) · [Verify & troubleshoot](https://youtu.be/I8kmGSe53eU)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Walk a laptop through the four-step posture conversation: limited access, assessment, verdict and enforcement. You also break the pre-posture authorization on purpose and watch the laptop stay in Unknown.

![Lab topology](topology.svg)

## Background

- Credentials prove who you are; posture proves the device is fit to connect. The user is not blocked, they are sent to fix the problem and then let back in.
- Step 1: pre-posture access allows only ISE and remediation resources. Step 2: the Cisco Secure Client ISE Posture module checks the endpoint. Step 3: ISE marks it Compliant, NonCompliant or Unknown. Step 4: a CoA moves the live session to the matching authorization.
- Unknown is a state you must design for, not an error. If the pre-posture authorization blocks the traffic the agent needs, the scan never completes.
- Requirements and remediations live under Policy > Policy Elements > Results > Posture > Requirements. The posture policy under Work Centers > Posture > Posture Policy ties requirements to who they apply to.
- The posture policy alone does not grant or block access. Authorization profiles and rules for Unknown, NonCompliant and Compliant do that.
- The remediation timer sets how long the user has to fix a failure. Posture lease and reassessment settings control how often checks run.

## Prerequisites

- A lab ISE, a lab switch or VPN headend sending RADIUS to ISE, and a test laptop with Cisco Secure Client and the ISE Posture module (never production).
- A simple requirement the laptop can fail and fix, such as a required service or file.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<REQUIREMENT_NAME>` | the lab posture requirement |
| `<PREPOSTURE_RESULT>` | limited authorization for Unknown (ISE PSNs, DNS, DHCP, remediation) |
| `<REMEDIATION_RESULT>` | remediation-only authorization for NonCompliant |
| `<FULL_ACCESS_RESULT>` | normal authorization for Compliant |
| `<INTERFACE>` | lab access port |

## Steps

### Part 1: Build the policy

1. Create one simple requirement `<REQUIREMENT_NAME>` and pair it with a remediation action.
2. Add the posture policy that applies the requirement to the test laptop.
3. Create the three authorization results and rules for Unknown, NonCompliant and Compliant.
4. Review the remediation timer and the posture lease and reassessment settings.

### Part 2: Quarantine, fix, release

5. Connect a test laptop that fails the requirement and confirm it lands in the remediation-only authorization.
6. Fix the condition on the laptop and let the agent report again.
7. Confirm a CoA moves the session to full access and the status changes from Unknown to Compliant.
8. On the switch run `show access-session interface <INTERFACE> details` and confirm the new authorization.

### Part 3: Negative test

9. Make the pre-posture authorization block the ISE policy service node, reconnect the laptop and observe it stuck in Unknown.
10. Restore the pre-posture authorization.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Restore the original authorization rules, remove the lab requirement and policy and delete the test endpoint.

## References

- [ISE Administrator Guide 3.3 — Compliance (posture)](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_compliance.html)
- [ISE Posture Prescriptive Deployment Guide](https://community.cisco.com/t5/security-knowledge-base/ise-posture-prescriptive-deployment-guide/ta-p/3680273)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
