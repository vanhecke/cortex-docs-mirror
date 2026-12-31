# Suspicious cloud user data modification attempt followed by VM restart
Sev: Low
Tactic: Execution (TA0002)
Tech: Cloud Administration Command (T1651)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-cloud-user-data-modification-attempt-followed-by-vm-restart

## Description

Suspicious user data modification followed by VM restart, possibly an attempt to run altered startup scripts at boot.

## Attacker's goals

Execute arbitrary code, establish persistence, or alter instance startup behavior through modified user data.

## Investigative actions

Review the identity who modified the instance user data. Inspect the user data script for malicious content.
