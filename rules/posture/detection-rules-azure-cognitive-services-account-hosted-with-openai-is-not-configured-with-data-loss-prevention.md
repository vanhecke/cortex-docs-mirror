# Azure Cognitive Services account hosted with OpenAI is not configured with data loss prevention
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_COGNITIVE_SERVICES_ACCOUNT
Clouds: AZURE
FID: 60001002
FType: Azure Cognitive Services account hosted with OpenAI is not configured with data loss prevention
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cognitive-services-account-hosted-with-openai-is-not-configured-with-data-loss-prevention

## Description

Azure Cognitive Services accounts hosted with OpenAI lacking data loss prevention settings risk unauthorized data exfiltration. This misconfiguration allows sensitive data processed by the service to be sent to unintended destinations. OpenAI-hosted Azure Cognitive Services utilize outbound network connections. Without data loss prevention enabled, these connections are unrestricted, creating an opportunity for malicious actors to exploit misconfigured settings and exfiltrate sensitive data. An attacker could potentially leverage this to gain access to confidential information. The impact of this misconfiguration includes data breaches, regulatory non-compliance, and reputational damage. Implementing data loss prevention is crucial for maintaining data confidentiality and integrity, minimizing the risk of sensitive information leakage. To mitigate this risk, explicitly configure allowed outbound URLs within the Azure Cognitive Services account's data loss prevention settings. Restrict access only to trusted domains, regularly review and update these settings, and enforce the principle of least privilege to limit potential exposure.

## Remediation

To enable data loss prevention on existing Azure Cognitive Services account hosted with OpenAI, follow the below URL: https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-data-loss-prevention?tabs=azure-cli#enabling-data-loss-prevention
