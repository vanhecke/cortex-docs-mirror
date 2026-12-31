# Modification of PAM
Sev: High
Tactic: Persistence (TA0003); Credential Access (TA0006); Defense Impairment (TA0112)
Tech: Modify Authentication Process: Pluggable Authentication Modules (T1556.003)
ReqData: XDR Agent
Tags: Persistence Analytics, Evasion Analytics, Credentials Grabbing Analytics, Authentication Process Modification Analytics, Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/modification-of-pam

## Description

Modification of PAM configuration files.

## Attacker's goals

Establish persistence, capture plaintext credentials, or bypass authentication mechanisms by altering PAM configurations.

## Investigative actions

Review the full command line of the process modifying the PAM configuration file. Inspect the modified file for directives frequently used for backdoors (e.g., pam_permit.so, pam_exec.so expose_authtok, pam_tty_audit.so). Check for legitimate configuration management agents deploying customized authentication policies. Verify whether the modification is part of legitimate system administration, provisioning, or authorized security testing.

## Variations (fields that differ from the rule above)

### Modification of PAM from a Kubernetes pod
