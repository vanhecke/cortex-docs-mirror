# An Azure virtual network was modified
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-virtual-network-was-modified

## Description

An Azure virtual network has been modified or deleted.

## Attacker's goals

Manipulate, interrupt, or destroy data.

## Investigative actions

Verify whether the identity should be making this action.* Check the audit logs for any suspicious activity related to the virtual network.
