# Mimikatz command-line arguments
Sev: High
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mimikatz-command-line-arguments

## Description

These command-line arguments are often used by Mimikatz to dump and harvest credentials.

## Attacker's goals

An attacker is attempting to use Mimikatz, a known credential theft tool, to dump and harvest credentials.

## Investigative actions

Investigate the executed process to verify if it is malicious. Investigate the command line purpose.

## Variations (fields that differ from the rule above)

### Mimikatz command-line arguments by an AI agent
