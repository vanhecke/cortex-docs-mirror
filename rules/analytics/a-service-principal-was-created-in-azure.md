# A Service Principal was created in Azure

ID: analytics/a-service-principal-was-created-in-azure
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Privilege Escalation (TA0004)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A Service Principal was created in Azure. This could indicate a malicious actor attempting to gain access to a resource.

## Goal

Access user data.* Gain control of the Azure environment.

## Response

Check the Service Principal to ensure it has the correct access rights.* Review the Azure Activity Log to determine the source of the Service Principal creation.
