# Certutil pfx parsing

ID: analytics/certutil-pfx-parsing
Severity: Low
Type: analytics_bioc
MITRE: Data from Local System (T1005)
Tactics: Collection (TA0009)
Data sources: XDR Agent
Tags: Active Directory Certificate Services Analytics

Certutil was used to parse a pfx certificate file.

## Goal

Attackers want to check pfx details. If details suffice, the correct certificate can be used for authentication, persistence or NTLM extraction.

## Response

Check if the pfx parsing is legitimate for the user (Testing, IT, etc.). Follow further actions done by the user (ex. authentication using certificates).
