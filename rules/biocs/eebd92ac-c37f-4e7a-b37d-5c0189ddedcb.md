# Credential dumping via fgdump.exe
Sev: SEV_030_MEDIUM
Cat: CREDENTIAL_ACCESS
Status: ENABLED
Source: Palo Alto Networks
RuleID: 223
ID: eebd92ac-c37f-4e7a-b37d-5c0189ddedcb
Prevent: yes
XQL: no
Tactic: TA0006 - Credential Access
Tech: T1003 - OS Credential Dumping
Modified: 1770828374714
src: biocs/eebd92ac-c37f-4e7a-b37d-5c0189ddedcb

## Comment

Attackers may use fgdump.exe to perform local credential dumping.

## Indicator

```
Process action type = execution AND target process name = fgdump.exe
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: fgdump.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
