# Suspicious process loads AMSI DLL
Sev: SEV_010_INFO
Cat: EXECUTION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 162
ID: d0ce0ecf-50f0-4dff-83f0-8bdc6b5d8dbd
Prevent: yes
XQL: no
Tactic: TA0002 - Execution
Tech: T1059.001 - Command and Scripting Interpreter: PowerShell
Modified: 1798372066819
src: biocs/d0ce0ecf-50f0-4dff-83f0-8bdc6b5d8dbd

## Comment

Amsi.dll is expected to be loaded from a few known processes (e.g. PowerShell). An image load from an unrelated LOLBIN may indicate PowerShell execution.

## Indicator

```
Image Load module path = *\amsi.dll Process initiated by = rundll32.exe , regasm.exe , installutil.exe , regsvcs.exe , regsvr32.exe AND initiator cmd != *printui.dll* AND *lenovo\* AND *\program files*\common files\vmware\* AND *\program files*\NVIDIA Corporation\* AND *PolicyAgentProvider.dll* AND *\windows\ccm\* AND *\windows\installer\* AND *GeneralTel.dll* AND *LogiLDA.dll* Host host os = windows
no entity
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
connector
xdr_actor value
connector
xdr_actor value
connector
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
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
no entity
ENUM xdr_agent attribute
xdr_agent operator
xdr_agent value
```

## Filter

```
investigation.MODULE_EVENT.filter.AND[0].SEARCH_FIELD: agent_os_type
investigation.MODULE_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.MODULE_EVENT.filter.AND[0].SEARCH_VALUE: 1
investigation.MODULE_EVENT.filter.AND[0].isExtended: no
investigation.MODULE_EVENT.filter.AND[0].node: xdr_agent
investigation.MODULE_EVENT.filter.AND[1].SEARCH_FIELD: action_module_path
investigation.MODULE_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.MODULE_EVENT.filter.AND[1].SEARCH_VALUE: *\amsi.dll
investigation.MODULE_EVENT.filter.AND[1].isExtended: no
investigation.MODULE_EVENT.filter.AND[2].OR[0].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[0].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[0].SEARCH_FIELD: actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[0].SEARCH_TYPE: EQ
investigation.MODULE_EVENT.filter.AND[2].OR[0].SEARCH_VALUE: rundll32.exe
investigation.MODULE_EVENT.filter.AND[2].OR[0].isExtended: no
investigation.MODULE_EVENT.filter.AND[2].OR[0].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[2].OR[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[1].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[1].SEARCH_FIELD: actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[1].SEARCH_TYPE: EQ
investigation.MODULE_EVENT.filter.AND[2].OR[1].SEARCH_VALUE: regasm.exe
investigation.MODULE_EVENT.filter.AND[2].OR[1].isExtended: no
investigation.MODULE_EVENT.filter.AND[2].OR[1].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[2].OR[2].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[2].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[2].SEARCH_FIELD: actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[2].SEARCH_TYPE: EQ
investigation.MODULE_EVENT.filter.AND[2].OR[2].SEARCH_VALUE: installutil.exe
investigation.MODULE_EVENT.filter.AND[2].OR[2].isExtended: no
investigation.MODULE_EVENT.filter.AND[2].OR[2].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[2].OR[3].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[3].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[3].SEARCH_FIELD: actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[3].SEARCH_TYPE: EQ
investigation.MODULE_EVENT.filter.AND[2].OR[3].SEARCH_VALUE: regsvcs.exe
investigation.MODULE_EVENT.filter.AND[2].OR[3].isExtended: no
investigation.MODULE_EVENT.filter.AND[2].OR[3].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[2].OR[4].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[4].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[4].SEARCH_FIELD: actor_process_image_name
investigation.MODULE_EVENT.filter.AND[2].OR[4].SEARCH_TYPE: EQ
investigation.MODULE_EVENT.filter.AND[2].OR[4].SEARCH_VALUE: regsvr32.exe
investigation.MODULE_EVENT.filter.AND[2].OR[4].isExtended: no
investigation.MODULE_EVENT.filter.AND[2].OR[4].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[0].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[0].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[0].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[0].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[0].SEARCH_VALUE: *printui.dll*
investigation.MODULE_EVENT.filter.AND[3].AND[0].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[0].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[1].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[1].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[1].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[1].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[1].SEARCH_VALUE: *lenovo\*
investigation.MODULE_EVENT.filter.AND[3].AND[1].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[1].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[2].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[2].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[2].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[2].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[2].SEARCH_VALUE: *\program files*\common files\vmware\*
investigation.MODULE_EVENT.filter.AND[3].AND[2].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[2].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[3].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[3].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[3].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[3].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[3].SEARCH_VALUE: *\program files*\NVIDIA Corporation\*
investigation.MODULE_EVENT.filter.AND[3].AND[3].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[3].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[4].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[4].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[4].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[4].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[4].SEARCH_VALUE: *PolicyAgentProvider.dll*
investigation.MODULE_EVENT.filter.AND[3].AND[4].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[4].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[5].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[5].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[5].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[5].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[5].SEARCH_VALUE: *\windows\ccm\*
investigation.MODULE_EVENT.filter.AND[3].AND[5].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[5].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[6].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[6].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[6].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[6].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[6].SEARCH_VALUE: *\windows\installer\*
investigation.MODULE_EVENT.filter.AND[3].AND[6].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[6].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[7].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[7].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[7].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[7].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[7].SEARCH_VALUE: *GeneralTel.dll*
investigation.MODULE_EVENT.filter.AND[3].AND[7].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[7].node: xdr_actor
investigation.MODULE_EVENT.filter.AND[3].AND[8].EXTRA_FIELDS[0]: causality_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[8].EXTRA_FIELDS[1]: os_actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[8].SEARCH_FIELD: actor_process_command_line
investigation.MODULE_EVENT.filter.AND[3].AND[8].SEARCH_TYPE: WILDCARD_NOT
investigation.MODULE_EVENT.filter.AND[3].AND[8].SEARCH_VALUE: *LogiLDA.dll*
investigation.MODULE_EVENT.filter.AND[3].AND[8].isExtended: no
investigation.MODULE_EVENT.filter.AND[3].AND[8].node: xdr_actor
investigationType: MODULE_EVENT
is_bql: no
runOnCGO: no
```
