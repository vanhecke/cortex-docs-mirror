# Shim database registration via Registry
Sev: SEV_010_INFO
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 272
ID: 746eabe1-e0c3-11ea-88e5-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1546.011 - Event Triggered Execution: Application Shimming
Modified: 1798372066819
src: biocs/746eabe1-e0c3-11ea-88e5-faffc26aac4a

## Comment

Application shim databases may be leveraged for privilege escalation and persistence, and can be installed by modifying the Registry.

## Indicator

```
Registry action type = create_registry_key , set_registry_value AND registry key name = *software\microsoft\windows nt\currentversion\appcompatflags\installedsdb* , *software\microsoft\windows nt\currentversion\appcompatflags\custom* Host host os = windows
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
investigation.REGISTRY_EVENT.filter.AND[2].OR[0].SEARCH_FIELD: action_registry_key_name
investigation.REGISTRY_EVENT.filter.AND[2].OR[0].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[2].OR[0].SEARCH_VALUE: *software\microsoft\windows nt\currentversion\appcompatflags\installedsdb*
investigation.REGISTRY_EVENT.filter.AND[2].OR[0].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].OR[0].node: attributes
investigation.REGISTRY_EVENT.filter.AND[2].OR[1].SEARCH_FIELD: action_registry_key_name
investigation.REGISTRY_EVENT.filter.AND[2].OR[1].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[2].OR[1].SEARCH_VALUE: *software\microsoft\windows nt\currentversion\appcompatflags\custom*
investigation.REGISTRY_EVENT.filter.AND[2].OR[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].OR[1].node: attributes
investigationType: REGISTRY_EVENT
is_bql: no
runOnCGO: yes
```
