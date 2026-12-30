# Unverified domain added to Azure AD

ID: analytics/unverified-domain-added-to-azure-ad
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A new unverified domain was added to Azure AD.

## Goal

An attacker attempts to change Active Directory configuration for persistence or defense evasion.

## Response

Check if the new domain is known for the organization. Check whether the user changing the configuration is permitted. Monitor network activity to and from the added domain.

## Variation 1: Rare unverified domain addition to Azure AD

Name: Rare unverified domain addition to Azure AD
Severity: Low
