# An Azure firewall rule group was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify System Firewall: Cloud Firewall (T1686.001)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-firewall-rule-group-was-modified

## Description

An Azure firewall rule group was modified or deleted.

## Attacker's goals

Bypass security controls to gain access to restricted resources within the Azure cloud environment.

## Investigative actions

Check the Azure Firewall rule configuration to identify the changes made. Verify whether the identity should be making this action.
