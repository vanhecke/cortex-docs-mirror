# PIM privilege member removal
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/pim-privilege-member-removal

## Description

A cloud identity has removed a user's privileged role within PIM.

## Attacker's goals

Disrupt system and network access by blocking legitimate user accounts.

## Investigative actions

Investigate the suspected identity who initiated the removal. Identify the privileged accounts that were affected. Review the current access rights of the privileged accounts.
