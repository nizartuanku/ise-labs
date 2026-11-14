# Lab: Contractors, ask ISE first and the user last

Module 2 · Lesson 2.6 · Use case UC14

Video series: [Problem](https://youtu.be/QGSQ_rVf5OE) · [Design](https://youtu.be/FIdgfmusoNg) · [Configure](https://youtu.be/4YEHEcY_Rgk) · [Verify & troubleshoot](https://youtu.be/VT-GG8hawBc)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Choose the right way to learn who a contractor is. You compare passive identity from ISE with active authentication, see why HTTPS needs a decrypt-resign rule for the portal and write a fallback rule for traffic the firewall cannot identify.

![Lab topology](topology.svg)

## Background

- Passive identity (ISE over pxGrid): ISE shares user-to-IP mappings from its sessions, the firewall already knows the user and no prompt is shown. It covers any traffic from the mapped IP.
- Active authentication (captive portal): the firewall redirects HTTP and HTTPS traffic to a captive portal and asks for credentials. It needs a routed interface and a portal port, and HTTPS must be decrypted before the portal can be served.
- The identity policy decides which traffic relies on passive mappings and which uses active authentication. Access control rules then match the identified users and groups.
- Use the portal as the fallback, not the default, and plan a rule for non-web traffic from unidentified hosts.

## Prerequisites

- A lab firewall management center with a managed routed firewall and a lab ISE integrated over pxGrid (never production).
- One client that ISE authenticates and one non-domain contractor laptop that ISE does not know.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<FMC_FQDN>` | the lab management center |
| `<ISE_ADMIN_FQDN>` | the lab ISE administration node |
| `<CONTRACTOR_GROUP>` | directory group or user set the rules match |
| `<PORTAL_PORT>` | captive portal port in the identity policy (default TCP 885) |
| `<FALLBACK_ACTION>` | your chosen action for unidentified non-web traffic |

## Steps

### Part 1: Build the policy

1. Add ISE as an identity source over pxGrid so known users are identified passively first.
2. Create an identity policy rule with the Active Authentication action for contractor traffic that is not already identified and set the portal port `<PORTAL_PORT>`.
3. Add a Decrypt - Resign rule for the traffic that must be redirected so HTTPS requests can reach the portal.
4. Write access control rules for `<CONTRACTOR_GROUP>` and an explicit fallback rule for unidentified non-web traffic with `<FALLBACK_ACTION>`.

### Part 2: Test

5. Connect a client that ISE authenticates and confirm it is identified passively with no prompt.
6. Connect the non-domain contractor laptop, browse to an HTTPS site and confirm the captive portal appears.
7. Disable the decrypt-resign rule and retry: the HTTPS request is no longer redirected. Re-enable it.
8. From an unidentified host start a non-HTTP application and confirm it hits your fallback rule.

## Where this lab follows the documentation

The Problem episode says passive systems like ISE "only track domain logins" and that non-web traffic "is blocked" until the contractor logs in through a browser. Per the Secure Firewall documentation, ISE shares user-to-IP mappings **from its sessions** over pxGrid, so any user ISE authenticates (for example 802.1X, guest portal or VPN) can be identified passively, not only domain logins. Active authentication works on **HTTP/HTTPS only**; other traffic from a host the firewall cannot identify stays **unidentified** and is handled by **whatever access control rule you design for it** (your fallback rule), which may allow or block it.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab identity and decryption rules and the fallback rule and deploy again.

## References

- [Management Center 7.4 — Captive Portal (Active Authentication)](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/identity-captive-portal.html)
- [Management Center 7.6 — Captive Portal (Active Authentication)](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-captive-portal.html)
- [Configure Identity Policy on Secure Firewall](https://www.cisco.com/c/en/us/support/docs/security/secure-firewall-management-center/221610-configure-identity-policy-on-secure-fire.html)
- [Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
