# A Google Workspace service was configured as unrestricted

ID: analytics/a-google-workspace-service-was-configured-as-unrestricted
Severity: Informational
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

An identity configured a Google Workspace service as unrestricted Apps configured with a trusted or limited access setting can access data for unrestricted services.

## Goal

Malicious apps can be used to access the organization's Google data.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variation 1: A Google Workspace service was configured as unrestricted by a suspicious identity

Name: A Google Workspace service was configured as unrestricted by a suspicious identity
Severity: Low

## Variation 2: A Google Workspace service was configured as unrestricted from an unusual ASN

Name: A Google Workspace service was configured as unrestricted from an unusual ASN
Severity: Low

## Variation 3: A Google Workspace service was configured as unrestricted by a non-administrative identity

Name: A Google Workspace service was configured as unrestricted by a non-administrative identity
