# Alibaba Cloud RAM password policy does not expire in 90 days

ID: posture/detection-rules-alibaba-cloud-ram-password-policy-does-not-expire-in-90-days
Severity: Medium
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Alibaba Cloud accounts lacking a 90-day password expiration policy for Resource Access Management (RAM) users present a significant security risk. Failure to enforce regular password changes weakens account security and increases the likelihood of unauthorized access. The RAM service manages user access to Alibaba Cloud resources. A lack of password expiration allows attackers to maintain access even if credentials are compromised. This could lead to data breaches, unauthorized resource modification, and service disruptions. Attackers could exploit weak or stolen passwords to gain persistent access. The impact of this misconfiguration includes compromised accounts, data breaches, and potential financial loss. Regular password changes significantly reduce the window of opportunity for attackers. Implementing strong password policies, including mandatory expiration, enhances account security and aligns with industry best practices. To mitigate this risk, enforce a password expiration policy of 90 days or less for all RAM users. Regularly review and update user access permissions. Consider implementing multi-factor authentication (MFA) for added security. These steps significantly strengthen Alibaba Cloud account security and reduce the risk of breaches.

## Response

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' In the 'Password Max Age' section, check 'Enable' checkbox and enter 90 or less based on your requirement Click on 'OK'
