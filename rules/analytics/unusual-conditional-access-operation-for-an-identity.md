# Unusual Conditional Access operation for an identity
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process: Conditional Access Policies (T1556.009)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-conditional-access-operation-for-an-identity

## Description

An identity attempted to add or update an Azure AD Conditional Access policy.

## Attacker's goals

An attacker attempts to change Active Directory configuration for persistence or defense evasion. With a modified Conditional Access policy, an attacker might be able to access the tenant without possible blockage for later access.

## Investigative actions

Check implications of the updated policy. Check whether the user changing the configuration is permitted to perform such actions.

## Variations (fields that differ from the rule above)

### Suspicious Conditional Access operation for an identity
Sev: Low

**Description:**
An identity that doesn't usually modify Azure AD Conditional Access policies successfully modified a policy.
