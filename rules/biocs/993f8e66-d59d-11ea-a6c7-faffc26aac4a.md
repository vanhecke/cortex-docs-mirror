# Suspicious .NET process spawns csc.exe
Sev: SEV_020_LOW
Cat: EVASION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 97
ID: 993f8e66-d59d-11ea-a6c7-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0005 - Stealth
Tech: T1036 - Masquerading; T1027.004 - Obfuscated Files or Information: Compile After Delivery
Modified: 1798372066819
src: biocs/993f8e66-d59d-11ea-a6c7-faffc26aac4a

## Comment

A suspicious process in the Microsoft .NET directory spawned the C# compiler. This may occur if an attacker masquerades a process like MSBuild (e.g. PowerLessShell).

## Indicator

```
Process action type = execution AND target process name = csc.exe Process initiated by != ieexec.exe AND msbuild.exe AND aspnet_compiler.exe AND servicemodelreg.exe AND webdev.webserver.exe AND installutil.exe AND microsoft.workflow.compiler.exe AND regasm.exe AND initiator path = *windows\microsoft.net* AND cgo name != werfault.exe Host host os = windows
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: csc.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].node: attributes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].EXTRA_FIELDS[0]: causality_actor_process_image_path
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].EXTRA_FIELDS[1]: os_actor_process_image_path
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: actor_process_image_path
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: *windows\microsoft.net*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].SEARCH_VALUE: ieexec.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[0].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].SEARCH_VALUE: msbuild.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[1].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].SEARCH_VALUE: aspnet_compiler.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[2].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].SEARCH_VALUE: servicemodelreg.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[3].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].SEARCH_VALUE: webdev.webserver.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[4].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].SEARCH_VALUE: installutil.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[5].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].SEARCH_VALUE: microsoft.workflow.compiler.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[6].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].EXTRA_FIELDS[1]: os_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].SEARCH_FIELD: actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].SEARCH_VALUE: regasm.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].AND[7].node: xdr_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].SEARCH_FIELD: causality_actor_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].SEARCH_TYPE: NEQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].SEARCH_VALUE: werfault.exe
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].isExtended: yes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[3].node: xdr_causality_actor
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].SEARCH_FIELD: agent_os_type
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].SEARCH_VALUE: 1
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[4].node: xdr_agent
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: no
```
