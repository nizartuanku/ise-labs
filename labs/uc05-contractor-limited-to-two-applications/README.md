# Lab: Limit a contractor to two applications with SGTs

Module 1 · Lesson 1.5 · Use case UC05

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Reduce a contractor's reach to exactly two applications without new VLANs or IP lists. You create the security groups, assign the contractor tag, subscribe the firewall management center to the right pxGrid topics and prove a third application is blocked.

![Lab topology](topology.svg)

## Background

- ISE assigns a security group tag (SGT) to the contractor session in the authorization policy. The firewall never sees a username here, it sees a tag.
- ISE shares IP-to-SGT mappings with the firewall management center over pxGrid. The destination needs a tag too, so the firewall needs a mapping from each application server IP address to its SGT, which it receives through the SXP topic on pxGrid.
- Firewall access control rules match source and destination SGTs. Only the rules for the two applications allow the contractor tag; everything else is blocked. Place them above any broader allow rule because rules are evaluated top-down.
- When the contractor reaches too much, the rule is usually fine and the tag often never arrived. Without the SXP topic subscription the destination match quietly fails. ISE-PIC does not support SXP, so destination tags need a full ISE deployment.

## Prerequisites

- A lab ISE (full deployment), a lab firewall management center and managed firewall, and two lab application servers (never production).
- pxGrid connectivity between ISE and the management center is already working.
- A contractor test user and a test client.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<CONTRACTOR_SGT>` | security group for contractor sessions |
| `<APP_SGT>` | security group for the application servers |
| `<APP1_IP> and <APP2_IP>` | the two lab application servers |
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<FMC_FQDN>` | the lab management center |

## Steps

### Part 1: Tags in ISE

1. Create `<CONTRACTOR_SGT>` and `<APP_SGT>` under Work Centers > TrustSec > Components > Security Groups.
2. Map `<APP1_IP>` and `<APP2_IP>` to `<APP_SGT>` under IP SGT Static Mapping.
3. In the policy set give the contractor authorization rule the contractor security group.
4. Under Work Centers > TrustSec > Settings > SXP Settings enable Publish SXP bindings on pxGrid.

### Part 2: Firewall side

5. Add ISE as an identity source in the management center and subscribe to the SXP topic as well as the Session Directory topic. Confirm the minimum ISE version for the SXP topic in the guide for your release.
6. Build the rules: allow source `<CONTRACTOR_SGT>` to destination `<APP_SGT>`, then block `<CONTRACTOR_SGT>` to anything else, above any broader allow rule. Deploy.

### Part 3: Prove it

7. Log in as the contractor test user and open both applications: allowed.
8. Request a third application: blocked by the expected rule.
9. Remove the SXP topic subscription and observe that the destination match stops working. Restore it.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab rules, the static mappings and the tags, restore the SXP topic subscription and deploy again.

## References

- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)
- [Secure Firewall Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)
- [Configure and Verify SGACL on Catalyst 9800](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/224722-configure-and-verify-sgacl-on-catalyst.html)
- [Understanding TrustSec-Based Access Control on Firepower](https://www.cisco.com/c/en/us/support/docs/security/firepower-management-center/200715-Understanding-TrustSec-Based-Access-Cont.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
