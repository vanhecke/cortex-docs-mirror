# Billing admin role was removed

ID: analytics/billing-admin-role-was-removed
Severity: Low
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

Sensitive Action - Billing admin role was removed.

## Goal

Prevent billing notifications from being sent to the billing admin.

## Response

Check if the identity intended to remove the billing admin. Check if the identity performed additional malicious operations in the cloud environment.
