# Bitsadmin.exe used to download data
Sev: SEV_010_INFO
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 325
ID: 6aa957eb-d63e-4cee-99aa-89e21ef3acc8
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1197 - BITS Jobs
Modified: 1770828394424
src: biocs/6aa957eb-d63e-4cee-99aa-89e21ef3acc8

## Comment

Some attacks were known for abusing BITSAdmin in the past to hide how data was downloaded using legitimate Windows tools.

## Indicator

```
Process action type = execution AND target process cmd = */transfer * AND target process cmd != */upload * AND target process name = bitsadmin.exe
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
connector
TEXT attributes attribute
attributes operator
attributes value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: bitsadmin.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: */transfer *
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_TYPE: WILDCARD_NOT
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_VALUE: */upload *
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
