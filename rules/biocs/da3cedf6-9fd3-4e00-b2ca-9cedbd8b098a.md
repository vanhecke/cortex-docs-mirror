# Unsigned process reads Chromium credentials file
Sev: SEV_010_INFO
Cat: CREDENTIAL_ACCESS
Status: ENABLED
Source: Palo Alto Networks
RuleID: 322
ID: da3cedf6-9fd3-4e00-b2ca-9cedbd8b098a
Prevent: yes
XQL: no
Tactic: TA0006 - Credential Access
Tech: T1555.003 - Credentials from Password Stores: Credentials from Web Browsers
Modified: 1798372066819
src: biocs/da3cedf6-9fd3-4e00-b2ca-9cedbd8b098a

## Comment

Adversaries may acquire credentials from web browsers by reading files specific to the target browser.

## Indicator

```
File file path = *\users\*\appdata\local\7star\7star\user data\* , *\users\*\appdata\local\amigo\user data\* , *\users\*\appdata\local\bravesoftware\brave-browser\user data\* , *\users\*\appdata\local\centbrowser\user data\* , *\users\*\appdata\local\chedot\user data\* , *\users\*\appdata\local\google chrome sxs\user data\* , *\users\*\appdata\local\chromium\user data\* , *\users\*\appdata\local\coccoc\browser\user data\* , *\users\*\appdata\local\elements browser\user data\* , *\users\*\appdata\local\epic privacy browser\user data\* , *\users\*\appdata\local\google\chrome\user data\* , *\users\*\appdata\local\kometa\user data\* , *\users\*\appdata\local\orbitum\user data\* , *\users\*\appdata\local\sputnik\sputnik\user data\* , *\users\*\appdata\local\torch\user data\* , *\users\*\appdata\local\ucozmedia\uran\user data\* , *\users\*\appdata\local\vivaldi\user data\* , *\users\*\appdata\local\yandex\yandexbrowser\user data\* , *\users\*\appdata\local\microsoft\edge\user data\* AND file name = *login data AND action type = read Process initiated by != chrome.exe AND chromedriver.exe AND amigo.exe AND brave.exe AND centbrowser.exe AND chedot.exe AND browser.exe AND epic.exe AND kometa.exe AND orbitum.exe AND torch.exe AND uran.exe AND vivaldi.exe AND msedge.exe AND cgo name != svchost.exe AND system AND cgo signature = Unsigned , Invalid Signature AND initiator signature = Unsigned , Invalid Signature Host host os != linux AND host os = windows
no entity
TEXT attributes attribute
attributes operator
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
attributes value
connector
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
TEXT xdr_actor attribute
xdr_actor operator
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
xdr_actor value
connector
TEXT xdr_causality_actor attribute
xdr_causality_actor operator
xdr_causality_actor value
connector
xdr_causality_actor value
connector
ENUM xdr_causality_actor attribute
xdr_causality_actor operator
xdr_causality_actor value
connector
xdr_causality_actor value
connector
ENUM xdr_actor attribute
xdr_actor operator
xdr_actor value
connector
xdr_actor value
no entity
ENUM xdr_agent attribute
xdr_agent operator
xdr_agent value
connector
ENUM xdr_agent attribute
xdr_agent operator
xdr_agent value
```

## Filter

