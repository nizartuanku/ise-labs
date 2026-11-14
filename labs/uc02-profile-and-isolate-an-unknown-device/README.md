# Lab: Profile an unknown device and isolate it

Module 1 · Lesson 1.2 · Use case UC02

Video series: [Problem](https://youtu.be/8G5imClmkz8) · [Design](https://youtu.be/TQ3u5uZlQV0) · [Configure](https://youtu.be/0jgIzNBzwbE) · [Verify & troubleshoot](https://youtu.be/aNGeTQnldWk)

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Turn identification into enforcement. You connect an unregistered test device, watch ISE profile it, and compare what happens with the global profiler CoA type set to No CoA and then to Reauth.

![Lab topology](topology.svg)

## Background

- Profiling probes collect attributes about the endpoint, for example DHCP, HTTP, RADIUS and MAC (OUI) data. Endpoint profiling policies match them, and each matching condition adds to a certainty factor. One signal is weak, several together are hard to fake.
- The assigned profile, or an endpoint identity group, is then used as a condition in authorization rules.
- A Change of Authorization (CoA) re-applies authorization to the live session so the device moves into its restricted result without waiting for a reconnect.
- The global profiler CoA setting defaults to No CoA, so a newly profiled device keeps its old access until it reconnects. Choose Reauth or Port Bounce under Administration > System > Settings > Profiling.
- Stage to question mapping: probes (did the data reach ISE), profiling policy (what is this device), authorization rule (what should it reach), CoA (has the switch been told).

## Prerequisites

- A lab ISE with profiling probes enabled on the policy service node and a lab switch sending RADIUS and DHCP information to ISE (never production).
- A test device ISE does not know yet, such as a lab printer or a VM with a recognizable DHCP signature.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<ISE_PSN_FQDN>` | the lab policy service node |
| `<INTERFACE>` | lab access port |
| `<PRINTER_GROUP>` | endpoint identity group for the profiled device class |
| `<RESTRICTED_RESULT>` | authorization result for the isolated class, for example a printer VLAN or a dACL to the print server only |

## Steps

### Part 1: Prepare

1. Enable the probes your deployment needs on the policy service node (for example DHCP and RADIUS).
2. Review the endpoint profiling policies for the test device class.
3. Place profiled devices in `<PRINTER_GROUP>` under Administration > Identity Management > Groups > Endpoint Identity Groups, or match the profile directly.
4. Add an authorization rule that uses the group or profile as a condition and returns `<RESTRICTED_RESULT>`.

### Part 2: Identify the device

5. Connect the unknown test device and watch the endpoint go from Unknown to an identified profile in Context Visibility > Endpoints.

### Part 3: Compare CoA types

6. With the global CoA type at No CoA, confirm the session keeps its original access.
7. Change the CoA type to Reauth, repeat the test and confirm a CoA appears in Live Logs and the session receives the restricted authorization.
8. On the switch run `show access-session interface <INTERFACE> details` and confirm the new VLAN or dACL.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Set the global CoA type back to its original value, remove the lab rule and group and delete the test endpoint.

## References

- [ISE Administrator Guide 3.3 — Asset Visibility (profiling)](https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_asset_visibility.html)
- [ISE Profiling Design Guide](https://community.cisco.com/t5/security-knowledge-base/ise-profiling-design-guide/ta-p/3739456)
- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
