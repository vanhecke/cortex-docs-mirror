# Subdomain Fuzzing
Sev: Low
Tactic: Reconnaissance (TA0043)
Tech: Active Scanning: Wordlist Scanning (T1595.003)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: 20 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/subdomain-fuzzing

## Description

The root domain within the network is experiencing an unusually high number of access requests to its subdomains, significantly exceeding the typical activity levels for that domain. This anomaly could suggest that someone is attempting to enumerate subdomains or uncover additional virtual hosts associated with the domain, possibly as part of a reconnaissance effort to identify vulnerable or less-secured entry points into the network.

## Attacker's goals

Scan a known external facing asset to gain knowledge about the organization.

## Investigative actions

Verify that the domain doesn't host numerous subdomains. Verify that the source of the scan is not a known external scanner.

## Variations (fields that differ from the rule above)

### Subdomain Fuzzing To a Rare Destination
Sev: Medium
