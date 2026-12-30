# User account delegation change

ID: analytics/user-account-delegation-change
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user account was modified with delegation to a service.

## Goal

An attacker may attempt to control an Active Directory environment.

## Response

Verify this action with the user who performed the change. Check if the account modified is a service account. Follow actions by the user, including TGT and TGS requests. Monitor for anomalous Kerberos activity.

## Variation 1: User account delegation to KRBTGT

Name: User account delegation to KRBTGT
Severity: High
Description: A user account was modified with delegation to the KRBTGT service.
MITRE: Steal or Forge Kerberos Tickets (T1558)
Tactics: Credential Access (TA0006)

## Variation 2: User account delegation to a DC

Name: User account delegation to a DC
Severity: Low
Description: A user account was modified with delegation to a service on a domain controller.
