# Device Registration Policy modification

ID: analytics/device-registration-policy-modification
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556)
Tactics: Defense Impairment (TA0112)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity changed the Device Registration policy.

## Goal

An attacker attempts to change Active Directory configuration for persistence or defense evasion. With a modified Device Registration policy, an attacker might be able to access the tenant without possible blockage for later access.

## Response

Check what policy has been changed. Check whether the user changing the configuration is permitted to perform such actions.

## Variation 1: A user modified the Device Registration Policy for the first time

Name: A user modified the Device Registration Policy for the first time
Severity: Low
