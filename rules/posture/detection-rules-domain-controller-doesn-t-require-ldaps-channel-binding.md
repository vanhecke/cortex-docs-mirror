# Domain Controller doesn't require LDAPS channel binding
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-doesn-t-require-ldaps-channel-binding

## Description

Identifies Domain Controllers where LDAPS channel binding is not enforced. This leaves the server vulnerable to LDAP relay attacks.

## Remediation

Enable LDAPS channel binding on the Domain Controller by setting the 'LdapEnforceChannelBinding' registry value to 2 (Always) under HKLM\SYSTEM\CurrentControlSet\Services\NTDS\Parameters. Ensure all clients support channel binding tokens before enforcing. Test in audit mode (value 1) first to identify incompatible clients.
