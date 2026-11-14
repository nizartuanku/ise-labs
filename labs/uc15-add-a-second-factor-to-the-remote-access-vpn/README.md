# Lab: Add a second factor to the remote access VPN

Module 3 · Lesson 3.1 · Use case UC15

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Turn a password-only VPN login into password plus a second factor. You build the Duo application and the on-premises proxy, point a RADIUS server group at the proxy, raise the timeout so users can approve a push, and test approve, deny and timeout.

![Lab topology](topology.svg)

## Background

- The user connects with Secure Client to the remote access VPN on the firewall. The firewall does not check the password itself: it sends a RADIUS request to the Duo Authentication Proxy.
- The proxy checks the primary credentials against Active Directory or a RADIUS server such as ISE. Only after the password clears does it ask Duo for the second factor, for example a push to the user's phone.
- On approval the proxy returns Access-Accept and the tunnel comes up. The firewall never talks to the phone, so troubleshooting is a matter of following each hop: client, firewall, proxy, directory, Duo.
- The default RADIUS timeout is too short for a push approval. Raise it or users will see logins time out.

## Prerequisites

- A lab firewall with remote access VPN, a lab directory or ISE and a test Duo account, or a virtual lab (never production).
- A host that can run the Duo Authentication Proxy on premises.
- A test user enrolled in Duo with a phone that can receive a push.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<DUO_PROXY_HOST>` | the lab host running the Duo Authentication Proxy |
| `<RADIUS_GROUP_NAME>` | the RADIUS server group that points to the proxy |
| `<CONNECTION_PROFILE>` | the lab remote access connection profile |
| `<RADIUS_SHARED_SECRET>` | a lab-only secret, never reuse a real one |
| `<TEST_USER>` | the test user enrolled in Duo |

## Steps

### Part 1: Duo and the proxy

1. In the Duo Admin Panel, protect a new application of the type Cisco Firepower Threat Defense VPN to generate the integration keys.
2. Install the Duo Authentication Proxy on `<DUO_PROXY_HOST>` and configure the primary-credential client block (an AD client or a RADIUS client) plus the RADIUS server section that the firewall will talk to. Follow the Duo guide for your exact configuration.

### Part 2: Firewall side

3. In the management center, create a RADIUS server group named `<RADIUS_GROUP_NAME>` under Objects > Object Management > AAA Server > RADIUS Server Group, pointing to the proxy with `<RADIUS_SHARED_SECRET>`.
4. Raise the RADIUS timeout for the proxy to 60 seconds so users have time to approve the push.
5. Under Devices > VPN > Remote Access, assign `<RADIUS_GROUP_NAME>` as the authentication server of `<CONNECTION_PROFILE>` and deploy.

### Part 3: Test

6. Log in as `<TEST_USER>`, approve the push and confirm the tunnel comes up.
7. Log in again and deny the push. Confirm the login is refused rather than timed out.
8. Set the RADIUS timeout back to a short value, log in and wait before approving. Observe the timeout, then restore 60 seconds.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab RADIUS server group from the connection profile, delete the Duo application and test enrollment, stop the proxy and deploy again.

## References

- [Duo MFA Authentication Using Management Center (Secure Firewall use case)](https://cisco.com/c/en/us/td/docs/security/secure-firewall/usecase/duo-mfa-authentication-using-management-center.html)
- [Duo for Cisco Firepower Threat Defense VPN](https://duo.com/docs/cisco-firepower)
- [Duo Single Sign-On for Cisco Firepower Threat Defense VPN](https://duo.com/docs/sso-ciscofirepower)
- [Management Center 7.4 — Remote Access VPN](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/secure-connections-remote-access.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
