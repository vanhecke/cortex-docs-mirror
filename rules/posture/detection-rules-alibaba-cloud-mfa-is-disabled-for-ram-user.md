# Alibaba Cloud MFA is disabled for RAM user
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_RAM_USER
Clouds: ALIBABA_CLOUD
FID: 60000324
FType: Alibaba Cloud MFA is disabled for RAM user
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1556.006 (T1556.006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-mfa-is-disabled-for-ram-user

## Description

Unauthorized access to Alibaba Cloud accounts can occur if Multi-Factor Authentication (MFA) is disabled for RAM users. Disabling MFA weakens account security and increases the risk of credential compromise. Alibaba Cloud's RAM service manages user access. The 'user_RL' RAM user lacks MFA, leaving the account vulnerable to unauthorized logins if credentials are stolen or compromised. Attackers could gain access to sensitive data and resources, potentially leading to data breaches or service disruptions. A compromised account with disabled MFA can result in significant data loss, financial losses, and reputational damage. Requiring MFA adds a crucial layer of security, significantly reducing the likelihood of successful attacks, even if credentials are compromised. This best practice enhances account security and protects against unauthorized access. To mitigate this risk, enable MFA for all RAM users, especially those with privileged access. Regularly review and update MFA settings for all users. Implement strong password policies and enforce regular password changes to further enhance security.

## Remediation

Manual steps: Alibaba RAM User - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management In the left-side navigation pane, click 'Users' Select the reported user In the 'Authentication' tab, Click on 'Modify Logon Settings' Choose the 'Required' radio button for 'Enable MFA' Click on 'OK' Click on 'Close'
