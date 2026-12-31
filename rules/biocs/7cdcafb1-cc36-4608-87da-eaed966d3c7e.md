# AMSI Bypass
Sev: SEV_030_MEDIUM
Cat: LATERAL_MOVEMENT
Status: ENABLED
Source: Palo Alto Networks
RuleID: 342
ID: 7cdcafb1-cc36-4608-87da-eaed966d3c7e
Prevent: yes
XQL: no
Tactic: TA0112 - Defense Impairment
Tech: T1685 - Disable or Modify Tools
Modified: 1770828397992
src: biocs/7cdcafb1-cc36-4608-87da-eaed966d3c7e

## Comment

AMSI (Antimalware Scan Interface) provides enhanced malware protection on Windows 10 machines. Attackers may try to bypass this mechanism and run malicious code.

## Indicator

```
Process action type = execution AND target process cmd = *system.management.automation.amsiutils*amsiinitfailed*
no entity
attribute
operator
value
connector
TEXT attributes attribute
attributes operator
attributes value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: *system.management.automation.amsiutils*amsiinitfailed*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
