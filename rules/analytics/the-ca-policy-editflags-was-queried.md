# The CA policy EditFlags was queried

ID: analytics/the-ca-policy-editflags-was-queried
Severity: Medium
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Active Directory Certificate Services Analytics

The CA policy EditFlags was queried.

## Goal

Querying this registry value can indicate an attacker is looking for an enabled EDITF_ATTRIBUTESUBJECTALTNAME2 flag. When this flag is enabled, it allows users to request certificates with a Subject Alternate Name(SAN). This can allow an attacker to obtain a certificate with higher privileges.

## Response

Check if the action was allowed by the user. Monitor certificate enrollments with Subject Alternate Names. Check for unusual high privilege users certificate authentications.
