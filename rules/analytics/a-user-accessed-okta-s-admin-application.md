# A user accessed Okta's admin application

ID: analytics/a-user-accessed-okta-s-admin-application
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Domain or Tenant Policy Modification (T1484), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

An attempt to access Okta's admin management application.

## Goal

Adversaries are attempting to infiltrate Okta's administrative application, a breach that could lead to the manipulation of authentication procedures, creation of persistent user accounts, and various activities aiding in the compromise of additional assets.

## Response

Reach out to the user responsible for the alert to confirm the legitimacy of the activity. Examine the user's actions preceding and following the activation of the alert. Assess the reputation of the IP address along with that of the Autonomous System Number (ASN).

## Variation 1: Suspicious Okta Admin App Access Attempt

Name: Suspicious Okta Admin App Access Attempt
Severity: Low
Description: A user attempted to access the Okta Admin Application in a suspicious way.
