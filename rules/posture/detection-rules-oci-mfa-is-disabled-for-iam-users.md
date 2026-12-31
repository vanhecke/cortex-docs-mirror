# OCI MFA is disabled for IAM users
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_USER
Clouds: OCI
FID: 60000454
FType: OCI MFA is disabled for IAM users
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1556.006 (T1556.006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-mfa-is-disabled-for-iam-users

## Description

MFA disabled for users elevates the risk of unauthorized access and potential account compromise. MFA provides an additional layer of security, significantly reducing the risk of unauthorized access. The OCI IAM service allows users to manage access to resources. Disabling MFA for IAM users creates a significant security risk. Compromised credentials could grant attackers complete control over OCI resources, leading to data breaches, service disruptions, or malicious activities. Lack of MFA weakens the security posture, increasing the likelihood of successful attacks. A successful compromise due to this misconfiguration can lead to data exfiltration, resource hijacking, and significant financial losses. Implementing MFA adds a critical second layer of verification, making it exponentially harder for attackers to gain unauthorized access even if credentials are stolen. This significantly enhances the overall security posture of the OCI environment. To mitigate this risk, enforce MFA for all IAM users. Regularly review and update user access policies. Ensure only authorized personnel possess access privileges, and promptly disable accounts of terminated employees. Use strong, unique passwords and implement robust password management practices.

## Remediation

Manual steps: OCI IAM User - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'Domain Policies'. Go to 'Sign-on policies' and select 'Default Sign-on Policy'. Under the 'Sign-on rules' header, click the three dots on the rule with the highest priority. Select 'Edit sign-on rule'. Make a change to ensure that 'Allow access' is selected and 'Prompt for an additional factor' is enabled Click 'Save changes'.
