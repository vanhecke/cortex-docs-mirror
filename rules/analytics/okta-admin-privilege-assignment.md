# Okta admin privilege assignment

ID: analytics/okta-admin-privilege-assignment
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Privilege Escalation (TA0004)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

A user assigned admin privileges to a new user or group.

## Goal

An attacker is attempting to gain access to sensitive information or systems, while privilege escalation involves their attempt to increase control and access within the system or network.

## Response

Reach out to the user responsible for the alert to confirm the legitimacy of the activity. Examine the user's actions preceding and following the activation of the alert. Analyze the actions carried out by the user responsible for granting permission.

## Variation 1: Abnormal Okta admin privilege assignment with suspicious characteristics

Name: Abnormal Okta admin privilege assignment with suspicious characteristics
Severity: Low
Description: A suspicious user assignment of admin privileges to a new user or group.
