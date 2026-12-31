# Port Monitor added in Registry
Sev: SEV_020_LOW
Cat: PERSISTENCE
Status: ENABLED
Source: Palo Alto Networks
RuleID: 204
ID: bc1df7df-f4a0-4470-bfbd-e042fc8cfe0a
Prevent: yes
XQL: no
Tactic: TA0003 - Persistence
Tech: T1547.010 - Boot or Logon Autostart Execution: Port Monitors
Modified: 1798372066819
src: biocs/bc1df7df-f4a0-4470-bfbd-e042fc8cfe0a

## Comment

Adversaries may use port monitors to run an adversary-supplied DLL during system boot for persistence or privilege escalation.

## Indicator

```
Registry registry data = *.dll AND registry key name = HKEY_LOCAL_MACHINE\SYSTEM\*ControlSet*\Control\Print\Monitors\ART AND action type = set_registry_value Host host os = windows
no entity
TEXT attributes attribute
attributes operator
attributes value
connector
TEXT attributes attribute
attributes operator
attributes value
connector
ENUM action attribute
action operator
action value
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
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_FIELD: event_sub_type
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_TYPE: EQ
investigation.REGISTRY_EVENT.filter.AND[1].SEARCH_VALUE: 4
investigation.REGISTRY_EVENT.filter.AND[1].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_FIELD: action_registry_key_name
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[2].SEARCH_VALUE: HKEY_LOCAL_MACHINE\SYSTEM\*ControlSet*\Control\Print\Monitors\ART
investigation.REGISTRY_EVENT.filter.AND[2].isExtended: no
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_FIELD: action_registry_data
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_TYPE: WILDCARD
investigation.REGISTRY_EVENT.filter.AND[3].SEARCH_VALUE: *.dll
investigation.REGISTRY_EVENT.filter.AND[3].isExtended: no
investigationType: REGISTRY_EVENT
runOnCGO: yes
```
