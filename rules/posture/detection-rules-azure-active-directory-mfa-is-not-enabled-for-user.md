# Azure Active Directory MFA is not enabled for user
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_USER_REGISTRATION_DETAILS
Clouds: AZURE
FID: 60000954
FType: Azure Active Directory MFA is not enabled for user
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-active-directory-mfa-is-not-enabled-for-user

## Description

Untrusted users accessing Azure resources pose a significant security risk. Lack of Multi-Factor Authentication (MFA) for Azure Active Directory (Azure AD) accounts allows unauthorized access even with compromised credentials. Azure AD MFA adds a second layer of security beyond passwords. Without MFA, attackers who obtain user credentials can easily access accounts and resources, potentially leading to data breaches, account hijacking, and lateral movement within the environment. This bypasses a crucial security control. A successful attack exploiting this misconfiguration could result in unauthorized access to sensitive data, service disruptions, and significant financial losses. Implementing MFA significantly reduces this risk by requiring an additional verification step, making unauthorized access much harder. Enable Azure AD MFA for all users via Conditional Access policies. Regularly review and update MFA policies to ensure all users are protected. Consider implementing strong password policies and educating users about security best practices to further enhance security.

## Remediation

To enable per-user Azure AD Multi-Factor Authentication; follow below URL: https://docs.microsoft.com/en-us/azure/active-directory/authentication/howto-mfa-userstates
