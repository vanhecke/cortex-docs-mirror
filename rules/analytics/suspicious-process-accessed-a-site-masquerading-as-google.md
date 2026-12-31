# Suspicious process accessed a site masquerading as Google
Sev: Informational
Tactic: Command and Control (TA0011); Stealth (TA0005)
Tech: Web Service: Bidirectional Communication (T1102.002); Masquerading (T1036)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-accessed-a-site-masquerading-as-google

## Description

A suspicious process accessed a site masquerading as Google.

## Attacker's goals

Masquerade legitimate looking Google services for defense evasion and C&C.

## Investigative actions

See whether this site has a malicious reputation. Follow process activities. Monitor traffic to the site.

## Variations (fields that differ from the rule above)

### Suspicious process resolved the DNS name of a site masquerading as Google

**Description:**
A suspicious process resolved the DNS name of a site masquerading as Google.
