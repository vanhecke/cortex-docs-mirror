# Outlook files accessed by an unsigned process

ID: analytics/outlook-files-accessed-by-an-unsigned-process
Severity: Low
Type: analytics
MITRE: Data Staged: Local Data Staging (T1074.001), Email Collection: Local Email Collection (T1114.001)
Tactics: Collection (TA0009)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use an uncommon and unsigned process to access Outlook data files.

## Goal

Gain access to the data in the compromised mailbox.

## Response

Examine the process command and file activity to identify the mailbox. Check if the process performed any other suspicious file activity. Check if the process generated network connections.
