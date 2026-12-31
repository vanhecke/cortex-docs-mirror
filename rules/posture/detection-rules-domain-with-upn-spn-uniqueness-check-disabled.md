# Domain with UPN/SPN uniqueness check disabled
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-with-upn-spn-uniqueness-check-disabled

## Description

Identifies Active Directory domains where UPN and SPN uniqueness checks are disabled. This vulnerability allows attackers to create duplicate identifiers, potentially leading to identity spoofing or service hijacking.

## Remediation

Enable UPN/SPN uniqueness enforcement by setting the 21st character of the dsHeuristics attribute to '0'. Use ADSIEdit or PowerShell to modify the dsHeuristics attribute on the CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration partition. This ensures that duplicate UPNs and SPNs cannot be created in the forest.
