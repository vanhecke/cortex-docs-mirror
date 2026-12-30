# Identity assigned an Azure AD Administrator Role

ID: analytics/identity-assigned-an-azure-ad-administrator-role
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics

An identity was assigned an Azure AD Administrator role.

## Goal

An attacker may add additional roles or permissions to an attacker controlled cloud account to maintain persistent access to a tenant.

## Response

Check if the added account is new to the organization. Check whether the account that added the account to the role is permitted to perform such actions. Check what can be affected by the assigned role* Follow further actions done by the account that was added to the role.

## Variation 1: Identity assigned an Azure AD Administrator Role by an Application

Name: Identity assigned an Azure AD Administrator Role by an Application
Severity: Medium
Description: An identity was assigned an Azure AD Administrator role by an application.

## Variation 2: Suspicious Azure AD Administrator Role assignment

Name: Suspicious Azure AD Administrator Role assignment
Severity: Low
