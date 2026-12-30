# Suspicious process execution from tmp folder

ID: analytics/suspicious-process-execution-from-tmp-folder
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts: Hidden Files and Directories (T1564.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

An unpopular process was executed from the tmp folder.

## Goal

Attackers may try to run the executable application from a folder that is writable to all users and use it to avoid detection.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variation 1: A web server process executed an unpopular application from the tmp folder

Name: A web server process executed an unpopular application from the tmp folder
Severity: Medium
Description: An executable application ran from the tmp folder by a web server process.

## Variation 2: Suspicious cron job task execution of a binary from the tmp folder

Name: Suspicious cron job task execution of a binary from the tmp folder
Severity: Medium

## Variation 3: Suspicious interactive execution of a binary from the tmp folder

Name: Suspicious interactive execution of a binary from the tmp folder
Severity: Medium

## Variation 4: Suspicious process execution from tmp folder in a Kubernetes pod

Name: Suspicious process execution from tmp folder in a Kubernetes pod