```
investigation.FILE_EVENT.filter.AND[0].SEARCH_FIELD: event_sub_type
investigation.FILE_EVENT.filter.AND[0].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[0].SEARCH_VALUE: 2
investigation.FILE_EVENT.filter.AND[0].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[0].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[0].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[0].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[0].SEARCH_VALUE: chrome.exe
investigation.FILE_EVENT.filter.AND[1].AND[0].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[0].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[1].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[1].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[1].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[1].SEARCH_VALUE: chromedriver.exe
investigation.FILE_EVENT.filter.AND[1].AND[1].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[1].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[2].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[2].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[2].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[2].SEARCH_VALUE: amigo.exe
investigation.FILE_EVENT.filter.AND[1].AND[2].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[2].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[3].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[3].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[3].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[3].SEARCH_VALUE: brave.exe
investigation.FILE_EVENT.filter.AND[1].AND[3].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[3].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[4].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[4].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[4].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[4].SEARCH_VALUE: centbrowser.exe
investigation.FILE_EVENT.filter.AND[1].AND[4].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[4].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[5].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[5].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[5].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[5].SEARCH_VALUE: chedot.exe
investigation.FILE_EVENT.filter.AND[1].AND[5].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[5].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[6].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[6].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[6].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[6].SEARCH_VALUE: browser.exe
investigation.FILE_EVENT.filter.AND[1].AND[6].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[6].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[7].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[7].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[7].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[7].SEARCH_VALUE: epic.exe
investigation.FILE_EVENT.filter.AND[1].AND[7].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[7].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[8].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[8].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[8].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[8].SEARCH_VALUE: kometa.exe
investigation.FILE_EVENT.filter.AND[1].AND[8].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[8].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[9].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[9].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[9].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[9].SEARCH_VALUE: orbitum.exe
investigation.FILE_EVENT.filter.AND[1].AND[9].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[9].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[10].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[10].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[10].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[10].SEARCH_VALUE: torch.exe
investigation.FILE_EVENT.filter.AND[1].AND[10].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[10].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[11].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[11].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[11].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[11].SEARCH_VALUE: uran.exe
investigation.FILE_EVENT.filter.AND[1].AND[11].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[11].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[12].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[12].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[12].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[12].SEARCH_VALUE: vivaldi.exe
investigation.FILE_EVENT.filter.AND[1].AND[12].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[12].node: xdr_actor
investigation.FILE_EVENT.filter.AND[1].AND[13].EXTRA_FIELDS[0]: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[13].SEARCH_FIELD: actor_process_image_name
investigation.FILE_EVENT.filter.AND[1].AND[13].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[1].AND[13].SEARCH_VALUE: msedge.exe
investigation.FILE_EVENT.filter.AND[1].AND[13].isExtended: no
investigation.FILE_EVENT.filter.AND[1].AND[13].node: xdr_actor
investigation.FILE_EVENT.filter.AND[2].SEARCH_FIELD: action_file_name
investigation.FILE_EVENT.filter.AND[2].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[2].SEARCH_VALUE: *login data
investigation.FILE_EVENT.filter.AND[2].isExtended: no
investigation.FILE_EVENT.filter.AND[2].node: attributes
investigation.FILE_EVENT.filter.AND[3].AND[0].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[3].AND[0].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[3].AND[0].SEARCH_VALUE: svchost.exe
investigation.FILE_EVENT.filter.AND[3].AND[0].isExtended: yes
investigation.FILE_EVENT.filter.AND[3].AND[0].node: xdr_causality_actor
investigation.FILE_EVENT.filter.AND[3].AND[1].SEARCH_FIELD: causality_actor_process_image_name
investigation.FILE_EVENT.filter.AND[3].AND[1].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[3].AND[1].SEARCH_VALUE: system
investigation.FILE_EVENT.filter.AND[3].AND[1].isExtended: yes
investigation.FILE_EVENT.filter.AND[3].AND[1].node: xdr_causality_actor
investigation.FILE_EVENT.filter.AND[4].SEARCH_FIELD: agent_os_type
investigation.FILE_EVENT.filter.AND[4].SEARCH_TYPE: NEQ
investigation.FILE_EVENT.filter.AND[4].SEARCH_VALUE: 4
investigation.FILE_EVENT.filter.AND[4].isExtended: no
investigation.FILE_EVENT.filter.AND[4].node: xdr_agent
investigation.FILE_EVENT.filter.AND[5].OR[0].SEARCH_FIELD: causality_actor_process_signature_status
investigation.FILE_EVENT.filter.AND[5].OR[0].SEARCH_TYPE: COMPLEX_EQ
investigation.FILE_EVENT.filter.AND[5].OR[0].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_UNSIGNED"}
investigation.FILE_EVENT.filter.AND[5].OR[0].isExtended: yes
investigation.FILE_EVENT.filter.AND[5].OR[0].node: xdr_causality_actor
investigation.FILE_EVENT.filter.AND[5].OR[1].SEARCH_FIELD: causality_actor_process_signature_status
investigation.FILE_EVENT.filter.AND[5].OR[1].SEARCH_TYPE: COMPLEX_EQ
investigation.FILE_EVENT.filter.AND[5].OR[1].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_INVALID"}
investigation.FILE_EVENT.filter.AND[5].OR[1].isExtended: yes
investigation.FILE_EVENT.filter.AND[5].OR[1].node: xdr_causality_actor
investigation.FILE_EVENT.filter.AND[6].OR[0].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.FILE_EVENT.filter.AND[6].OR[0].SEARCH_FIELD: actor_process_signature_status
investigation.FILE_EVENT.filter.AND[6].OR[0].SEARCH_TYPE: COMPLEX_EQ
investigation.FILE_EVENT.filter.AND[6].OR[0].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_UNSIGNED"}
investigation.FILE_EVENT.filter.AND[6].OR[0].isExtended: no
investigation.FILE_EVENT.filter.AND[6].OR[0].node: xdr_actor
investigation.FILE_EVENT.filter.AND[6].OR[1].EXTRA_FIELDS[0]: causality_actor_process_signature_status
investigation.FILE_EVENT.filter.AND[6].OR[1].SEARCH_FIELD: actor_process_signature_status
investigation.FILE_EVENT.filter.AND[6].OR[1].SEARCH_TYPE: COMPLEX_EQ
investigation.FILE_EVENT.filter.AND[6].OR[1].SEARCH_VALUE: {"COLLECTION_TYPE": "SIGNATURE_STATUS", "COLLECTION_VALUE": "SIGNATURE_INVALID"}
investigation.FILE_EVENT.filter.AND[6].OR[1].isExtended: no
investigation.FILE_EVENT.filter.AND[6].OR[1].node: xdr_actor
investigation.FILE_EVENT.filter.AND[7].OR[0].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[0].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[0].SEARCH_VALUE: *\users\*\appdata\local\7star\7star\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[0].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[0].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[1].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[1].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[1].SEARCH_VALUE: *\users\*\appdata\local\amigo\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[1].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[1].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[2].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[2].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[2].SEARCH_VALUE: *\users\*\appdata\local\bravesoftware\brave-browser\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[2].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[2].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[3].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[3].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[3].SEARCH_VALUE: *\users\*\appdata\local\centbrowser\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[3].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[3].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[4].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[4].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[4].SEARCH_VALUE: *\users\*\appdata\local\chedot\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[4].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[4].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[5].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[5].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[5].SEARCH_VALUE: *\users\*\appdata\local\google chrome sxs\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[5].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[5].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[6].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[6].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[6].SEARCH_VALUE: *\users\*\appdata\local\chromium\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[6].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[6].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[7].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[7].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[7].SEARCH_VALUE: *\users\*\appdata\local\coccoc\browser\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[7].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[7].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[8].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[8].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[8].SEARCH_VALUE: *\users\*\appdata\local\elements browser\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[8].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[8].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[9].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[9].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[9].SEARCH_VALUE: *\users\*\appdata\local\epic privacy browser\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[9].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[9].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[10].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[10].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[10].SEARCH_VALUE: *\users\*\appdata\local\google\chrome\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[10].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[10].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[11].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[11].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[11].SEARCH_VALUE: *\users\*\appdata\local\kometa\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[11].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[11].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[12].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[12].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[12].SEARCH_VALUE: *\users\*\appdata\local\orbitum\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[12].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[12].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[13].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[13].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[13].SEARCH_VALUE: *\users\*\appdata\local\sputnik\sputnik\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[13].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[13].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[14].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[14].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[14].SEARCH_VALUE: *\users\*\appdata\local\torch\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[14].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[14].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[15].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[15].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[15].SEARCH_VALUE: *\users\*\appdata\local\ucozmedia\uran\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[15].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[15].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[16].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[16].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[16].SEARCH_VALUE: *\users\*\appdata\local\vivaldi\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[16].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[16].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[17].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[17].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[17].SEARCH_VALUE: *\users\*\appdata\local\yandex\yandexbrowser\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[17].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[17].node: attributes
investigation.FILE_EVENT.filter.AND[7].OR[18].SEARCH_FIELD: action_file_path
investigation.FILE_EVENT.filter.AND[7].OR[18].SEARCH_TYPE: WILDCARD
investigation.FILE_EVENT.filter.AND[7].OR[18].SEARCH_VALUE: *\users\*\appdata\local\microsoft\edge\user data\*
investigation.FILE_EVENT.filter.AND[7].OR[18].isExtended: no
investigation.FILE_EVENT.filter.AND[7].OR[18].node: attributes
investigation.FILE_EVENT.filter.AND[8].SEARCH_FIELD: agent_os_type
investigation.FILE_EVENT.filter.AND[8].SEARCH_TYPE: EQ
investigation.FILE_EVENT.filter.AND[8].SEARCH_VALUE: 1
investigation.FILE_EVENT.filter.AND[8].isExtended: no
investigation.FILE_EVENT.filter.AND[8].node: xdr_agent
investigationType: FILE_EVENT
runOnCGO: no
```
