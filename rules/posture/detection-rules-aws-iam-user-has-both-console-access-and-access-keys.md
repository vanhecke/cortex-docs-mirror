# AWS IAM user has both Console access and Access Keys

ID: posture/detection-rules-aws-iam-user-has-both-console-access-and-access-keys
Severity: Low
Type: Detection
MITRE: T1552 (T1552) (T1552)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS IAM users possessing both console access and access keys represent a significant security risk. Such configurations increase the attack surface, as compromised credentials could grant complete control over the AWS account. The AWS Identity and Access Management (IAM) service allows for granular control over user access. However, granting both console access and access keys to the same user creates a single point of failure. An attacker gaining access to either the console password or the access keys gains complete control, bypassing security measures intended to separate privileges. A successful compromise of an IAM user with both access types could lead to data breaches, unauthorized resource modification, or complete account takeover. This severely impacts data confidentiality, integrity, and availability. Separating access types mitigates the risk by limiting the impact of a single credential compromise. To remediate this misconfiguration, implement a least privilege principle. Assign console access only to human users who require interactive access to the AWS console. Grant access keys only to automated systems and applications needing programmatic access. Regularly review and audit IAM user permissions to ensure they remain appropriate and minimize the risk of overly permissive configurations.

## Response

Manual steps: AWS IAM Credential Report - Manual remediation steps: Sign in to the AWS console and navigate to the 'IAM' service. Identify the reported IAM user. In 'Security credentials' tab check for presence of Access Keys. Based on the requirement and company policy, either delete the Access Keys or remove the Console access for this IAM user.
