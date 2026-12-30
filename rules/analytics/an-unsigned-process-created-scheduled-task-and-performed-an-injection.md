# An unsigned process created scheduled task and performed an injection

ID: analytics/an-unsigned-process-created-scheduled-task-and-performed-an-injection
Severity: Medium
Type: analytics
MITRE: Scheduled Task/Job: Scheduled Task (T1053.005), Process Injection (T1055)
Tactics: Persistence (TA0003), Stealth (TA0005)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

An unsigned process created scheduled task and performed an injection.

## Goal

To ensure they have persistence on the system, the threat actor may use scheduled tasks to set persistence, Then, to avoid detection and carry out stealth execution, they may inject a malicious payload into a remote process.

## Response

Investigate the injection payload and the injection process. Check if the scheduled task trigger payload is malicious.

## Variation 1: Possible an unsigned installer created scheduled task and performed an injection

Name: Possible an unsigned installer created scheduled task and performed an injection
Severity: Low
Description: Possible an unsigned installer created scheduled task and performed an injection.
