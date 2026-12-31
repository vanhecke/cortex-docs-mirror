# User account flagged as hidden
Sev: SEV_010_INFO
Cat: EVASION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 275
ID: d80fdcc9-4e46-4a90-bffd-666fcadb212e
Prevent: yes
XQL: no
Tactic: TA0005 - Stealth
Tech: T1078 - Valid Accounts
Modified: 1770828384318
src: biocs/d80fdcc9-4e46-4a90-bffd-666fcadb212e

## Comment

Look for unsigned processes that add an entry to the hidden users Registry key.

## Indicator

```
Registry action type = all AND registry data = 0 AND registry key name = *SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList Host host os = windows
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
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_VALUE: *SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList
investigation.REGISTRY_EVENT.filter.AND[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_FIELD: action_registry_data
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_VALUE: 0
investigation.REGISTRY_EVENT.filter.AND[2].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_FIELD: agent_os_type
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_VALUE: 1
investigation.REGISTRY_EVENT.filter.AND[3].isExtended: no
investigationType: REGISTRY_EVENT
runOnCGO: yes
```
