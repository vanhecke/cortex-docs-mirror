# Manipulation of Windows DNS configuration using WMIC
Sev: SEV_020_LOW
Cat: TAMPERING
Status: ENABLED
Source: Palo Alto Networks
RuleID: 128
ID: ff9612ae-22ca-4ac2-bd3b-6bf1244dad8a
Prevent: yes
XQL: no
Tactic: TA0002 - Execution
Tech: T1047 - Windows Management Instrumentation
Modified: 1798372066819
src: biocs/ff9612ae-22ca-4ac2-bd3b-6bf1244dad8a

## Comment

This command can be leveraged by attackers to change the way DNS requests are sent, bypassing the corporate DNS servers.

## Indicator

```
Process action type = execution AND target process cmd = *call*SetDNSServerSearchOrder* AND target process name = wmic.exe Process initiator signature = Signed , Unsigned , N/A , Invalid Signature , Weak Hash , cgo signature = Signed , Unsigned , N/A , Invalid Signature , Weak Hash AND initiator signer != Citrix Systems, Inc. AND cgo signer != Citrix Systems, Inc. AND initiator cmd != *Nutanix* AND cgo cmd != *Nutanix* Host host os = windows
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
no entity
ENUM xdr_actor attribute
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
ENUM xdr_causality_actor attribute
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
TEXT xdr_actor attribute
xdr_actor operator
xdr_actor value
connector
TEXT xdr_causality_actor attribute
xdr_causality_actor operator
xdr_causality_actor value
connector
TEXT xdr_actor attribute
xdr_actor operator
xdr_actor value
connector
TEXT xdr_causality_actor attribute
xdr_causality_actor operator
xdr_causality_actor value
no entity
ENUM xdr_agent attribute
xdr_agent operator
xdr_agent value
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: wmic.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].node: attributes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: *call*SetDNSServerSearchOrder*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].node: attributes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[0].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[0].SEARCH_FIELD: actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[0].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[0].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_SIGNED"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[0].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[1].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[1].SEARCH_FIELD: actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[1].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[1].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_UNSIGNED"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[2].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[2].SEARCH_FIELD: actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[2].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[2].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_UNAVAILABLE"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[2].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[2].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[3].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[3].SEARCH_FIELD: actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[3].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[3].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_INVALID"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[3].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[3].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[4].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[4].SEARCH_FIELD: actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[4].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[4].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_WEAK_HASH"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[4].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[4].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[5].SEARCH_FIELD: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[5].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[5].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_SIGNED"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[5].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[5].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[6].SEARCH_FIELD: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[6].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[6].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_UNSIGNED"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[6].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[6].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[7].SEARCH_FIELD: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[7].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[7].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_UNAVAILABLE"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[7].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[7].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[8].SEARCH_FIELD: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[8].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[8].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_INVALID"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[8].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[8].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[9].SEARCH_FIELD: causality_actor_process_signature_status
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[9].SEARCH_TYPE: COMPLEX_EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[9].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_WEAK_HASH"}
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[9].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].OR[9].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[0].EXTRA_FIELDS[0]: causality_actor_process_signature_vendor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[0].SEARCH_FIELD: actor_process_signature_vendor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[0].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[0].SEARCH_VALUE: Citrix Systems, Inc.
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[0].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[1].SEARCH_FIELD: causality_actor_process_signature_vendor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[1].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[1].SEARCH_VALUE: Citrix Systems, Inc.
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[1].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].AND[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[0].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[0].SEARCH_FIELD: actor_process_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[0].SEARCH_TYPE: WILDCARD_NOT
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[0].SEARCH_VALUE: *Nutanix*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[0].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[1].SEARCH_FIELD: causality_actor_process_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[1].SEARCH_TYPE: WILDCARD_NOT
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[1].SEARCH_VALUE: *Nutanix*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[1].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].AND[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[5].SEARCH_FIELD: agent_os_type
investigation.PROCESS_EXECUTION_EVENT.filter.AND[5].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[5].SEARCH_VALUE: 1
investigation.PROCESS_EXECUTION_EVENT.filter.AND[5].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
