# Suspicious executable created in a .NET directory
Sev: SEV_040_HIGH
Cat: EVASION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 151
ID: 5bc9ba00-d590-11ea-ba6f-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0005 - Stealth
Tech: T1127 - Trusted Developer Utilities Proxy Execution
Modified: 1798372066819
src: biocs/5bc9ba00-d590-11ea-ba6f-faffc26aac4a

## Comment

Cmd.exe created an executable file in the Microsoft .NET directory. This behavior is exhibited in the PowerLessShell tool to disguise MSBuild.exe.

## Indicator

```
File file path = *windows\microsoft.net*.exe AND action type = create Process initiated by = cmd.exe
no entity
TEXT attributes attribute
attributes operator
attributes value
connector
ENUM action attribute
action operator
action value
no entity
TEXT xdr_actor attribute
xdr_actor operator
xdr_actor value
```

## Filter

```
investigation.FILE_EVENT.filter.AND[0].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].SEARCH_VALUE: 1
investigation.FILE_EVENT.filter.AND[0].isExtended: no
investigation.FILE_EVENT.filter.AND[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[1].SEARCH_VALUE: cmd.exe
investigation.FILE_EVENT.filter.AND[1].isExtended: no
investigation.FILE_EVENT.filter.AND[1].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[2].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[2].SEARCH_VALUE: *windows\microsoft.net*.exe
investigation.FILE_EVENT.filter.AND[2].isExtended: no
investigation.FILE_EVENT.filter.AND[2].node: attributes
investigationType: FILE_EVENT
is_bql: no
runOnCGO: no
```
