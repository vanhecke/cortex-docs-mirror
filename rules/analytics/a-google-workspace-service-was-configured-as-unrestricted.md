# A Google Workspace service was configured as unrestricted
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Domain or Tenant Policy Modification (T1484)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-google-workspace-service-was-configured-as-unrestricted

## Description

An identity configured a Google Workspace service as unrestricted Apps configured with a trusted or limited access setting can access data for unrestricted services.

## Attacker's goals

Malicious apps can be used to access the organization's Google data.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A Google Workspace service was configured as unrestricted by a suspicious identity
Sev: Low

### A Google Workspace service was configured as unrestricted from an unusual ASN
Sev: Low

### A Google Workspace service was configured as unrestricted by a non-administrative identity
