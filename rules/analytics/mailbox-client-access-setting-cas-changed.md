# Mailbox Client Access Setting (CAS) changed

ID: analytics/mailbox-client-access-setting-cas-changed
Severity: Medium
Type: analytics_bioc
MITRE: Data Staged: Local Data Staging (T1074.001)
Tactics: Collection (TA0009)
Data sources: Windows Event Collector, XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use PowerShell to change the Client Access Settings (CAS) for a mailbox, hence gaining access to the data.

## Goal

Gain access to the data in the compromised mailbox.

## Response

Examine the PowerShell command to identify which mailbox's access setting has been modified. Verify that the change in the client access setting was executed by a trusted source.
