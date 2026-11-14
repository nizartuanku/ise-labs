# Lab: Share ISE identity with cloud security through pxGrid Cloud

Module 7 · Lesson 7.7 · Use case UC61

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Keep ISE on-premises and still give cloud services its context. You enable pxGrid Cloud, register the deployment, create the app instance and one-time password, activate the identity source for the cloud-delivered management center and sync SGTs to Secure Access.

![Lab topology](topology.svg)

## Background

- pxGrid Cloud is enabled on an on-prem ISE node with the pxGrid persona. ISE opens a secure outbound connection (HTTPS, port 443) to the pxGrid Cloud portal, so you do not open inbound holes in the perimeter.
- The Catalyst Cloud Portal sits in the middle as a secure app store. It creates an app instance and a one-time password (OTP) that links a cloud service to your ISE.
- Security Cloud Control uses that OTP to create and activate the ISE identity source for the cloud-delivered management center, so firewall policy can use live user sessions. Secure Access can receive SGTs from ISE through an integration module.
- Requirements: an ISE version covered by the Cisco guide for this integration, an active Advantage license, a full ISE deployment (ISE-PIC is not supported) and outbound port 443 from ISE, through a proxy if needed (Administration > System > Settings > Proxy).

## Prerequisites

- A lab ISE with an Advantage license and a lab Security Cloud Control or Secure Access tenant (never production).
- A test user who can authenticate through 802.1X or VPN on the lab network.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<PXGRID_NODE>` | the ISE node with the pxGrid persona |
| `<APP_INSTANCE_NAME>` | the app instance for the cloud service |
| `<ONE_TIME_PASSWORD>` | the short-lived OTP, use it at once and never store it |
| `<INTEGRATION_MODULE_NAME>` | the Secure Access integration module |

## Steps

### Part 1: ISE and the portal

1. Under Administration > System > Deployment, open `<PXGRID_NODE>`, enable pxGrid Cloud and register the deployment in the Catalyst Cloud Portal.
2. In the portal app configuration create `<APP_INSTANCE_NAME>` for the cloud service and copy `<ONE_TIME_PASSWORD>`. It is short-lived, so use it right away.

### Part 2: Activate the consumers

3. In Security Cloud Control, as documented in Cisco's cloud-delivered management center guide, go to Policies > Threat Defense > Integration > Other Integrations > Identity > Identity Sources, choose Identity Services Engine (pxGrid Cloud) and complete the activation.
4. In Secure Access go to Platform Management > Platform Integrations, add the integration module `<INTEGRATION_MODULE_NAME>`, enter the OTP from ISE and save. Back on ISE, activate the instance under the pxGrid Integration cloud settings.

### Part 3: Prove it

5. Log in the test user through 802.1X or VPN on the lab network.
6. Generate traffic through the cloud firewall and find the user's identity in the policy events.
7. Check that the SGTs appear in Secure Access, then build a rule on a user or group and on a synced SGT.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Deactivate the identity source and integration module, delete the app instance and disable pxGrid Cloud on the lab node.

## References

- [cdFMC: ISE pxGrid Cloud identity source (ISE 3.4 and later)](https://www.cisco.com/c/en/us/td/docs/security/cdo/cloud-delivered-firewall-management-center-in-cdo/managing-firewall-threat-defense-services-with-cisco-defense-orchestrator/pxgrid-cloud-identity-source_ise3-4.html)
- [Cisco Secure Access integration with ISE](https://www.cisco.com/c/en/us/support/docs/security/secure-access/225897-cisco-secure-access-integration-with.html)
- [pxGrid Cloud Solution Guide — Overview](https://www.cisco.com/c/en/us/td/docs/security/pxgrid_cloud/solution_guide/b_pxgrid_cloud_solution_guide_2024/m_pxcloud_overview_2024.html)
- [Integrate cloud-delivered FMC with ISE](https://www.cisco.com/c/en/us/support/docs/security/secure-firewall-management-center/222886-integrate-cloud-delivered-firewall-manag.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
