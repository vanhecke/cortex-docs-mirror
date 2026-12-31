# Nagios enumeration
Sev: SEV_020_LOW
Cat: CREDENTIAL_ACCESS
Status: ENABLED
Source: Palo Alto Networks
RuleID: 194
ID: 2f6f3ade-073e-11eb-9c0f-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0006 - Credential Access
Tech: T1003 - OS Credential Dumping
Modified: 1798372066819
src: biocs/2f6f3ade-073e-11eb-9c0f-faffc26aac4a

## Comment

A Nagios XI database may be enumerated for the credentials of the hosts monitored.

## Indicator

```
Process action type = execution AND target process cmd =~ mysql.*nagios\.nagios_(hosts|services|commands)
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: mysql.*nagios\.nagios_(hosts|services|commands)
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].node: attributes
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: yes
```
