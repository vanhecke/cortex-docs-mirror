# Office process accessed an unusual .LNK file

ID: analytics/office-process-accessed-an-unusual-lnk-file
Severity: Low
Type: analytics_bioc
MITRE: User Execution (T1204), Boot or Logon Autostart Execution: Shortcut Modification (T1547.009)
Tactics: Execution (TA0002), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may embed a .LNK file in an Office document to execute malicious code.

## Goal

Modify or create a shortcut to gain code or program execution.

## Response

Check if the Office document contains a shortcut object. Check the content (strings) of the document object for a .LNK shortcut. Check the content of the shortcut.
