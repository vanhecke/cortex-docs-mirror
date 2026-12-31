# Non-privileged user with DCSync rights on the domain
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GENERIC_PRINCIPAL; AD_GROUP; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1003 (T1003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-privileged-user-with-dcsync-rights-on-the-domain

## Description

Identifies non-privileged identities with DCSync (DS-Replication-Get-Changes-All) rights on the domain. DCSync enables replication of all password hashes from Active Directory.

## Remediation

Remove DS-Replication-Get-Changes and DS-Replication-Get-Changes-All permissions from non-privileged identities on the domain object. Only Domain Controllers and authorized replication accounts should have these rights.
