# OCI IAM password policy for local (non-federated) users does not have minimum 14 characters
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_AUTHENTICATION_POLICY
Clouds: OCI
FID: 60000449
FType: OCI IAM password policy for local (non-federated) users does not have minimum 14 characters
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-iam-password-policy-for-local-non-federated-users-does-not-have-minimum-14-characters

## Description

Weak passwords in Oracle Cloud Infrastructure (OCI) accounts pose a significant security risk. Accounts with passwords shorter than 14 characters are vulnerable to brute-force attacks and unauthorized access. The OCI Identity and Access Management (IAM) service allows configuring password policies for local users. Failing to enforce a minimum password length increases the likelihood of successful credential stuffing or brute-force attacks, leading to account compromise and potential data breaches. Attackers could exploit weak passwords to gain unauthorized access to sensitive resources. A misconfiguration allowing passwords shorter than 14 characters significantly increases the risk of account takeover. Strong passwords are crucial for mitigating unauthorized access to OCI resources and protecting sensitive data. Implementing a robust password policy is essential for maintaining a secure cloud environment. To mitigate this risk, enforce a minimum password length of at least 14 characters for all local OCI users. Regularly review and update password policies to align with best practices and industry standards. Consider using multi-factor authentication (MFA) for enhanced security.

## Remediation

Manual steps: OCI IAM Authentication Policy - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'Domain Policies', and then go to 'Password Policies'. Click on the name of the password policy you wish to modify (e.g., 'Default Password Policy'). Click the 'Edit password rules' button at the top of the policy details page. Scroll to the 'The following criteria apply to passwords:' section. For the 'Password length (minimum)' rule, set the 'Minimum' value to at least '14'. Click 'Save changes'.
