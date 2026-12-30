# Keylogging using system commands

ID: analytics/keylogging-using-system-commands
Severity: Low
Type: analytics_bioc
MITRE: Input Capture: Keylogging (T1056.001)
Tactics: Credential Access (TA0006), Collection (TA0009)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Usage of a Linux system utility to capture input.

## Goal

Attackers may capture keystrokes to intercept user credentials.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Keylogging using system commands in a Kubernetes pod

Name: Keylogging using system commands in a Kubernetes pod
