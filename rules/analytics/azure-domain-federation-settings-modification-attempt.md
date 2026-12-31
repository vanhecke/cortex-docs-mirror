# Azure domain federation settings modification attempt
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001); Domain or Tenant Policy Modification (T1484)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-domain-federation-settings-modification-attempt

## Description

A user or application attempted to modify the federation settings of the domain.

## Attacker's goals

An attacker attempts to change Active Directory configuration for persistence or defense evasion.

## Investigative actions

Check what configuration has been changed. Check whether the user changing the configuration is permitted.

## Variations (fields that differ from the rule above)

### A successful Azure domain federation settings modification
Sev: Medium

**Description:**
A user or application successfully modified the federation settings of the domain.
