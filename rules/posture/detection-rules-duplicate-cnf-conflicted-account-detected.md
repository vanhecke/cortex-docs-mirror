# Duplicate (CNF-conflicted) account detected
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/duplicate-cnf-conflicted-account-detected

## Description

Identifies duplicate accounts in Active Directory that were created by replication conflicts. When two domain controllers create objects with the same name simultaneously, AD renames the duplicate by appending a CNF: marker. These conflicted objects should be investigated and removed as they indicate process failures and may cause confusion or security issues.

## Remediation

Identify and remove the duplicate account. Use the following PowerShell commands to find all CNF-conflicted objects: Get-ADObject -LDAPFilter '(cn=CNF:)' and Get-ADObject -LDAPFilter '(sAMAccountName=$duplicate)'. Compare the duplicate with the original object to determine which one is authoritative, then delete the conflicted copy. Investigate the root cause of the replication conflict to prevent future occurrences.
