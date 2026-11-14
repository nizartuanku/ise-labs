# Lab: Stop MFA fatigue with Verified Duo Push

Module 3 · Lesson 3.6 · Use case UC20

Video series: coming soon on the [Hexward Labs channel](https://www.youtube.com/@nizartuanku).

Reference: Cisco ISE documentation listed under References. Check the guide for your exact version.

> **Use a lab ISE and lab network devices (or a virtual lab), never production.**

## Goal

Make the approve button useless to anyone not sitting at the login screen. You trigger several plain pushes, mark one as fraud, require Verified Duo Push with a 6-digit code and prove that a push started by someone else can no longer be completed.

![Lab topology](topology.svg)

## Background

- MFA fatigue (push bombing) means an attacker who already has a valid password keeps sending pushes, hoping the user taps Approve once out of tiredness. One careless tap gives the attacker a session.
- Plain push is a simple approve or deny decision, so its security depends on the user never making a mistake. Verified Duo Push shows a numeric code on the login screen and the user must type that code into Duo Mobile. A push started by someone else cannot be completed.
- Risk-based controls tighten only during an attack: Risk-Based Factor Selection limits users to the most secure factors when Duo detects a pattern such as push harassment, and Risk-Based Remembered Devices ends remembered sessions after an anomalous login.
- Number matching helps but is not the end goal. Phishing-resistant MFA such as passkeys and proximity verification bind the login to a device that is physically present.

## Prerequisites

- A lab Duo account, a test application and a test user with a phone (never production).
- Permission to change the Duo authentication methods policy for the test application only.

Values you will use (keep them as placeholders in anything you share, never commit real values):

| Placeholder | What it is |
|---|---|
| `<TEST_USER>` | the Duo test user |
| `<TEST_APP>` | the Duo test application |
| `<CODE_LENGTH>` | verification code length, 6 digits recommended |
| `<POLICY_NAME>` | the Duo policy applied to the test application |

## Steps

### Part 1: The flood

1. With plain push allowed, start several logins for `<TEST_USER>` on `<TEST_APP>` and deny them on the test phone. Note how the Authentication Log records them.
2. Mark one of the pushes as fraud from Duo Mobile and find that event in the log.

### Part 2: Verified push

3. In `<POLICY_NAME>`, enable Require Verified Duo Push with a code length of `<CODE_LENGTH>`.
4. Enable Risk-Based Factor Selection and Risk-Based Remembered Devices for the test application.
5. Start a new login and confirm the phone now asks for the code shown on the login screen.

### Part 3: Negative test

6. Start a login from one browser and try to approve it on the phone without looking at that browser. The push cannot be completed without the code.
7. In the log, confirm the attempt appears and review the source IP and location.

## Where this lab follows the documentation

The Problem episode says verified push works because the attacker "can't see the victim's physical monitor." It is the other way around. With Verified Duo Push, the code is shown on the screen where the login was started. When the attacker logs in, the code appears on the attacker's screen; the real user never sees it, so they cannot complete a push they did not start. When the real user logs in, they see the code on their own screen and type it into Duo Mobile. The Design episode explains it correctly.

## Check your work

Use [checklist.md](checklist.md). If something does not work, start with
[troubleshooting.md](troubleshooting.md).

## Clean up

Remove the lab policy and test application, and delete the test user.

## References

- [Duo Authentication Methods Security Guide](https://duo.com/docs/authentication-methods-security-guide)
- [Duo Risk-Based Authentication](https://duo.com/docs/risk-based-auth)
- [CISA guidance on phishing-resistant MFA and number matching](https://cisa.gov/news-events/alerts/2022/10/31/cisa-releases-guidance-phishing-resistant-and-numbers-matching)

---
*Always confirm menu paths and behavior against the guide for your exact ISE version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
