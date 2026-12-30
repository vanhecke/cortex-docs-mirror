# Exchange DKIM signing configuration disabled

ID: analytics/exchange-dkim-signing-configuration-disabled
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Phishing (T1566)
Tactics: Initial Access (TA0001), Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user disabled an Exchange DomainKeys Identified Mail (DKIM) signing configuration. DKIM helps ensure that emails are authorized and not spoofed.

## Goal

An attacker is attempting to evade detection.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Check for a possible phishing campaign on the organization.

## Variation 1: A recently configured Exchange DKIM signing configuration was disabled

Name: A recently configured Exchange DKIM signing configuration was disabled
Severity: Informational
