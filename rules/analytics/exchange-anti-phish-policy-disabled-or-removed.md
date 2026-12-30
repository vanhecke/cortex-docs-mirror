# Exchange anti-phish policy disabled or removed

ID: analytics/exchange-anti-phish-policy-disabled-or-removed
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Phishing (T1566)
Tactics: Initial Access (TA0001), Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user disabled or removed an Exchange anti-phish policy, which may indicate evasion of a possible phishing campaign.

## Goal

An attacker is attempting to evade detection.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Check for a possible phishing campaign on the organization.

## Variation 1: Recently configured Exchange anti-phish policy disabled or removed

Name: Recently configured Exchange anti-phish policy disabled or removed
Severity: Informational
