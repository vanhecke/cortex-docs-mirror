# Suspicious Udev driver rule execution manipulation

ID: analytics/suspicious-udev-driver-rule-execution-manipulation
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Udev driver rule was modified with unusual pattern, might be used by adversaries to backdoor existing drivers.

## Goal

Adversaries can use this technique to execute arbitrary commands once the machine boots.

## Response

Check if the action was done using an automation service. Check the rule modification content and look for any suspicious payloads. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variation 1: Unusual Udev driver rule execution manipulation

Name: Unusual Udev driver rule execution manipulation
