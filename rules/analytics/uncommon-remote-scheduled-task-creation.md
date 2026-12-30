# Uncommon remote scheduled task creation

ID: analytics/uncommon-remote-scheduled-task-creation
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

The schtasks.exe command enables creating, deleting, querying, changing, running, and ending scheduled tasks on a local or remote computer. Adversaries may attempt to use the command to execute programs or persist malware on remote machines.

## Goal

Attackers can attempt to use the command to execute programs or persist malware on remote endpoints.

## Response

Investigate the initiator process and whether it should create remote tasks. Investigate the scheduled task execution on the remote machine.

## Variation 1: Uncommon remote scheduled task creation via RDP by an AI agent

Name: Uncommon remote scheduled task creation via RDP by an AI agent
Severity: High

## Variation 2: Uncommon remote scheduled task creation by a remote actor via RDP

Name: Uncommon remote scheduled task creation by a remote actor via RDP
Severity: High
