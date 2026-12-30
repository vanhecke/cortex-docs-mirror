# Using XTI in playbooks

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Threat management > Extended Threat Intelligence > Using XTI in playbooks
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/using-xti-in-playbooks
Products: cortex-xdr
Summary: Automate XTI indicator triage, enrichment, and response with supported playbook commands and scripts.
Extended Threat Intelligence (XTI) provides built-in commands and scripts to automate triage, enrichment, and response for threat intel use cases.

## XTI playbook commands/scripts

The following built-in commands and scripts can be used to investigate XTI indicators and threat objects.

The supported commands and scripts are:

****Category****
- Command/Script: **Command/Script**
- Type: **Type**
- Description: **Description**

****Commands****
- Command/Script: 
- Type: 
- Description: 

**Indicator Lifecycle**
- Command/Script: *createNewIndicator*
- Type: Write
- Description: Create an indicator (IP, domain, file hash, or URL). Note: The createNewIndicator command is only supported with types IP

**Indicator Lifecycle**
- Command/Script: *setIndicator*
- Type: Write
- Description: Update an indicator (IP, domain, file hash, or URL).

****Scripts****
- Command/Script: 
- Type: 
- Description: 

**Threat Object**
- Command/Script: *CortexXTIGetThreatActors*
- Type: Read
- Description: List and describe threat actors.

**Threat Object**
- Command/Script: *CortexXTIGetMalwareFamilies*
- Type: Read
- Description: List and describe malware families.

**Threat Object**
- Command/Script: *CortexXTIGetReports*
- Type: Read
- Description: List and describe threat intel reports.

**Behavioral Threat Analysis (BTA)**
- Command/Script: *CortexXTIGetBTAContext*
- Type: Read
- Description: Show Behavioral Threat Analysis (BTA) context.

\
For more information on specific scripts, see the in-product Script Helper available from **Investigation & Response → Automation → Scripts → Script Helper**.

**Related links**

For general information about playbooks, see [Playbooks](../../investigate-and-respond-to-cases/automation/playbooks.md).
