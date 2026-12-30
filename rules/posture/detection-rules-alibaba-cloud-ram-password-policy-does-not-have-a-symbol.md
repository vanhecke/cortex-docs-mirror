# Alibaba Cloud RAM password policy does not have a symbol

ID: posture/detection-rules-alibaba-cloud-ram-password-policy-does-not-have-a-symbol
Severity: Medium
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Alibaba Cloud accounts lacking a symbol requirement in their RAM password policy represent a significant security risk. Weak passwords are easily guessed or cracked, potentially leading to unauthorized access and account compromise. The RAM (Resource Access Management) service manages user access to Alibaba Cloud resources. A password policy without a symbol requirement allows users to create passwords lacking complexity, increasing the likelihood of successful brute-force or dictionary attacks. This misconfiguration directly exposes the account to credential stuffing and other automated attacks. Successful exploitation of this misconfiguration grants attackers complete control over the Alibaba Cloud account, including access to sensitive data, compute resources, and other services. Enforcing a strong password policy with symbol requirements is crucial to minimizing this risk and protecting sensitive information. To remediate this, enforce a robust password policy requiring a minimum password length, complexity (uppercase, lowercase, numbers, and symbols), and regular password changes. Regularly review and update password policies to adapt to evolving threat landscapes. Implement multi-factor authentication (MFA) for enhanced security.

## Response

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' Under the 'Charset' section, check 'Symbol' checkbox Click on 'OK'
