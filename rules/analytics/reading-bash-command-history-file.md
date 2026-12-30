# Reading bash command history file

ID: analytics/reading-bash-command-history-file
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials: Shell History (T1552.003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Attackers may access the bash history file to glean cleartext usernames and passwords that were entered on the command line.

## Goal

Adversaries may search the bash history file to search for insecurely stored credentials.

## Response

Investigate the process activities and use of the extracted credentials.
