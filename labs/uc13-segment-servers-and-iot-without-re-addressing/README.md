# Lab: Segment servers and IoT without re-addressing

Module 2 · Lesson 2.5 · Use case UC13

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Segment by role with tags and keep every IP address where it is. You create the SGTs, tag the server statically, tag the camera through authorization, build a deny cell in the matrix and a firewall rule, and verify the mappings before you test.

![Lab topology](topology.svg)

## Background

- ISE assigns an SGT to an endpoint during authorization. Devices that never authenticate, such as servers, get a tag through a static IP-SGT mapping. Bindings are shared with network devices over SXP and with subscribers such as the firewall over pxGrid.
- SGACLs sit at the intersection of a source-group row and a destination-group column in the egress policy matrix. The firewall can match source and destination SGTs in access control rules.
- The camera and the database keep the same subnet and IP addresses. The traffic is dropped because of group membership, not an address.
- Prove the tags before you enforce. Enforcing on a wrong mapping blocks the wrong team. ISE-PIC does not support SXP.

## Prerequisites

- A lab ISE, lab switches and a lab firewall management center, or a virtual lab (never production).
- A test camera and a test server in the same subnet, and a user device with permitted access.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<SERVERS_SGT>` | security group for servers |
| `<IOT_SGT>` | security group for IoT cameras |
| `<SERVER_IP>` | the lab server |
| `<SXP_PEER>` | the lab switch used as an SXP peer |
| `<DENY_SGACL>` | the deny SGACL for the matrix cell |

## Steps

### Part 1: Tags

1. Create the security groups for servers, IoT cameras and users under Work Centers > TrustSec > Components > Security Groups.
2. Add a static IP-SGT mapping for `<SERVER_IP>` and an SGT result for the camera's authorization.
3. Configure SXP with `<SXP_PEER>` so the network devices learn the bindings.

### Part 2: Policy

4. Build `<DENY_SGACL>` under Work Centers > TrustSec > Components > Security Group ACLs and place it in the egress matrix cell where `<IOT_SGT>` meets `<SERVERS_SGT>`.
5. Enable Publish SXP bindings on pxGrid, subscribe the management center to the SXP topic and write a rule blocking source `<IOT_SGT>` to destination `<SERVERS_SGT>`.

### Part 3: Verify, then test

6. Confirm the tags first: ISE live sessions show the assigned SGT, `show cts sxp connections` and `show cts role-based sgt-map all` show the bindings and connection events show source and destination SGT.
7. Test: the camera cannot reach the server, a permitted user device can.
8. Remove the static mapping, observe the server lose its tag, then restore it.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab mappings, matrix cell, SGACL and firewall rule and deploy again.

## References

- [ISE Administrator Guide 3.3 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html)
- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)
- [Configure ISE 3.2 to Assign Security Group Tags to PassiveID Sessions](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-32/218315-configure-cisco-ise-3-2-to-assign-securi.html)
- [Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
