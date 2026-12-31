# An Azure virtual network Device was modified
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-virtual-network-device-was-modified

## Description

An Azure virtual network Device was modified or deleted.

## Attacker's goals

Gain access to resources within the virtual network. Gain access to sensitive data stored on the virtual network.

## Investigative actions

Investigate the Azure portal for the relevant virtual network device and review the changes made to it.* Review the Azure Activity Log for any suspicious activities related to the virtual network device.
