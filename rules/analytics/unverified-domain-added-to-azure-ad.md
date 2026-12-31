# Unverified domain added to Azure AD
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/unverified-domain-added-to-azure-ad

## Description

A new unverified domain was added to Azure AD.

## Attacker's goals

An attacker attempts to change Active Directory configuration for persistence or defense evasion.

## Investigative actions

Check if the new domain is known for the organization. Check whether the user changing the configuration is permitted. Monitor network activity to and from the added domain.

## Variations (fields that differ from the rule above)

### Rare unverified domain addition to Azure AD
Sev: Low
