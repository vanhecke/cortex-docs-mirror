# A Google Workspace identity created, assigned or modified a role
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-google-workspace-identity-created-assigned-or-modified-a-role

## Description

A Google Workspace identity created, assigned or modified a delegated admin role.

## Attacker's goals

An adversary may create, assign or modify a role to elevate the permissions of other user accounts and persist in their target's environment.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check the identity's role designation in the organization. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A non-administrative Google Workspace identity created, assigned or modified a role from an unusual ASN
Sev: Low

### A non-administrative Google Workspace identity created, assigned or modified a role
Sev: Low

### A Google Workspace identity created, assigned or modified a role from an unusual ASN
Sev: Low
