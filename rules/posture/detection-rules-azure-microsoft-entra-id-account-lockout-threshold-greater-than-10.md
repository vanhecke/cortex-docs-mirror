# Azure Microsoft Entra ID account lockout threshold greater than 10
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_GROUP_SETTINGS
Clouds: AZURE
FID: 60001496
FType: Azure Microsoft Entra ID account lockout threshold greater than 10
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-entra-id-account-lockout-threshold-greater-than-10

## Description

Azure Microsoft Entra ID accounts with lockout thresholds exceeding 10 are vulnerable to brute-force and password spray attacks. A high threshold allows attackers numerous login attempts before account lockout, increasing the chance of unauthorized access. The Microsoft Entra ID account lockout threshold setting determines the number of failed login attempts permitted before an account is locked. A threshold above 10 significantly weakens security, enabling attackers to repeatedly guess credentials without triggering account lockouts. Successful compromise could lead to data breaches, privilege escalation, and lateral movement within the environment. An insufficient lockout threshold exposes accounts to successful credential compromise, potentially leading to significant data loss, service disruption, and regulatory fines. Lowering the threshold enhances security by quickly disabling accounts exhibiting suspicious activity, reducing the window of opportunity for attackers. Implement a threshold of 10 or less for all Microsoft Entra ID accounts. Regularly review and update this setting to maintain optimal security. Monitor for suspicious login attempts and promptly investigate any unusual activity. Consider implementing multi-factor authentication (MFA) for enhanced protection.

## Remediation

Manual steps: Azure Active Directory Group Settings - Manual remediation steps: Log in to Azure Portal and search for 'Microsoft Entra ID' Select 'Microsoft Entra ID' Under Manage, select Security Under Manage, select Authentication methods Under Manage, select Password protection Set the 'Lockout threshold' to 10 or fewer Click 'Save'
