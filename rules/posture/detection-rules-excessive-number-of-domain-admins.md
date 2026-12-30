# Excessive number of Domain Admins

ID: posture/detection-rules-excessive-number-of-domain-admins
Severity: Medium
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies when the Domain Admins group has an excessive number of members (more than 5). Having too many domain administrators increases the attack surface and violates the principle of least privilege. Each Domain Admin account is a high-value target for credential theft and lateral movement attacks.

## Response

Review the Domain Admins group membership and remove any accounts that do not require full domain administrative privileges. Follow the principle of least privilege by: 1) Using delegated administration with fine-grained permissions instead of Domain Admin access. 2) Creating separate admin accounts for domain administration (not used for daily work). 3) Implementing a Privileged Access Management (PAM) solution for just-in-time access. 4) Regularly auditing Domain Admins membership as part of your access review process.
