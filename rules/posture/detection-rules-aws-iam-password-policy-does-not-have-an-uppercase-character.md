# AWS IAM password policy does not have an uppercase character

ID: posture/detection-rules-aws-iam-password-policy-does-not-have-an-uppercase-character
Severity: Informational
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS IAM password policies lacking an uppercase character requirement represent a significant security risk. Weak passwords increase the likelihood of unauthorized access to AWS resources. The IAM password policy governs password complexity for all users within an AWS account. Without enforcing uppercase characters, passwords become easier to guess or crack through brute-force attacks, potentially leading to account compromise and unauthorized access to sensitive data and services. This misconfiguration exposes the entire AWS environment to increased risk. A successful attack exploiting this misconfiguration could result in data breaches, service disruptions, and significant financial losses. Strong password policies, including uppercase character requirements, are a fundamental security control minimizing the risk of unauthorized access. To mitigate this, enforce a strong password policy requiring uppercase characters, along with minimum length, special characters, and regular rotation. Regularly review and update IAM password policies to ensure they meet current security best practices. Implement multi-factor authentication (MFA) for all IAM users to further enhance security.

## Response

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' check 'Require at least one uppercase letter'. Click on 'Apply password policy'
