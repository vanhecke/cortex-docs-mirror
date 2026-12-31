# An unsigned process created scheduled task and performed an injection
Sev: Medium
Tactic: Persistence (TA0003); Stealth (TA0005)
Tech: Scheduled Task/Job: Scheduled Task (T1053.005); Process Injection (T1055)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: 4 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-unsigned-process-created-scheduled-task-and-performed-an-injection

## Description

An unsigned process created scheduled task and performed an injection.

## Attacker's goals

To ensure they have persistence on the system, the threat actor may use scheduled tasks to set persistence, Then, to avoid detection and carry out stealth execution, they may inject a malicious payload into a remote process.

## Investigative actions

Investigate the injection payload and the injection process. Check if the scheduled task trigger payload is malicious.

## Variations (fields that differ from the rule above)

### Possible an unsigned installer created scheduled task and performed an injection
Sev: Low

**Description:**
Possible an unsigned installer created scheduled task and performed an injection.
