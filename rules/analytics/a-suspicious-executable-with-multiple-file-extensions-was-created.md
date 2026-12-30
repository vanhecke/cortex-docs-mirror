# A suspicious executable with multiple file extensions was created

ID: analytics/a-suspicious-executable-with-multiple-file-extensions-was-created
Severity: Medium
Type: analytics_bioc
MITRE: User Execution: Malicious File (T1204.002), Masquerading: Double File Extension (T1036.007)
Tactics: Execution (TA0002), Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An executable file with multiple extensions was created. This technique is frequently used to disguise malware as user content.

## Goal

Bypassing defenses and/or tricking the user into executing a file that seems like a trustworthy file.

## Response

Investigate the actor process and the file created to determine if it was used for legitimate purposes or malicious activity.

## Variation 1: A suspicious executable with multiple file extensions was created by an AI agent

Name: A suspicious executable with multiple file extensions was created by an AI agent
