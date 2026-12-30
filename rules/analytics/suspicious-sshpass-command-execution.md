# Suspicious sshpass command execution

ID: analytics/suspicious-sshpass-command-execution
Severity: Low
Type: analytics_bioc
MITRE: Brute Force: Credential Stuffing (T1110.004)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

The sshpass command was executed, This could be an attempt to check for credential stuffing.

## Goal

Attackers may try to check and reuse credentials on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Suspicious sshpass command execution in a Kubernetes pod

Name: Suspicious sshpass command execution in a Kubernetes pod
