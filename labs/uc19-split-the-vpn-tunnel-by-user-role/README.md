# Lab: Split the VPN tunnel by user role

Module 3 · Lesson 3.5 · Use case UC19

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Stop using one global split setting. You build an admins policy that tunnels everything and a sales policy that tunnels only the CRM, map two users to them through an identity attribute and compare the secured routes on each client.

![Lab topology](topology.svg)

## Background

- The group policy holds the split. Each role gets its own group policy with its own split tunnel setting.
- Identity picks the policy. At login an identity attribute, for example a SAML attribute or a value returned by the AAA server, assigns the group policy.
- Cloud applications change IP addresses constantly, so dynamic split tunneling adds domain-based include or exclude lists through a custom attribute. Dynamic access policies (DAP) can add endpoint conditions on top.
- Two group policies and one mapping decide the split. Get the mapping wrong and the split never changes.

## Prerequisites

- A lab firewall with remote access VPN and test clients, or a virtual lab (never production).
- Two test users that the identity source can tell apart.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ADMINS_POLICY>` | group policy that tunnels all traffic |
| `<SALES_POLICY>` | group policy that tunnels only the CRM network |
| `<CRM_NETWORK>` | network object for the lab CRM |
| `<EXCLUDE_DOMAIN>` | plain domain name to send outside the tunnel |
| `<MAPPING_ATTRIBUTE>` | identity attribute whose value is the group policy name |

## Steps

### Part 1: Policies

1. Under Devices > VPN > Remote Access, create `<ADMINS_POLICY>` (tunnel all traffic) and `<SALES_POLICY>` (tunnel specified networks: `<CRM_NETWORK>`).
2. Map each test user to a policy at login through `<MAPPING_ATTRIBUTE>`, for example the SAML attribute cisco_group_policy whose value is the group policy name.

### Part 2: Test the split

3. Connect each test user and compare the secured routes in the client.
4. Create a custom attribute object of the Dynamic Split Tunneling type, add `<EXCLUDE_DOMAIN>` as a plain domain name, and add it to the Secure Client custom attributes of `<SALES_POLICY>`.
5. Reconnect as the sales user and confirm traffic to `<EXCLUDE_DOMAIN>` leaves outside the tunnel.

### Part 3: Optional endpoint conditions

6. Under Devices > Dynamic Access Policy, add a DAP record that evaluates an endpoint criterion and observe how it changes the session.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab group policies, the custom attribute and any DAP record, and deploy again.

## References

- [Configure Dynamic Group Policy Assignment (Secure Client 5)](https://www.cisco.com/c/en/us/support/docs/security/secure-client-5/221173-configure-dynamic-group-policy-assignmen.html)
- [Configure AnyConnect Dynamic Split Tunnel on FTD](https://www.cisco.com/c/en/us/support/docs/security/anyconnect-secure-mobility-client-v4x/220247-configure-anyconnect-dynamic-split-tunne.html)
- [Configure Group Policy Assignment for SAML VPN Users](https://www.cisco.com/c/en/us/support/docs/security-vpn/webvpn-ssl-vpn/223460-configure-group-policy-assignment-for.html)
- [Configure DAP Policies on Secure Firewall](https://www.cisco.com/c/en/us/support/docs/security/security/220321-configure-dap-policies-on-secure-firewal.html)
- [FTD Dynamic Access Policy Use Cases](https://www.cisco.com/c/en/us/td/docs/security/firepower/ftd_dap_usecase/b_ftd_dap_usecases.html)
- [Management Center 7.4 — Remote Access VPN](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/secure-connections-remote-access.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
