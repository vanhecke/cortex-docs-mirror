# Alibaba Cloud RAM password policy does not have a lowercase character
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_PASSWORD_POLICY
Clouds: ALIBABA_CLOUD
FID: 60000337
FType: Alibaba Cloud RAM password policy does not have a lowercase character
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-password-policy-does-not-have-a-lowercase-character

## Description

Alibaba Cloud accounts lacking a lowercase character requirement in their RAM password policy exhibit a significant security weakness. This misconfiguration allows attackers to utilize simpler, easily guessable passwords to compromise accounts. The RAM (Resource Access Management) service controls user access to Alibaba Cloud resources. A weak password policy, lacking a lowercase character requirement, significantly reduces password complexity and strength. Attackers can leverage brute-force or dictionary attacks to gain unauthorized access, potentially leading to data breaches, account takeover, and resource compromise. The impact of this misconfiguration is substantial, ranging from unauthorized access to sensitive data and resources to complete account takeover. Enforcing a strong password policy, including lowercase characters, significantly strengthens account security and reduces the risk of successful attacks. This best practice minimizes the attack surface and improves the overall security posture. To mitigate this risk, immediately enforce a strong password policy for all Alibaba Cloud RAM users. This policy must mandate a minimum password length, inclusion of uppercase and lowercase characters, numbers, and special symbols. Regularly review and update password policies to adapt to evolving threat landscapes. Implement multi-factor authentication (MFA) for enhanced security.

## Remediation

Manual steps: Alibaba RAM Password Policy - Manual remediation steps: Log in to Alibaba Cloud Portal Go to Resource Access Management (RAM) service In the left-side navigation pane, click on 'Settings' In the 'Password' tab, under the 'Password' Section, click on 'Modify' Under the 'Charset' section, check 'Lower case' checkbox Click on 'OK'
