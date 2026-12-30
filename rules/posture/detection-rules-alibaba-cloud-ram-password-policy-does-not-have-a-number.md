# Alibaba Cloud RAM password policy does not have a number

ID: posture/detection-rules-alibaba-cloud-ram-password-policy-does-not-have-a-number
Severity: Medium
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Alibaba Cloud accounts lacking a numerical requirement in their RAM password policy represent a significant security risk. This misconfiguration weakens password strength, increasing the likelihood of unauthorized access. The RAM (Resource Access Management) service manages user access to Alibaba Cloud resources. Without enforcing a numerical character requirement in password policies, attackers can easily guess or brute-force passwords, potentially gaining control of accounts and associated resources. This could lead to data breaches, service disruptions, or malicious activity. Compromised accounts could result in unauthorized resource access, data exfiltration, and financial loss. A robust password policy, including numerical characters, significantly enhances security by increasing password complexity and making brute-force attacks exponentially more difficult. This is crucial for protecting sensitive data and maintaining the integrity of the cloud environment. To mitigate this risk, enforce a numerical requirement within the RAM password policy. Regularly review and update password policies to incorporate additional complexity measures like minimum length, special character requirements, and password expiration policies. Implement multi-factor authentication (MFA) for enhanced security.

## Response

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' Under the 'Charset' section, check 'Number' checkbox Click on 'OK'
