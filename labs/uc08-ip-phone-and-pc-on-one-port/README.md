# Lab: An IP phone and a PC on one port

Module 1 · Lesson 1.8 · Use case UC08

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Let one port carry two devices safely. You configure the port with a data and a voice VLAN, build the phone and PC authorization rules, confirm two sessions on the port and then remove the voice permission on purpose.

![Lab topology](topology.svg)

## Background

- Multi-domain authentication (MDA) divides the port into a data domain and a voice domain, and the port needs a voice VLAN.
- ISE authorizes the phone with the AV pair `device-traffic-class=voice`, which tells the switch to place it in the voice domain. The PC authenticates in the data domain with its own independent policy.
- Without the voice attribute the switch treats the phone as a data device even if it authenticates successfully.
- Multi-domain host mode allows one voice and one data device. Multi-auth host mode also supports a voice domain plus several data clients; guides differ on which to use, so follow the deployment guide for your design. The classic IOS-XE syntax is used here.

## Prerequisites

- A lab ISE, a lab switch, a lab IP phone and a test PC, or a virtual lab (never production).
- A voice VLAN and a data VLAN defined on the lab switch.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<INTERFACE>` | lab access port |
| `<DATA_VLAN>` | access VLAN for the PC |
| `<VOICE_VLAN>` | voice VLAN for the phone |
| `<PHONE_PROFILE>` | authorization profile with Voice Domain Permission |

## Steps

### Part 1: Port and policy

1. On `<INTERFACE>` set `switchport mode access`, `switchport access vlan <DATA_VLAN>`, `switchport voice vlan <VOICE_VLAN>`, `authentication host-mode multi-domain`, `authentication port-control auto`, `mab` and `dot1x pae authenticator`.
2. Create or reuse `<PHONE_PROFILE>` under Policy > Policy Elements > Results > Authorization > Authorization Profiles and enable Voice Domain Permission.
3. Add one rule that assigns `<PHONE_PROFILE>` to the phone and a second rule that grants standard data access to the PC.

### Part 2: Connect and verify

4. Connect the phone, then the PC behind it.
5. Run `show access-session interface <INTERFACE> details` and confirm two sessions: one VOICE and one DATA.
6. Check ISE live logs: the phone matched the voice profile and the PC got its data authorization.

### Part 3: Remove the voice attribute

7. Disable Voice Domain Permission in `<PHONE_PROFILE>`, reconnect the phone and observe it being treated as a data device. Restore the setting.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Restore the original port configuration and remove the lab profile and rules.

## References

- [Catalyst 9300 (IOS XE 17.9) — Configuring IEEE 802.1X Port-Based Authentication](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_802_1x_port_based_authentication.html)
- [ISE Secure Wired Access Prescriptive Deployment Guide](https://community.cisco.com/t5/security-knowledge-base/ise-secure-wired-access-prescriptive-deployment-guide/ta-p/3641515)
- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
