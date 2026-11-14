# Lab: Map the design to the right ISE license tier

Module 6 · Lesson 6.10 · Use case UC60

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Design first, then license. You read the Licensing page, map a planned feature to its tier, test it on one endpoint and compare the TACACS+ license count with the PSNs that run it.

![Lab topology](topology.svg)

## Background

- ISE subscription licenses come in three tiers: Essentials, Advantage and Premier. The tiers nest, so each higher tier includes the features of the lower ones.
- Device administration (TACACS+) is separate from the three tiers and needs its own license, one for each PSN on which you enable it. VM licenses are separate too: each virtual machine or cloud-deployed node needs one.
- Roughly: basic network access (802.1X, MAB) and guest need Essentials; profiling, pxGrid, ANC and TrustSec need Advantage; posture, MDM and threat-centric NAC need Premier. Always confirm in the licensing guide for your version.
- A standard deployment registers with a token from Cisco Smart Software Manager. Air-gapped networks use Specific License Reservation (SLR), which activates the license without sending usage information to Cisco.

## Prerequisites

- A lab ISE and a test endpoint (never production).
- A list of the features you plan to use.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<PLANNED_FEATURE>` | the feature you want to test, for example posture |
| `<REQUIRED_TIER>` | the tier that includes the feature |
| `<TACACS_PSN_COUNT>` | number of PSNs with the Device Admin Service enabled |
| `<VM_NODE_COUNT>` | number of virtual or cloud nodes |

## Steps

### Part 1: Map the design

1. List every feature you plan and find its tier in the licensing guide. The highest tier you need decides the purchase.
2. Open Administration > System > Licensing and note the tiers in use and their status.
3. Compare: is `<REQUIRED_TIER>` for `<PLANNED_FEATURE>` active on the deployment?

### Part 2: Test and count

4. Test `<PLANNED_FEATURE>` on a single test endpoint.
5. List the PSNs with the Device Admin Service enabled (Administration > System > Deployment > edit the node) and compare `<TACACS_PSN_COUNT>` with the Device Administration license count.
6. Confirm a VM license for every virtual or cloud node, `<VM_NODE_COUNT>` in total.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Revert any lab feature you enabled only for the test.

## References

- [Cisco ISE Licensing Guide](https://www.cisco.com/c/en/us/products/collateral/security/identity-services-engine/ise-licensing-guide-og.html)
- [ISE 3.4 Administrator Guide — Licensing](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_licensing.html)
- [Cisco ISE licenses](https://cisco.com/c/en/us/td/docs/security/ise/articles/licenses-ise-article.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
