# A user logged on to multiple workstations via Schannel
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004); Credential Access (TA0006)
Tech: Account Manipulation (T1098); Valid Accounts (T1078); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-logged-on-to-multiple-workstations-via-schannel

## Description

A user logged on to multiple workstations with a certificate via Schannel. This may be indicative of a compromised account.

## Attacker's goals

Elevate permissions and establish persistence.

## Investigative actions

Verify the activity with the performing user. Check for possible certificate authentications with the subject user. Check if the user logged in to other endpoints via Schannel.

## Variations (fields that differ from the rule above)

### Rare user authentication with a certificate via Schannel
Sev: Low

**Description:**
A rare user authentication with a certificate via Schannel was observed. This may be indicative of a compromised account.

### Abnormal authentication with a certificate via Schannel

**Description:**
An abnormal authentication with a certificate via Schannel was observed. This may be indicative of a compromised account.
