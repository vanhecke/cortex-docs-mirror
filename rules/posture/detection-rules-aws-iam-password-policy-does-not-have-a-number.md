# AWS IAM password policy does not have a number

ID: posture/detection-rules-aws-iam-password-policy-does-not-have-a-number
Severity: Informational
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

IAM users can be compromised if passwords lack complexity requirements. A password policy without a number requirement allows for easily guessable passwords, increasing the risk of unauthorized access to AWS resources. The AWS IAM service manages user access. A weak password policy, specifically one lacking a numeric character requirement, significantly weakens the security posture. Attackers can easily brute-force or guess passwords without numbers, leading to account takeover and potential data breaches. The impact of this misconfiguration is unauthorized access to AWS resources, data exfiltration, and potential financial losses. Enforcing a numeric requirement in password policies significantly strengthens password complexity and reduces the likelihood of successful brute-force attacks. To mitigate this, ensure your IAM password policy mandates at least one number. Regularly review and update your password policy to incorporate other complexity requirements such as minimum length, uppercase letters, and special characters. Implement multi-factor authentication (MFA) for enhanced security.

## Response

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' check 'Require at least one number'. Click on 'Apply password policy'
