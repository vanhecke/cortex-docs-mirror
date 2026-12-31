# Uncommon remote scheduled task creation
Sev: Low
Tactic: Execution (TA0002)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-remote-scheduled-task-creation

## Description

The schtasks.exe command enables creating, deleting, querying, changing, running, and ending scheduled tasks on a local or remote computer. Adversaries may attempt to use the command to execute programs or persist malware on remote machines.

## Attacker's goals

Attackers can attempt to use the command to execute programs or persist malware on remote endpoints.

## Investigative actions

Investigate the initiator process and whether it should create remote tasks. Investigate the scheduled task execution on the remote machine.

## Variations (fields that differ from the rule above)

### Uncommon remote scheduled task creation via RDP by an AI agent
Sev: High

### Uncommon remote scheduled task creation by a remote actor via RDP
Sev: High
