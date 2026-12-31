# Run downloaded script using pipe
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/run-downloaded-script-using-pipe

## Description

Downloading a script using wget or curl and executing it using a pipe to a shell.

## Attacker's goals

Attackers may try to download a script using wget or curl.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Run downloaded script using pipe in a Kubernetes pod
