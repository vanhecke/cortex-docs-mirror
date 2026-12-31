# Active Setup Registry Autostart
Sev: SEV_020_LOW
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 338
ID: 6dedf6eb-38a0-467b-858c-cacef3ddb3bb
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1547.014 - Boot or Logon Autostart Execution: Active Setup
Modified: 1798372066819
src: biocs/6dedf6eb-38a0-467b-858c-cacef3ddb3bb

## Comment

Suspicious modification of the active setup registry for persistence and privilege escalation.

## Indicator

```
Registry action type = create_registry_key , set_registry_value AND registry data = *.dll AND registry key name = HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Active Setup\Installed Components AND registry value name = StubPath Host host os = windows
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
investigation.REGISTRY_EVENT.filter.AND[0].SEARCH_FIELD: agent_os_type
investigation.REGISTRY_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[0].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[0].node: xdr_agent
investigation.REGISTRY_EVENT.filter.AND[1].OR[0].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[1].OR[0].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[1].OR[0].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[1].OR[0].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[1].OR[1].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[1].OR[1].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[1].OR[1].SEARCH_VALUE: 4
investigation.REGISTRY_EVENT.filter.AND[1].OR[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_FIELD: action_registry_key_name
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_VALUE: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Active Setup\Installed Components
investigation.REGISTRY_EVENT.filter.AND[2].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].node: attributes
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_FIELD: action_registry_data
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_VALUE: *.dll
investigation.REGISTRY_EVENT.filter.AND[3].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[3].node: attributes
investigation.REGISTRY_EVENT.filter.AND[4].SEARCH_FIELD: action_registry_value_name
investigation.REGISTRY_EVENT.filter.AND[4].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[4].SEARCH_VALUE: StubPath
investigation.REGISTRY_EVENT.filter.AND[4].isExtended: no
investigationType: REGISTRY_EVENT
runOnCGO: yes
```
