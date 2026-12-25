# ISE labs

Hands-on lab scenarios for the **Cisco ISE and Zero Trust Access** use-case series on the
[Hexward Labs YouTube channel](https://www.youtube.com/@nizartuanku).

Each lab folder holds the scenario and topology, free to use. Work out the fix or design yourself, then check it against the Study Pack. All environment-specific values are placeholders, so nothing here contains real tenant data or secrets.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

Looking for the firewall side? See [fmc-ftd-labs](https://github.com/nizartuanku/fmc-ftd-labs).

## Studying for 300-715 SISE?

Start with the [300-715 exam checklist](EXAM-BLUEPRINT.md): every v1.2 exam topic mapped to a lab in this repository.

Fixing a live issue instead? The [troubleshooting index](TROUBLESHOOTING.md) (75 symptoms) is part of the Study Pack.

Wondering what the paid notes look like? Read a [free sample lesson](SAMPLE-LESSON.md) (1.4 rolling out 802.1X without lockouts), complete and unedited.

1. Watch the free use-case series: [Cisco 300-715 SISE Study Series](https://www.youtube.com/playlist?list=PLA1JKX2CiVPk)
2. Take the matching lab scenario in this repository
3. Want the complete notes, worked scenarios, checklists and quizzes in one guided path? See the [Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=ise_labs&utm_content=top)

## Free here vs in the Study Pack

| | Free (GitHub and YouTube) | [Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=ise&utm_content=compare) |
|---|---|---|
| Video lesson | Yes | Yes |
| Lab scenario and topology | Yes | Yes |
| Goal, prerequisites and task list | No | Yes |
| Step-by-step solution | No | Yes |
| Verification checklist | No | Yes |
| Troubleshooting by symptom, plus the full index | No | Yes |
| Written notes and a quiz per lesson | No | Yes |

## Labs

| Lab | Lesson | Scenario |
|---|---|---|
| [uc01-employees-in-guests-out](labs/uc01-employees-in-guests-out/) | Module 1 Lesson 1.1 | Employees in, guests out on one port |
| [uc02-profile-and-isolate-an-unknown-device](labs/uc02-profile-and-isolate-an-unknown-device/) | Module 1 Lesson 1.2 | Profile an unknown device and isolate it |
| [uc03-quarantine-and-remediate-a-noncompliant-laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/) | Module 1 Lesson 1.3 | Quarantine a non-compliant laptop and release it |
| [uc04-roll-out-8021x-without-lockouts](labs/uc04-roll-out-8021x-without-lockouts/) | Module 1 Lesson 1.4 | Phase one port from monitor mode to closed mode |
| [uc05-contractor-limited-to-two-applications](labs/uc05-contractor-limited-to-two-applications/) | Module 1 Lesson 1.5 | Limit a contractor to two applications with SGTs |
| [uc06-byod-onboarding-for-personal-phones](labs/uc06-byod-onboarding-for-personal-phones/) | Module 1 Lesson 1.6 | BYOD onboarding, from shared password to one certificate per device |
| [uc07-sponsored-guest-with-automatic-expiry](labs/uc07-sponsored-guest-with-automatic-expiry/) | Module 1 Lesson 1.7 | A sponsored guest that expires on its own |
| [uc08-ip-phone-and-pc-on-one-port](labs/uc08-ip-phone-and-pc-on-one-port/) | Module 1 Lesson 1.8 | An IP phone and a PC on one port |
| [uc09-firewall-rules-by-user-not-by-ip](labs/uc09-firewall-rules-by-user-not-by-ip/) | Module 2 Lesson 2.1 | Firewall rules by user, not by IP address |
| [uc10-finance-reaches-the-erp-and-nothing-else](labs/uc10-finance-reaches-the-erp-and-nothing-else/) | Module 2 Lesson 2.2 | Finance reaches the ERP and nothing else |
| [uc11-policy-that-follows-the-user-between-sites](labs/uc11-policy-that-follows-the-user-between-sites/) | Module 2 Lesson 2.3 | Policy that follows the user between sites |
| [uc12-compromised-host-auto-quarantine-from-a-firewall-event](labs/uc12-compromised-host-auto-quarantine-from-a-firewall-event/) | Module 2 Lesson 2.4 | Auto-quarantine a compromised host from a firewall event |
| [uc13-segment-servers-and-iot-without-re-addressing](labs/uc13-segment-servers-and-iot-without-re-addressing/) | Module 2 Lesson 2.5 | Segment servers and IoT without re-addressing |
| [uc14-contractors-captive-portal-or-ise-identity](labs/uc14-contractors-captive-portal-or-ise-identity/) | Module 2 Lesson 2.6 | Contractors, ask ISE first and the user last |
| [uc15-add-a-second-factor-to-the-remote-access-vpn](labs/uc15-add-a-second-factor-to-the-remote-access-vpn/) | Module 3 Lesson 3.1 | Add a second factor to the remote access VPN |
| [uc16-only-compliant-devices-get-vpn-access](labs/uc16-only-compliant-devices-get-vpn-access/) | Module 3 Lesson 3.2 | Only compliant devices get VPN access |
| [uc17-vendor-vpn-access-that-expires-on-its-own](labs/uc17-vendor-vpn-access-that-expires-on-its-own/) | Module 3 Lesson 3.3 | Vendor VPN access that ends on time |
| [uc18-let-entra-id-decide-who-connects-to-the-vpn](labs/uc18-let-entra-id-decide-who-connects-to-the-vpn/) | Module 3 Lesson 3.4 | Let Entra ID decide who connects to the VPN |
| [uc19-split-the-vpn-tunnel-by-user-role](labs/uc19-split-the-vpn-tunnel-by-user-role/) | Module 3 Lesson 3.5 | Split the VPN tunnel by user role |
| [uc20-stop-mfa-fatigue-with-verified-duo-push](labs/uc20-stop-mfa-fatigue-with-verified-duo-push/) | Module 3 Lesson 3.6 | Stop MFA fatigue with Verified Duo Push |
| [uc58-lose-the-primary-pan-and-keep-the-network-running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/) | Module 6 Lesson 6.8 | Lose the primary PAN and keep the network running |
| [uc59-send-ise-authentication-events-to-the-siem](labs/uc59-send-ise-authentication-events-to-the-siem/) | Module 6 Lesson 6.9 | Send ISE authentication events to the SIEM |
| [uc60-map-the-design-to-the-right-ise-license-tier](labs/uc60-map-the-design-to-the-right-ise-license-tier/) | Module 6 Lesson 6.10 | Map the design to the right ISE license tier |
| [uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud](labs/uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud/) | Module 7 Lesson 7.7 | Share ISE identity with cloud security through pxGrid Cloud |
| [uc62-run-the-same-firewall-policy-in-aws-and-azure](labs/uc62-run-the-same-firewall-policy-in-aws-and-azure/) | Module 7 Lesson 7.8 | Run the same firewall policy in AWS and Azure |

## Want more?

These scenarios are the free hands-on part. The full written lessons, self-check questions
with answers and worked scenarios are in the
[Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=ise_labs).

Teach Cisco security or run a study group? The [Hexward Labs affiliate program](https://whop.com/nizar-tuanku/affiliates/) pays 20% on referred sales.

---
*Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
