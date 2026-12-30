# Removal of an Azure Owner from an Application or Service Principal

ID: analytics/removal-of-an-azure-owner-from-an-application-or-service-principal
Severity: Low
Type: analytics_bioc
MITRE: Indicator Removal (T1070)
Tactics: Stealth (TA0005)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An Azure Owner was removed from an application or service principal. This may indicate malicious activity or unauthorized access to the application or service.

## Goal

Remove owners from applications for full control of the application or service principal. Manipulate or delete data stored in the Azure environment.

## Response

Check the Azure Activity Log to identify which user removed the Azure Owner.* Check the Azure Role Assignments to identify the current Azure Owners.* Check the Application or Service Principal to identify if any changes have been made.

## Variation 1: Removal of an Azure AD privileged user from an Application or Service Principal

Name: Removal of an Azure AD privileged user from an Application or Service Principal
