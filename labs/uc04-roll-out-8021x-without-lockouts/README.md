# Lab: Phase one port from monitor mode to closed mode

Module 1 · Lesson 1.4 · Use case UC04

Video series: [Problem](https://youtu.be/8ODGUXXOruw) · [Design](https://youtu.be/laSA9X0N0VU) · [Configure](https://youtu.be/C0F4dSkgG_o) · [Verify & troubleshoot](https://youtu.be/S7K-hEhRIW0)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Prove that 802.1X does not need a one-weekend cutover. You configure one port in monitor mode, add a pre-auth ACL for low-impact mode and finally remove open mode, using one working and one failing client.

![Lab topology](topology.svg)

## Background

- Monitor (open) mode authenticates everyone but keeps the port open with `authentication open`. Traffic passes even if ISE returns a failure, and every attempt is logged in ISE. Goal: visibility.
- Low-impact mode keeps the port open but limits pre-authentication traffic with a pre-auth ACL. After a successful authentication ISE sends a downloadable ACL (dACL) with the precise access for that session. Goal: limit.
- Closed mode gives no access until authentication succeeds. Before authentication the port only processes 802.1X (EAP) frames. Goal: enforce.
- Move to the next phase only when authentication results are clean for every device class. In monitor mode a failure is invisible to the user, so ISE logs are the only place you will see it.
- dACLs rely on the switch learning the endpoint IP address (device tracking). Confirm this in the switch guide for your release. The classic IOS-XE syntax is used here; newer releases can also use the access-session policy style.

## Prerequisites

- A lab ISE and a lab switch with AAA and RADIUS to ISE already configured (`aaa new-model`, `dot1x system-auth-control` and a RADIUS server group to the policy service nodes). Never production.
- One working 802.1X client and one client with a deliberately wrong credential.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<INTERFACE>` | lab access port |
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<DACL_NAME>` | downloadable ACL that grants the access for authenticated sessions |

## Steps

### Part 1: Monitor mode

1. On `<INTERFACE>` set `switchport mode access`, `authentication port-control auto`, `authentication open`, `mab` and `dot1x pae authenticator`.
2. Connect the working client and the client with a wrong credential. Both pass traffic; Live Logs show one success and one failure.

### Part 2: Low-impact mode

3. Create `ip access-list extended PRE-AUTH` that permits UDP bootps and domain and denies everything else, and apply it inbound on the port.
4. Create `<DACL_NAME>` under Policy > Policy Elements > Results > Authorization > Downloadable ACLs and return it in the authorization profile.
5. Reconnect both clients. The failing client gets only DHCP and DNS, the working client gets its dACL. Fix the failing client and confirm success in Live Logs.

### Part 3: Closed mode

6. Remove `authentication open` from the port.
7. Break the credential again and observe that the client gets no access.
8. Check `show access-session interface <INTERFACE> details` at each phase.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Restore the original port configuration, remove the PRE-AUTH ACL and the lab dACL.

## References

- [ISE Secure Wired Access Prescriptive Deployment Guide](https://community.cisco.com/t5/security-knowledge-base/ise-secure-wired-access-prescriptive-deployment-guide/ta-p/3641515)
- [Catalyst 9300 (IOS XE 17.9) — Configuring IEEE 802.1X Port-Based Authentication](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_802_1x_port_based_authentication.html)
- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
