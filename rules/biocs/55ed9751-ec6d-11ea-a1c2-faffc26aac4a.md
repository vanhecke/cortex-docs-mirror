# Modifying ELF file capabilities via setcap
Sev: SEV_010_INFO
Cat: FILE_PRIVILEGE_MANIPULATION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 309
ID: 55ed9751-ec6d-11ea-a1c2-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0004 - Privilege Escalation
Tech: T1068 - Exploitation for Privilege Escalation
Modified: 1770828390753
src: biocs/55ed9751-ec6d-11ea-a1c2-faffc26aac4a

## Comment

An attacker may attempt to gain privileges by setting the capabilities of a file.

## Indicator

```
Process action type = execution AND target process name = setcap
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: setcap
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: yes
```
