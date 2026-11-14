# Lab: Auto-quarantine a compromised host from a firewall event

Module 2 · Lesson 2.4 · Use case UC12

Video series: [Problem](https://youtu.be/RhLSifbdzNE) · [Design](https://youtu.be/QL8ihTeiqTM) · [Configure](https://youtu.be/GZ3uTj6dRns) · [Verify & troubleshoot](https://youtu.be/ReR_vUTUE9s)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Close the gap between detection and enforcement. You build the ANC policy and authorization exception in ISE, the remediation instance and correlation policy in the management center, trigger the event and watch the endpoint lose access through a CoA.

![Lab topology](topology.svg)

## Background

- Detection: the management center raises an event that matches a correlation rule. Remediation: the correlation policy triggers a remediation using the ISE ANC module and sends the instruction to ISE over pxGrid. The firewall never talks to the switch.
- ANC policy: ISE applies the configured Adaptive Network Control policy (for example Quarantine) to the endpoint. The ANC policy only marks the endpoint, on its own it blocks nothing.
- Enforcement: an authorization rule that matches that ANC policy gives the endpoint a restricted result and ISE pushes it to the switch with a CoA.
- Every hop can fail silently. An ANC policy with no matching authorization rule changes nothing on the switch. ISE-PIC cannot enforce quarantine (use full ISE) and the pxGrid client must be approved.

## Prerequisites

- A lab ISE (full deployment), a lab firewall management center with a managed firewall and a lab 802.1X or MAB switch (never production).
- ISE connected to the management center as a pxGrid identity source.
- A test endpoint that can generate traffic matching your correlation rule.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ANC_POLICY_NAME>` | the lab ANC policy with action Quarantine |
| `<RESTRICTED_RESULT>` | restricted authorization, for example a dACL that permits only remediation servers |
| `<REMEDIATION_INSTANCE>` | the ISE ANC remediation instance |
| `<CORRELATION_POLICY>` | the lab correlation policy |
| `<INTERFACE>` | lab access port |

## Steps

### Part 1: ISE side

1. Create `<ANC_POLICY_NAME>` under Operations > Adaptive Network Control > Policy List and set its action to Quarantine.
2. Add an authorization rule (usually as an authorization exception above the normal rules) that matches endpoints carrying that ANC policy and returns `<RESTRICTED_RESULT>`.

### Part 2: Management center side

3. Create `<REMEDIATION_INSTANCE>` under Policies > Actions > Instances using the ISE ANC module, and add a remediation that applies the ANC policy.
4. Build a correlation rule for an event you trust, add it to `<CORRELATION_POLICY>`, attach the remediation as the response and activate the policy.

### Part 3: Trigger and verify

5. Connect a test endpoint through the lab port and confirm its normal authorization in ISE.
6. Generate test traffic from the endpoint that matches the correlation rule.
7. Confirm the endpoint appears under the ANC policy, receives the restricted authorization through a CoA and can no longer reach internal hosts.
8. Clear the ANC assignment in ISE, reconnect the endpoint and confirm normal access returns.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Deactivate the correlation policy, remove the remediation instance, the ANC policy and the authorization exception, and clear any ANC assignment.

## References

- [ISE Administrator Guide 3.3 — Maintain and Monitor (Adaptive Network Control)](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_maintain_monitor.html)
- [Management Center 7.6 Administration — Correlation Remediations (PDF)](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/760/management-center-admin-76/correlation-remediations.pdf)
- [Management Center 7.6 — Cisco ISE/ISE-PIC Identity Source](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/identity-ise.html)
- [ISE Administrator Guide 3.5 — pxGrid (PDF)](https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_pxgrid.pdf)
- [Network Access Threat Containment At-a-Glance](https://cisco.com/c/en/us/products/collateral/security/identity-services-engine/network-access-threat-containment-aag.html)
- [Configure Firepower 6.1 pxGrid Remediation with ISE](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/210524-configure-firepower-6-1-pxgrid-remediati.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
