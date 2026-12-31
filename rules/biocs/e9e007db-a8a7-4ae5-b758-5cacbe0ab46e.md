# Compressed archive created using tar
Sev: SEV_010_INFO
Cat: COLLECTION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 190
ID: e9e007db-a8a7-4ae5-b758-5cacbe0ab46e
Prevent: yes
XQL: no
Tactic: TA0009 - Collection
Tech: T1560 - Archive Collected Data
Modified: 1770828367735
src: biocs/e9e007db-a8a7-4ae5-b758-5cacbe0ab46e

## Comment

Attackers may use the tar built-in tool to stage a file for exfiltration.

## Indicator

```
Process action type = execution AND target process cmd = *-cvzf* AND target process name = tar
no entity
attribute
operator
value
connector
TEXT attributes attribute
attributes operator
attributes value
connector
TEXT attributes attribute
attributes operator
attributes value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: tar
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: *-cvzf*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
