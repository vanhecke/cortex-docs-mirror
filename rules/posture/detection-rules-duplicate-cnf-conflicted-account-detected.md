# Duplicate (CNF-conflicted) account detected

ID: posture/detection-rules-duplicate-cnf-conflicted-account-detected
Severity: Low
Type: Detection
MITRE: T1078 (T1078) (T1078)
Tactics: TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies duplicate accounts in Active Directory that were created by replication conflicts. When two domain controllers create objects with the same name simultaneously, AD renames the duplicate by appending a CNF: marker. These conflicted objects should be investigated and removed as they indicate process failures and may cause confusion or security issues.

## Response

Identify and remove the duplicate account. Use the following PowerShell commands to find all CNF-conflicted objects: Get-ADObject -LDAPFilter '(cn=CNF:)' and Get-ADObject -LDAPFilter '(sAMAccountName=$duplicate)'. Compare the duplicate with the original object to determine which one is authoritative, then delete the conflicted copy. Investigate the root cause of the replication conflict to prevent future occurrences.
