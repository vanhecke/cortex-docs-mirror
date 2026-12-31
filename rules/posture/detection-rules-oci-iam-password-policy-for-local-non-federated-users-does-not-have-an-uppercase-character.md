# OCI IAM password policy for local (non-federated) users does not have an uppercase character
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_AUTHENTICATION_POLICY
Clouds: OCI
FID: 60000450
FType: OCI IAM password policy for local (non-federated) users does not have an uppercase character
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-iam-password-policy-for-local-non-federated-users-does-not-have-an-uppercase-character

## Description

Weak password policies for OCI accounts lacking uppercase characters increase the risk of unauthorized access. This misconfiguration allows attackers to easily guess passwords, compromising accounts and potentially the entire cloud environment. The policy targets the password policy settings within OCI for local users. Bypassing the requirement for uppercase characters significantly weakens password strength. Attackers can leverage brute-force or dictionary attacks to crack passwords, gaining access to sensitive data and resources. This ultimately leads to data breaches, service disruptions, and potential financial losses. A compromised OCI account could lead to complete control of associated resources, including sensitive data exfiltration, infrastructure modification, or deployment of malicious software. Enforcing strong password policies with uppercase characters significantly enhances security by increasing the complexity and difficulty of password guessing attempts. To mitigate this risk, enforce a robust password policy requiring uppercase characters, minimum length, special characters, and regular password changes. Regularly review and update password policies to stay ahead of evolving attack vectors. Implement multi-factor authentication (MFA) for all users to add another layer of security.

## Remediation

Manual steps: OCI IAM Authentication Policy - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'Domain Policies', and then go to 'Password Policies'. Click on the name of the password policy you wish to modify (e.g., 'Default Password Policy'). Click the 'Edit password rules' button at the top of the policy details page. Scroll to the 'Passwords must meet the following character requirements:' section. For the 'Uppercase (minimum)' rule, set the 'Minimum' value to at least '1'. Click 'Save changes'.
