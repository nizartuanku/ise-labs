# ISE labs

Hands-on lab outlines for the **Cisco ISE and Zero Trust Access** use-case series on the
[Hexward Labs YouTube channel](https://www.youtube.com/@nizartuanku).

Each lab is a self-contained folder for one real-world use case: goal, prerequisites,
numbered steps, a verification checklist and troubleshooting notes. All environment-specific
values are placeholders (for example `<ISE_PSN_FQDN>`), so nothing here contains real
tenant data, addresses or secrets.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

Looking for the firewall side? See [fmc-ftd-labs](https://github.com/nizartuanku/fmc-ftd-labs).

## Studying for 300-715 SISE?

Start with the [300-715 exam checklist](EXAM-BLUEPRINT.md): every v1.2 exam topic mapped to a lab in this repository.

Fixing a live issue instead? Search the [troubleshooting index](TROUBLESHOOTING.md): 75 symptoms with the likely cause and what to check, each linked to its lab.

Wondering what the paid notes look like? Read a [free sample lesson](SAMPLE-LESSON.md) (1.4 rolling out 802.1X without lockouts), complete and unedited.

1. Watch the free use-case series: [Cisco 300-715 SISE Study Series](https://www.youtube.com/playlist?list=PLA1JKX2CiVPk)
2. Do the matching lab outline in this repository
3. Want the complete notes, worked scenarios, checklists and quizzes in one guided path? See the [Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=ise_labs&utm_content=top)

## Labs

| Lab | Lesson | Topic |
|---|---|---|
| [uc01-employees-in-guests-out](labs/uc01-employees-in-guests-out/) | Module 1 Lesson 1.1 | Return an employee authorization and a guest redirect on the same port or SSID and prove the guest cannot reach internal applications |
| [uc02-profile-and-isolate-an-unknown-device](labs/uc02-profile-and-isolate-an-unknown-device/) | Module 1 Lesson 1.2 | Watch an endpoint move from Unknown to a profile, compare No CoA with Reauth and confirm the restricted authorization is applied |
| [uc03-quarantine-and-remediate-a-noncompliant-laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/) | Module 1 Lesson 1.3 | Build posture requirements and three authorization rules, fail a laptop, fix it and confirm the CoA releases it; then prove Unknown is a designed state |
| [uc04-roll-out-8021x-without-lockouts](labs/uc04-roll-out-8021x-without-lockouts/) | Module 1 Lesson 1.4 | Move one lab port through monitor, low-impact and closed mode and watch a failing client go from passing, to limited, to blocked |
| [uc05-contractor-limited-to-two-applications](labs/uc05-contractor-limited-to-two-applications/) | Module 1 Lesson 1.5 | Tag the contractor session in ISE, publish IP-to-SGT mappings over pxGrid and write firewall rules that allow only two destination SGTs |
| [uc06-byod-onboarding-for-personal-phones](labs/uc06-byod-onboarding-for-personal-phones/) | Module 1 Lesson 1.6 | Onboard a test phone through the BYOD portal, reconnect it with its own certificate and prove rule order decides whether it loops back to onboarding |
| [uc07-sponsored-guest-with-automatic-expiry](labs/uc07-sponsored-guest-with-automatic-expiry/) | Module 1 Lesson 1.7 | Create a short-lived guest type, issue an account as a sponsor, watch it expire and see why a sponsor-specified start date can expire early |
| [uc08-ip-phone-and-pc-on-one-port](labs/uc08-ip-phone-and-pc-on-one-port/) | Module 1 Lesson 1.8 | Configure multi-domain authentication, authorize the phone with the voice attribute and prove the phone is treated as a data device without it |
| [uc09-firewall-rules-by-user-not-by-ip](labs/uc09-firewall-rules-by-user-not-by-ip/) | Module 2 Lesson 2.1 | Integrate ISE with the management center over pxGrid, build a passive identity policy and prove a user rule keeps matching after the IP address changes |
| [uc10-finance-reaches-the-erp-and-nothing-else](labs/uc10-finance-reaches-the-erp-and-nothing-else/) | Module 2 Lesson 2.2 | Tag the finance team with an SGT, allow only the ERP destination tag and prove a broad IP rule above it breaks the policy |
| [uc11-policy-that-follows-the-user-between-sites](labs/uc11-policy-that-follows-the-user-between-sites/) | Module 2 Lesson 2.3 | Move a test client to a new address and prove the same user and SGT rules match, then see how an unsubscribed topic leaves a stale mapping |
| [uc12-compromised-host-auto-quarantine-from-a-firewall-event](labs/uc12-compromised-host-auto-quarantine-from-a-firewall-event/) | Module 2 Lesson 2.4 | Chain a correlation rule, the ISE ANC remediation, an ANC policy and an authorization rule so a test endpoint is quarantined by CoA |
| [uc13-segment-servers-and-iot-without-re-addressing](labs/uc13-segment-servers-and-iot-without-re-addressing/) | Module 2 Lesson 2.5 | Put a camera and a server in one subnet, tag them differently, deny the pair in the egress matrix and the firewall and prove the tags before enforcing |
| [uc14-contractors-captive-portal-or-ise-identity](labs/uc14-contractors-captive-portal-or-ise-identity/) | Module 2 Lesson 2.6 | Identify one client passively through ISE, serve a captive portal to an unknown laptop and design the fallback for unidentified non-web traffic |
| [uc15-add-a-second-factor-to-the-remote-access-vpn](labs/uc15-add-a-second-factor-to-the-remote-access-vpn/) | Module 3 Lesson 3.1 | Put a Duo Authentication Proxy between the firewall and the directory so a stolen password alone no longer opens the VPN |
| [uc16-only-compliant-devices-get-vpn-access](labs/uc16-only-compliant-devices-get-vpn-access/) | Module 3 Lesson 3.2 | Start every VPN session restricted, assess the device with the Secure Client posture module and upgrade access with a CoA |
| [uc17-vendor-vpn-access-that-expires-on-its-own](labs/uc17-vendor-vpn-access-that-expires-on-its-own/) | Module 3 Lesson 3.3 | Give vendors their own connection profile with session limits, a Duo policy and an access-hours window, and test each limit |
| [uc18-let-entra-id-decide-who-connects-to-the-vpn](labs/uc18-let-entra-id-decide-who-connects-to-the-vpn/) | Module 3 Lesson 3.4 | Move VPN authentication to SAML with Entra ID, keep MFA central and let a claim pick the firewall group policy |
| [uc19-split-the-vpn-tunnel-by-user-role](labs/uc19-split-the-vpn-tunnel-by-user-role/) | Module 3 Lesson 3.5 | Give each role its own group policy and split tunnel setting, map users at login and exclude cloud domains with dynamic split tunneling |
| [uc20-stop-mfa-fatigue-with-verified-duo-push](labs/uc20-stop-mfa-fatigue-with-verified-duo-push/) | Module 3 Lesson 3.6 | Compare a plain push flood with Verified Duo Push, add risk-based controls and read the Authentication Log |
| [uc58-lose-the-primary-pan-and-keep-the-network-running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/) | Module 6 Lesson 6.8 | Back up the configuration, operational data and internal CA, then promote the secondary admin node and bring the original back as secondary |
| [uc59-send-ise-authentication-events-to-the-siem](labs/uc59-send-ise-authentication-events-to-the-siem/) | Module 6 Lesson 6.9 | Create a remote logging target, map the logging categories to it and prove with a packet capture that passed and failed events arrive |
| [uc60-map-the-design-to-the-right-ise-license-tier](labs/uc60-map-the-design-to-the-right-ise-license-tier/) | Module 6 Lesson 6.10 | List every planned feature, find its tier, compare with the licenses active on the deployment and test one feature on a single endpoint |
| [uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud](labs/uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud/) | Module 7 Lesson 7.7 | Enable pxGrid Cloud on an on-prem ISE node, create the app instance and activate the identity source so cloud policy can use users and SGTs |
| [uc62-run-the-same-firewall-policy-in-aws-and-azure](labs/uc62-run-the-same-firewall-policy-in-aws-and-azure/) | Module 7 Lesson 7.8 | Launch a virtual firewall from the marketplace, onboard it to the cloud-delivered management center and deploy the same access policy |

## Want more?

These outlines are the free hands-on part. The full written lessons, self-check questions
with answers and worked scenarios are in the
[Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=ise_labs).

Teach Cisco security or run a study group? The [Hexward Labs affiliate program](https://whop.com/nizar-tuanku/affiliates/) pays 20% on referred sales.

---
*Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
