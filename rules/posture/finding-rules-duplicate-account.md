# Duplicate account

ID: posture/finding-rules-duplicate-account
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies duplicate (CNF-conflicted) accounts in Active Directory. When a domain controller detects a replication conflict where two objects share the same name, it renames the duplicate by appending a CNF: marker to the CN. These conflicted objects indicate replication issues or process failures and should be investigated and removed.
