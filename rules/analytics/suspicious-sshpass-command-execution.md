# Suspicious sshpass command execution
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force: Credential Stuffing (T1110.004)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-sshpass-command-execution

## Description

The sshpass command was executed, This could be an attempt to check for credential stuffing.

## Attacker's goals

Attackers may try to check and reuse credentials on the host.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Suspicious sshpass command execution in a Kubernetes pod
