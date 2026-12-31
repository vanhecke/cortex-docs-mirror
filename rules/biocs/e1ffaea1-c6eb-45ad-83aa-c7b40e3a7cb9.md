# Scripting process reads Outlook data files
Sev: SEV_010_INFO
Cat: COLLECTION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 219
ID: e1ffaea1-c6eb-45ad-83aa-c7b40e3a7cb9
Prevent: yes
XQL: no
Tactic: TA0009 - Collection
Tech: T1114 - Email Collection
Modified: 1798372066819
src: biocs/e1ffaea1-c6eb-45ad-83aa-c7b40e3a7cb9

## Comment

Attackers may try to retrieve email data and sensitive information from .ost and .pst files.

## Indicator

```
File file name = *.ost , *.pst AND action type = read Process initiated by = cscript.exe , wscript.exe , powershell.exe , mshta.exe , rundll32.exe , cmd.exe , cgo name = cscript.exe , wscript.exe , powershell.exe , mshta.exe , rundll32.exe , cmd.exe
no entity
TEXT attributes attribute
attributes operator
attributes value
connector
attributes value
connector
ENUM action attribute
action operator
action value
no entity
TEXT xdr_actor attribute
xdr_actor operator
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
TEXT xdr_causality_actor attribute
xdr_causality_actor operator
xdr_causality_actor value
connector
xdr_causality_actor value
connector
xdr_causality_actor value
connector
xdr_causality_actor value
connector
xdr_causality_actor value
connector
xdr_causality_actor value
```

## Filter

```
investigation.FILE_EVENT.filter.AND[0].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].SEARCH_VALUE: 2
investigation.FILE_EVENT.filter.AND[0].isExtended: no
investigation.FILE_EVENT.filter.AND[1].OR[0].SEARCH_FIELD: action_file_name
investigation.FILE_EVENT.filter.AND[1].OR[0].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[1].OR[0].SEARCH_VALUE: *.ost
investigation.FILE_EVENT.filter.AND[1].OR[0].isExtended: no
investigation.FILE_EVENT.filter.AND[1].OR[1].SEARCH_FIELD: action_file_name
investigation.FILE_EVENT.filter.AND[1].OR[1].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[1].OR[1].SEARCH_VALUE: *.pst
investigation.FILE_EVENT.filter.AND[1].OR[1].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[0].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[0].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[0].SEARCH_VALUE: cscript.exe
investigation.FILE_EVENT.filter.AND[2].OR[0].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[0].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[1].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[1].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[1].SEARCH_VALUE: wscript.exe
investigation.FILE_EVENT.filter.AND[2].OR[1].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[1].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[2].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[2].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[2].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[2].SEARCH_VALUE: powershell.exe
investigation.FILE_EVENT.filter.AND[2].OR[2].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[2].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[3].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[3].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[3].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[3].SEARCH_VALUE: mshta.exe
investigation.FILE_EVENT.filter.AND[2].OR[3].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[3].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[4].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[4].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[4].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[4].SEARCH_VALUE: rundll32.exe
investigation.FILE_EVENT.filter.AND[2].OR[4].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[4].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[5].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[5].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[5].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[5].SEARCH_VALUE: cmd.exe
investigation.FILE_EVENT.filter.AND[2].OR[5].isExtended: no
investigation.FILE_EVENT.filter.AND[2].OR[5].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[6].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[6].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[6].SEARCH_VALUE: cscript.exe
investigation.FILE_EVENT.filter.AND[2].OR[6].isExtended: yes
investigation.FILE_EVENT.filter.AND[2].OR[6].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[7].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[7].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[7].SEARCH_VALUE: wscript.exe
investigation.FILE_EVENT.filter.AND[2].OR[7].isExtended: yes
investigation.FILE_EVENT.filter.AND[2].OR[7].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[8].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[8].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[8].SEARCH_VALUE: powershell.exe
investigation.FILE_EVENT.filter.AND[2].OR[8].isExtended: yes
investigation.FILE_EVENT.filter.AND[2].OR[8].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[9].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[9].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[9].SEARCH_VALUE: mshta.exe
investigation.FILE_EVENT.filter.AND[2].OR[9].isExtended: yes
investigation.FILE_EVENT.filter.AND[2].OR[9].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[10].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[10].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[10].SEARCH_VALUE: rundll32.exe
investigation.FILE_EVENT.filter.AND[2].OR[10].isExtended: yes
investigation.FILE_EVENT.filter.AND[2].OR[10].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].OR[11].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[2].OR[11].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].OR[11].SEARCH_VALUE: cmd.exe
investigation.FILE_EVENT.filter.AND[2].OR[11].isExtended: yes
investigation.FILE_EVENT.filter.AND[2].OR[11].node: xdr_actor
investigationType: FILE_EVENT
runOnCGO: yes
```
