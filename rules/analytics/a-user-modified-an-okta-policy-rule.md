# A user modified an Okta policy rule

ID: analytics/a-user-modified-an-okta-policy-rule
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Domain or Tenant Policy Modification (T1484), Modify Authentication Process (T1556)
Tactics: Persistence (TA0003), Defense Impairment (TA0112)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

An Okta policy rule was modified by a user, suggesting a potential compromise of the account.

## Goal

An attacker may attempt to modify an Okta policy rule to weaken an organization's security controls.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate if any other security policies have been changed or removed.

## Variation 1: A user modified an Okta policy rule with suspicious characteristics

Name: A user modified an Okta policy rule with suspicious characteristics
Severity: Low
Description: An Okta policy rule was modified by a suspicious user, suggesting a potential compromise of the account.
