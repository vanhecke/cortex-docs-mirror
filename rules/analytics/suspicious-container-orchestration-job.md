# Suspicious container orchestration job
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Scheduled Task/Job: Container Orchestration Job (T1053.007)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 10 Minutes
src: analytics-alerts/alerts-by-name/suspicious-container-orchestration-job

## Description

A suspicious orchestration job ran with a rare command line.

## Attacker's goals

Adversaries may abuse task scheduling functionality provided by container orchestration tools The adversaries do that to schedule deployment of containers configured to execute malicious code.

## Investigative actions

Investigate The process activities and impact on the relevant container.
