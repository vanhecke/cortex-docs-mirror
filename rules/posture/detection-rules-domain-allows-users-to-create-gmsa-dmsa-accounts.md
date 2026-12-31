# Domain allows users to create gMSA/dMSA accounts
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-allows-users-to-create-gmsa-dmsa-accounts

## Description

Identifies Active Directory domains where unprivileged users are allowed to create gMSA or dMSA accounts. This configuration increases the risk of unauthorized account creation and persistence.

## Remediation

Restrict gMSA/dMSA account creation permissions to authorized administrators only. Set the 28th character of the dsHeuristics attribute to '1' to block non-admin users from creating Managed Service Accounts. Use ADSIEdit or PowerShell to modify the dsHeuristics attribute on the CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration partition.
