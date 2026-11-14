# Lab: A sponsored guest that expires on its own

Module 1 · Lesson 1.7 · Use case UC07

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Make sure no guest account lingers. You build a guest type with a short access time that starts at first login, create an account as a sponsor, test the login and the expiry, and then repeat with a start date in the past.

![Lab topology](topology.svg)

## Background

- Four settings decide the life of a guest account: the sponsor (an employee ties every visitor to a person), the guest type (Maximum Access Time and when the clock starts: from first login or from a sponsor-specified date), the connection (central web authentication redirect, then a CoA that activates access) and cleanup.
- When the time runs out the account stops working. Two separate purges exist: the guest account purge deletes expired accounts on a schedule, and the endpoint purge removes guest device MAC entries based on elapsed days.
- Typical menus: Work Centers > Guest Access > Portals & Components > Guest Types and Sponsor Groups; Work Centers > Guest Access > Settings > Guest Account Purge Policy; Administration > Identity Management > Settings > Endpoint Purge.
- The start of the clock matters. With a sponsor-specified date the timer starts at that date, so a short duration can expire before the visitor arrives. For walk-in visitors from first login is usually the safer choice.

## Prerequisites

- A lab ISE with the sponsor and guest portals, a lab wireless controller or switch with redirect, and a sponsor test user (never production).
- One guest test client.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<GUEST_TYPE_NAME>` | the short-lived lab guest type |
| `<SPONSOR_GROUP_NAME>` | the lab sponsor group |
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<GUEST_REDIRECT_PROFILE>` | authorization result that redirects guest web traffic to the portal |

## Steps

### Part 1: Build the guest lifecycle

1. Create `<GUEST_TYPE_NAME>` with a short Maximum Access Time (for example one hour) that starts from first login.
2. Limit which guest types `<SPONSOR_GROUP_NAME>` may create.
3. Configure the sponsor portal and the sponsored-guest portal.
4. Use `<GUEST_REDIRECT_PROFILE>` for unauthenticated guest web traffic and an Internet-only authorization rule that applies after the CoA.
5. Review the guest account purge schedule and the endpoint purge rule for guest endpoints.

### Part 2: Issue and test

6. As a sponsor test user create a guest account in the sponsor portal.
7. Connect the guest client, log in through the guest portal and confirm the CoA in live logs.
8. After the access time ends reconnect and confirm the account no longer authenticates.

### Part 3: Start date in the past

9. Repeat with a sponsor-specified start date in the past and observe an account that is already expired at arrival.

## Where this lab follows the documentation

The Problem episode says the expired account is purged "the second their time was up". Per the ISE guest documentation, an expired account **stops authenticating** when its access time ends, and the **guest account purge policy deletes expired accounts later, on its schedule**. Endpoint purge is a separate policy. The Design episode describes this correctly.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Delete the lab guest accounts, the guest type and the sponsor group, and restore the purge settings you changed.

## References

- [ISE Administrator Guide 3.3 — Guest and Secure WiFi](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_guest.html)
- [ISE Guest Account Management](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/215931-ise-guest-account-management.html)
- [ISE Guest Access Prescriptive Deployment Guide](https://community.cisco.com/t5/security-knowledge-base/ise-guest-access-prescriptive-deployment-guide/ta-p/3640475)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
