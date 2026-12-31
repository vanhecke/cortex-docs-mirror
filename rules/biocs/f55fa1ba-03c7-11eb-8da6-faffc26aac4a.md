# VMware enumeration attempt
Sev: SEV_010_INFO
Cat: DISCOVERY
Status: ENABLED
Source: Palo Alto Networks
RuleID: 72
ID: f55fa1ba-03c7-11eb-8da6-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0007 - Discovery
Tech: T1497 - Virtualization/Sandbox Evasion
Modified: 1798372066819
src: biocs/f55fa1ba-03c7-11eb-8da6-faffc26aac4a

## Comment

An attacker may check for virtualization by searching for local vmx (VMware configuration) files.

## Indicator

```
Process action type = execution AND target process cmd =~ (find|locate).*\.vmx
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: (find|locate).*\.vmx
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].node: attributes
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: yes
```
