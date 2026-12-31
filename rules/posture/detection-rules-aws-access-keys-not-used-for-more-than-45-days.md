# AWS access keys not used for more than 45 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_CREDENTIAL_REPORT
Clouds: AWS
FID: 60000044
FType: AWS access keys not used for more than 45 days
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-access-keys-not-used-for-more-than-45-days

## Description

Inactive AWS access keys pose a significant security risk. These keys, unused for over 45 days, represent potential entry points for attackers if compromised. AWS Identity and Access Management (IAM) allows programmatic access to resources via access keys. A compromised inactive key, even if not currently in use, could grant unauthorized access to sensitive data and resources. Attackers might leverage stolen credentials from previous breaches or phishing campaigns to gain access. Failure to rotate or delete unused access keys increases the organization's attack surface and the likelihood of a data breach. Compromised credentials can lead to data exfiltration, unauthorized resource modification, or even complete account takeover. Proactive key management is crucial for minimizing risk. Regularly rotate and delete unused AWS access keys to mitigate risk. Implement a policy that automatically disables or deletes access keys after a defined period of inactivity (e.g., 45 days). Enforce strong password policies and multi-factor authentication (MFA) for all IAM users. Regularly review IAM user permissions and access keys to identify and remediate any unused or unnecessary keys.

## Remediation

Manual steps: AWS IAM Credential Report - Manual remediation steps: To delete the reported AWS User access key follow below mentioned URL: https://aws.amazon.com/premiumsupport/knowledge-center/delete-access-key/
