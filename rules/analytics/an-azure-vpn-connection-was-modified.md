# An Azure VPN Connection was modified

ID: analytics/an-azure-vpn-connection-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

Modification or removal of an Azure VPN connection was detected. This alert indicates a change to an existing VPN connection or the deletion of an existing connection.

## Goal

Bypass security measures.

## Response

Check how Azure VPN Connection was modified.* Verify whether the identity should be making this action.
