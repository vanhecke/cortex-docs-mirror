# Credentials from Web Browsers
Sev: SEV_010_INFO
Cat: CREDENTIAL_ACCESS
Status: ENABLED
Source: Palo Alto Networks
RuleID: 249
ID: 737d6f4d-8ddc-4334-abbd-dab5b9a6dc52
Prevent: yes
XQL: no
Tactic: TA0006 - Credential Access
Tech: T1555.003 - Credentials from Password Stores: Credentials from Web Browsers
Modified: 1798372066819
src: biocs/737d6f4d-8ddc-4334-abbd-dab5b9a6dc52

## Comment

Detects attempt to copy browser files to acquire credentials.

## Indicator

```
Process action type = execution AND target process cmd =~ .*[/]Application Support[/](Island|Google)([/]Chrome[/]Default|[/]Chrome[/]User Data[/]Default)?[/].*Login Data.* AND target process name = cp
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
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].SEARCH_VALUE: cp
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[0].node: attributes
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_FIELD: action_process_image_command_line
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_TYPE: REGEX
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].SEARCH_VALUE: .*[/]Application Support[/](Island|Google)([/]Chrome[/]Default|[/]Chrome[/]User Data[/]Default)?[/].*Login Data.*
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].isExtended: no
investigation.PROCESS_EXECUTION_EVENT.filter.AND[1].node: attributes
investigationType: PROCESS_EXECUTION_EVENT
runOnCGO: yes
```
