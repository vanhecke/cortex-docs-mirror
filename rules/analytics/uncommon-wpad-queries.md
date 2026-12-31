# Uncommon WPAD queries
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Adversary-in-the-Middle (T1557)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-wpad-queries

## Description

There were multiple attempts to access WPAD resources by a single host in your network. This may indicate a malicious activity.

## Attacker's goals

Attackers may attempt to move laterally over the network by exploiting problems in WPAD.

## Investigative actions

Verify that the source host is legitimate.* Examine the legitimacy of the application that produced this uncommon WPAD. Examine the parent process of this application.

## Variations (fields that differ from the rule above)

### Uncommon WPAD queries to a external domain

### Suspicious WPAD queries
Sev: Low

### Uncommon WPAD queries using an uncommon port
