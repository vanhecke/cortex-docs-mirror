# Weak minimum password length in domain policy
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/weak-minimum-password-length-in-domain-policy

## Description

Identifies Active Directory domains where the minimum password length policy is set to less than 8 characters. Short passwords are easier to guess or brute-force, increasing the risk of account compromise.

## Remediation

Increase the minimum password length to at least 8 characters (12 or more is recommended). This can be configured via Group Policy: Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy > Minimum password length. Alternatively, use PowerShell: Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 8. Ensure the change is applied to the Default Domain Policy GPO or the appropriate GPO linked to the domain.
