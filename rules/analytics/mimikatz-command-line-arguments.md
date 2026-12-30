# Mimikatz command-line arguments

ID: analytics/mimikatz-command-line-arguments
Severity: High
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

These command-line arguments are often used by Mimikatz to dump and harvest credentials.

## Goal

An attacker is attempting to use Mimikatz, a known credential theft tool, to dump and harvest credentials.

## Response

Investigate the executed process to verify if it is malicious. Investigate the command line purpose.

## Variation 1: Mimikatz command-line arguments by an AI agent

Name: Mimikatz command-line arguments by an AI agent
