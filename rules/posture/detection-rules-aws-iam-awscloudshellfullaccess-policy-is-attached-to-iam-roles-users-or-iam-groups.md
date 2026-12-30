# AWS IAM AWSCloudShellFullAccess policy is attached to IAM roles, users, or IAM groups

ID: posture/detection-rules-aws-iam-awscloudshellfullaccess-policy-is-attached-to-iam-roles-users-or-iam-groups
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The 'AWSCloudShellFullAccess' AWS IAM policy grants excessive permissions to AWS CloudShell, increasing the risk of unauthorized access and data breaches. AWS CloudShell provides a browser-based shell for interacting with AWS services. The 'AWSCloudShellFullAccess' policy grants full access, enabling users to perform any action within their AWS account. This misconfiguration creates a significant security risk, as attackers gaining access to a user or role with this policy could exfiltrate sensitive data or make unauthorized modifications. Compromise of an account with this policy attached could result in complete account takeover, data exfiltration, and service disruption. Least privilege access is crucial; granting only necessary permissions minimizes the impact of a compromised account. Restricting access to only the required CloudShell functions significantly reduces the attack surface. Mitigate this risk by replacing the 'AWSCloudShellFullAccess' policy with custom policies granting only the necessary permissions for intended CloudShell tasks. Regularly review and audit IAM roles and users to ensure only required permissions are assigned. Consider implementing multi-factor authentication (MFA) for all users to add an extra layer of security.

## Response

Manual steps: AWS IAM Policy - Manual remediation steps: Login to the IAM console at https://console.aws.amazon.com/iam/ In the left pane, select Policies Search for and select AWSCloudShellFullAccess On the Entities attached tab, for each item, check the box and select Detach
