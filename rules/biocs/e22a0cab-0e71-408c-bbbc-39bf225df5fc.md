# WerFault ReflectDebugger key set in Registry
Sev: SEV_030_MEDIUM
Cat: EXECUTION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 349
ID: e22a0cab-0e71-408c-bbbc-39bf225df5fc
Prevent: yes
XQL: no
Tactic: TA0005 - Stealth
Tech: T1218 - System Binary Proxy Execution
Modified: 1770828399464
src: biocs/e22a0cab-0e71-408c-bbbc-39bf225df5fc

## Comment

The WerFault.exe signed Windows process may be tricked into running a malicious executable by setting the ReflectDebugger key in the Registry.

## Indicator

```
Registry action type = create_registry_key , delete_registry_key , rename_registry_key , set_registry_value AND registry value name = *reflectdebugger* Host host os = windows
no entity
ENUM action attribute
action operator
action value
connector
action value
connector
action value
connector
action value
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
investigation.REGISTRY_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[0].OR[0].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: 2
investigation.REGISTRY_EVENT.filter.AND[0].OR[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[0].OR[2].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[0].OR[2].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].OR[2].SEARCH_VALUE: 3
investigation.REGISTRY_EVENT.filter.AND[0].OR[2].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[0].OR[3].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[0].OR[3].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].OR[3].SEARCH_VALUE: 4
investigation.REGISTRY_EVENT.filter.AND[0].OR[3].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_FIELD: action_registry_value_name
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_VALUE: *reflectdebugger*
investigation.REGISTRY_EVENT.filter.AND[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_FIELD: agent_os_type
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[2].isExtended: no
investigationType: REGISTRY_EVENT
runOnCGO: yes
```
