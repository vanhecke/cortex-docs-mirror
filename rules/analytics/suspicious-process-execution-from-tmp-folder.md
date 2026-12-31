# Suspicious process execution from tmp folder
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts: Hidden Files and Directories (T1564.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-execution-from-tmp-folder

## Description

An unpopular process was executed from the tmp folder.

## Attacker's goals

Attackers may try to run the executable application from a folder that is writable to all users and use it to avoid detection.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### A web server process executed an unpopular application from the tmp folder
Sev: Medium

**Description:**
An executable application ran from the tmp folder by a web server process.

### Suspicious cron job task execution of a binary from the tmp folder
Sev: Medium

### Suspicious interactive execution of a binary from the tmp folder
Sev: Medium

### Suspicious process execution from tmp folder in a Kubernetes pod
