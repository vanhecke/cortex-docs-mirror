# Domain Controller doesn't require LDAP signing
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-doesn-t-require-ldap-signing

## Description

Identifies Domain Controllers where LDAP signing is not required. Without LDAP signing, network traffic is susceptible to manipulation and relay attacks.

## Remediation

Enable LDAP signing on the Domain Controller by configuring the 'Domain controller: LDAP server signing requirements' Group Policy setting to 'Require signing'. This can be found under Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options. After applying the policy, restart the Domain Controller to enforce the change.
