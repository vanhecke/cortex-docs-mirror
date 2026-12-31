# Office process accessed an unusual .LNK file
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: User Execution (T1204); Boot or Logon Autostart Execution: Shortcut Modification (T1547.009)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/office-process-accessed-an-unusual-lnk-file

## Description

An attacker may embed a .LNK file in an Office document to execute malicious code.

## Attacker's goals

Modify or create a shortcut to gain code or program execution.

## Investigative actions

Check if the Office document contains a shortcut object. Check the content (strings) of the document object for a .LNK shortcut. Check the content of the shortcut.
