# An Azure virtual network Device was modified

ID: analytics/an-azure-virtual-network-device-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: Azure Audit Log
Modules: Cloud

An Azure virtual network Device was modified or deleted.

## Goal

Gain access to resources within the virtual network. Gain access to sensitive data stored on the virtual network.

## Response

Investigate the Azure portal for the relevant virtual network device and review the changes made to it.* Review the Azure Activity Log for any suspicious activities related to the virtual network device.
