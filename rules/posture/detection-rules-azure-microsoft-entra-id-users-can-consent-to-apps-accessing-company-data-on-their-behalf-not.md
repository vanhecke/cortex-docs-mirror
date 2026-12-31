# Azure Microsoft Entra ID users can consent to apps accessing company data on their behalf not set to verified publishers
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_AUTHORIZATION_POLICY
Clouds: AZURE
FID: 60000971
FType: Azure Microsoft Entra ID users can consent to apps accessing company data on their behalf not set to verified publishers
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-entra-id-users-can-consent-to-apps-accessing-company-data-on-their-behalf-not

## Description

Unverified applications gaining access to company data through Azure Microsoft Entra ID user consent poses a significant security risk. The rule addresses the setting that controls whether Azure Microsoft Entra ID users can grant consent to applications, even if those applications are not from verified publishers. Allowing unverified apps to access company data exposes the organization to data breaches, unauthorized access, and potential compliance violations. Attackers could use unverified apps to infiltrate the environment, exfiltrating sensitive data or gaining unauthorized privileges. A misconfiguration in this setting leads to increased risk of data breaches, resulting in financial losses, reputational damage, and legal penalties. Restricting consent to verified publishers ensures that only trusted applications can access organizational data, minimizing the attack surface and protecting sensitive information. To mitigate this risk, enforce the setting to only allow user consent for applications from verified publishers. Regularly review and update the list of verified publishers to ensure it remains accurate and current. Implement a robust application vetting process before granting access to company data.

## Remediation

Manual steps: Azure Active Directory Authorization Policy - Manual remediation steps: Log in to Azure Portal and search for 'Microsoft Entra ID' Select 'Microsoft Entra ID' Select 'Enterprise Applications' Select 'Consent and permissions' Select 'User consent settings' Under User consent for applications, select 'Allow user consent for apps from verified publishers, for selected permissions (Recommended)' Select Save
