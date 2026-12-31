# Exchange DKIM signing configuration disabled
Sev: Low
Tactic: Initial Access (TA0001); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Phishing (T1566)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-dkim-signing-configuration-disabled

## Description

A user disabled an Exchange DomainKeys Identified Mail (DKIM) signing configuration. DKIM helps ensure that emails are authorized and not spoofed.

## Attacker's goals

An attacker is attempting to evade detection.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected. Check for a possible phishing campaign on the organization.

## Variations (fields that differ from the rule above)

### A recently configured Exchange DKIM signing configuration was disabled
Sev: Informational
