# Azure Active Directory Security Defaults is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_ENFORCEMENT_POLICY
Clouds: AZURE
FID: 60000571
FType: Azure Active Directory Security Defaults is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-active-directory-security-defaults-is-disabled

## Description

Azure Active Directory instances with disabled Security Defaults represent a significant security risk. Disabling this feature removes crucial pre-configured security settings designed to mitigate common identity-related attacks. Security Defaults in Azure Active Directory provide essential protection against various threats, including brute-force attacks, phishing attempts, and compromised credentials. Without these settings, attackers can more easily compromise accounts, leading to data breaches, unauthorized access, and potential lateral movement within the organization's cloud environment. The impact of this misconfiguration is substantial. Compromised accounts could allow attackers to access sensitive data, disrupt operations, or deploy malware. Enabling Security Defaults strengthens the organization's security posture by providing a baseline of protection against common attack vectors. This is a critical preventative measure. To remediate this misconfiguration, immediately enable Azure Active Directory Security Defaults for all tenants. Regularly review and update the configuration to ensure it remains aligned with evolving threat landscapes and organizational security requirements. Consider implementing multi-factor authentication (MFA) for all users as an additional layer of defense.

## Remediation

Login to Azure portal. Navigate to 'Azure Active Directory' Select 'Properties' under 'Manage' Click on 'Manage Security defaults' if not selected Under 'Enable Security defaults' select 'Yes' for 'Enable Security defaults' Click on 'Save'
