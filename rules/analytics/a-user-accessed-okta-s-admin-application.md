# A user accessed Okta's admin application
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Domain or Tenant Policy Modification (T1484); Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-accessed-okta-s-admin-application

## Description

An attempt to access Okta's admin management application.

## Attacker's goals

Adversaries are attempting to infiltrate Okta's administrative application, a breach that could lead to the manipulation of authentication procedures, creation of persistent user accounts, and various activities aiding in the compromise of additional assets.

## Investigative actions

Reach out to the user responsible for the alert to confirm the legitimacy of the activity. Examine the user's actions preceding and following the activation of the alert. Assess the reputation of the IP address along with that of the Autonomous System Number (ASN).

## Variations (fields that differ from the rule above)

### Suspicious Okta Admin App Access Attempt
Sev: Low

**Description:**
A user attempted to access the Okta Admin Application in a suspicious way.
