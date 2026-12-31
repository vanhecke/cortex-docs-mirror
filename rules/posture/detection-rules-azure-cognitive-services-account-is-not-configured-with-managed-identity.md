# Azure Cognitive Services account is not configured with managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_COGNITIVE_SERVICES_ACCOUNT
Clouds: AZURE
FID: 60000839
FType: Azure Cognitive Services account is not configured with managed identity
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cognitive-services-account-is-not-configured-with-managed-identity

## Description

Azure Cognitive Services accounts lacking managed identities present a significant security risk. Failing to utilize managed identities exposes sensitive credentials within application code, increasing the attack surface and the potential for data breaches. Azure Cognitive Services accounts rely on authentication for access. Without a managed identity, developers often embed service principal credentials directly into their application code. This practice exposes these secrets, potentially leading to unauthorized access and data exfiltration if the application or its hosting environment is compromised. An attacker gaining access to these credentials could completely control the Cognitive Services account. The impact of this misconfiguration is severe, potentially resulting in unauthorized access to sensitive data processed by the Cognitive Services account, leading to data breaches, compliance violations, and reputational damage. Using managed identities eliminates the need to manage and secure secrets directly within the application, significantly reducing this risk. To mitigate this, enforce the use of managed identities for all Azure Cognitive Services accounts. Ensure that each Cognitive Services account is configured with a system-assigned or user-assigned managed identity. Regularly audit the configuration of your Cognitive Services accounts to confirm that managed identities are properly configured and utilized.

## Remediation

Manual steps: Azure Cognitive Services Account - Manual remediation steps: Login to Azure portal Navigate to 'Azure AI services' Click on the reported Azure AI service Select 'Identity' under 'Resource Management' from left panel Configure either System assigned or User assigned identity Click on Save
