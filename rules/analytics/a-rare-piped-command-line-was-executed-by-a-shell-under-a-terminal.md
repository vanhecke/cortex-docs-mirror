# A rare piped command line was executed by a shell under a terminal

ID: analytics/a-rare-piped-command-line-was-executed-by-a-shell-under-a-terminal
Severity: Informational
Type: analytics_bioc
MITRE: User Execution: Malicious Copy and Paste (T1204.004), Command and Scripting Interpreter: Unix Shell (T1059.004), Ingress Tool Transfer (T1105)
Tactics: Execution (TA0002), Command and Control (TA0011)
Data sources: XDR Agent
Tags: Shell Analytics, ClickFix Analytics

A process was executed by a shell under a user terminal, with a rarely seen command line and its output piped onward to another process - a pattern consistent with a ClickFix social-engineering paste (fetch-and-pipe-to-interpreter).

## Goal

Gain initial access by luring the user into executing a malicious command in a terminal.

## Response

Review the full command line and the destination host/URL it contacts. Determine whether the user was legitimately installing software or was socially engineered into pasting the command. Inspect any child processes spawned from the terminal session (the pipe sink). Check the reputation of the contacted host/domain. Check for a network connection shortly before the command and whether the command originated from a malicious website.

## Variation 1: A rare piped command line connected to a globally rare domain was executed by a shell under a terminal

Name: A rare piped command line connected to a globally rare domain was executed by a shell under a terminal
Severity: Low
