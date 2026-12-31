# Mailbox Client Access Setting (CAS) changed
Sev: Medium
Tactic: Collection (TA0009)
Tech: Data Staged: Local Data Staging (T1074.001)
ReqData: Windows Event Collector; XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mailbox-client-access-setting-cas-changed

## Description

An attacker may use PowerShell to change the Client Access Settings (CAS) for a mailbox, hence gaining access to the data.

## Attacker's goals

Gain access to the data in the compromised mailbox.

## Investigative actions

Examine the PowerShell command to identify which mailbox's access setting has been modified. Verify that the change in the client access setting was executed by a trusted source.
