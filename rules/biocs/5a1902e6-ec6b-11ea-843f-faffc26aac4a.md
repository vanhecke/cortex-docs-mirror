# Space after filename creation
Sev: SEV_010_INFO
Cat: EVASION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 227
ID: 5a1902e6-ec6b-11ea-843f-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0005 - Stealth
Tech: T1036.006 - Masquerading: Space after Filename
Modified: 1798372066819
src: biocs/5a1902e6-ec6b-11ea-843f-faffc26aac4a

## Comment

An attacker may append a space to the end of a filename to change how it's processed by the operating system.

## Indicator

```
File action type = create , rename AND file name =~ \.[a-z]+\s+ Host host os = linux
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
no entity
ENUM xdr_agent attribute
xdr_agent operator
xdr_agent value
```

## Filter

```
investigation.FILE_EVENT.filter.AND[0].OR[0].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].OR[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].OR[0].SEARCH_VALUE: 1
investigation.FILE_EVENT.filter.AND[0].OR[0].isExtended: no
investigation.FILE_EVENT.filter.AND[0].OR[1].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].OR[1].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].OR[1].SEARCH_VALUE: 3
investigation.FILE_EVENT.filter.AND[0].OR[1].isExtended: no
investigation.FILE_EVENT.filter.AND[1].SEARCH_FIELD: action_file_name
investigation.FILE_EVENT.filter.AND[1].SEARCH_TYPE: REGEX
investigation.FILE_EVENT.filter.AND[1].SEARCH_VALUE: \.[a-z]+\s+
investigation.FILE_EVENT.filter.AND[1].isExtended: no
investigation.FILE_EVENT.filter.AND[1].node: attributes
investigation.FILE_EVENT.filter.AND[2].SEARCH_FIELD: agent_os_type
investigation.FILE_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[2].SEARCH_VALUE: 4
investigation.FILE_EVENT.filter.AND[2].isExtended: no
investigation.FILE_EVENT.filter.AND[2].node: xdr_agent
investigationType: FILE_EVENT
is_bql: no
runOnCGO: yes
```
