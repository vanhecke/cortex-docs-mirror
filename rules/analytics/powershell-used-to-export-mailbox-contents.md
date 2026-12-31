# PowerShell used to export mailbox contents
Sev: Medium
Tactic: Collection (TA0009)
Tech: Data Staged: Local Data Staging (T1074.001)
ReqData: Windows Event Collector; XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-used-to-export-mailbox-contents

## Description

An attacker may use PowerShell to export the contents of a mailbox as part of the data staging before exfiltration.

## Attacker's goals

Export the content of a mailbox, preparing for data exfiltration.

## Investigative actions

Examine the PowerShell command to identify which mailbox has been exported. Verify that this command was executed by a trusted source.
