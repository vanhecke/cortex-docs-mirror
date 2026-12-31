# Azure Cognitive Services account configured with local authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_COGNITIVE_SERVICES_ACCOUNT
Clouds: AZURE
FID: 60000844
FType: Azure Cognitive Services account configured with local authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cognitive-services-account-configured-with-local-authentication

## Description

Azure Cognitive Services accounts configured with local authentication present a significant security risk. Local authentication enables access using local accounts and passwords, bypassing the security and auditing capabilities of Azure Active Directory. Azure Cognitive Services relies on authentication settings to control access. Using local authentication instead of Azure AD integration exposes the service to potential credential stuffing attacks and compromises. Attackers might exploit weak or stolen local passwords to gain unauthorized access, leading to data breaches or service disruptions. A successful compromise could result in unauthorized access to sensitive data processed by the Cognitive Services account. Using Azure AD provides centralized identity management, multi-factor authentication, and robust auditing capabilities, significantly reducing the risk of unauthorized access and improving overall security posture. To mitigate this misconfiguration, enforce Azure AD authentication for all Azure Cognitive Services accounts. Disable local authentication methods entirely. Regularly review and update access control lists to ensure only authorized users and applications have access with appropriate 'Contributor' or 'Owner' roles, as needed.

## Remediation

Manual steps: Azure Cognitive Services Account - Manual remediation steps: To disable local authentication in Azure AI Services, follow the below URL: https://learn.microsoft.com/en-us/azure/ai-services/disable-local-auth
