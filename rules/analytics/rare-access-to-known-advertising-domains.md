# Rare access to known advertising domains
Sev: Informational
Tactic: Command and Control (TA0011); Persistence (TA0003)
Tech: Application Layer Protocol (T1071); Software Extensions: Browser Extensions (T1176.001)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: 1 Day
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-access-to-known-advertising-domains

## Description

The endpoint performed many connections to unpopular advertising domains. This could indicate the presence of adware on the endpoint.

## Attacker's goals

Causing the user to view excessive advertising content.

## Investigative actions

Investigate the infected machine and search for suspicious browser extensions, see if changes were made to the homepage or if the browser is slower than usual, check whether sites that do not have ads usually, display ads when accessed from the possibly infected endpoint. Search for suspicious redirections or proxy configuration on the infected machine. Search for a C&C communication.

## Variations (fields that differ from the rule above)

### Rare access to known advertising domains from a Rare User Agent

**Description:**
The endpoint performed many connections to unpopular advertising domains from a rare user agent. This could indicate the presence of adware on the endpoint.

### Suspicious Rare access to known advertising domains
Sev: Low
