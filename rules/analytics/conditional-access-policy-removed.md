# Conditional Access policy removed
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process: Conditional Access Policies (T1556.009)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/conditional-access-policy-removed

## Description

An identity removed a Conditional Access policy.

## Attacker's goals

An attacker attempts to change Active Directory configuration for persistence or defense evasion. Without a Conditional Access policy, an attacker would be able to access the tenant without possible blockage for later access.

## Investigative actions

Check implications of the policy being removed. Check whether the user changing the configuration is permitted to perform such actions.
