# Write to .bash_profile
Sev: SEV_010_INFO
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 119
ID: 1119d1ec-cdfb-404b-ae82-475b8fcf8ddc
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1546.004 - Event Triggered Execution: Unix Shell Configuration Modification
Modified: 1770828353993
src: biocs/1119d1ec-cdfb-404b-ae82-475b8fcf8ddc

## Comment

Commands in ~/.bash_profile are executed on every user shell login with a username and password.

## Indicator

```
File file name = .bash_profile AND action type = write
no entity
TEXT attributes attribute
attributes operator
attributes value
connector
ENUM action attribute
action operator
action value
```

## Filter

```
investigation.FILE_EVENT.filter.AND[0].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].SEARCH_VALUE: 6
investigation.FILE_EVENT.filter.AND[0].isExtended: no
investigation.FILE_EVENT.filter.AND[1].SEARCH_FIELD: action_file_name
investigation.FILE_EVENT.filter.AND[1].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[1].SEARCH_VALUE: .bash_profile
investigation.FILE_EVENT.filter.AND[1].isExtended: no
investigationType: FILE_EVENT
runOnCGO: yes
```
