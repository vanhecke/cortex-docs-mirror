# Shim database file access
Sev: SEV_010_INFO
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 125
ID: 69db2597-e0c3-11ea-b0e2-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence; TA0004 - Privilege Escalation
Tech: T1546.011 - Event Triggered Execution: Application Shimming
Modified: 1798372066819
src: biocs/69db2597-e0c3-11ea-b0e2-faffc26aac4a

## Comment

An attacker may install a malicious SDB (shim database) file on disk for privilege escalation and persistence.

## Indicator

```
File action type = create , rename , write AND file path = *\windows\apppatch\custom\*
no entity
ENUM action attribute
action operator
action value
connector
action value
connector
action value
connector
TEXT attributes attribute
attributes operator
attributes value
```

## Filter

```
investigation.FILE_EVENT.filter.AND[0].OR[0].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].OR[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: 1
investigation.FILE_EVENT.filter.AND[0].OR[0].isExtended: no
investigation.FILE_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: 3
investigation.FILE_EVENT.filter.AND[0].OR[1].isExtended: no
investigation.FILE_EVENT.filter.AND[0].OR[2].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].OR[2].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].OR[2].SEARCH_VALUE: 6
investigation.FILE_EVENT.filter.AND[0].OR[2].isExtended: no
investigation.FILE_EVENT.filter.AND[1].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[1].SEARCH_VALUE: *\windows\apppatch\custom\*
investigation.FILE_EVENT.filter.AND[1].isExtended: no
investigation.FILE_EVENT.filter.AND[1].node: attributes
investigationType: FILE_EVENT
is_bql: no
runOnCGO: yes
```
