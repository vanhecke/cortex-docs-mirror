# Alibaba Cloud RAM password history check policy is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_PASSWORD_POLICY
Clouds: ALIBABA_CLOUD
FID: 60000343
FType: Alibaba Cloud RAM password history check policy is disabled
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-password-history-check-policy-is-disabled

## Description

Resource Access Management (RAM) users in Alibaba Cloud accounts can reuse previously used passwords if password history checks are disabled. This poses a significant security risk, allowing attackers to easily regain access using known credentials. The RAM password history check policy controls the number of previous passwords a user cannot reuse. Disabling this setting eliminates this crucial security layer. Without password history checks, compromised credentials can be easily reused to gain unauthorized access, leading to data breaches and account takeovers. Attackers could exploit this misconfiguration to bypass authentication and gain control over resources. A disabled password history check significantly increases the risk of unauthorized access and data breaches. Reusing passwords is a common attack vector, and disabling this security feature significantly weakens the account's overall security posture. Enabling the check prevents attackers from easily regaining access using previously used passwords. To mitigate this misconfiguration, enable the RAM password history check policy. Configure the policy to retain a sufficient number of previous passwords (e.g., 24). Regularly review and update RAM user passwords to further enhance security. Implement strong password policies, including password complexity requirements and regular password changes.

## Remediation

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' In the 'Do Not Repeat History' section, check 'Enable' checkbox and enter the value between 1 to 24 instead of 0 based on your requirement. Click on 'OK'
