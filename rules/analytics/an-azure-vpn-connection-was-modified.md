# An Azure VPN Connection was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-vpn-connection-was-modified

## Description

Modification or removal of an Azure VPN connection was detected. This alert indicates a change to an existing VPN connection or the deletion of an existing connection.

## Attacker's goals

Bypass security measures.

## Investigative actions

Check how Azure VPN Connection was modified.* Verify whether the identity should be making this action.
