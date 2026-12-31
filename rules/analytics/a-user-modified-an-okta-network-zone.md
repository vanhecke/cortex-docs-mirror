# A user modified an Okta network zone
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-user-modified-an-okta-network-zone

## Description

An Okta network zone was modified by a user.

## Attacker's goals

An attacker may attempt to modify an Okta network zone to weaken an organization's security controls.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate if any other network zones have been changed or removed.

## Variations (fields that differ from the rule above)

### The user has made an unusual modification to the Okta Network zone
Sev: Medium

**Description:**
An atypical modification to the Okta Network zone has been performed by the user.

### A user modified an Okta network zone with suspicious characteristics
Sev: Low

**Description:**
An Okta network zone was modified by a user with suspicious characteristics.
