# Operator groups that are not empty

ID: posture/detection-rules-operator-groups-that-are-not-empty
Severity: Medium
Type: Detection
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory operator groups (Server Operators, Account Operators, Backup Operators, Print Operators) that have members. These built-in groups grant significant privileges and should be empty in most environments. Members of these groups can perform privileged operations such as managing services, creating accounts, backing up data, or managing printers, which can be abused for privilege escalation.

## Response

Review the membership of the operator group and remove any unnecessary members. Operator groups (Server Operators, Account Operators, Backup Operators, Print Operators) should be empty in most environments. Delegate specific administrative tasks using fine-grained delegation or Group Policy rather than relying on these legacy built-in groups. If members are required, ensure they are documented and regularly reviewed as part of your privileged access management process.
