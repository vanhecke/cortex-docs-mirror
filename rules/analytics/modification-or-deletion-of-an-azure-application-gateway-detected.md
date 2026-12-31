# Modification or Deletion of an Azure Application Gateway Detected
Sev: Informational
Tactic: Persistence (TA0003)
Tech: External Remote Services (T1133)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/modification-or-deletion-of-an-azure-application-gateway-detected

## Description

Modification or Deletion of an Azure Application Gateway Detected. A change has been detected in an Azure Application Gateway. This may indicate unauthorized access or malicious activity.

## Attacker's goals

Gain access to the resources behind the Azure Application Gateway.

## Investigative actions

Check the Azure Application Gateway to identify the changes made. Verify whether the identity should be making this action.
