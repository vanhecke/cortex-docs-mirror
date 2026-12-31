# User with altSecurityIdentities attribute set
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0006 (TA0006)
Tech: T1550 (T1550); T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-altsecurityidentities-attribute-set

## Description

Identifies user accounts with the altSecurityIdentities attribute configured. The altSecurityIdentities attribute maps X.509 certificates or external Kerberos accounts to an AD identity. When set on a privileged account, it can serve as a persistence mechanism or enable impersonation attacks.

## Remediation

Review the altSecurityIdentities attribute on this account. If the mapped certificates or external Kerberos identities are not required, remove them. In Active Directory Users and Computers, open the account properties, go to the Attribute Editor tab, and clear the altSecurityIdentities attribute. If the mapping is legitimate, ensure it uses strong certificate mapping (not weak mapping) as weak certificate mappings are vulnerable and unsupported since February 2025 (KB5014754).
