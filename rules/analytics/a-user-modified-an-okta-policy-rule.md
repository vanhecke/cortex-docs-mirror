# A user modified an Okta policy rule
Sev: Informational
Tactic: Persistence (TA0003); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Domain or Tenant Policy Modification (T1484); Modify Authentication Process (T1556)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-user-modified-an-okta-policy-rule

## Description

An Okta policy rule was modified by a user, suggesting a potential compromise of the account.

## Attacker's goals

An attacker may attempt to modify an Okta policy rule to weaken an organization's security controls.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate if any other security policies have been changed or removed.

## Variations (fields that differ from the rule above)

### A user modified an Okta policy rule with suspicious characteristics
Sev: Low

**Description:**
An Okta policy rule was modified by a suspicious user, suggesting a potential compromise of the account.
