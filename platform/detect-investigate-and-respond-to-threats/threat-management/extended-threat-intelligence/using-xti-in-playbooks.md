# Using XTI in playbooks
> Automate XTI indicator triage, enrichment, and response with supported playbook commands and scripts.
Applies to: XSIAM XDR CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/using-xti-in-playbooks, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/using-xti-in-playbooks, cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/using-xti-in-playbooks, cortex-agentix/detect-investigate-and-respond-to-threats/extended-threat-intelligence/using-xti-in-playbooks

Extended Threat Intelligence (XTI) provides built-in commands and scripts to automate triage, enrichment, and response for threat intel use cases.

## XTI playbook commands/scripts

The following built-in commands and scripts can be used to investigate XTI indicators and threat objects.

The supported commands and scripts are:

| Category | Command/Script | Type | Description |
|---|---|---|---|
| **Category** | **Command/Script** | **Type** | **Description** |
| **Commands** | | | |
| Indicator Lifecycle | _createNewIndicator_ | Write | Create an indicator (IP, domain, file hash, or URL). Note: The createNewIndicator command is only supported with types IP\|Domain\|File\|URL. |
| Indicator Lifecycle | _setIndicator_ | Write | Update an indicator (IP, domain, file hash, or URL). |
| **Scripts** | | | |
| Threat Object | _CortexXTIGetThreatActors_ | Read | List and describe threat actors. |
| Threat Object | _CortexXTIGetMalwareFamilies_ | Read | List and describe malware families. |
| Threat Object | _CortexXTIGetReports_ | Read | List and describe threat intel reports. |
| Behavioral Threat Analysis (BTA) | _CortexXTIGetBTAContext_ | Read | Show Behavioral Threat Analysis (BTA) context. |

\
For more information on specific scripts, see the in-product Script Helper available from **Investigation & Response → Automation → Scripts → Script Helper**.

**Related links**

For general information about playbooks, see [Playbooks](../../../../reference/developer/cortex-xsiam-development-guide/playbooks.md).
