# Ensure 'Phishing-resistant MFA strength' is required for Administrators
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000285
FType: Phishing-resistant MFA strength' is required for Administrators is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-phishing-resistant-mfa-strength-is-required-for-administrators

## Description

Require administrators to use phishing-resistant multi-factor authentication (MFA) methods, such as hardware tokens or biometric authentication, to significantly reduce the risk of their accounts being compromised by phishing attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To create a phishing-resistant MFA CA policy for users in administrative roles: Navigate to the Microsoft Entra ID admin center https://entra.microsoft.com. Click to expand Microsoft Entra ID > Applications select Enterprise Applications. Under Security, select Conditional Access. Click New policy. Go to Users > Users and groups > Include > Select users and groups > Directory roles Add at least the Directory roles listed after these steps. Select Cloud apps or actions > All cloud apps (and don't exclude any apps). Grant > Grant Access with Require authentication strength (Preview): Phishing-resistant MFA Click 'Select' Set Enable policy to Report-only and click Create At minimum these directory roles should be included for the policy: Application administrator Authentication administrator Billing administrator Cloud application administrator Conditional Access administrator Exchange administrator Global administrator Global reader Helpdesk administrator Password administrator Privileged authentication administrator Privileged role administrator Security administrator SharePoint administrator User administrator WARNING: Ensure administrators are pre-registered with strong authentication before enforcing the policy. After which the policy must be set to “On”.
