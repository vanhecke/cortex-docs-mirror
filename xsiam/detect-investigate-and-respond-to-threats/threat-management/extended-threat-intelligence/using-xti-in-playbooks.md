---
description: >-
  Automate XTI indicator triage, enrichment, and response with supported
  playbook commands and scripts.
tags:
  - cortex-xsiam
---

# Using XTI in playbooks

Extended Threat Intelligence (XTI) provides built-in commands and scripts to automate triage, enrichment, and response for threat intel use cases.

## XTI playbook commands/scripts

The following built-in commands and scripts can be used to investigate XTI indicators and threat objects.

The supported commands and scripts are:

<table data-header-hidden><thead><tr><th>Category</th><th width="253.84375">Command/Script</th><th width="94.29296875">Type</th><th width="251.31640625">Description</th></tr></thead><tbody><tr><td><strong>Category</strong></td><td><strong>Command/Script</strong></td><td><strong>Type</strong></td><td><strong>Description</strong></td></tr><tr><td><strong>Commands</strong></td><td><br></td><td><br></td><td><br></td></tr><tr><td>Indicator Lifecycle</td><td><em>createNewIndicator</em><br></td><td>Write</td><td><p>Create an indicator (IP, domain, file hash, or URL).</p><p>Note: The createNewIndicator command is only supported with types IP|Domain|File|URL.</p></td></tr><tr><td>Indicator Lifecycle</td><td><em>setIndicator</em></td><td>Write</td><td>Update an indicator (IP, domain, file hash, or URL).</td></tr><tr><td><strong>Scripts</strong></td><td><br></td><td><br></td><td><br></td></tr><tr><td>Threat Object</td><td><em>CortexXTIGetThreatActors</em></td><td>Read</td><td>List and describe threat actors.</td></tr><tr><td>Threat Object</td><td><em>CortexXTIGetMalwareFamilies</em></td><td>Read</td><td>List and describe malware families.</td></tr><tr><td>Threat Object</td><td><em>CortexXTIGetReports</em></td><td>Read</td><td>List and describe threat intel reports.</td></tr><tr><td>Behavioral Threat Analysis (BTA)</td><td><em>CortexXTIGetBTAContext</em></td><td>Read</td><td>Show Behavioral Threat Analysis (BTA) context.</td></tr></tbody></table>

\
For more information on specific scripts, see the in-product Script Helper available from **Investigation & Response → Automation → Scripts → Script Helper**.

**Related links**

For general information about playbooks, see [Playbooks](https://app.gitbook.com/s/urXrv6qkJRLbdhMdvPIU/cortex-xsiam-development-guide/playbooks).

<br>
