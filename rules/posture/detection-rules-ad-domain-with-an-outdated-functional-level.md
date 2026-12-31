# AD domain with an outdated functional level
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0112 (TA0112)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ad-domain-with-an-outdated-functional-level

## Description

Identifies Active Directory domains running at an outdated functional level (Windows Server 2012 R2 or lower). Outdated levels lack critical security enhancements available in newer versions.

## Remediation

Raise the domain functional level to the latest supported version (at least Windows Server 2016). Before raising the level, ensure all Domain Controllers in the domain are running the target Windows Server version or higher. Use the Active Directory Domains and Trusts console or PowerShell: Set-ADDomainMode -Identity -DomainMode Windows2016Domain. This operation is irreversible, so plan and test accordingly.
