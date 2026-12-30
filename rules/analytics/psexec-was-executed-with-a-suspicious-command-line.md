# PsExec was executed with a suspicious command line

ID: analytics/psexec-was-executed-with-a-suspicious-command-line
Severity: Informational
Type: analytics_bioc
MITRE: System Services: Service Execution (T1569.002), Valid Accounts (T1078)
Tactics: Execution (TA0002), Privilege Escalation (TA0004)
Data sources: XDR Agent

PsExec.exe was executed.

## Goal

An adversary may attempt to use PsExec to gain execution capabilities, run remote commands or perform privilege escalation.

## Response

Check if any other suspicious activities happened under the same causality. Confirm the PsExec.exe command is benign.

## Variation 1: PsExec was executed with a suspicious command line by a LOLBIN

Name: PsExec was executed with a suspicious command line by a LOLBIN
Severity: Low
Description: PsExec.exe was executed with NT/System privilege level by a LOLBIN.

## Variation 2: PsExec was executed with a suspicious command line by an unsigned actor

Name: PsExec was executed with a suspicious command line by an unsigned actor
Severity: Medium
Description: PsExec.exe was executed with NT/System privilege level by an unsigned actor.

## Variation 3: PsExec was executed with a suspicious command line by an AI agent

Name: PsExec was executed with a suspicious command line by an AI agent
Severity: Low

## Variation 4: PsExec was executed with a suspicious command line

Severity: Low
Description: PsExec.exe was executed with NT/System privilege level.

## Variation 5: PsExec was executed with a suspicious command line

Severity: Low
Description: PsExec.exe was executed with plain-text credentials.
