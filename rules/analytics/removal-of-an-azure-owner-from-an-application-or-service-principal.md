# Removal of an Azure Owner from an Application or Service Principal
Sev: Low
Tactic: Stealth (TA0005)
Tech: Indicator Removal (T1070)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/removal-of-an-azure-owner-from-an-application-or-service-principal

## Description

An Azure Owner was removed from an application or service principal. This may indicate malicious activity or unauthorized access to the application or service.

## Attacker's goals

Remove owners from applications for full control of the application or service principal. Manipulate or delete data stored in the Azure environment.

## Investigative actions

Check the Azure Activity Log to identify which user removed the Azure Owner.* Check the Azure Role Assignments to identify the current Azure Owners.* Check the Application or Service Principal to identify if any changes have been made.

## Variations (fields that differ from the rule above)

### Removal of an Azure AD privileged user from an Application or Service Principal
