# Lab: Send ISE authentication events to the SIEM

Module 6 · Lesson 6.9 · Use case UC59

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Make sure the auditor's question can be answered outside ISE. You create the target, map Passed Authentications, Failed Attempts and RADIUS Accounting to it, test a success and a failure and see what happens when the mapping is removed.

![Lab topology](topology.svg)

## Background

- Targets say where: a remote logging target defines the SIEM address, the transport and the facility code. Categories say what: ISE groups events into logging categories such as Passed Authentications, Failed Attempts and RADIUS Accounting.
- The mapping is the gatekeeper. A category is sent only to the targets you map it to, so creating a target alone sends nothing.
- ISE sends each event as a syslog message tagged with a message code and a severity. Without RADIUS Accounting the SIEM sees logins but not complete sessions.
- Transport options: UDP syslog (the default, usual port 514), TCP syslog for reliable delivery, and secure syslog, which is TCP with TLS and needs ISE to trust the SIEM certificate.

## Prerequisites

- A lab ISE, a lab SIEM or syslog collector and a test user (never production).

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<TARGET_NAME>` | the remote logging target |
| `<SIEM_ADDRESS>` | the lab SIEM or collector |
| `<SIEM_PORT>` | the port the collector listens on |
| `<FACILITY_CODE>` | syslog facility code, for example LOCAL6 |
| `<PSN_NAME>` | the PSN that handles the test authentications |

## Steps

### Part 1: Build

1. Create the target under Administration > System > Logging > Remote Logging Targets > Add: name `<TARGET_NAME>`, type (UDP, TCP or Secure Syslog), `<SIEM_ADDRESS>`, `<SIEM_PORT>` and `<FACILITY_CODE>`.
2. Raise the maximum message length above the default of 1024 bytes so the SIEM does not receive truncated messages. Check the allowed range in the guide for your ISE version.
3. Under Administration > System > Logging > Logging Categories, edit Passed Authentications, Failed Attempts and RADIUS Accounting and move `<TARGET_NAME>` from Available to Selected. Save each one.
4. Make sure the collector listens on the same transport and port as the target.

### Part 2: Prove it

5. Start a TCP Dump on `<PSN_NAME>` (Operations > Troubleshoot > Diagnostic Tools > General Tools > TCP Dump), filtered on the SIEM address.
6. Log in successfully with the test user. Confirm syslog packets leave ISE and a Passed Authentications event reaches the SIEM.
7. Log in with a wrong password and confirm a Failed Attempts event arrives.
8. Negative test: remove the target from Passed Authentications, repeat the login and observe that nothing is sent. Restore the mapping.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab target and its category mappings and stop the packet capture.

## References

- [Configure an external syslog server on ISE](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/222223-configure-external-syslog-server-on-ise.html)
- [ISE 3.4 Administrator Guide — Maintain and Monitor](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_maintain_monitor.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
