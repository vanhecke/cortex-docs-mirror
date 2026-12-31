# Suspicious Udev driver rule execution manipulation
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Boot or Logon Autostart Execution: Kernel Modules and Extensions (T1547.006)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-udev-driver-rule-execution-manipulation

## Description

Udev driver rule was modified with unusual pattern, might be used by adversaries to backdoor existing drivers.

## Attacker's goals

Adversaries can use this technique to execute arbitrary commands once the machine boots.

## Investigative actions

Check if the action was done using an automation service. Check the rule modification content and look for any suspicious payloads. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variations (fields that differ from the rule above)

### Unusual Udev driver rule execution manipulation
