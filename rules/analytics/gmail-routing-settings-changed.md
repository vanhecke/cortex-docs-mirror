# Gmail routing settings changed
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data Staged (T1074); Email Collection (T1114)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/gmail-routing-settings-changed

## Description

Gmail routing settings were modified.

## Attacker's goals

Email Collection.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new routing settings look suspicious. Investigate the IP address associated with the routing settings. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### Gmail routing settings changed by a non-administrative Google Workspace identity
Sev: Low
