# User with the attribute userPassword set
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1003 (T1003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-the-attribute-userpassword-set

## Description

Detects accounts that have the userPassword LDAP attribute set. The userPassword attribute stores passwords in clear text and can be queried using LDAP, which can potentially expose passwords.

## Remediation

Remove the userPassword attribute from the affected account. Use Active Directory Users and Computers or PowerShell to clear the userPassword attribute: Set-ADUser -Identity -Clear userPassword Ensure that no applications or services rely on this attribute before removing it.
