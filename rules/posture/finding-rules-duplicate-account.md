# Duplicate account
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000020
FType: Duplicate account
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/duplicate-account

## Description

Identifies duplicate (CNF-conflicted) accounts in Active Directory. When a domain controller detects a replication conflict where two objects share the same name, it renames the duplicate by appending a CNF: marker to the CN. These conflicted objects indicate replication issues or process failures and should be investigated and removed.
