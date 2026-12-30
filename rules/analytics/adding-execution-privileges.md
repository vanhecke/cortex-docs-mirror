# Adding execution privileges

ID: analytics/adding-execution-privileges
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

A script was granted execution privileges using chmod before being run.

## Goal

Attackers may use chmod to grant execution privileges to scripts or binaries for malicious execution.

## Response

Verify that this activity is not part of normal IT operations. Check for similar commands executed on other hosts.

## Variation 1: Adding execution privileges in a Kubernetes pod

Name: Adding execution privileges in a Kubernetes pod
