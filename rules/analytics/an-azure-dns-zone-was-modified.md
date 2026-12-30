# An Azure DNS Zone was modified

ID: analytics/an-azure-dns-zone-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol: DNS (T1071.004)
Tactics: Command and Control (TA0011)
Data sources: Azure Audit Log
Modules: Cloud

An Azure DNS zone has been changed or removed, which may indicate malicious activity or a misconfiguration.

## Goal

Take control of DNS zones to redirect traffic to malicious websites.

## Response

Verify whether the identity should be making this action.* Check what Azure DNS zones were changed or removed.
