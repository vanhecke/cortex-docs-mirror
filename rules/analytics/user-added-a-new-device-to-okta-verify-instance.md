# User added a new device to Okta Verify instance

ID: analytics/user-added-a-new-device-to-okta-verify-instance
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

The user has successfully registered a new device with the Okta Verify application.

## Goal

Attackers may exploit the device registration process in Okta by registering unauthorized devices, thereby gaining access to sensitive resources and user accounts within an organization.

## Response

Reach out to the user responsible for the device registration to confirm its legitimacy. Examine the user's actions preceding and following the activation of the alert. Assess the reputation of the IP address along with that of the Autonomous System Number (ASN). Make sure the IP address is not showing any abnormal activity. Monitor the activity from the new registered device and ensure that it matches the user's normal activity.

## Variation 1: Suspicious device enrollment to Okta

Name: Suspicious device enrollment to Okta
Severity: Low
Description: A new device was registered on Okta with suspicious characteristics, which increased the alert severity.
