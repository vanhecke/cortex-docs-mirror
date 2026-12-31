# Domain allows anonymous access to AD
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0043 (TA0043)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-allows-anonymous-access-to-ad

## Description

Identifies Active Directory domains where anonymous access to Active Directory is allowed. This configuration enables unauthenticated attackers to query and discover information about the domain.

## Remediation

Disable anonymous access to Active Directory by setting the 7th character of the dsHeuristics attribute to '0' (or a value other than '2'). Use ADSIEdit or PowerShell to modify the dsHeuristics attribute on the CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration partition. Additionally, review and restrict the 'Pre-Windows 2000 Compatible Access' group membership.
