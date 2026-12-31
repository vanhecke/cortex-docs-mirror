# Adding execution privileges
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/adding-execution-privileges

## Description

A script was granted execution privileges using chmod before being run.

## Attacker's goals

Attackers may use chmod to grant execution privileges to scripts or binaries for malicious execution.

## Investigative actions

Verify that this activity is not part of normal IT operations. Check for similar commands executed on other hosts.

## Variations (fields that differ from the rule above)

### Adding execution privileges in a Kubernetes pod
