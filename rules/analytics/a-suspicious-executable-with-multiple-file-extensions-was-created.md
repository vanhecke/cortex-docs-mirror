# A suspicious executable with multiple file extensions was created
Sev: Medium
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: User Execution: Malicious File (T1204.002); Masquerading: Double File Extension (T1036.007)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-suspicious-executable-with-multiple-file-extensions-was-created

## Description

An executable file with multiple extensions was created. This technique is frequently used to disguise malware as user content.

## Attacker's goals

Bypassing defenses and/or tricking the user into executing a file that seems like a trustworthy file.

## Investigative actions

Investigate the actor process and the file created to determine if it was used for legitimate purposes or malicious activity.

## Variations (fields that differ from the rule above)

### A suspicious executable with multiple file extensions was created by an AI agent
