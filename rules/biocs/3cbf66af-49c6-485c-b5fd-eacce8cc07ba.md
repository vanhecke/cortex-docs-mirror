# Microsoft Office spawns curl/wget on a macOS device
Sev: SEV_010_INFO
Cat: EXFILTRATION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 156
ID: 3cbf66af-49c6-485c-b5fd-eacce8cc07ba
Prevent: yes
XQL: no
Tactic: TA0010 - Exfiltration
Tech: T1048.003 - Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol
Modified: 1798372066819
src: biocs/3cbf66af-49c6-485c-b5fd-eacce8cc07ba

## Comment

Microsoft Office Word/Excel/PowerPoint/Outlook spawn wget/curl on a macOS device.

## Indicator

```
Process action type = execution AND target process name = curl , wget Process initiated by = Microsoft Excel , Microsoft Word , Microsoft PowerPoint , Microsoft Outlook , cgo name = Microsoft Excel , Microsoft Word , Microsoft PowerPoint , Microsoft Outlook , os parent name = Microsoft Excel , Microsoft Word , Microsoft PowerPoint , Microsoft Outlook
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
TEXT xdr_os_actor attribute
xdr_os_actor operator
xdr_os_actor value
connector
xdr_os_actor value
connector
xdr_os_actor value
connector
xdr_os_actor value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: curl
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: wget
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].OR[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].SEARCH_VALUE: Microsoft Excel
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[0].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].SEARCH_VALUE: Microsoft Word
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].SEARCH_VALUE: Microsoft PowerPoint
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[2].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].SEARCH_VALUE: Microsoft Outlook
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[3].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[4].SEARCH_FIELD: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[4].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[4].SEARCH_VALUE: Microsoft Excel
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[4].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[4].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[5].SEARCH_FIELD: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[5].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[5].SEARCH_VALUE: Microsoft Excel
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[5].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[5].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[6].SEARCH_FIELD: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[6].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[6].SEARCH_VALUE: Microsoft Word
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[6].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[6].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[7].SEARCH_FIELD: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[7].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[7].SEARCH_VALUE: Microsoft Word
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[7].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[7].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[8].SEARCH_FIELD: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[8].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[8].SEARCH_VALUE: Microsoft PowerPoint
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[8].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[8].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[9].SEARCH_FIELD: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[9].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[9].SEARCH_VALUE: Microsoft PowerPoint
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[9].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[9].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[10].SEARCH_FIELD: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[10].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[10].SEARCH_VALUE: Microsoft Outlook
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[10].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[10].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[11].SEARCH_FIELD: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[11].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[11].SEARCH_VALUE: Microsoft Outlook
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[11].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].OR[11].node: xdr_actor
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
