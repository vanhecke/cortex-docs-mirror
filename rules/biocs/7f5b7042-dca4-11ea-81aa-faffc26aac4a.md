# Rundll32.exe with 'main' as EntryPoint
Sev: SEV_030_MEDIUM
Cat: EXECUTION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 18
ID: 7f5b7042-dca4-11ea-81aa-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0005 - Stealth
Tech: T1218.011 - System Binary Proxy Execution: Rundll32
Modified: 1798372066819
src: biocs/7f5b7042-dca4-11ea-81aa-faffc26aac4a

## Comment

Rundll32.exe ran with 'main' as EntryPoint. Attackers may leverage rundll32.exe to execute malicious functions and DLLs.

## Indicator

```
Process action type = execution AND target process cmd =~ rundll32.*dll[\s]*,[\s]*main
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: REGEX
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: rundll32.*dll[\s]*,[\s]*main
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].node: attributes
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: yes
```
