# Operator groups that are not empty
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/operator-groups-that-are-not-empty

## Description

Identifies Active Directory operator groups (Server Operators, Account Operators, Backup Operators, Print Operators) that have members. These built-in groups grant significant privileges and should be empty in most environments. Members of these groups can perform privileged operations such as managing services, creating accounts, backing up data, or managing printers, which can be abused for privilege escalation.

## Remediation

Review the membership of the operator group and remove any unnecessary members. Operator groups (Server Operators, Account Operators, Backup Operators, Print Operators) should be empty in most environments. Delegate specific administrative tasks using fine-grained delegation or Group Policy rather than relying on these legacy built-in groups. If members are required, ensure they are documented and regularly reviewed as part of your privileged access management process.
