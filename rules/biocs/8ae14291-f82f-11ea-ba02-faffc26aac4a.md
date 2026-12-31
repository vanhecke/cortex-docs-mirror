# Office process spawns verclsid.exe
Sev: SEV_010_INFO
Cat: EXECUTION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 170
ID: 8ae14291-f82f-11ea-ba02-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0001 - Initial Access
Tech: T1566.001 - Phishing: Spearphishing Attachment
Modified: 1798372066819
src: biocs/8ae14291-f82f-11ea-ba02-faffc26aac4a

## Comment

A Microsoft Office process launching verclsid.exe may be a sign of phishing.

## Indicator

```
Process action type = execution AND target process name = verclsid.exe Process initiated by = winword.exe , excel.exe , powerpnt.exe
no entity
attribute
operator
value
connector
TEXT attributes attribute
attributes operator
attributes value
no entity
TEXT xdr_actor attribute
xdr_actor operator
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: winword.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: excel.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].SEARCH_VALUE: powerpnt.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[2].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: verclsid.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].node: attributes
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: no
```
