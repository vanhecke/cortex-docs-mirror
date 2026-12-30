# Multiple Azure AD admin role removals

ID: analytics/multiple-azure-ad-admin-role-removals
Severity: Low
Type: analytics
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An Azure AD identity removed multiple administrators from their roles.

## Goal

An attacker may want to lock out an organization and retain sole access.

## Response

Check if the identity performing the actions was authorized to perform them. Check what roles the users were removed from. Check whether the identity is a newly added admin. Check if the identity is operating in its usual manner (location, time, operations)* Check if the identity performed additional operations in the cloud environment that might be malicious.
