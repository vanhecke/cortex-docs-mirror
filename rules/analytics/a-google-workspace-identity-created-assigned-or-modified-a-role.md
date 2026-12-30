# A Google Workspace identity created, assigned or modified a role

ID: analytics/a-google-workspace-identity-created-assigned-or-modified-a-role
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A Google Workspace identity created, assigned or modified a delegated admin role.

## Goal

An adversary may create, assign or modify a role to elevate the permissions of other user accounts and persist in their target's environment.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check the identity's role designation in the organization. Follow further actions done by the account.

## Variation 1: A non-administrative Google Workspace identity created, assigned or modified a role from an unusual ASN

Name: A non-administrative Google Workspace identity created, assigned or modified a role from an unusual ASN
Severity: Low

## Variation 2: A non-administrative Google Workspace identity created, assigned or modified a role

Name: A non-administrative Google Workspace identity created, assigned or modified a role
Severity: Low

## Variation 3: A Google Workspace identity created, assigned or modified a role from an unusual ASN

Name: A Google Workspace identity created, assigned or modified a role from an unusual ASN
Severity: Low
