# An Azure DNS Zone was modified
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: DNS (T1071.004)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-dns-zone-was-modified

## Description

An Azure DNS zone has been changed or removed, which may indicate malicious activity or a misconfiguration.

## Attacker's goals

Take control of DNS zones to redirect traffic to malicious websites.

## Investigative actions

Verify whether the identity should be making this action.* Check what Azure DNS zones were changed or removed.
