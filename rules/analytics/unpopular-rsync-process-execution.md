# Unpopular rsync process execution

ID: analytics/unpopular-rsync-process-execution
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts: Hidden Files and Directories (T1564.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

An unpopular rsync process was executed on the host.

## Goal

Attackers may attempt to transfer tools or other files to a compromised host.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variation 1: Unpopular rsync process execution in a Kubernetes Pod

Name: Unpopular rsync process execution in a Kubernetes Pod
