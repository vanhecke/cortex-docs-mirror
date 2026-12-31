# Multiple Azure AD admin role removals
Sev: Low
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-azure-ad-admin-role-removals

## Description

An Azure AD identity removed multiple administrators from their roles.

## Attacker's goals

An attacker may want to lock out an organization and retain sole access.

## Investigative actions

Check if the identity performing the actions was authorized to perform them. Check what roles the users were removed from. Check whether the identity is a newly added admin. Check if the identity is operating in its usual manner (location, time, operations)* Check if the identity performed additional operations in the cloud environment that might be malicious.
