# Unusual Conditional Access operation for an identity

ID: analytics/unusual-conditional-access-operation-for-an-identity
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process: Conditional Access Policies (T1556.009)
Tactics: Defense Impairment (TA0112)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity attempted to add or update an Azure AD Conditional Access policy.

## Goal

An attacker attempts to change Active Directory configuration for persistence or defense evasion. With a modified Conditional Access policy, an attacker might be able to access the tenant without possible blockage for later access.

## Response

Check implications of the updated policy. Check whether the user changing the configuration is permitted to perform such actions.

## Variation 1: Suspicious Conditional Access operation for an identity

Name: Suspicious Conditional Access operation for an identity
Severity: Low
Description: An identity that doesn't usually modify Azure AD Conditional Access policies successfully modified a policy.
