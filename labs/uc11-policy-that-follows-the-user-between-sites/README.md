# Lab: Policy that follows the user between sites

Module 2 · Lesson 2.3 · Use case UC11

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Write the rule once and let the mapping do the moving. You build one identity rule and one SGT rule, move the client so it receives a new IP address, confirm both rules still match and then break the Session Directory subscription.

![Lab topology](topology.svg)

## Background

- Every new authentication or login creates a session in ISE with the user's current IP address. ISE publishes user-to-IP mappings in the Session Directory topic and SGT-to-IP mappings in the SXP topic over pxGrid. The management center subscribes and refreshes its mapping tables, it never pulls a list.
- The same identity or SGT rule matches at the new address because the rule is anchored to the user or tag, not the IP. Rules do not move; the user-to-IP and SGT-to-IP mappings do.
- Stale mappings are the real risk. Session data decides how long a mapping lives, so if session updates stop reaching the management center the firewall keeps enforcing an old address.

## Prerequisites

- A lab ISE, a lab firewall management center with a managed firewall, and a test client that can move to another port, VLAN or site (never production).
- A test user.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<FMC_FQDN>` | the lab management center |
| `<ISE_ADMIN_FQDN>` | the lab ISE administration node |
| `<TEST_USER>` | the lab test user |
| `<USER_SGT>` | security group assigned to the test user |

## Steps

### Part 1: Integration

1. Add ISE as an identity source over pxGrid and subscribe to the Session Directory topic for users and the SXP topic for tags.
2. Approve the pending client in ISE (Administration > pxGrid Services > Client Management > Clients).
3. Enable Publish SXP bindings on pxGrid under Work Centers > TrustSec > Settings > SXP Settings.
4. Check Administration > pxGrid Services > Diagnostics for an active WebSocket connection to the management center.

### Part 2: Move the user

5. Build one identity rule and one SGT rule for `<TEST_USER>` and `<USER_SGT>`.
6. Log in from one switch port or SSID and confirm both rules match.
7. Move the client to another port, VLAN or site so it receives a new address and re-authenticates.
8. Confirm Analysis > Users > Active Sessions shows the new IP and the same rules match with no rule change.

### Part 3: Stale mapping

9. Unsubscribe the Session Directory topic, move the client again and observe the stale mapping. Restore the subscription.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Restore the topic subscription and remove the lab rules.

## References

- [Secure Firewall Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)
- [Configure and Troubleshoot ISE 3.2 with FMC](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-32/220856-configure-and-troubleshoot-ise-3-2-with.html)
- [Configure ISE 3.2 to Assign Security Group Tags to PassiveID Sessions](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-32/218315-configure-cisco-ise-3-2-to-assign-securi.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
