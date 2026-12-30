# AWS CloudWatch Log groups not encrypted by Customer Managed Key (CMK)

ID: posture/detection-rules-aws-cloudwatch-log-groups-not-encrypted-by-customer-managed-key-cmk
Severity: Low
Type: Detection
MITRE: T1486 (T1486) (T1486)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

CloudWatch Log groups lacking encryption with a Customer Managed Key (CMK) expose sensitive data to default key management, reducing organizational control over log data protection and potentially compromising data confidentiality. CloudWatch Log groups consolidate log streams, sharing common retention and access settings. Relying on the default KMS key for encryption provides less granular control over key management compared to a Customer Managed Key. This misconfiguration increases the risk of unauthorized access to sensitive log data if the default key's security is ever compromised. An adversary exploiting environment access could potentially decrypt and exfiltrate critical operational or user information stored within these logs. The impact of this misconfiguration includes potential data breaches, non-compliance with regulatory mandates, and a diminished ability to control cryptographic operations on sensitive log information. Implementing CMK encryption ensures that log data at rest is protected by an organization-managed key, offering enhanced control over key policies, rotation, and access. This significantly strengthens the confidentiality of critical log data. To mitigate this, configure all CloudWatch Log groups to utilize a Customer Managed Key (CMK) for encryption, rather than the default KMS key. Verify that the selected CMK is enabled and actively managed. Establish and enforce a regular key rotation schedule for CMKs, and routinely audit existing log group configurations to confirm their compliance with CMK encryption best practices.

## Response

Manual steps: CloudWatch Log Group - Manual remediation steps: To change the encryption key for a AWS CloudWatch Log groups: Use the associate-kms-key command as follows: aws logs associate-kms-key --log-group-name <Loggroup name that is reported> --kms-key-id <KMS CMK KEY ARN> Note: When using customer-managed CMKs to encrypt AWS CloudWatch Log groups, Ensure authorized entities have access to the key and its associated operations.
