# Cisco ISE troubleshooting index

Symptom-first index of every troubleshooting note in this repository. Find the behavior you see,
read the likely cause, then open the lab to reproduce and verify the fix in a lab or virtual environment.

**75 symptoms from 25 labs.** Use your browser's find (Ctrl+F) to search for the error or behavior you see.

**Searchable version:** [hexwardlabs.com/troubleshooting](https://hexwardlabs.com/troubleshooting?src=github#ise) filters all 416 Cisco FTD, FMC and ISE symptoms as you type.

## Sections

- [Network access: 802.1X, MAB, guest, BYOD, posture](#network-access-8021x-mab-guest-byod-posture)
- [Identity firewall and TrustSec](#identity-firewall-and-trustsec)
- [Remote access VPN and MFA](#remote-access-vpn-and-mfa)
- [Operations and resilience](#operations-and-resilience)
- [Cloud and hybrid](#cloud-and-hybrid)

## Network access: 802.1X, MAB, guest, BYOD, posture

| Symptom | Likely cause | What to check | Lab |
|---|---|---|---|
| The guest received an internal address | The VLAN override is not being accepted | Check Allow AAA Override on the 9800 policy profile, reconnect the client and recheck the session | [Employees in guests out](labs/uc01-employees-in-guests-out/troubleshooting.md) |
| The guest matches the employee rule | Rule order or an overly broad condition | Compare the matched rule in Live Logs and move the specific rule above the broad one | [Employees in guests out](labs/uc01-employees-in-guests-out/troubleshooting.md) |
| No VLAN change at all | The profile does not return the three tunnel attributes | Open the profile and confirm the VLAN is set in common tasks | [Employees in guests out](labs/uc01-employees-in-guests-out/troubleshooting.md) |
| The device stays Unknown | The profiling data never reached ISE | Check the probes first, then the DHCP helper or span configuration | [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/troubleshooting.md) |
| The profile is right but access is unchanged | ISE updated its database but never told the switch | Check the global CoA type and CoA settings on the switch | [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/troubleshooting.md) |
| The wrong profile is assigned | Weak or conflicting signals | Look at the endpoint attributes and the certainty factor of the matching policies | [Profile and isolate an unknown device](labs/uc02-profile-and-isolate-an-unknown-device/troubleshooting.md) |
| The laptop stays Unknown | Pre-posture access blocks traffic the agent needs | Check that the pre-posture authorization allows the ISE PSNs, DNS and DHCP | [Quarantine and remediate a noncompliant laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/troubleshooting.md) |
| Compliant but still limited | No CoA after the verdict or the Compliant rule does not match | Check Live Logs for the CoA and the rule order | [Quarantine and remediate a noncompliant laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/troubleshooting.md) |
| The requirement never runs | The posture policy does not apply to the endpoint | Check the policy conditions and the agent provisioning | [Quarantine and remediate a noncompliant laptop](labs/uc03-quarantine-and-remediate-a-noncompliant-laptop/troubleshooting.md) |
| Devices disappeared after closed mode | They were failing during monitor mode and nobody checked the logs | Revert the port to low-impact, fix the credentials, verify success in Live Logs, then retry | [Roll out 802.1X without lockouts](labs/uc04-roll-out-8021x-without-lockouts/troubleshooting.md) |
| A dACL is not applied | The switch has not learned the endpoint IP address | Check device tracking and the switch guide for your release | [Roll out 802.1X without lockouts](labs/uc04-roll-out-8021x-without-lockouts/troubleshooting.md) |
| Everything passes in closed mode | `authentication open` is still configured on the port | Check the running configuration of the interface | [Roll out 802.1X without lockouts](labs/uc04-roll-out-8021x-without-lockouts/troubleshooting.md) |
| The contractor still reaches a server they should not | The source tag is missing or the destination tag never arrived | Confirm the source tag in the ISE session and the connection events, then confirm the SXP topic subscription and published bindings | [Contractor limited to two applications](labs/uc05-contractor-limited-to-two-applications/troubleshooting.md) |
| No source SGT in connection events | Session Directory topic not subscribed or the session is not in ISE | Check the pxGrid subscription and the session in Live Logs | [Contractor limited to two applications](labs/uc05-contractor-limited-to-two-applications/troubleshooting.md) |
| The allow rule never matches | A broader rule above it matches first | Check rule order top-down | [Contractor limited to two applications](labs/uc05-contractor-limited-to-two-applications/troubleshooting.md) |
| The phone onboards and then returns to the onboarding portal | The certificate exists but the policy does not use it yet | Check the authorization rule order: the rule using the certificate authentication profile must be above the redirect rule | [Byod onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/troubleshooting.md) |
| The portal never appears | The redirect or redirect ACL is missing or wrong | Check the authorization result and the redirect ACL on the controller | [Byod onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/troubleshooting.md) |
| The certificate is rejected | The policy set does not trust the issuing authority | Check the certificate authentication profile and the trusted certificates | [Byod onboarding for personal phones](labs/uc06-byod-onboarding-for-personal-phones/troubleshooting.md) |
| The visitor arrived and the account was already expired | The clock started at a sponsor-specified date and the duration was short | Check when the clock started; use from first login for walk-in visitors or correct the date and duration | [Sponsored guest with automatic expiry](labs/uc07-sponsored-guest-with-automatic-expiry/troubleshooting.md) |
| The guest is never redirected | Redirect profile or redirect ACL is not applied | Check the authorization rule and the controller redirect ACL | [Sponsored guest with automatic expiry](labs/uc07-sponsored-guest-with-automatic-expiry/troubleshooting.md) |
| Expired accounts are still listed | The guest account purge deletes on its own schedule | Check the purge policy schedule; an expired account stops authenticating even before it is purged | [Sponsored guest with automatic expiry](labs/uc07-sponsored-guest-with-automatic-expiry/troubleshooting.md) |
| The phone authenticated but behaves like a PC | The voice attribute is missing | Enable Voice Domain Permission in the phone's authorization profile, then check the host mode | [Ip phone and PC on one port](labs/uc08-ip-phone-and-pc-on-one-port/troubleshooting.md) |
| Only one session appears on the port | The host mode does not allow two domains | Check authentication host-mode on the interface | [Ip phone and PC on one port](labs/uc08-ip-phone-and-pc-on-one-port/troubleshooting.md) |
| The phone has no voice VLAN | The port has no voice VLAN configured | Check switchport voice vlan on the interface | [Ip phone and PC on one port](labs/uc08-ip-phone-and-pc-on-one-port/troubleshooting.md) |

## Identity firewall and TrustSec

| Symptom | Likely cause | What to check | Lab |
|---|---|---|---|
| The rule names the right group but never matches | No user-to-IP mapping, so traffic falls to the default action | Check that the identity policy is attached to the access control policy and that the management center is subscribed to the Session Directory topic | [Firewall rules by user not by IP](labs/uc09-firewall-rules-by-user-not-by-ip/troubleshooting.md) |
| The integration stays pending | The pxGrid client was not approved in ISE | Approve it under Administration > pxGrid Services > Client Management > Clients | [Firewall rules by user not by IP](labs/uc09-firewall-rules-by-user-not-by-ip/troubleshooting.md) |
| No user and group objects to pick | No Active Directory realm on the management center | Add and sync the realm first | [Firewall rules by user not by IP](labs/uc09-firewall-rules-by-user-not-by-ip/troubleshooting.md) |
| The finance tag is present but the user still reaches another server | An earlier, broader allow rule wins | Look at the rules above yours and move the SGT rules above the general allow rules | [Finance reaches the ERP and nothing else](labs/uc10-finance-reaches-the-erp-and-nothing-else/troubleshooting.md) |
| No source SGT in connection events | Mappings are not published or the topics are not subscribed | Check publishing on pxGrid and the subscriptions | [Finance reaches the ERP and nothing else](labs/uc10-finance-reaches-the-erp-and-nothing-else/troubleshooting.md) |
| The ERP is blocked for finance too | The destination has no tag | Check the static mapping of the ERP IP address | [Finance reaches the ERP and nothing else](labs/uc10-finance-reaches-the-erp-and-nothing-else/troubleshooting.md) |
| The old IP still has her rights or the firewall enforces the old address | Session updates are not reaching the management center over pxGrid | Check that the pxGrid client is approved and the Session Directory topic is subscribed, then retest | [Policy that follows the user between sites](labs/uc11-policy-that-follows-the-user-between-sites/troubleshooting.md) |
| SGT conditions never match | SXP bindings are not published | Enable Publish SXP bindings on pxGrid | [Policy that follows the user between sites](labs/uc11-policy-that-follows-the-user-between-sites/troubleshooting.md) |
| The new address never appears in Active Sessions | The client did not re-authenticate | Check the session in ISE Live Logs | [Policy that follows the user between sites](labs/uc11-policy-that-follows-the-user-between-sites/troubleshooting.md) |
| ISE shows the ANC policy but the host still connects normally | No authorization rule matches the ANC policy, or it sits below the rule that normally matches the endpoint | Check that a rule actually matches the ANC policy and sits above the normal rule | [Compromised host auto quarantine from a firewall event](labs/uc12-compromised-host-auto-quarantine-from-a-firewall-event/troubleshooting.md) |
| The remediation fails or never reaches ISE | The deployment is ISE-PIC (cannot enforce quarantine) or the pxGrid client is not approved | Use full ISE and approve the client under Administration > pxGrid Services > Client Management > Clients | [Compromised host auto quarantine from a firewall event](labs/uc12-compromised-host-auto-quarantine-from-a-firewall-event/troubleshooting.md) |
| The correlation policy never fires | The policy is not activated or the rule does not match the test traffic | Check that the policy is active and review the event | [Compromised host auto quarantine from a firewall event](labs/uc12-compromised-host-auto-quarantine-from-a-firewall-event/troubleshooting.md) |
| The source tag is present but the firewall has no destination tag | The management center is not subscribed to the SXP topic, bindings are not published, the ISE version is not supported or ISE-PIC is used | Check the SXP topic subscription, Publish SXP bindings on pxGrid and the supported version | [Segment servers and IOT without re addressing](labs/uc13-segment-servers-and-iot-without-re-addressing/troubleshooting.md) |
| The wrong team is blocked | A tag or mapping is wrong and enforcement started first | Prove the mappings before enforcing | [Segment servers and IOT without re addressing](labs/uc13-segment-servers-and-iot-without-re-addressing/troubleshooting.md) |
| The switch does not enforce the SGACL | The device never learned the bindings | Check the SXP connection and the sgt-map | [Segment servers and IOT without re addressing](labs/uc13-segment-servers-and-iot-without-re-addressing/troubleshooting.md) |
| The portal never shows for HTTPS sites | The traffic is not decrypted | Apply a decrypt-resign rule to it | [Contractors captive portal or ISE identity](labs/uc14-contractors-captive-portal-or-ise-identity/troubleshooting.md) |
| The portal never shows at all | The interface is not routed or the identity rule does not use Active Authentication | Confirm the interface mode and the rule action | [Contractors captive portal or ISE identity](labs/uc14-contractors-captive-portal-or-ise-identity/troubleshooting.md) |
| Non-web traffic from the laptop is not handled as expected | No fallback rule for unidentified hosts | Write the rule and choose allow or block deliberately | [Contractors captive portal or ISE identity](labs/uc14-contractors-captive-portal-or-ise-identity/troubleshooting.md) |

## Remote access VPN and MFA

| Symptom | Likely cause | What to check | Lab |
|---|---|---|---|
| Password accepted and push arrives, but the login times out | The RADIUS timeout is too short for the push approval | Edit the RADIUS server group for the proxy, set at least 60 seconds, deploy and retest | [Add a second factor to the remote access VPN](labs/uc15-add-a-second-factor-to-the-remote-access-vpn/troubleshooting.md) |
| The proxy log is empty | The request never reached the proxy: wrong address, shared secret or port between firewall and proxy | Check the server group settings and reachability from the firewall to the proxy | [Add a second factor to the remote access VPN](labs/uc15-add-a-second-factor-to-the-remote-access-vpn/troubleshooting.md) |
| The password is rejected before any push | The proxy cannot validate the primary credentials against the directory or ISE | Check the proxy client block and test the directory account directly | [Add a second factor to the remote access VPN](labs/uc15-add-a-second-factor-to-the-remote-access-vpn/troubleshooting.md) |
| The session is stuck in Unknown | The posture module cannot reach ISE: the redirect ACL on the firewall or the client provisioning policy is wrong | Check the redirect ACL and the client provisioning policy, then reconnect | [Only compliant devices get VPN access](labs/uc16-only-compliant-devices-get-vpn-access/troubleshooting.md) |
| The device is Compliant in ISE but access stays limited | The CoA is not applied | Confirm dynamic authorization is enabled on the RADIUS server group and the firewall receives and applies the CoA | [Only compliant devices get VPN access](labs/uc16-only-compliant-devices-get-vpn-access/troubleshooting.md) |
| The non-compliant laptop gets full access | The authorization rule for NonCompliant is missing or below a broader rule | Review rule order in the VPN policy set | [Only compliant devices get VPN access](labs/uc16-only-compliant-devices-get-vpn-access/troubleshooting.md) |
| The vendor session stays up all night | The group policy maximum connection time is still unlimited | Set an explicit value in minutes and deploy | [Vendor VPN access that expires on its own](labs/uc17-vendor-vpn-access-that-expires-on-its-own/troubleshooting.md) |
| An off-hours login still works | The RADIUS server does not return the access-hours attribute, or the named time range does not exist on the firewall | Check the attribute in the authorization result and the time range on the firewall | [Vendor VPN access that expires on its own](labs/uc17-vendor-vpn-access-that-expires-on-its-own/troubleshooting.md) |
| Shared vendor credentials work from two places | No simultaneous login limit in the group policy | Set simultaneous login per user | [Vendor VPN access that expires on its own](labs/uc17-vendor-vpn-access-that-expires-on-its-own/troubleshooting.md) |
| Login works but everyone lands in the same default group policy | The cisco_group_policy claim is missing, or the user receives more than one value | Send exactly one value per user, or use an authorization server to choose the policy | [Let entra ID decide who connects to the VPN](labs/uc18-let-entra-id-decide-who-connects-to-the-vpn/troubleshooting.md) |
| Login fails after the browser step | The IdP certificate or the SAML URLs do not match on both sides | Recheck the certificate and every URL on both sides, character by character | [Let entra ID decide who connects to the VPN](labs/uc18-let-entra-id-decide-who-connects-to-the-vpn/troubleshooting.md) |
| The browser never opens | The connection profile is not set to SAML or the change was not deployed | Confirm the authentication method and deploy | [Let entra ID decide who connects to the VPN](labs/uc18-let-entra-id-decide-who-connects-to-the-vpn/troubleshooting.md) |
| Every user gets the same routes | The mapping is wrong: the attribute value does not match the group policy name exactly | Compare the attribute value with the group policy name character by character | [Split the VPN tunnel by user role](labs/uc19-split-the-vpn-tunnel-by-user-role/troubleshooting.md) |
| Dynamic split breaks the session or is ignored | Wildcard entries, or the client platform does not support dynamic split tunneling | Use plain domain names, check the Secure Client release notes and plan a static split fallback | [Split the VPN tunnel by user role](labs/uc19-split-the-vpn-tunnel-by-user-role/troubleshooting.md) |
| Sales traffic still goes through the tunnel | The sales user landed in the admins policy | Check the assigned group policy in active sessions | [Split the VPN tunnel by user role](labs/uc19-split-the-vpn-tunnel-by-user-role/troubleshooting.md) |
| The phone still shows a plain approve button | The policy that requires Verified Duo Push does not apply to this application or user | Check which policy applies to the application and the user group | [Stop MFA fatigue with verified Duo push](labs/uc20-stop-mfa-fatigue-with-verified-duo-push/troubleshooting.md) |
| A reported flood but no log entries are found | The log filter is too narrow | Search by user and widen the time range | [Stop MFA fatigue with verified Duo push](labs/uc20-stop-mfa-fatigue-with-verified-duo-push/troubleshooting.md) |
| A user approved one push during the flood | A valid password plus one tap was enough | Treat the password as compromised, reset it and review every session from that approval onward | [Stop MFA fatigue with verified Duo push](labs/uc20-stop-mfa-fatigue-with-verified-duo-push/troubleshooting.md) |

## Operations and resilience

| Symptom | Likely cause | What to check | Lab |
|---|---|---|---|
| Certificates from the internal CA stop being trusted after a restore | The configuration backup excludes the internal CA keys | Import the separately exported Internal CA Store (Import Internal CA Store in the same CLI menu) | [Lose the primary PAN and keep the network running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/troubleshooting.md) |
| A restore fails | The encryption key differs from the one used when the backup was taken | Use the same encryption key that was set at backup time | [Lose the primary PAN and keep the network running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/troubleshooting.md) |
| Automatic failover took far longer than expected | Failover period is the polling interval times the failure polls, plus the promotion time | Recalculate the failover period and plan for minutes, not seconds | [Lose the primary PAN and keep the network running](labs/uc58-lose-the-primary-pan-and-keep-the-network-running/troubleshooting.md) |
| The dump is empty | The category mapping is missing, or you captured on a node that did not handle the authentication | Check the category mapping and capture on the node that processed the login | [Send ISE authentication events to the SIEM](labs/uc59-send-ise-authentication-events-to-the-siem/troubleshooting.md) |
| Packets leave but nothing is stored | ISE and the collector disagree on transport or port, or the secure syslog certificate is not trusted | Align the transport and port and check certificate trust for secure syslog | [Send ISE authentication events to the SIEM](labs/uc59-send-ise-authentication-events-to-the-siem/troubleshooting.md) |
| Messages arrive cut off | The maximum message length is still the default | Raise the message length on the target | [Send ISE authentication events to the SIEM](labs/uc59-send-ise-authentication-events-to-the-siem/troubleshooting.md) |
| The license page looks fine but the feature fails | A tier mismatch: for example posture needs Premier, not Essentials or Advantage | Map the feature to its tier again and compare with the active tiers | [Map the design to the right ISE license tier](labs/uc60-map-the-design-to-the-right-ise-license-tier/troubleshooting.md) |
| TACACS+ does not work on one PSN | No Device Administration license for that PSN, or the Device Admin Service is not enabled | Match the license count to the PSNs and enable the service | [Map the design to the right ISE license tier](labs/uc60-map-the-design-to-the-right-ise-license-tier/troubleshooting.md) |
| A virtual node reports a license problem | The VM license is independent of the feature tiers and is missing | Add the VM license for that node | [Map the design to the right ISE license tier](labs/uc60-map-the-design-to-the-right-ise-license-tier/troubleshooting.md) |

## Cloud and hybrid

| Symptom | Likely cause | What to check | Lab |
|---|---|---|---|
| The identity source never activates | Unsupported ISE version, missing Advantage license or an ISE-PIC deployment | Check the version, the Advantage license and that this is a full ISE deployment | [Share ISE identity with cloud security through pxGrid cloud](labs/uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud/troubleshooting.md) |
| Registration or activation stalls | No outbound port 443 from ISE, or the proxy is not configured | Check outbound 443 and the proxy settings | [Share ISE identity with cloud security through pxGrid cloud](labs/uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud/troubleshooting.md) |
| Activation fails with a rejected code | The OTP expired or the registration was wrong | Repeat the registration from the start and use the new OTP immediately | [Share ISE identity with cloud security through pxGrid cloud](labs/uc61-share-ise-identity-with-cloud-security-through-pxgrid-cloud/troubleshooting.md) |
| Registration stays in a pending setup state | Outbound 443 or 8305 from the device is blocked | Check the network path first, then paste the CLI registration command again | [Run the same firewall policy in AWS and azure](labs/uc62-run-the-same-firewall-policy-in-aws-and-azure/troubleshooting.md) |
| Onboarding is rejected | The FTDv version is not supported for management by the cloud-delivered management center | Check the supported versions in Cisco's documentation | [Run the same firewall policy in AWS and azure](labs/uc62-run-the-same-firewall-policy-in-aws-and-azure/troubleshooting.md) |
| The pasted command fails | The command was edited or truncated | Paste the entire generated command unchanged | [Run the same firewall policy in AWS and azure](labs/uc62-run-the-same-firewall-policy-in-aws-and-azure/troubleshooting.md) |

## Still stuck?

- Work through the full use case, verification steps and quiz in the [Cisco ISE & Zero Trust Access Study Pack](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=troubleshooting_ise).
- Preparing for 300-715 SISE? See the [exam checklist](EXAM-BLUEPRINT.md).
- Found a symptom that is missing? Open an issue.

*Always confirm behavior against the guide for your exact ISE version. Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco Systems.*
