# A user logged on to multiple workstations via Schannel

ID: analytics/a-user-logged-on-to-multiple-workstations-via-schannel
Severity: Informational
Type: analytics
MITRE: Account Manipulation (T1098), Valid Accounts (T1078), Steal or Forge Authentication Certificates (T1649)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004), Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A user logged on to multiple workstations with a certificate via Schannel. This may be indicative of a compromised account.

## Goal

Elevate permissions and establish persistence.

## Response

Verify the activity with the performing user. Check for possible certificate authentications with the subject user. Check if the user logged in to other endpoints via Schannel.

## Variation 1: Rare user authentication with a certificate via Schannel

Name: Rare user authentication with a certificate via Schannel
Severity: Low
Description: A rare user authentication with a certificate via Schannel was observed. This may be indicative of a compromised account.

## Variation 2: Abnormal authentication with a certificate via Schannel

Name: Abnormal authentication with a certificate via Schannel
Description: An abnormal authentication with a certificate via Schannel was observed. This may be indicative of a compromised account.
