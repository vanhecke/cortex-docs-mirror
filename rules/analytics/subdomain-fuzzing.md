# Subdomain Fuzzing

ID: analytics/subdomain-fuzzing
Severity: Low
Type: analytics
MITRE: Active Scanning: Wordlist Scanning (T1595.003)
Tactics: Reconnaissance (TA0043)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

The root domain within the network is experiencing an unusually high number of access requests to its subdomains, significantly exceeding the typical activity levels for that domain. This anomaly could suggest that someone is attempting to enumerate subdomains or uncover additional virtual hosts associated with the domain, possibly as part of a reconnaissance effort to identify vulnerable or less-secured entry points into the network.

## Goal

Scan a known external facing asset to gain knowledge about the organization.

## Response

Verify that the domain doesn't host numerous subdomains. Verify that the source of the scan is not a known external scanner.

## Variation 1: Subdomain Fuzzing To a Rare Destination

Name: Subdomain Fuzzing To a Rare Destination
Severity: Medium
