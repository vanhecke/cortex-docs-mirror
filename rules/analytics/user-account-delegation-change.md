# User account delegation change
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-account-delegation-change

## Description

A user account was modified with delegation to a service.

## Attacker's goals

An attacker may attempt to control an Active Directory environment.

## Investigative actions

Verify this action with the user who performed the change. Check if the account modified is a service account. Follow actions by the user, including TGT and TGS requests. Monitor for anomalous Kerberos activity.

## Variations (fields that differ from the rule above)

### User account delegation to KRBTGT
Sev: High
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets (T1558)

**Description:**
A user account was modified with delegation to the KRBTGT service.

### User account delegation to a DC
Sev: Low

**Description:**
A user account was modified with delegation to a service on a domain controller.
