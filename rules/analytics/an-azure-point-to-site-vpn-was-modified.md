# An Azure Point-to-Site VPN was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-point-to-site-vpn-was-modified

## Description

An Azure Point-to-Site VPN was modified or deleted.

## Attacker's goals

Bypass security controls.

## Investigative actions

Determine how the Azure Point-to-Site VPN was modified or deleted. Verify whether the identity performing this action is authorized to make such changes.
