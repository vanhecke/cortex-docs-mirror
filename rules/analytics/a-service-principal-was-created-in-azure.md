# A Service Principal was created in Azure
Sev: Informational
Tactic: Initial Access (TA0001); Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-service-principal-was-created-in-azure

## Description

A Service Principal was created in Azure. This could indicate a malicious actor attempting to gain access to a resource.

## Attacker's goals

Access user data.* Gain control of the Azure environment.

## Investigative actions

Check the Service Principal to ensure it has the correct access rights.* Review the Azure Activity Log to determine the source of the Service Principal creation.
