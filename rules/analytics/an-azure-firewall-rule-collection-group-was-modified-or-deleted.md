# An Azure Firewall rule collection group was modified or deleted
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-firewall-rule-collection-group-was-modified-or-deleted

## Description

An Azure Firewall rule collection group was modified or deleted. This could indicate a malicious actor attempting to bypass security measures.

## Attacker's goals

Bypass security measures to gain access to cloud resources.

## Investigative actions

Check the Azure Firewall rule collection group to identify the modified or deleted rules.
