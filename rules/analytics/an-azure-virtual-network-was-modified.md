# An Azure virtual network was modified

ID: analytics/an-azure-virtual-network-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: Azure Audit Log
Modules: Cloud

An Azure virtual network has been modified or deleted.

## Goal

Manipulate, interrupt, or destroy data.

## Response

Verify whether the identity should be making this action.* Check the audit logs for any suspicious activity related to the virtual network.
