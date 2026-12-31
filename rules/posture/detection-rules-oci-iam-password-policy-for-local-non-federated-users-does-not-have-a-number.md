# OCI IAM password policy for local (non-federated) users does not have a number
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_AUTHENTICATION_POLICY
Clouds: OCI
FID: 60000453
FType: OCI IAM password policy for local (non-federated) users does not have a number
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-iam-password-policy-for-local-non-federated-users-does-not-have-a-number

## Description

Oracle Cloud Infrastructure (OCI) accounts lacking a numeric requirement in their password policies for local (non-federated) users represent a significant security risk. This misconfiguration weakens password strength, increasing the likelihood of unauthorized access. The OCI Identity and Access Management (IAM) service manages user authentication and authorization. A password policy without a numeric requirement allows attackers to easily guess or crack passwords using brute-force attacks, potentially leading to account compromise and unauthorized access to sensitive resources. This can result in data breaches, service disruptions, and financial losses. The impact of this misconfiguration is substantial, ranging from data exfiltration and system compromise to complete account takeover. Enforcing a strong password policy with numeric characters significantly enhances security by increasing the complexity and guessability of passwords, making brute-force attacks far more difficult. To mitigate this risk, enforce a password policy that mandates at least one numeric character, along with other requirements such as minimum length, complexity (uppercase, lowercase, and special characters), and regular password changes. Regularly review and update password policies to maintain strong security posture.

## Remediation

Manual steps: OCI IAM Authentication Policy - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'Domain Policies', and then go to 'Password Policies'. Click on the name of the password policy you wish to modify (e.g., 'Default Password Policy'). Click the 'Edit password rules' button at the top of the policy details page. Scroll to the 'Passwords must meet the following character requirements:' section. For the 'Numeric (minimum)' rule, set the 'Minimum' value to at least '1'. Click 'Save changes'.
