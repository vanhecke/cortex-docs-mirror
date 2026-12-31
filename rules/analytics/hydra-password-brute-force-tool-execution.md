# Hydra Password Brute-Force Tool Execution
Sev: High
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Guessing (T1110.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/hydra-password-brute-force-tool-execution

## Description

Attackers may use brute-force techniques to gain access to accounts when usernames and/or passwords are unknown.

## Attacker's goals

The attacker attempts to gain access to the account or host.

## Investigative actions

Verify that the commands are executed from a trusted source. Audit the victim account or host and verify that they haven't been compromised.

## Variations (fields that differ from the rule above)

### Hydra Password Brute-Force Tool Execution from a Kubernetes pod
