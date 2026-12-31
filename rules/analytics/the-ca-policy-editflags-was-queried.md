# The CA policy EditFlags was queried
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: XDR Agent
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/the-ca-policy-editflags-was-queried

## Description

The CA policy EditFlags was queried.

## Attacker's goals

Querying this registry value can indicate an attacker is looking for an enabled EDITF_ATTRIBUTESUBJECTALTNAME2 flag. When this flag is enabled, it allows users to request certificates with a Subject Alternate Name(SAN). This can allow an attacker to obtain a certificate with higher privileges.

## Investigative actions

Check if the action was allowed by the user. Monitor certificate enrollments with Subject Alternate Names. Check for unusual high privilege users certificate authentications.
