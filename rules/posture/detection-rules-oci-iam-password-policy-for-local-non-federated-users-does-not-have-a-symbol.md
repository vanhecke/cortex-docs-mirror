# OCI IAM password policy for local (non-federated) users does not have a symbol
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_AUTHENTICATION_POLICY
Clouds: OCI
FID: 60000452
FType: OCI IAM password policy for local (non-federated) users does not have a symbol
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-iam-password-policy-for-local-non-federated-users-does-not-have-a-symbol

## Description

Lack of symbol requirement in OCI password policies for local users exposes accounts to brute-force attacks and unauthorized access. This weakens overall account security and increases the risk of compromise. The OCI Identity and Access Management (IAM) service governs password policies. A missing symbol requirement in the password policy allows attackers to easily guess passwords, potentially leading to account takeover and unauthorized access to sensitive resources within the OCI environment. Weak passwords significantly increase the attack surface. Compromised accounts could result in data breaches, service disruptions, and significant financial losses. Enforcing strong passwords with symbols significantly reduces the likelihood of successful brute-force attacks and enhances overall security posture. A robust password policy is crucial for protecting OCI resources. To mitigate this misconfiguration, implement a comprehensive password policy that mandates a minimum password length, complexity requirements (including symbols, uppercase, and lowercase characters), and regular password changes. Regularly review and update password policies to adapt to evolving security threats.

## Remediation

Manual steps: OCI IAM Authentication Policy - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'Domain Policies', and then go to 'Password Policies'. Click on the name of the password policy you wish to modify (e.g., 'Default Password Policy'). Click the 'Edit password rules' button at the top of the policy details page. Scroll to the 'Passwords must meet the following character requirements:' section. For the 'Special (minimum)' rule, set the 'Minimum' value to at least '1'. Click 'Save changes'.
