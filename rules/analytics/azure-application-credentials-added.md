# Azure application credentials added

ID: analytics/azure-application-credentials-added
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Use Alternate Authentication Material (T1550)
Tactics: Persistence (TA0003), Lateral Movement (TA0008)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics

An identity added credentials to an Azure application.

## Goal

An attacker may add certificates or modify authentication methods of an application to authenticate as the application.

## Response

Check if the modified application is new to the organization. Check whether the account that modified the credentials is supposed to perform such actions. Check for possible logins from the application modified. Follow further actions done by the application.

## Variation 1: Suspicious credential operation on an Azure application

Name: Suspicious credential operation on an Azure application
Severity: Medium
Description: An identity added a certificate to an Azure application in a suspicious way.

## Variation 2: Unusual certificate operation on an Azure application

Name: Unusual certificate operation on an Azure application
Severity: Low
Description: An identity added a certificate to an Azure application with some unusual parameters.
