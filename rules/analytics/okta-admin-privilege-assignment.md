# Okta admin privilege assignment
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-admin-privilege-assignment

## Description

A user assigned admin privileges to a new user or group.

## Attacker's goals

An attacker is attempting to gain access to sensitive information or systems, while privilege escalation involves their attempt to increase control and access within the system or network.

## Investigative actions

Reach out to the user responsible for the alert to confirm the legitimacy of the activity. Examine the user's actions preceding and following the activation of the alert. Analyze the actions carried out by the user responsible for granting permission.

## Variations (fields that differ from the rule above)

### Abnormal Okta admin privilege assignment with suspicious characteristics
Sev: Low

**Description:**
A suspicious user assignment of admin privileges to a new user or group.
