# Domain Controller with RBCD enabled
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-with-rbcd-enabled

## Description

Identifies Domain Controllers that have Resource-Based Constrained Delegation (RBCD) enabled. RBCD allows specifying which accounts can delegate to the resource, but if misconfigured on a Domain Controller, it can lead to full domain compromise.

## Remediation

Remove the RBCD configuration from the Domain Controller. Clear the msDS-AllowedToActOnBehalfOfOtherIdentity attribute on the DC computer object. Domain Controllers should not have RBCD enabled as it can be exploited for privilege escalation and full domain compromise.
