# Empty group
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP
Clouds: ON_PREM
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/empty-group

## Description

Identifies Active Directory groups with no members. Empty groups should be reviewed and removed to reduce attack surface.

## Remediation

Review the empty group and determine if it is still needed. If the group is no longer required, delete it from Active Directory. If it should have members, add the appropriate users or groups.
