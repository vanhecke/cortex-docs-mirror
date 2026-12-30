# AWS IAM Password policy is unsecure

ID: posture/detection-rules-aws-iam-password-policy-is-unsecure
Severity: Medium
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Weak or missing IAM password policies expose AWS accounts to brute-force attacks and credential compromise. An attacker could easily guess or crack weak passwords, gaining unauthorized access to sensitive resources. The AWS IAM password policy governs the complexity and lifespan of user passwords. A misconfigured or absent policy allows the use of easily guessable passwords, increasing the risk of unauthorized access and data breaches. Attackers exploiting this misconfiguration could gain full control of accounts, potentially leading to data exfiltration, service disruption, or lateral movement within the AWS environment. The impact of a weak IAM password policy includes compromised accounts, data breaches, and potential financial losses. Strong password policies significantly improve account security by making it exponentially harder for attackers to guess or crack passwords. Enforcing strong password policies is crucial for minimizing the risk of unauthorized access and maintaining the integrity of the cloud environment. To mitigate this risk, implement a robust IAM password policy with a minimum length of at least 14 characters, requiring at least one uppercase letter, one lowercase letter, one number, and one symbol. Additionally, enforce password expiration, reuse restrictions, and a mechanism for password resets, ideally without requiring administrator intervention for password changes.

## Response

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to AWS Console and navigate to the 'IAM' Service Click on 'Account Settings' Under 'Password Policy', select and set all the options Click on 'Apply password policy'
