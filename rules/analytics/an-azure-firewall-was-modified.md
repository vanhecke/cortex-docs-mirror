# An Azure Firewall was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-firewall-was-modified

## Description

An Azure Firewall was modified or deleted. This may indicate a security risk.

## Attacker's goals

Bypass security measures.

## Investigative actions

Verify whether the identity should be making this action. Check what changes were made to Azure Firewall.
