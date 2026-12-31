# Command enumeration via sudo
Sev: SEV_010_INFO
Cat: PRIVILEGE_ESCALATION
Status: ENABLED
Source: Palo Alto Networks
RuleID: 209
ID: 7af2c323-fd91-11ea-9ce5-faffc26aac4a
Prevent: yes
XQL: no
Tactic: TA0004 - Privilege Escalation
Tech: T1548.003 - Abuse Elevation Control Mechanism: Sudo and Sudo Caching
Modified: 1798372066819
src: biocs/7af2c323-fd91-11ea-9ce5-faffc26aac4a

## Comment

The 'sudo -l' command was executed to enumerate commands that can be executed by a user.

## Indicator

```
Process action type = execution AND target process cmd =~ -l |-l$ AND target process name = sudo Host host os = linux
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: sudo
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: REGEX
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: -l |-l$
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_FIELD: agent_os_type
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].SEARCH_VALUE: 4
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[2].node: xdr_agent
investigationType: PROCESS_EXECUTION_EVENT
is_bql: no
runOnCGO: yes
```
