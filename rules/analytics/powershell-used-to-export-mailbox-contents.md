# PowerShell used to export mailbox contents

ID: analytics/powershell-used-to-export-mailbox-contents
Severity: Medium
Type: analytics_bioc
MITRE: Data Staged: Local Data Staging (T1074.001)
Tactics: Collection (TA0009)
Data sources: Windows Event Collector, XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use PowerShell to export the contents of a mailbox as part of the data staging before exfiltration.

## Goal

Export the content of a mailbox, preparing for data exfiltration.

## Response

Examine the PowerShell command to identify which mailbox has been exported. Verify that this command was executed by a trusted source.
