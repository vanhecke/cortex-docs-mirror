# Modification of PAM

ID: analytics/modification-of-pam
Severity: High
Type: analytics_bioc
MITRE: Modify Authentication Process: Pluggable Authentication Modules (T1556.003)
Tactics: Persistence (TA0003), Credential Access (TA0006), Defense Impairment (TA0112)
Data sources: XDR Agent
Tags: Persistence Analytics, Evasion Analytics, Credentials Grabbing Analytics, Authentication Process Modification Analytics, Kubernetes - AGENT, Containers

Modification of PAM configuration files.

## Goal

Establish persistence, capture plaintext credentials, or bypass authentication mechanisms by altering PAM configurations.

## Response

Review the full command line of the process modifying the PAM configuration file. Inspect the modified file for directives frequently used for backdoors (e.g., pam_permit.so, pam_exec.so expose_authtok, pam_tty_audit.so). Check for legitimate configuration management agents deploying customized authentication policies. Verify whether the modification is part of legitimate system administration, provisioning, or authorized security testing.

## Variation 1: Modification of PAM from a Kubernetes pod

Name: Modification of PAM from a Kubernetes pod
