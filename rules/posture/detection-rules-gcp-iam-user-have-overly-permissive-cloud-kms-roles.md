# GCP IAM user have overly permissive Cloud KMS roles
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_MEMBER
Clouds: GCP
FID: 60000141
FType: GCP IAM user have overly permissive Cloud KMS roles
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-iam-user-have-overly-permissive-cloud-kms-roles

## Description

Overly permissive Cloud KMS roles assigned to GCP IAM users create a significant security risk. These roles grant excessive access to encryption keys, potentially enabling unauthorized data manipulation or exfiltration. Cloud KMS roles such as 'Cloud KMS Admin' and 'Cloud KMS CryptoKey Encrypter/Decrypter' offer extensive control over encryption keys. Granting these roles without adhering to the principle of least privilege increases the attack surface. An attacker gaining access to an account with such permissions could decrypt sensitive data, modify encryption keys, or disrupt critical services. The impact of this misconfiguration includes data breaches, service disruption, and regulatory non-compliance. Following the principle of least privilege by assigning only necessary roles minimizes the potential damage from compromised credentials. Restricting access to sensitive resources reduces the blast radius of a successful attack. Mitigate this risk by implementing role-based access control (RBAC) and following the principle of least privilege. Grant only the minimum necessary permissions to each IAM user. Regularly review and audit IAM roles to identify and revoke excessive permissions. Employ multi-factor authentication (MFA) for all accounts with access to Cloud KMS.

## Remediation

Login to GCP Portal Go to IAM & Admin (Left Panel) Select IAM From the list of users, choose the reported IAM user Click on Edit permissions pencil icon For member having 'Cloud KMS Admin' and any of the 'Cloud KMS CryptoKey Encrypter/Decrypter', 'Cloud KMS CryptoKey Encrypter', 'Cloud KMS CryptoKey Decrypter' or any CryptoKey roles granted/assigned, Click on the Delete Bin icon to remove the role from a member
