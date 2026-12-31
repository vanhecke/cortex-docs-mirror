# AWS MFA not enabled for IAM users
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_CREDENTIAL_REPORT
Clouds: AWS
FID: 60000019
FType: AWS MFA not enabled for IAM users
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-mfa-not-enabled-for-iam-users

## Description

IAM users lacking MFA enablement pose a significant security risk, increasing the likelihood of unauthorized access and potential data breaches. AWS Identity and Access Management (IAM) allows granular control over access to AWS resources. MFA adds a second layer of security beyond passwords, significantly reducing the risk of account compromise even if credentials are stolen. Without MFA, attackers gaining access to user credentials could easily access sensitive data and resources. A successful attack exploiting this misconfiguration could result in data exfiltration, resource modification, or complete account takeover. Implementing MFA is crucial to protect against credential theft and unauthorized access. It significantly reduces the impact of compromised credentials. To remediate, enforce MFA for all IAM users. Regularly review IAM user access and ensure MFA is enabled for all accounts with privileged access. Implement strong password policies and consider using least privilege access principles to further enhance security.

## Remediation

Sign in to the AWS and navigate to the 'IAM' service. Navigate to the user that was reported in the alert. Under 'Security Credentials', check "Assigned MFA Device" and follow the instructions to enable MFA for the user.
