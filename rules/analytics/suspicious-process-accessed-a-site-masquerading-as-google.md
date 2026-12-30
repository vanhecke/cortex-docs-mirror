# Suspicious process accessed a site masquerading as Google

ID: analytics/suspicious-process-accessed-a-site-masquerading-as-google
Severity: Informational
Type: analytics_bioc
MITRE: Web Service: Bidirectional Communication (T1102.002), Masquerading (T1036)
Tactics: Command and Control (TA0011), Stealth (TA0005)
Data sources: XDR Agent

A suspicious process accessed a site masquerading as Google.

## Goal

Masquerade legitimate looking Google services for defense evasion and C&C.

## Response

See whether this site has a malicious reputation. Follow process activities. Monitor traffic to the site.

## Variation 1: Suspicious process resolved the DNS name of a site masquerading as Google

Name: Suspicious process resolved the DNS name of a site masquerading as Google
Description: A suspicious process resolved the DNS name of a site masquerading as Google.
