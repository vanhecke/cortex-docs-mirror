# OCI IAM password policy for local (non-federated) users does not have a lowercase character
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_AUTHENTICATION_POLICY
Clouds: OCI
FID: 60000451
FType: OCI IAM password policy for local (non-federated) users does not have a lowercase character
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-iam-password-policy-for-local-non-federated-users-does-not-have-a-lowercase-character

## Description

Oracle Cloud Infrastructure (OCI) accounts lacking a lowercase character requirement in their password policy for local users present a significant security risk. This misconfiguration weakens password strength, making accounts vulnerable to brute-force attacks and unauthorized access. The OCI password policy setting controls the complexity requirements for local user passwords. Without enforcing lowercase characters, attackers can significantly reduce the complexity of guessing passwords. This increases the likelihood of successful brute-force or credential stuffing attacks, potentially leading to account compromise and unauthorized access to sensitive resources within the OCI environment. A compromised OCI account can result in data breaches, service disruptions, and significant financial losses. Enforcing strong password policies, including a lowercase character requirement, is crucial for mitigating these risks. Strong passwords increase the difficulty of unauthorized access and significantly improve the overall security posture. To remediate this misconfiguration, enforce a comprehensive password policy that includes a minimum length requirement, at least one lowercase character, one uppercase character, one number, and a special character. Regularly review and update password policies to maintain a high level of security. Consider implementing multi-factor authentication (MFA) for added protection.

## Remediation

Manual steps: OCI IAM Authentication Policy - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'Domain Policies', and then go to 'Password Policies'. Click on the name of the password policy you wish to modify (e.g., 'Default Password Policy'). Click the 'Edit password rules' button at the top of the policy details page. Scroll to the 'Passwords must meet the following character requirements:' section. For the 'Lowercase (minimum)' rule, set the 'Minimum' value to at least '1'. Click 'Save changes'.
