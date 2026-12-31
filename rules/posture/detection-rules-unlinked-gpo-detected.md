# Unlinked GPO detected
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0112 (TA0112)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unlinked-gpo-detected

## Description

Identifies GPOs not linked to any site, domain, or organizational unit. Unlinked GPOs create unnecessary clutter and can cause unintended consequences if accidentally linked.

## Remediation

Review the unlinked GPO and determine if it is still needed. If it is no longer required, delete it to reduce clutter. If it serves as a template or backup, rename it clearly and document its purpose.
