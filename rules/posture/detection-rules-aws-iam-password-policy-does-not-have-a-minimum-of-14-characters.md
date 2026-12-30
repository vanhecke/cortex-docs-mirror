# AWS IAM password policy does not have a minimum of 14 characters

ID: posture/detection-rules-aws-iam-password-policy-does-not-have-a-minimum-of-14-characters
Severity: Informational
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Weak IAM password policies increase the risk of unauthorized access to AWS resources. An attacker could potentially brute-force or guess a short password, gaining control of accounts and sensitive data. IAM password policies govern the complexity and length requirements for user credentials. A minimum length of 14 characters significantly strengthens password security, making them more resistant to brute-force attacks. Failing to enforce this best practice leaves AWS accounts vulnerable to credential stuffing and compromise. Compromised AWS accounts can lead to data breaches, service disruptions, and financial losses. Strong passwords are a fundamental element of a robust security posture. Enforcing a minimum password length significantly reduces the likelihood of successful credential-based attacks. To mitigate this misconfiguration, configure the AWS IAM password policy to mandate a minimum length of 14 characters. Regularly review and update IAM password policies to incorporate enhanced security measures, ensuring alignment with industry best practices.

## Response

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' In the 'Minimum password length' field, put 14 or more (As per preference). Click on 'Apply password policy'
