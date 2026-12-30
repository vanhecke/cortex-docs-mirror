# Azure account deletion by a non-standard account

ID: analytics/azure-account-deletion-by-a-non-standard-account
Severity: Low
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An Azure AD account deletion was performed by a user that doesn't typically delete users.

## Goal

Interrupt availability and access to Azure by deleting access accounts.

## Response

Follow further actions by the initiator. Check what services, groups and applications are affected by the deleted user being removed. Check if the deleted user had a privileged role.

## Variation 1: Azure account deletion by a non-standard account with high administrative activity

Name: Azure account deletion by a non-standard account with high administrative activity
Severity: Informational
Description: An Azure AD account deletion was performed by an identity with high administrative activity that doesn't typically delete users.

## Variation 2: A suspicious Azure account deletion by a non-standard account

Name: A suspicious Azure account deletion by a non-standard account
Severity: Medium
Description: An Azure AD account deletion was performed by a user that doesn't typically delete users in a suspicious manner.
