# Lab: Vendor VPN access that ends on time

Module 3 · Lesson 3.3 · Use case UC17

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Make vendor access end by design. You separate the identity, the factor and the time limit, give each its own control, then watch a session disconnect at the maximum connection time, a second login follow the limit and an off-hours login fail.

![Lab topology](topology.svg)

## Background

- Dedicated connection profile: vendors connect to their own profile, which maps them to a vendor group policy. That isolation lets you apply vendor-only controls.
- Session limits in the group policy: a maximum connection time, an idle timeout and a simultaneous login limit cap every session. The maximum connection time is unlimited unless you set it.
- MFA per group: a Duo policy on the vendor application or group enforces MFA and device rules for vendors, separately from employees.
- Time window from RADIUS: the RADIUS server, for example ISE, can return an access-hours time range in the authorization. The time range it names must exist on the firewall. The account itself should also expire when the contract ends.

## Prerequisites

- A lab firewall with remote access VPN, a lab ISE and a test Duo account, or a virtual lab (never production).
- A test vendor user enrolled in Duo.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<VENDOR_PROFILE>` | the vendor connection profile |
| `<VENDOR_GROUP_POLICY>` | the vendor group policy |
| `<MAX_CONNECT_MINUTES>` | maximum connection time, short for the lab |
| `<TIME_RANGE_NAME>` | access-hours time range defined on the firewall |
| `<TEST_VENDOR>` | the test vendor account |

## Steps

### Part 1: Firewall side

1. Under Devices > VPN > Remote Access, create the dedicated connection profile `<VENDOR_PROFILE>`.
2. Build `<VENDOR_GROUP_POLICY>` with simultaneous login per user set to 1, the maximum connection time set to `<MAX_CONNECT_MINUTES>` and an idle timeout. Deploy.
3. Define the time range `<TIME_RANGE_NAME>` on the firewall.

### Part 2: Duo and RADIUS

4. Apply a custom Duo policy to the vendor application or group (MFA required, device rules).
5. In ISE, return the access-hours time range `<TIME_RANGE_NAME>` in the authorization for vendor users. ISE time-and-date conditions can also restrict when vendor rules match.

### Part 3: Test

6. Log in as `<TEST_VENDOR>`, approve MFA and wait past the maximum connection time. Confirm the session disconnects.
7. Log in twice with the same account from two clients and confirm the second login follows your limit.
8. Configure an access-hours window that excludes the current time and try to log in. Confirm the login is refused.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab vendor profile, group policy, time range and Duo policy, disable the test account and deploy again.

## References

- [FDM 7.6 — Remote Access VPN](https://www.cisco.com/c/en/us/td/docs/security/firepower/760/fdm/fptd-fdm-config-guide-760/fptd-fdm-ravpn.html)
- [Management Center 7.4 — Remote Access VPN](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/secure-connections-remote-access.html)
- [Duo Policy Guide](https://duo.com/docs/policy)
- [Configure Time-Based TACACS+ Access with ISE 3.3](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-33/223123-configure-time-based-tacacs-access-for.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
