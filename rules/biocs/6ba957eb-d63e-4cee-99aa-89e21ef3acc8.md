# Bitsadmin.exe used to upload data
Sev: SEV_040_HIGH
Cat: EXFILTRATION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 271
ID: 6ba957eb-d63e-4cee-99aa-89e21ef3acc8
Prevent: yes
XQL: no
Tactic: TA0010 - Exfiltration; TA0005 - Stealth
Tech: T1048 - Exfiltration Over Alternative Protocol; T1197 - BITS Jobs
Modified: 1770828383656
src: biocs/6ba957eb-d63e-4cee-99aa-89e21ef3acc8

## Comment

Some attacks are known to abuse BITSAdmin to hide how data upload using legitimate Windows tools.

## Indicator

```
Process action type = execution AND target process cmd = */transfer * AND */upload * AND target process name = bitsadmin.exe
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_VALUE: */upload *
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
