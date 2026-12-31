# Remote usage of VM Service Account token
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal Application Access Token (T1528); Unsecured Credentials (T1552)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/remote-usage-of-vm-service-account-token

## Description

A GCP Service Account token, which is attached to a VM, was used externally of the cloud environment.

## Attacker's goals

Exfiltrate token and abuse it remotely.

## Investigative actions

Check if the service account was attached to a specific VM. Check if the service account was used by a user. Check if the relevant VM is compromised.

## Variations (fields that differ from the rule above)

### Suspicious usage of VM Service Account token
Sev: High
