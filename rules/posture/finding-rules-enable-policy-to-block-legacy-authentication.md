# Enable policy to block legacy authentication

ID: posture/finding-rules-enable-policy-to-block-legacy-authentication
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Today most compromising sign-in attempts come from legacy authentication. Older office clients such as Office 2010 don’t support modern authentication and use legacy protocols such as IMAP SMTP and POP3. Legacy authentication does not support multi-factor authentication (MFA). Even if an MFA policy is configured in your environment, bad actors can bypass these enforcements through legacy protocols. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Enable policy to block legacy authentication”. Click on the tab titled “Implementation” for remediation instructions.
