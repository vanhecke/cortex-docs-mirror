# Azure AD Users can consent to apps accessing company data on their behalf is enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_AUTHORIZATION_POLICY
Clouds: AZURE
FID: 60000572
FType: Azure AD Users can consent to apps accessing company data on their behalf is enabled
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-ad-users-can-consent-to-apps-accessing-company-data-on-their-behalf-is-enabled

## Description

Azure Active Directory users possessing the ability to consent to applications accessing company data on their behalf presents a significant security risk. This misconfiguration allows users to grant potentially malicious applications access to sensitive organizational data without explicit administrator approval. The 'Users can consent to apps accessing company data on their behalf' setting in Azure Active Directory controls whether users can grant application permissions to access company resources. Enabling this setting bypasses administrator review, increasing the risk of data breaches and unauthorized access. A compromised user account could grant an attacker access to sensitive information. Such a misconfiguration could lead to data exfiltration, account takeover, and potential compliance violations. Disabling this setting enforces a centralized control over application access, mitigating the risk of unauthorized data access and reducing the attack surface. It ensures that all application permissions are reviewed and approved by designated administrators. To remediate this, disable the 'Users can consent to apps accessing company data on their behalf' setting in Azure Active Directory. Regularly review and audit application permissions granted to users. Implement strong authentication measures, including multi-factor authentication, to further protect user accounts and prevent unauthorized access.

## Remediation

Manual steps: Azure Active Directory Authorization Policy - Manual remediation steps: To configure user consent to apps accessing company data on their behalf, follow the below URL: https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/configure-user-consent?pivots=portal
