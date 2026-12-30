# Hydra Password Brute-Force Tool Execution

ID: analytics/hydra-password-brute-force-tool-execution
Severity: High
Type: analytics_bioc
MITRE: Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Attackers may use brute-force techniques to gain access to accounts when usernames and/or passwords are unknown.

## Goal

The attacker attempts to gain access to the account or host.

## Response

Verify that the commands are executed from a trusted source. Audit the victim account or host and verify that they haven't been compromised.

## Variation 1: Hydra Password Brute-Force Tool Execution from a Kubernetes pod

Name: Hydra Password Brute-Force Tool Execution from a Kubernetes pod
