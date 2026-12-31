# Print spooler set to load new DLL on boot
Sev: SEV_010_INFO
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 81
ID: 87bff3b7-1bdb-4e2d-8bea-36bfb0a5da11
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1547.010 - Boot or Logon Autostart Execution: Port Monitors
Modified: 1798372066819
src: biocs/87bff3b7-1bdb-4e2d-8bea-36bfb0a5da11

## Comment

Malware can use this technique to load malicious code at startup that will persist on system reboot. This DLL must be located in C:\Windows\System32 and will be loaded by the print spooler service, spoolsv.exe, on boot. A port monitor can be set through the AddMonitor API.

## Indicator

```
Registry action type = set_registry_value , create_registry_key AND registry data != BPSLMONITOR.DLL AND registry key name = *Control\Print\Monitors* AND registry value name = driver Host host os = windows
no entity
ENUM action attribute
action operator
action value
connector
action value
connector
TEXT attributes attribute
attributes operator
attributes value
connector
TEXT attributes attribute
attributes operator
attributes value
connector
TEXT attributes attribute
attributes operator
attributes value
no entity
ENUM xdr_agent attribute
xdr_agent operator
xdr_agent value
```

## Filter

```
investigation.REGISTRY_EVENT.filter.AND[0].OR[0].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[0].OR[0].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: 4
investigation.REGISTRY_EVENT.filter.AND[0].OR[0].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_FIELD: action_registry_key_name
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_VALUE: *Control\Print\Monitors*
investigation.REGISTRY_EVENT.filter.AND[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[1].node: attributes
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_FIELD: agent_os_type
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[2].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].node: xdr_agent
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_FIELD: action_registry_value_name
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_VALUE: driver
investigation.REGISTRY_EVENT.filter.AND[3].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[4].SEARCH_FIELD: action_registry_data
investigation.REGISTRY_EVENT.filter.AND[4].SEARCH_TYPE: NEQ
investigation.REGISTRY_EVENT.filter.AND[4].SEARCH_VALUE: BPSLMONITOR.DLL
investigation.REGISTRY_EVENT.filter.AND[4].isExtended: no
investigationType: REGISTRY_EVENT
is_bql: no
runOnCGO: yes
```
