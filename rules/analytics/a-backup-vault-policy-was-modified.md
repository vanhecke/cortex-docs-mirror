# A Backup vault policy was modified
Sev: Low
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-backup-vault-policy-was-modified

## Description

A cloud identity has modified backup vault access policy.

## Attacker's goals

Manipulate access to a backup vault.

## Investigative actions

Check if the {identity_name} intended to modify the backup vault policy. Check additional activity by {identity_name}.
