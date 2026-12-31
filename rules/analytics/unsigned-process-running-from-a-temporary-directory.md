# Unsigned process running from a temporary directory
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts: Hidden Files and Directories (T1564.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-process-running-from-a-temporary-directory

## Description

Malware often runs from a temporary folder.

## Attacker's goals

Evade detection by staging and executing unsigned malware from a temporary directory.

## Investigative actions

Investigate the unsigned process. Verify whether the process is legitimate (e.g., an installer extracting to %TEMP%) or potentially malicious. Review the parent process command line and the causality chain. Check the SHA256 of the unsigned binary against threat intelligence.

## Variations (fields that differ from the rule above)

### Unsigned process running from a temporary directory spawned by an untrusted parent process
Sev: Low
