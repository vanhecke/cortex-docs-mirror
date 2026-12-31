# A user created a pfx file for the first time
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-created-a-pfx-file-for-the-first-time

## Description

A user created a pfx file for the first time.

## Attacker's goals

Attackers may export certificates to pfx files to use them for authentication, persistence or NTLM extraction.

## Investigative actions

Check if the pfx creation is legitimate for the user (testing, IT, etc.). Follow further actions done by the user (ex. authentication using certificates).

## Variations (fields that differ from the rule above)

### A user created a pfx in a suspicious folder for the first time
Sev: Low

**Description:**
A user created a pfx in a suspicious folder which is publicly accessible, for the first time.
