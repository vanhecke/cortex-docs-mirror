# Identity assigned an Azure AD Administrator Role
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/identity-assigned-an-azure-ad-administrator-role

## Description

An identity was assigned an Azure AD Administrator role.

## Attacker's goals

An attacker may add additional roles or permissions to an attacker controlled cloud account to maintain persistent access to a tenant.

## Investigative actions

Check if the added account is new to the organization. Check whether the account that added the account to the role is permitted to perform such actions. Check what can be affected by the assigned role* Follow further actions done by the account that was added to the role.

## Variations (fields that differ from the rule above)

### Identity assigned an Azure AD Administrator Role by an Application
Sev: Medium

**Description:**
An identity was assigned an Azure AD Administrator role by an application.

### Suspicious Azure AD Administrator Role assignment
Sev: Low
