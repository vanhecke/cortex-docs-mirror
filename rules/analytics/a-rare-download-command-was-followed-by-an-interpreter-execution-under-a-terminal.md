# A rare download command was followed by an interpreter execution under a terminal

ID: analytics/a-rare-download-command-was-followed-by-an-interpreter-execution-under-a-terminal
Severity: Informational
Type: analytics
MITRE: User Execution: Malicious Copy and Paste (T1204.004), Command and Scripting Interpreter: Unix Shell (T1059.004), Ingress Tool Transfer (T1105)
Tactics: Execution (TA0002), Command and Control (TA0011)
Data sources: XDR Agent
Tags: Shell Analytics, ClickFix Analytics

A download utility fetched content and a shell or scripting interpreter was executed right after it by the same shell, under a user terminal - the fetch-and-execute pattern used by ClickFix social-engineering pastes.

## Goal

Gain initial access by luring the user into executing a malicious command in a terminal.

## Response

Review the full fetch command line and the destination host/URL it contacts. Determine whether the user was legitimately installing software or was socially engineered into pasting the command. Inspect any child processes spawned by the interpreter. Check the reputation of the contacted host/domain. Check for a network connection shortly before the command and whether the command originated from a malicious website.

## Variation 1: A rare download command was followed by an interpreter execution under a terminal with the download piped into the interpreter

Name: A rare download command was followed by an interpreter execution under a terminal with the download piped into the interpreter
Description: A download utility fetched content and a shell or scripting interpreter was executed right after it by the same shell, under a user terminal - the fetch-and-execute pattern used by ClickFix social-engineering pastes. The fetch output was streamed directly into the interpreter through the same anonymous pipe (curl sh).

## Variation 2: A rare download command was followed by an interpreter execution under a terminal with both processes piped

Name: A rare download command was followed by an interpreter execution under a terminal with both processes piped
Description: A download utility fetched content and a shell or scripting interpreter was executed right after it by the same shell, under a user terminal - the fetch-and-execute pattern used by ClickFix social-engineering pastes. The fetch output was written to a pipe and the interpreter read its input from a pipe.
