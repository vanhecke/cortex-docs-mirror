# SaaS suspicious external domain user activity

ID: analytics/saas-suspicious-external-domain-user-activity
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Initial Access (TA0001)
Data sources: Google Workspace Audit Logs, Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection

An operation was performed by an identity. This identity belongs to a domain that was not seen in the organization before.

## Goal

Gain their initial foothold within the organization and explore the environment to achieve their target.

## Response

Investigate the external domain name. Check the identity activity in the organization.

## Variation 1: Suspicious external user activity detected from a domain first seen in the organization

Name: Suspicious external user activity detected from a domain first seen in the organization
Severity: Low
Description: An operation was performed by an identity. This identity belongs to a domain that was not seen in the organization, both in cloud and SaaS environments.
