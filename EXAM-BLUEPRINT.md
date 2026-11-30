# 300-715 SISE exam checklist (v1.2)

Every topic in the official Cisco 300-715 v1.2 exam outline, mapped to the free hands-on lab in this
repository that practices it. Tick a box when you can do the task without notes.

**Lab coverage: 21 of 28 topics.** Topics marked *no lab yet* are on the list for new labs.

How to use it:

1. Pick a topic and watch the matching lesson in the free [300-715 Study Series](https://www.youtube.com/playlist?list=PLA1JKX2CiVPk).
2. Do the lab on lab equipment or a virtual lab, never production.
3. Tick the box only when the lab's verification checklist passes.

## 1.0 Architecture and Deployment (10%)

- [ ] **1.1** Personas: [Lose the primary PAN and keep running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/)
- [ ] **1.2** Deployment options: [Lose the primary PAN and keep running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/), [Map the design to the right license tier](labs/uc60-map-the-design-to-the-right-ise-license-tier/)
- [ ] **1.3** Hardware and virtual machine performance specifications: *no lab yet*
- [ ] **1.4** Zero-touch provisioning: *no lab yet*

## 2.0 Policy Enforcement (25%)

- [ ] **2.1** Native AD and LDAP: *no lab yet*
- [ ] **2.2** Identity stores: LDAP, AD, PKI, multifactor, local: [BYOD onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/), [Add a second factor to the VPN](labs/uc15-add-a-second-factor-to-the-remote-access-vpn/), [Let Entra ID decide who connects](labs/uc18-let-entra-id-decide-who-connects-to-the-vpn/), [Stop MFA fatigue with Verified Duo Push](labs/uc20-stop-mfa-fatigue-with-verified-duo-push/)
- [ ] **2.3** Wireless network access with 802.1X: [Employees in, guests out](labs/uc01-employees-in-guests-out/)
- [ ] **2.4** Wired 802.1X and IBNS 2.0: monitor, low impact, closed mode: [Roll out 802.1X without lockouts](labs/uc04-roll-out-8021x-without-lockouts/)
- [ ] **2.4.d** Host mode: [IP phone and PC on one port](labs/uc08-ip-phone-and-pc-on-one-port/)
- [ ] **2.5** MAB: [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/), [IP phone and PC on one port](labs/uc08-ip-phone-and-pc-on-one-port/)
- [ ] **2.6** Cisco TrustSec: [Contractor limited to two applications](labs/uc05-contractor-limited-to-two-applications/), [Finance reaches the ERP and nothing else](labs/uc10-finance-reaches-the-erp-and-nothing-else/), [Policy that follows the user between sites](labs/uc11-policy-that-follows-the-user-between-sites/), [Segment servers and IoT without re-addressing](labs/uc13-segment-servers-and-iot-without-re-addressing/)
- [ ] **2.7** Authentication and authorization policies and profiles: [Employees in, guests out](labs/uc01-employees-in-guests-out/), [Quarantine and remediate a noncompliant laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/)

## 3.0 Web Auth and Guest Services (15%)

- [ ] **3.1** Web authentication: [Employees in, guests out](labs/uc01-employees-in-guests-out/)
- [ ] **3.2** Guest access services: [Employees in, guests out](labs/uc01-employees-in-guests-out/), [Sponsored guest with automatic expiry](labs/uc07-sponsored-guest-with-automatic-expiry/)
- [ ] **3.3** Sponsor and guest portals: [Sponsored guest with automatic expiry](labs/uc07-sponsored-guest-with-automatic-expiry/)

## 4.0 Profiler (15%)

- [ ] **4.1** Profiler services: [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/)
- [ ] **4.2** Probes: [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/)
- [ ] **4.3** CoA: [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/), [Auto-quarantine from a firewall event](labs/uc12-compromised-host-auto-quarantine-from-a-firewall-event/)
- [ ] **4.4** Endpoint identity management: [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/)

## 5.0 BYOD (15%)

- [ ] **5.1** BYOD use cases, components and flow: [BYOD onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/)
- [ ] **5.2** BYOD onboarding with the internal CA: [BYOD onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/)
- [ ] **5.3** Certificates for BYOD: [BYOD onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/)
- [ ] **5.4** BYOD device lifecycle operations: *no lab yet*

## 6.0 Endpoint Compliance (10%)

- [ ] **6.1** Posture services and client provisioning: [Quarantine and remediate a noncompliant laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/), [Only compliant devices get VPN access](labs/uc16-only-compliant-devices-get-vpn-access/)
- [ ] **6.2** Posture conditions, policy and client provisioning: [Quarantine and remediate a noncompliant laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/)
- [ ] **6.3** Posture Work Center: *no lab yet*

## 7.0 Network Access Device Administration (10%)

- [ ] **7.1** AAA protocols: *no lab yet*
- [ ] **7.2** TACACS+ device administration, command authorization and accounting: *no lab yet*

## Going further

- Exam outline source: [Cisco 300-715 v1.2 exam topics](https://learningcontent.cisco.com/documents/marketing/exam-topics/300-715-SISE-v1.2.pdf). Cisco can update it; check the date before you book.
- Studying firewalls too? The [300-710 SNCF checklist](https://github.com/nizartuanku/fmc-ftd-labs/blob/main/EXAM-BLUEPRINT.md) maps the FMC/FTD side.
- Want complete written lessons, worked scenarios and self-check quizzes for each topic in one guided path? See the [Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=blueprint_ise).
- Found a wrong mapping or a missing lab you need most? Open an issue.

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco Systems.*
