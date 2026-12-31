# Alibaba Cloud RAM password retry constraint policy is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_PASSWORD_POLICY
Clouds: ALIBABA_CLOUD
FID: 60000344
FType: Alibaba Cloud RAM password retry constraint policy is disabled
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-password-retry-constraint-policy-is-disabled

## Description

Alibaba Cloud Resource Access Management (RAM) present a significant security risk when password retry constraints are disabled. Disabling this crucial security measure allows attackers to repeatedly attempt logins with incorrect credentials, potentially leading to account takeover through brute-force attacks. The RAM password retry constraint policy controls the number of failed login attempts permitted within a specific timeframe. Disabling this setting removes a critical layer of protection against unauthorized access. Without this constraint, an attacker can launch a brute-force attack without facing lockout, increasing the likelihood of successful unauthorized access. Compromised accounts can lead to data breaches, service disruptions, and financial losses. Enabling password retry constraints significantly increases the difficulty of successful brute-force attacks by limiting the number of attempts and imposing temporary lockouts. This is a fundamental security best practice to protect accounts from unauthorized access. To mitigate this risk, immediately enable the RAM password retry constraint policy within your Alibaba Cloud account. Configure the policy to restrict the number of failed login attempts and the lockout duration. Regular review of this policy and its settings is recommended to ensure ongoing protection.

## Remediation

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' In the 'Max Attempts' section, check 'Enable' checkbox and enter the value between 1 to 32 Click on 'OK'
