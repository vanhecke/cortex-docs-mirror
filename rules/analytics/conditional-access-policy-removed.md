# Conditional Access policy removed

ID: analytics/conditional-access-policy-removed
Severity: Low
Type: analytics_bioc
MITRE: Modify Authentication Process: Conditional Access Policies (T1556.009)
Tactics: Defense Impairment (TA0112)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity removed a Conditional Access policy.

## Goal

An attacker attempts to change Active Directory configuration for persistence or defense evasion. Without a Conditional Access policy, an attacker would be able to access the tenant without possible blockage for later access.

## Response

Check implications of the policy being removed. Check whether the user changing the configuration is permitted to perform such actions.
