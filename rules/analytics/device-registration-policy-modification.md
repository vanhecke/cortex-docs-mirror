# Device Registration Policy modification
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process (T1556)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/device-registration-policy-modification

## Description

An identity changed the Device Registration policy.

## Attacker's goals

An attacker attempts to change Active Directory configuration for persistence or defense evasion. With a modified Device Registration policy, an attacker might be able to access the tenant without possible blockage for later access.

## Investigative actions

Check what policy has been changed. Check whether the user changing the configuration is permitted to perform such actions.

## Variations (fields that differ from the rule above)

### A user modified the Device Registration Policy for the first time
Sev: Low
