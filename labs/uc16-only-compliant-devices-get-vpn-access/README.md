# Lab: Only compliant devices get VPN access

Module 3 · Lesson 3.2 · Use case UC16

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Make credentials get a device connected and compliance get it access. You build the RADIUS group with CoA, the redirect ACL, three authorization profiles and the posture policy, then prove that a compliant laptop is upgraded and a non-compliant one stays restricted.

![Lab topology](topology.svg)

## Background

- Start restricted: after login ISE gives the VPN session a restricted authorization with a redirect ACL, and the posture state is Unknown.
- Assess: the Secure Client posture module checks the device against the posture requirements in ISE, for example active anti-malware. ISE then marks it Compliant or NonCompliant.
- Upgrade without reconnecting: ISE sends a RADIUS Change of Authorization to the firewall, which drops the redirect and applies the authorization that matches the new state.
- The redirect ACL is the linchpin. Without it the posture module cannot find ISE and the session never leaves Unknown.

## Prerequisites

- A lab ISE, a lab firewall with remote access VPN and test laptops, or a virtual lab (never production).
- The Secure Client posture module package and a posture policy in ISE.
- One test laptop that meets your requirement and one that does not.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<RADIUS_GROUP_NAME>` | RADIUS server group pointing to ISE with dynamic authorization enabled |
| `<REDIRECT_ACL_NAME>` | extended ACL on the firewall referenced by the Unknown profile |
| `<UNKNOWN_PROFILE>` | authorization profile with the redirect |
| `<NONCOMPLIANT_PROFILE>` | authorization profile with remediation-only access |
| `<COMPLIANT_PROFILE>` | authorization profile with full role-based access |

## Steps

### Part 1: Firewall side

1. Create `<RADIUS_GROUP_NAME>` under Objects > Object Management > AAA Server > RADIUS Server Group, point it to ISE and enable dynamic authorization so the firewall accepts CoA. Use it in the remote access VPN connection profile.
2. Create the extended ACL `<REDIRECT_ACL_NAME>` that ISE references by name in the Unknown profile, so posture traffic is redirected to ISE.
3. Add the posture module package to the Secure Client files (Objects > Object Management > VPN > Secure Client File) and deploy.

### Part 2: ISE side

4. Create three authorization profiles: `<UNKNOWN_PROFILE>` (with the redirect), `<NONCOMPLIANT_PROFILE>` and `<COMPLIANT_PROFILE>`.
5. In the VPN policy set, add one authorization rule per posture state that matches the session's posture status.
6. Under Work Centers > Posture, configure client provisioning, posture conditions, requirements and the posture policy.

### Part 3: Test

7. Connect the compliant test laptop. Confirm it starts in Unknown, turns Compliant and gets full access after the CoA.
8. Connect the test laptop that fails a requirement, for example anti-malware disabled. Confirm it becomes NonCompliant and stays restricted.
9. Remove `<REDIRECT_ACL_NAME>` from the firewall, reconnect and observe the session stuck in Unknown. Restore the ACL.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab authorization rules and profiles, the posture policy and the redirect ACL, and deploy again.

## References

- [Configure Linux VPN Posture with ISE 3.3 and FTD](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-33/222089-configure-linux-vpn-posture-with-ise-3-3.html)
- [ISE Posture over AnyConnect Remote Access VPN on FTD](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/215236-ise-posture-over-anyconnect-remote-acces.html)
- [Management Center 7.4 — Remote Access VPN](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/secure-connections-remote-access.html)
- [Configure DAP Policies on Secure Firewall](https://www.cisco.com/c/en/us/support/docs/security/security/220321-configure-dap-policies-on-secure-firewal.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
