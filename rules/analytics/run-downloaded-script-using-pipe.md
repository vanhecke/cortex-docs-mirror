# Run downloaded script using pipe

ID: analytics/run-downloaded-script-using-pipe
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Downloading a script using wget or curl and executing it using a pipe to a shell.

## Goal

Attackers may try to download a script using wget or curl.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Run downloaded script using pipe in a Kubernetes pod

Name: Run downloaded script using pipe in a Kubernetes pod
