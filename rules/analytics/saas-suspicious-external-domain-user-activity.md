# SaaS suspicious external domain user activity
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: External Remote Services (T1133)
ReqData: Google Workspace Audit Logs; Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/saas-suspicious-external-domain-user-activity

## Description

An operation was performed by an identity. This identity belongs to a domain that was not seen in the organization before.

## Attacker's goals

Gain their initial foothold within the organization and explore the environment to achieve their target.

## Investigative actions

Investigate the external domain name. Check the identity activity in the organization.

## Variations (fields that differ from the rule above)

### Suspicious external user activity detected from a domain first seen in the organization
Sev: Low

**Description:**
An operation was performed by an identity. This identity belongs to a domain that was not seen in the organization, both in cloud and SaaS environments.
