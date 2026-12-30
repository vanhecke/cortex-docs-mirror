# Uncommon WPAD queries

ID: analytics/uncommon-wpad-queries
Severity: Informational
Type: analytics
MITRE: Adversary-in-the-Middle (T1557)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

There were multiple attempts to access WPAD resources by a single host in your network. This may indicate a malicious activity.

## Goal

Attackers may attempt to move laterally over the network by exploiting problems in WPAD.

## Response

Verify that the source host is legitimate.* Examine the legitimacy of the application that produced this uncommon WPAD. Examine the parent process of this application.

## Variation 1: Uncommon WPAD queries to a external domain

Name: Uncommon WPAD queries to a external domain

## Variation 2: Suspicious WPAD queries

Name: Suspicious WPAD queries
Severity: Low

## Variation 3: Uncommon WPAD queries using an uncommon port

Name: Uncommon WPAD queries using an uncommon port
