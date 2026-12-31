# Schema Admins group is not empty
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/schema-admins-group-is-not-empty

## Description

Identifies when the Schema Admins group has members. The Schema Admins group grants the ability to modify the Active Directory schema, which cannot be undone and could require a full domain rebuild. Best practice is to keep this group empty and only add members temporarily when schema changes are required.

## Remediation

Remove all members from the Schema Admins group. Only add accounts to this group temporarily when a schema modification is required, and remove them immediately after the change is complete. Ensure that any schema changes are documented and approved through your change management process.
