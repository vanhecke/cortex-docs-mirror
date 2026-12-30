# Modification or Deletion of an Azure Application Gateway Detected

ID: analytics/modification-or-deletion-of-an-azure-application-gateway-detected
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Cloud

Modification or Deletion of an Azure Application Gateway Detected. A change has been detected in an Azure Application Gateway. This may indicate unauthorized access or malicious activity.

## Goal

Gain access to the resources behind the Azure Application Gateway.

## Response

Check the Azure Application Gateway to identify the changes made. Verify whether the identity should be making this action.
