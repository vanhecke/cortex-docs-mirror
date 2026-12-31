# Permissive file privileges were granted
Sev: SEV_010_INFO
Cat: EVASION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 103
ID: 1fc409f0-ec4e-11ea-829b-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0112 - Defense Impairment
Tech: T1222 - File and Directory Permissions Modification
Modified: 1798372066819
src: biocs/1fc409f0-ec4e-11ea-829b-faffc26aac4a

## Comment

Setting readable, writable, and executable permissions for all users may pose a major security risk.

## Indicator

```
Process action type = execution AND target process cmd = *chmod*777* , *chmod*a+*
no entity
attribute
operator
value
connector
TEXT attributes attribute
attributes operator
attributes value
connector
attributes value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: *chmod*777*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].node: attributes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: *chmod*a+*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].node: attributes
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: yes
```
