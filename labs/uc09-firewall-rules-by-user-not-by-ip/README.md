# Lab: Firewall rules by user, not by IP address

Module 2 · Lesson 2.1 · Use case UC09

Video series: [Problem](https://youtu.be/bRS5OpAOlY4) · [Design](https://youtu.be/ZNYk1rc9qEA) · [Configure](https://youtu.be/GlQHWaGpseQ) · [Verify & troubleshoot](https://youtu.be/gtvxAbFVEZ0)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Make a firewall rule follow a person. You add ISE as an identity source, approve the pxGrid client, build the identity policy and a group-based rule, change the test client's address and confirm the rule still matches.

![Lab topology](topology.svg)

## Background

- ISE is the publisher: it authenticates the user and knows who holds which IP address. pxGrid carries the data, in the Session Directory topic. The management center is the subscriber and keeps a current user-to-IP map. The firewall never asks the user, it asks ISE.
- The identity policy is the bridge. A rule with the action Passive Authentication, tied to the Active Directory realm and the ISE source, links the mappings to traffic without prompting the user. Access control rules then match users and groups instead of IP addresses.
- Topics: Session Directory carries user-to-IP mappings for user and group conditions. SXP carries SGT-to-IP mappings for SGT conditions and ISE must be configured separately to publish SXP bindings.
- Without the identity policy the rules never see a user. ISE-PIC can also provide passive identity, but it does not support SXP or SGT tagging and does not support the 7.6 quick configuration method. Either way an Active Directory realm on the management center is required to pull in user and group objects.

## Prerequisites

- A lab ISE, a lab firewall management center with a managed firewall and a lab Active Directory (never production).
- Network reachability between the management center and the ISE administration node, pxGrid enabled in the ISE deployment and an Active Directory realm configured on the management center.
- A test user and a test client that can renew its DHCP lease.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<FMC_FQDN>` | the lab management center |
| `<ISE_ADMIN_FQDN>` | the lab ISE administration node |
| `<ERS_OPERATOR_ACCOUNT>` | ISE account in the ERS Operator group used for quick configuration |
| `<AD_REALM>` | the realm configured on the management center |
| `<AD_GROUP>` | directory group used in the rule |
| `<RESTRICTED_APP>` | lab application the rule protects |

## Steps

### Part 1: Integrate ISE

1. Add ISE as an identity source in the management center. The 7.6 quick configuration method takes the credentials of `<ERS_OPERATOR_ACCOUNT>`, no manual pxGrid certificate exchange. Subscribe to the Session Directory topic.
2. Approve the management center as a pending client in ISE (Administration > pxGrid Services > Client Management > Clients). The pipeline stops here until you do.
3. Create an identity policy rule with the action Passive Authentication using `<AD_REALM>` and the ISE source.
4. Reference the identity policy in the access control policy (it must not be None) and write an allow rule with `<AD_GROUP>` in the source conditions instead of subnets. Deploy.

### Part 2: Prove it follows the user

5. Log in as the test user and open `<RESTRICTED_APP>`: allowed, with the username in connection events.
6. Release and renew the test client's DHCP lease (or move it to another port) so it gets a new address.
7. Confirm the same rule still matches at the new address.

### Part 3: Break the identity policy

8. Set the identity policy in the access control policy to None and observe the user rule stop matching. Restore it.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Restore the identity policy setting, remove the lab rule and, if the integration is lab-only, remove the identity source and the pxGrid client.

## References

- [Secure Firewall Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)
- [Configure and Troubleshoot ISE 3.2 with FMC](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-32/220856-configure-and-troubleshoot-ise-3-2-with.html)
- [Configure Identity Policy on Secure Firewall](https://www.cisco.com/c/en/us/support/docs/security/secure-firewall-management-center/221610-configure-identity-policy-on-secure-fire.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
