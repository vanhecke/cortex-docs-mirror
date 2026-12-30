# Suspicious cloud user data modification attempt followed by VM restart

ID: analytics/suspicious-cloud-user-data-modification-attempt-followed-by-vm-restart
Severity: Low
Type: analytics
MITRE: Cloud Administration Command (T1651)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

Suspicious user data modification followed by VM restart, possibly an attempt to run altered startup scripts at boot.

## Goal

Execute arbitrary code, establish persistence, or alter instance startup behavior through modified user data.

## Response

Review the identity who modified the instance user data. Inspect the user data script for malicious content.
