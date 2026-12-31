# Azure Microsoft Defender for Cloud set to Off for Agentless scanning for machines
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_CENTER_SETTINGS
Clouds: AZURE
FID: 60001472
FType: Azure Microsoft Defender for Cloud set to Off for Agentless scanning for machines
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-set-to-off-for-agentless-scanning-for-machines

## Description

Azure Microsoft Defender for Cloud's Agentless scanning, when disabled, leaves Virtual Machines vulnerable to undetected software vulnerabilities and unauthorized software installations. Agentless scanning leverages disk snapshots for vulnerability detection and sensitive data discovery without requiring agents on each Virtual Machine. Disabling this feature significantly reduces visibility into security posture, increasing the risk of successful attacks exploiting unknown vulnerabilities or compromised credentials. Attackers could leverage these undetected weaknesses for lateral movement and data exfiltration. The impact of this misconfiguration includes increased attack surface, delayed threat detection, and non-compliance. Enabling Agentless scanning provides comprehensive security monitoring with minimal performance overhead, enhancing threat detection capabilities and reducing the overall risk profile. To mitigate this, ensure Azure Microsoft Defender for Cloud is configured to enable Agentless scanning for all Virtual Machines. Regularly review the security settings of your Azure environment and prioritize remediation of any detected misconfigurations.

## Remediation

Log in to the Azure portal Navigate to 'Microsoft Defender for Cloud' Under 'Management', select 'Environment Settings' Click on the subscription name Select the 'Defender plans' Click on 'Settings & monitoring' at the top In the table, find 'Agentless scanning for machines' and select 'On' under Plan Click 'Continue' in the top left Click 'Save'
