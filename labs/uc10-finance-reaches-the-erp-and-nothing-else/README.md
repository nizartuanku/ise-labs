# Lab: Finance reaches the ERP and nothing else

Module 2 · Lesson 2.2 · Use case UC10

Video series: [Problem](https://youtu.be/E6OcDenW9nU) · [Design](https://youtu.be/jfXOvpMXChE) · [Configure](https://youtu.be/-rzQ1-qKPb4) · [Verify & troubleshoot](https://youtu.be/eTmkN-HK3Co)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Tag the team, allow one destination and deny the rest. You create the SGTs, map the ERP server, assign the finance tag, publish the mappings and build two ordered rules, then move a broad allow rule above them on purpose.

![Lab topology](topology.svg)

## Background

- ISE assigns a security group tag to finance sessions. The tag can come from 802.1X authorization or from passive identity: ISE can assign SGTs to PassiveID sessions by Active Directory group, based on login events.
- ISE publishes the IP-to-SGT mappings over pxGrid and SXP to the management center. Rules are evaluated top-down and the first match wins: rule 1 allows the finance SGT to the ERP SGT, rule 2 blocks the finance SGT to anything else, and any broader IP-based rules come later.
- A broader IP-based allow rule placed above your SGT rules catches the finance traffic first and the tag-based deny is never read.

## Prerequisites

- A lab ISE, a lab firewall management center with a managed firewall, a lab Active Directory and two lab servers (never production).
- ISE integrated with the management center over pxGrid, subscribed to the Session Directory and SXP topics.
- A finance test user.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<FINANCE_SGT>` | security group for finance sessions |
| `<ERP_SGT>` | security group for the ERP server |
| `<ERP_IP>` | the lab ERP server |
| `<OTHER_SERVER_IP>` | another lab server that must stay unreachable |
| `<FINANCE_AD_GROUP>` | directory group mapped to the finance tag |

## Steps

### Part 1: Tags

1. Create `<FINANCE_SGT>` and `<ERP_SGT>` under Work Centers > TrustSec > Components > Security Groups.
2. Map `<ERP_IP>` to `<ERP_SGT>` under IP SGT Static Mapping.
3. Assign `<FINANCE_SGT>`: in the authorization rule for 802.1X users, or by mapping `<FINANCE_AD_GROUP>` to the tag for PassiveID users (see the ISE PassiveID SGT guide in References for your version).
4. Enable Publish SXP bindings on pxGrid under Work Centers > TrustSec > Settings > SXP Settings.

### Part 2: Rules

5. In the management center write a rule allowing source `<FINANCE_SGT>` to destination `<ERP_SGT>`, then a rule blocking `<FINANCE_SGT>` to anything else, above any broader allow rule. Deploy.
6. Log in as the finance test user and open the ERP: allowed, with the source SGT in connection events.
7. Try `<OTHER_SERVER_IP>`: blocked.

### Part 3: Break the order

8. Move a broad IP-based allow rule above the SGT rules and observe the other server becoming reachable. Restore the order.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab rules, mappings and tags and deploy again.

## References

- [Configure ISE 3.2 to Assign Security Group Tags to PassiveID Sessions](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-32/218315-configure-cisco-ise-3-2-to-assign-securi.html)
- [Secure Firewall Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)
- [ISE Administrator Guide 3.3 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
