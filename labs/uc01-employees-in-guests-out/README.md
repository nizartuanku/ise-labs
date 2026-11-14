# Lab: Employees in, guests out on one port

Module 1 · Lesson 1.1 · Use case UC01

Video series: [Problem](https://youtu.be/wrI7jFvXrwk) · [Design](https://youtu.be/0GKZimWz-Cw) · [Configure](https://youtu.be/gLfrK5Hp2_s) · [Verify & troubleshoot](https://youtu.be/BwRzGEZ7qgQ)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Show that one cable or SSID can produce two outcomes. You build an employee profile and a guest profile in ISE, connect an employee and a guest test client, and confirm with ISE Live Logs and the switch session that each client received the right result.

![Lab topology](topology.svg)

## Background

- The network device only forwards a RADIUS Access-Request. ISE evaluates the policy set and authorization rules and returns an authorization profile (a VLAN, a downloadable ACL, a redirect or a combination). The device then enforces that answer.
- Employees typically land in the internal VLAN, optionally with a permissive dACL. A guest who has not logged in is redirected to the ISE guest portal with a redirect ACL. After portal login the guest gets a guest VLAN or a dACL that permits Internet only.
- Design point: the guest is usually redirected, not rejected, so the visitor can reach the portal and sign in.
- A dynamic VLAN needs three IETF attributes in the result: 64 Tunnel-Type = VLAN, 65 Tunnel-Medium-Type = 802 and 81 Tunnel-Private-Group-ID = the VLAN. ISE adds them when you set the VLAN in the authorization profile.
- On a Catalyst 9800 controller, Allow AAA Override must be enabled on the policy profile, otherwise the controller ignores the VLAN and ACL that ISE returns.

## Prerequisites

- A lab ISE with an Active Directory (or other identity source) join and a lab switch or wireless controller already sending RADIUS to ISE (never production).
- One employee test client and one guest test client, plus an internal test web server.
- A guest portal configured in ISE.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<EMPLOYEE_VLAN>` | internal VLAN for employees |
| `<GUEST_DACL_NAME>` | downloadable ACL that permits only Internet access for guests |
| `<AD_EMPLOYEES_GROUP>` | directory group that identifies employees |
| `<INTERNAL_APP>` | internal test web server |
| `<INTERFACE>` | lab access port |

## Steps

### Part 1: Build the results

1. Create two authorization profiles under Policy > Policy Elements > Results > Authorization: one for employees (VLAN `<EMPLOYEE_VLAN>`) and one for guests (redirect to the guest portal, or `<GUEST_DACL_NAME>`).
2. Build the guest dACL so it permits DHCP, DNS and Internet and denies internal subnets. This is the result people forget to test.
3. In the policy set, add two authorization rules above the default rule: members of `<AD_EMPLOYEES_GROUP>` get the employee profile, guests get the guest profile.
4. If you use a Catalyst 9800, enable Allow AAA Override on the policy profile.

### Part 2: Test both outcomes

5. Connect the employee client. Confirm it lands in the internal VLAN and reaches `<INTERNAL_APP>`.
6. Connect the guest client on the same port or SSID. Confirm it is redirected to the portal and gets Internet only after login.
7. Check ISE Live Logs (Operations > RADIUS > Live Logs): each client matched the expected rule and profile.
8. On the switch run `show access-session interface <INTERFACE> details` and compare the VLAN and dACL for each session.

### Part 3: Break it on purpose

9. On the 9800, disable Allow AAA Override, reconnect the guest and observe that the VLAN from ISE is ignored. Enable it again.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the two lab authorization rules and profiles and reset the policy profile to its original state.

## References

- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)
- [Configure Dynamic VLAN Assignment with ISE and Catalyst 9800 WLC](https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wlan-security/217043-configure-dynamic-vlan-assignment-with-c.html)
- [ISE Secure Wired Access Prescriptive Deployment Guide](https://community.cisco.com/t5/security-knowledge-base/ise-secure-wired-access-prescriptive-deployment-guide/ta-p/3641515)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
