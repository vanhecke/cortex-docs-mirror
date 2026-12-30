# Successful unusual guest user invitation

ID: analytics/successful-unusual-guest-user-invitation
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity successfully invited a guest user to the tenant with unusual characteristics.

## Goal

An attacker can invite users to for evasion.

## Response

Check who is the invited guest user. Check whether the inviter is permitted to perform such actions. Check if the domain of the invited guest is allowed for invitations in the organization.

## Variation 1: Rare successful guest invitation in the organization

Name: Rare successful guest invitation in the organization
Severity: Low
Description: An identity successfully invited a suspicious guest user to the tenant.
