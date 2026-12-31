# Domain with a single domain controller
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0040 (TA0040)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-with-a-single-domain-controller

## Description

Detects Active Directory domains that have only one domain controller. A single DC is a single point of failure; if it goes offline or is compromised, authentication and directory services for the entire domain become unavailable.

## Remediation

Deploy at least one additional domain controller for the affected domain to ensure redundancy and fault tolerance. Use 'Install-ADDSDomainController' in PowerShell or the Active Directory Domain Services Configuration Wizard to promote a new server as a domain controller. Ensure the new DC is placed in a different physical location or availability zone for maximum resilience.
