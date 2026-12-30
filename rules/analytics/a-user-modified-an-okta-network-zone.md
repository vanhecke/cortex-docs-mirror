# A user modified an Okta network zone

ID: analytics/a-user-modified-an-okta-network-zone
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify System Firewall: Cloud Firewall (T1686.001)
Tactics: Defense Impairment (TA0112)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

An Okta network zone was modified by a user.

## Goal

An attacker may attempt to modify an Okta network zone to weaken an organization's security controls.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate if any other network zones have been changed or removed.

## Variation 1: The user has made an unusual modification to the Okta Network zone

Name: The user has made an unusual modification to the Okta Network zone
Severity: Medium
Description: An atypical modification to the Okta Network zone has been performed by the user.

## Variation 2: A user modified an Okta network zone with suspicious characteristics

Name: A user modified an Okta network zone with suspicious characteristics
Severity: Low
Description: An Okta network zone was modified by a user with suspicious characteristics.
