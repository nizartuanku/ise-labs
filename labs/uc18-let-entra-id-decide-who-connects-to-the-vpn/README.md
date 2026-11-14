# Lab: Let Entra ID decide who connects to the VPN

Module 3 · Lesson 3.4 · Use case UC18

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Replace the local password check at the VPN with one trust relationship to the identity provider. You register the enterprise application, create the single sign-on server object, switch a lab connection profile to SAML and map users to group policies with a claim.

![Lab topology](topology.svg)

## Background

- Secure Client opens its embedded browser and sends the user to the identity provider (Entra ID). Entra ID authenticates the user, enforces MFA and returns a signed SAML assertion.
- The firewall validates the assertion with the IdP certificate it trusts and accepts it for the connection profile.
- SAML authenticates, it does not by itself decide access. A SAML claim such as cisco_group_policy maps the user to a firewall group policy, so authorization stays on the firewall.
- Certificates and URLs must match exactly on both sides. One trust relationship replaces a local password check.

## Prerequisites

- A lab firewall with remote access VPN, a test Entra ID tenant and test users, or a virtual lab (never production).
- Two firewall group policies, for example one per role.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ENTRA_APP_NAME>` | the enterprise application for the lab VPN |
| `<SSO_SERVER_OBJECT>` | the single sign-on server object in the management center |
| `<CONNECTION_PROFILE>` | the lab remote access connection profile |
| `<GROUP_POLICY_A>` | first lab group policy |
| `<GROUP_POLICY_B>` | second lab group policy |

## Steps

### Part 1: Entra ID

1. Register the firewall VPN as the enterprise application `<ENTRA_APP_NAME>`, set its SAML identifiers to match the connection profile and assign the users or groups allowed to use it.

### Part 2: Firewall side

2. Create `<SSO_SERVER_OBJECT>` under Objects > Object Management > AAA Server > Single Sign-on Server. Enter the IdP values from the Entra metadata and reference the IdP certificate so the firewall trusts the assertions.
3. Under Devices > VPN > Remote Access, set the authentication method of `<CONNECTION_PROFILE>` to SAML, select `<SSO_SERVER_OBJECT>` and deploy.

### Part 3: Claim and test

4. In Entra ID, send a cisco_group_policy claim whose value is the name of a firewall group policy. Send exactly one value per user. As an alternative, a separate authorization server such as an AD realm with an attribute map can choose the group policy.
5. Log in with an assigned test user. Confirm Entra prompts for MFA and the tunnel comes up.
6. Confirm two test users with different claim values land in `<GROUP_POLICY_A>` and `<GROUP_POLICY_B>`.
7. Remove the application assignment from a test user and confirm the login is refused.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Switch the lab connection profile back, delete the single sign-on server object and the enterprise application, and deploy again.

## References

- [Configure SAML Authentication for Multiple RAVPN Connection Profiles](https://www.cisco.com/c/en/us/support/docs/security/secure-client/222912-configure-saml-auth-for-multiple-ravpn-c.html)
- [Configure Group Policy Assignment for SAML VPN Users](https://www.cisco.com/c/en/us/support/docs/security-vpn/webvpn-ssl-vpn/223460-configure-group-policy-assignment-for.html)
- [Management Center 7.4 — Remote Access VPN](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/secure-connections-remote-access.html)
- [Cloud-delivered FMC — Configure Entra ID for Remote Access VPN](https://docs.manage.security.cisco.com/cdfmc/t-configure-entra-id-remote-access-vpn-support.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
