# User added a new device to Okta Verify instance
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-added-a-new-device-to-okta-verify-instance

## Description

The user has successfully registered a new device with the Okta Verify application.

## Attacker's goals

Attackers may exploit the device registration process in Okta by registering unauthorized devices, thereby gaining access to sensitive resources and user accounts within an organization.

## Investigative actions

Reach out to the user responsible for the device registration to confirm its legitimacy. Examine the user's actions preceding and following the activation of the alert. Assess the reputation of the IP address along with that of the Autonomous System Number (ASN). Make sure the IP address is not showing any abnormal activity. Monitor the activity from the new registered device and ensure that it matches the user's normal activity.

## Variations (fields that differ from the rule above)

### Suspicious device enrollment to Okta
Sev: Low

**Description:**
A new device was registered on Okta with suspicious characteristics, which increased the alert severity.
