# A rare piped command line was executed by a shell under a terminal
Sev: Informational
Tactic: Execution (TA0002); Command and Control (TA0011)
Tech: User Execution: Malicious Copy and Paste (T1204.004); Command and Scripting Interpreter: Unix Shell (T1059.004); Ingress Tool Transfer (T1105)
ReqData: XDR Agent
Tags: Shell Analytics, ClickFix Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-rare-piped-command-line-was-executed-by-a-shell-under-a-terminal

## Description

A process was executed by a shell under a user terminal, with a rarely seen command line and its output piped onward to another process - a pattern consistent with a ClickFix social-engineering paste (fetch-and-pipe-to-interpreter).

## Attacker's goals

Gain initial access by luring the user into executing a malicious command in a terminal.

## Investigative actions

Review the full command line and the destination host/URL it contacts. Determine whether the user was legitimately installing software or was socially engineered into pasting the command. Inspect any child processes spawned from the terminal session (the pipe sink). Check the reputation of the contacted host/domain. Check for a network connection shortly before the command and whether the command originated from a malicious website.

## Variations (fields that differ from the rule above)

### A rare piped command line connected to a globally rare domain was executed by a shell under a terminal
Sev: Low
