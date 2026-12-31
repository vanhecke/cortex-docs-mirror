# Alibaba Cloud RAM password policy does not have a minimum of 14 characters
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_PASSWORD_POLICY
Clouds: ALIBABA_CLOUD
FID: 60000336
FType: Alibaba Cloud RAM password policy does not have a minimum of 14 characters
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-password-policy-does-not-have-a-minimum-of-14-characters

## Description

Weak passwords for Alibaba Cloud Resource Access Management (RAM) users pose a significant security risk, allowing unauthorized access and data breaches. This misconfiguration increases the likelihood of brute-force attacks and compromises user accounts. Alibaba Cloud RAM user accounts require strong passwords for secure access. Failing to enforce a minimum password length increases the vulnerability to unauthorized access, potentially leading to account takeover and data exfiltration. Attackers can easily guess or brute-force shorter passwords. The impact of this misconfiguration includes compromised accounts, unauthorized access to sensitive data, and potential data breaches. A strong password policy, including a minimum length of 14 characters, significantly strengthens account security and mitigates the risk of unauthorized access. To mitigate this risk, enforce a minimum password length of 14 characters for all Alibaba Cloud RAM users. Regularly review and update password policies to adapt to evolving security threats. Consider implementing multi-factor authentication (MFA) for enhanced security.

## Remediation

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Security Settings' tab, In the 'Password Strength Settings' Section, Click on 'Edit Password Rule' In the 'Password Length' field, enter 14 as the minimum number of characters for password complexity. Click on 'OK' Click on 'Close'
