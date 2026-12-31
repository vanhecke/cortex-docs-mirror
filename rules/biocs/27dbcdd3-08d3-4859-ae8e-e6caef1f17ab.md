# Manipulation of Winlogon 'Notify' autostart Registry key
Sev: SEV_010_INFO
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 130
ID: 27dbcdd3-08d3-4859-ae8e-e6caef1f17ab
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1547.004 - Boot or Logon Autostart Execution: Winlogon Helper DLL
Modified: 1770828355923
src: biocs/27dbcdd3-08d3-4859-ae8e-e6caef1f17ab

## Comment

Since Winlogon handles the Secure Attention Sequence (SAS) (Ctrl+Alt+Del), notify subkeys found at HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Notify are used to notify event handles when SAS happens and load a DLL. This DLL can be edited to launch whenever such a SAS event occurs.

## Indicator

```
Registry action type = all AND registry key name = *\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Notify Host host os = windows
no entity
attribute
operator
value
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
investigation.REGISTRY_EVENT.filter.AND[0].OR[4].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[0].OR[4].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[0].OR[4].SEARCH_VALUE: 5
investigation.REGISTRY_EVENT.filter.AND[0].OR[4].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_FIELD: action_registry_key_name
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_VALUE: *\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Notify
investigation.REGISTRY_EVENT.filter.AND[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_FIELD: agent_os_type
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[2].isExtended: no
investigationType: REGISTRY_EVENT
runOnCGO: yes
```
