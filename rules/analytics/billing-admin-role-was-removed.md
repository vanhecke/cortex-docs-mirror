# Billing admin role was removed
Sev: Low
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/billing-admin-role-was-removed

## Description

Sensitive Action - Billing admin role was removed.

## Attacker's goals

Prevent billing notifications from being sent to the billing admin.

## Investigative actions

Check if the identity intended to remove the billing admin. Check if the identity performed additional malicious operations in the cloud environment.
