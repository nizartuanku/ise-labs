# Lab: BYOD onboarding, from shared password to one certificate per device

Module 1 · Lesson 1.6 · Use case UC06

Video series: [Problem](https://youtu.be/LL3w0G7D3Co) · [Design](https://youtu.be/Lu7taehhLtc) · [Configure](https://youtu.be/m-bVpDR4OYc)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Replace a shared Wi-Fi password with a certificate per device. You build the portals, native supplicant profile, client provisioning policy and certificate template, onboard a phone, and then break the rule order on purpose.

![Lab topology](topology.svg)

## Background

- Flow: the unregistered device is redirected to the BYOD portal, the user signs in, native supplicant provisioning (the Network Setup Assistant) configures the device and installs a unique client certificate, and the device reconnects authenticating with the certificate. The My Devices portal lets users manage their devices, for example a lost phone.
- Single SSID: the first connection uses the secure SSID with user credentials and is redirected to the BYOD portal; afterwards the same SSID uses certificate authentication. Dual SSID: an open onboarding SSID redirects to the portal and the device then moves to the secure SSID.
- Onboarding is a chain of a portal, a native supplicant profile and a certificate template, and the policy set must then trust and match the new certificate. If no authorization rule matches onboarded devices, they are sent back to onboarding.
- One certificate per device means you can remove one phone instead of changing everyone's password.

## Prerequisites

- A lab ISE, a lab wireless controller and a test phone, or a virtual lab (never production).
- ISE internal certificate authority available for the certificate template.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<SECURE_SSID>` | the lab secure SSID |
| `<ONBOARD_SSID>` | the lab open onboarding SSID (dual SSID only) |
| `<CERT_TEMPLATE_NAME>` | certificate template for onboarded devices |
| `<CAP_NAME>` | certificate authentication profile |

## Steps

### Part 1: Build the chain

1. Configure the BYOD and My Devices portals under Administration > Device Portal Management.
2. Add a Native Supplicant Profile with `<SECURE_SSID>` and certificate-based settings under Policy > Policy Elements > Results > Client Provisioning > Resources.
3. Map each device operating system to that profile in Policy > Client Provisioning.
4. Create `<CERT_TEMPLATE_NAME>` under Administration > System > Certificates > Certificate Authority > Certificate Templates.
5. Create `<CAP_NAME>` (Administration > Identity Management > External Identity Sources > Certificate Authentication Profile) and use it in the authentication policy.
6. Add two authorization rules in this order: onboarded device (certificate authentication, device registered) with access for registered BYOD devices, then not yet onboarded with a redirect to native supplicant provisioning.

### Part 2: Onboard a phone

7. Connect the test phone, follow the BYOD portal and run the Network Setup Assistant.
8. Confirm the phone reconnects with its certificate and receives the onboarded-device authorization.

### Part 3: Break the rule order

9. Move the onboarded-device rule below the redirect rule and watch the phone loop back to the portal. Restore the order.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the test phone from My Devices, revoke its certificate and delete the lab profile, templates and rules.

## References

- [ISE Administrator Guide 3.3 — BYOD](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html)
- [Configure ISE BYOD with Single and Dual SSID on Catalyst 9800](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/222841-configure-ise-byod-with-single-and-dual.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
