# Group with insecure membership

ID: posture/finding-rules-group-with-insecure-membership
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory groups that have members which may represent a security misconfiguration. Targets specific built-in groups by well-known SID: Domain Admins, Operator groups (Account Operators, Server Operators, Backup Operators, Print Operators), Schema Admins, and Pre-Windows 2000 Compatible Access. These groups should either be empty or have strictly controlled membership.
