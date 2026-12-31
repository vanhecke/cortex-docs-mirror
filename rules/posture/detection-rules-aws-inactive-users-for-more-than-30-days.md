# AWS Inactive users for more than 30 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_CREDENTIAL_REPORT
Clouds: AWS
FID: 60000026
FType: AWS Inactive users for more than 30 days
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-inactive-users-for-more-than-30-days

## Description

Inactive AWS user accounts, exceeding 30 days without login activity, pose a significant security risk. Compromised inactive accounts can remain undetected for extended periods, allowing attackers to maintain persistent access to sensitive resources. AWS Identity and Access Management (IAM) user accounts are central to managing access to cloud resources. Failure to regularly review and disable inactive accounts creates an opportunity for attackers to exploit credentials obtained through phishing or other means. Such accounts provide an easily exploitable entry point for lateral movement within an organization's AWS environment. The impact of an inactive account compromise includes unauthorized access to sensitive data, modification or deletion of resources, and potential disruption of services. Regularly removing inactive accounts minimizes this risk by reducing the potential attack surface. Proactive account management enhances security posture. To mitigate this risk, implement automated processes for identifying and disabling user accounts inactive for over 30 days. Regularly review user accounts, especially those with elevated privileges. Consider implementing a least privilege access model, granting only necessary permissions to each account. Utilize multi-factor authentication for all accounts to enhance security.

## Remediation

1.Sign in to AWS console and navigate to IAM. 2.Identify the user reported and Make sure that the user has legitimate reason to be inactive for such an extended period. Delete the user account, if the user no longer needs access to the console or no longer exists.
