---
description: >-
  Automate XTI indicator triage, enrichment, and response with supported
  playbook commands and scripts.
---

# Using XTI in playbooks

Extended Threat Intelligence (XTI) provides built-in commands and scripts to automate triage, enrichment, and response for threat intel use cases.

## XTI playbook commands/scripts&#x20;

The following built-in commands and scripts can be used to investigate XTI indicators and threat objects.&#x20;

The supported commands and scripts are:&#x20;

| **Category**                     | **Command/Script**                            | **Type**    | **Description**                                                                                                                                         |
| -------------------------------- | --------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Commands**                     | <p><br></p>                                   | <p><br></p> | <p><br></p>                                                                                                                                             |
| Indicator Lifecycle              | <p><em>createNewIndicator</em></p><p><br></p> | Write       | <p>Create an indicator (IP, domain, file hash, or URL).</p><p>Note: The createNewIndicator command is only supported with types IP|Domain|File|URL.</p> |
| Indicator Lifecycle              | _setIndicator_                                | Write       | Update an indicator (IP, domain, file hash, or URL).                                                                                                    |
| **Scripts**                      | <p><br></p>                                   | <p><br></p> | <p><br></p>                                                                                                                                             |
| Threat Object                    | _CortexXTIGetThreatActors_                    | Read        | List and describe threat actors.                                                                                                                        |
| Threat Object                    | _CortexXTIGetMalwareFamilies_                 | Read        | List and describe malware families.                                                                                                                     |
| Threat Object                    | _CortexXTIGetReports_                         | Read        | List and describe threat intel reports.                                                                                                                 |
| Behavioral Threat Analysis (BTA) | _CortexXTIGetBTAContext_                      | Read        | Show Behavioral Threat Analysis (BTA) context.                                                                                                          |

\
For more information on specific scripts, see the in-product Script Helper available from **Investigation & Response → Automation → Scripts → Script Helper**.

**Related links**

For general information about playbooks, see [Playbooks](https://app.gitbook.com/s/urXrv6qkJRLbdhMdvPIU/cortex-xsiam-development-guide/playbooks).

<br>
