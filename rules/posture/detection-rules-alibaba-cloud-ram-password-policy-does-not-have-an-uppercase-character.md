# Alibaba Cloud RAM password policy does not have an uppercase character

ID: posture/detection-rules-alibaba-cloud-ram-password-policy-does-not-have-an-uppercase-character
Severity: Medium
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Weak passwords compromise Alibaba Cloud account security. Failure to enforce uppercase characters in RAM user passwords significantly increases the risk of unauthorized access. Alibaba Cloud Resource Access Management (RAM) password policies govern user authentication. A weak password policy, lacking an uppercase character requirement, allows attackers to easily guess or crack passwords using brute-force methods. This grants them access to sensitive resources and potentially enables further lateral movement within the cloud environment. The impact of this misconfiguration is unauthorized access to Alibaba Cloud resources, leading to data breaches, service disruption, and financial loss. Enforcing strong password policies, including uppercase characters, significantly reduces the risk of successful password attacks and protects sensitive data. To mitigate this, enforce a strong password policy for all RAM users. This policy must require a minimum password length, a combination of uppercase and lowercase letters, numbers, and symbols. Regularly review and update password policies to maintain optimal security posture.

## Response

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' Under the 'Charset' section, check 'Upper case' checkbox Click on 'OK'
