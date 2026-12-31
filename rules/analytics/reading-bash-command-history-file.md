# Reading bash command history file
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Shell History (T1552.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/reading-bash-command-history-file

## Description

Attackers may access the bash history file to glean cleartext usernames and passwords that were entered on the command line.

## Attacker's goals

Adversaries may search the bash history file to search for insecurely stored credentials.

## Investigative actions

Investigate the process activities and use of the extracted credentials.
