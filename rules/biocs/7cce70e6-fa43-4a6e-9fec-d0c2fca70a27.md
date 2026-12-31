# Keychain Unlock
Sev: SEV_010_INFO
Cat: CREDENTIAL_ACCESS
Status: ENABLED
Source: Palo Alto Networks
RuleID: 254
ID: 7cce70e6-fa43-4a6e-9fec-d0c2fca70a27
Prevent: yes
XQL: no
Tactic: TA0006 - Credential Access
Tech: T1555.002 - Credentials from Password Stores: Securityd Memory
Modified: 1770828380292
src: biocs/7cce70e6-fa43-4a6e-9fec-d0c2fca70a27

## Comment

Detected Keychain unlocking.

## Indicator

```
Process action type = execution AND target process cmd =~ .*unlock-keychain.* AND target process name = security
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
```

## Filter

```
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_FIELD: action_process_image_name
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: security
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: REGEX
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: .*unlock-keychain.*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
