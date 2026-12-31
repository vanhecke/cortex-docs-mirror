# Alibaba Cloud RAM password policy configured to allow login after the password expires
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_PASSWORD_POLICY
Clouds: ALIBABA_CLOUD
FID: 60000345
FType: Alibaba Cloud RAM password policy configured to allow login after the password expires
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-password-policy-configured-to-allow-login-after-the-password-expires

## Description

Alibaba Cloud Resource Access Management (RAM) accounts allowing logins after password expiry pose a significant security risk. This misconfiguration enables continued access even after a password's expiration, bypassing crucial security controls. The RAM service's password expiration setting dictates user access behavior. By default, expired passwords should block logins, forcing password resets. However, allowing logins after expiry negates this protection. Attackers could exploit this by gaining access even if the password was compromised before expiry, potentially leading to unauthorized access and data breaches. The impact of this misconfiguration includes unauthorized access to Alibaba Cloud resources, data exfiltration, and potential account takeover. Enforcing password expiry with login denial ensures that only users with updated credentials can access the account, significantly reducing the risk of compromised credentials being exploited. To mitigate this risk, enforce password expiry and disallow logins after expiry in your Alibaba Cloud RAM password policy. Regularly review and update RAM user credentials and enforce strong password policies, including mandatory password resets. Promptly address any accounts found with this misconfiguration.

## Remediation

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' In the 'Disable Login After Password Expired' section, check 'Enable' checkbox Click on 'OK'
