# OU with risky permissions
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_ORGANIZATIONAL_UNIT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ou-with-risky-permissions

## Description

Identifies Organizational Units with dangerous permissions granted to non-privileged identities. Risky OU permissions can be abused to modify GPO links, move objects, or take control of OU contents.

## Remediation

Review and remove dangerous permissions on the Organizational Unit. Only authorized administrators should have write or modify access to OUs.
