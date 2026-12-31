# Outlook files accessed by an unsigned process
Sev: Low
Tactic: Collection (TA0009)
Tech: Data Staged: Local Data Staging (T1074.001); Email Collection: Local Email Collection (T1114.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/outlook-files-accessed-by-an-unsigned-process

## Description

An attacker may use an uncommon and unsigned process to access Outlook data files.

## Attacker's goals

Gain access to the data in the compromised mailbox.

## Investigative actions

Examine the process command and file activity to identify the mailbox. Check if the process performed any other suspicious file activity. Check if the process generated network connections.
