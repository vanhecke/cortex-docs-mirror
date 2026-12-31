# Keylogging using system commands
Sev: Low
Tactic: Credential Access (TA0006); Collection (TA0009)
Tech: Input Capture: Keylogging (T1056.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/keylogging-using-system-commands

## Description

Usage of a Linux system utility to capture input.

## Attacker's goals

Attackers may capture keystrokes to intercept user credentials.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Keylogging using system commands in a Kubernetes pod
