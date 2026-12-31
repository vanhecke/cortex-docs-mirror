# Alibaba Cloud RAM user has both console access and access keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_RAM_USER
Clouds: ALIBABA_CLOUD
FID: 60000423
FType: Alibaba Cloud RAM user has both console access and access keys
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-user-has-both-console-access-and-access-keys

## Description

Alibaba Cloud's Resource Access Management (RAM) users possessing both console access and access keys present a significant security risk. Allowing console login and access key usage concurrently increases the attack surface and potential for compromise. Alibaba Cloud's RAM allows assigning 'console access' or 'access keys' to users. Granting both simultaneously introduces a major misconfiguration. If an attacker compromises the access keys, they gain full control via console access, bypassing multi-factor authentication and potentially escalating privileges. The impact of this misconfiguration is severe, potentially leading to data breaches, unauthorized resource modification, and complete account takeover. Separating access methods improves security posture by limiting the impact of a single compromised credential. To mitigate this, ensure RAM users only have either 'console access' or 'access keys'. Regularly review user permissions, revoke access keys for users who only require console access, and enforce strong password policies and multi-factor authentication.

## Remediation

Manual steps: Alibaba RAM User - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management In the left-side navigation pane, click 'Users' Click on reported user Based on the requirement and company policy, either delete the access keys or Remove Logon Settings for the reported RAM user.
