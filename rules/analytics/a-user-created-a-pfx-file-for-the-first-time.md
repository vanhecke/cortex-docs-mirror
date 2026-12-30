# A user created a pfx file for the first time

ID: analytics/a-user-created-a-pfx-file-for-the-first-time
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A user created a pfx file for the first time.

## Goal

Attackers may export certificates to pfx files to use them for authentication, persistence or NTLM extraction.

## Response

Check if the pfx creation is legitimate for the user (testing, IT, etc.). Follow further actions done by the user (ex. authentication using certificates).

## Variation 1: A user created a pfx in a suspicious folder for the first time

Name: A user created a pfx in a suspicious folder for the first time
Severity: Low
Description: A user created a pfx in a suspicious folder which is publicly accessible, for the first time.
