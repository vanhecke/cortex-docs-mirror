# Azure domain federation settings modification attempt

ID: analytics/azure-domain-federation-settings-modification-attempt
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001), Domain or Tenant Policy Modification (T1484)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user or application attempted to modify the federation settings of the domain.

## Goal

An attacker attempts to change Active Directory configuration for persistence or defense evasion.

## Response

Check what configuration has been changed. Check whether the user changing the configuration is permitted.

## Variation 1: A successful Azure domain federation settings modification

Name: A successful Azure domain federation settings modification
Severity: Medium
Description: A user or application successfully modified the federation settings of the domain.
