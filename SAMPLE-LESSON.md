# Free sample lesson: 1.4 Roll out 802.1X without locking users out

This is one complete use case from the [Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=sample_lesson&utm_campaign=ise_labs), shown exactly as students see it, so you can judge the format before you buy.

- **Lab outline in this repo:** [uc04-roll-out-8021x-without-lockouts](labs/uc04-roll-out-8021x-without-lockouts/)
- **Stuck on 802.1X?** Search the [troubleshooting index](TROUBLESHOOTING.md).

---

**Module 1 · Lesson 1.4** — Use case UC04. Watch the series: [Problem](https://youtu.be/8ODGUXXOruw) · [Design](https://youtu.be/laSA9X0N0VU) · [Configure](https://youtu.be/C0F4dSkgG_o) · [Verify & troubleshoot](https://youtu.be/S7K-hEhRIW0)

## The problem

802.1X is enabled on Friday, and on Monday morning half the floor cannot work. In a one-step cutover the switch blocks traffic until a device passes authentication, so every untested printer, older device or misconfigured laptop is locked out at once. The rushed cutover becomes an outage and the project gets rolled back. **You do not need to cut over in one weekend: phase it. See first, limit second, enforce last.**

## How it works: three phases

1. **Monitor (Open) mode.** Authenticate everyone, but keep the port open with `authentication open`. Traffic passes even if ISE returns a failure, and every attempt is still logged in ISE. The goal is pure visibility: find and fix failing endpoints before anyone is locked out.
2. **Low-Impact mode.** Keep the port open, but limit pre-authentication traffic with a **pre-auth ACL** (the basics, such as DHCP and DNS). After a successful authentication, ISE sends a **downloadable ACL (dACL)** that grants the precise access for that session.
3. **Restricted (Closed) mode.** No access until authentication succeeds. Before authentication, the port only processes 802.1X (EAP) frames.

| Phase | Before authentication | If authentication fails | Goal |
|---|---|---|---|
| Monitor (Open) | All traffic passes | All traffic passes; the failure is logged in ISE | Visibility |
| Low-Impact | Only what the pre-auth ACL permits | Still limited by the pre-auth ACL, not blocked | Limit |
| Closed | Nothing except 802.1X (EAP) | No access | Enforce |

**Design point:** move to the next phase only when authentication results are clean for every device class. Low-Impact is where most deployments should live longer. In monitor mode a failure is invisible to the user, so the ISE logs are the only place you will see it.

## Configure

1. **Global prerequisites (lab switch):** AAA and RADIUS to ISE are already configured (`aaa new-model`, `dot1x system-auth-control`, and a RADIUS server group pointing at the ISE PSNs).
2. **Monitor mode on the access port** (classic IOS-XE syntax; newer releases can also use the `access-session` policy style, so check the switch guide for your release):

```
interface GigabitEthernet1/0/10
 switchport mode access
 authentication port-control auto
 authentication open
 mab
 dot1x pae authenticator
```

3. **Review ISE Live Logs** (Operations > RADIUS > Live Logs) per device class and fix every failure while users remain unaffected.
4. **Low-Impact mode:** add a pre-auth ACL that allows only the basics, and keep `authentication open`:

```
ip access-list extended PRE-AUTH
 permit udp any any eq bootps
 permit udp any any eq domain
 deny   ip any any
!
interface GigabitEthernet1/0/10
 ip access-group PRE-AUTH in
```

5. **dACLs from ISE:** create downloadable ACLs (Policy > Policy Elements > Results > Authorization > Downloadable ACLs) and return them in the authorization profiles. The dACL replaces the pre-auth limits for an authenticated session. dACLs rely on the switch learning the endpoint's IP address (device tracking); confirm this in the switch guide for your release.
6. **Closed mode:** only after the logs are clean, remove `authentication open` from the port.

## Lab: phase one port from monitor to closed

Use a lab ISE and a lab switch or a virtual lab, never production.

1. Configure one port in monitor mode. Connect a working 802.1X client and a client with a deliberately wrong credential. Both pass traffic; Live Logs show one success and one failure.
2. Add the PRE-AUTH ACL (low-impact). The failing client gets only DHCP and DNS; the working client gets its dACL.
3. Fix the failing client and confirm success in Live Logs.
4. Remove `authentication open` (closed). Break the credential again and observe that the client gets no access.

## Verify & troubleshoot

- [ ] ISE Live Logs show successful authentications for **every device class** before enforcement.
- [ ] `show access-session interface <interface> details` shows the method (dot1x or mab), the session status and, in low-impact, the expected dACL.
- [ ] A test device that fails authentication is **limited, not blocked**, in low-impact.
- [ ] Devices disappeared after closed mode? They were failing during monitor mode. Revert the port to low-impact, fix the credentials, verify success in Live Logs, then retry enforcement.

## Check yourself

1. What does `authentication open` change on the port?
2. What is the purpose of monitor mode?
3. In low-impact mode, what limits traffic before authentication, and what replaces it after success?
4. When is it safe to move to closed mode?
5. A test laptop worked in monitor mode and dropped the moment the port went closed. Why, and what do you do?

**Answers:** 1) Traffic passes regardless of the authentication result, while attempts are still logged. 2) Visibility: find and fix authentication failures before enforcing. 3) A pre-auth ACL on the port; after success, a dACL from ISE. 4) When ISE Live Logs show clean, successful authentications for every device class. 5) It was failing authentication all along, hidden by the open port; revert to low-impact, fix it, verify, then enforce again.

## References (Cisco documentation)

- [ISE Secure Wired Access Prescriptive Deployment Guide](https://community.cisco.com/t5/security-knowledge-base/ise-secure-wired-access-prescriptive-deployment-guide/ta-p/3641515)
- [Catalyst 9300 (IOS XE 17.9) — Configuring IEEE 802.1X Port-Based Authentication](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_802_1x_port_based_authentication.html)
- [ISE Administrator Guide 3.4 — Segmentation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-4/admin_guide/b_ise_admin_3_4/b_ISE_admin_segmentation.html)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*

## This was 1 of 62 use cases

The [Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=sample_lesson&utm_campaign=ise_labs) gives you every use case in this format: 802.1X, profiling, posture, guest, BYOD, identity-based firewall policy with FMC/FTD, remote access and MFA, TrustSec, and on-prem vs cloud ZTNA. One payment, every future lesson included.

The labs in this repository stay free either way.
