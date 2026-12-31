# An Azure Network Security Group was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-network-security-group-was-modified

## Description

An Azure Network Security Group was modified or deleted. This could indicate malicious activity or a misconfiguration.

## Attacker's goals

Bypass security measures to gain access to cloud resources.

## Investigative actions

Check the network security settings of the Azure account to identify any recent changes.
