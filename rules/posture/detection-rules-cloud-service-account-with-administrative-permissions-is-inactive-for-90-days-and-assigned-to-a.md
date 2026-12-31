# Cloud Service Account with Administrative Permissions is Inactive for 90 Days and Assigned to a Resource
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ROLE; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; GCP
FID: 40005047
FType: Cloud service account with administrative permissions is inactive for over 90 days and assigned to a resource found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/cloud-service-account-with-administrative-permissions-is-inactive-for-90-days-and-assigned-to-a

## Description

Identifies Service Accounts which are granted Administrative permissions and are inactive for over 90 days while being assigned to a resource. This introduces unnecessary risk to the environment, adding a potential avenue for initial access to be exploited by adversaries.

## Remediation

AWS: AWS IAM Role - Delete inactive customer-managed IAM Role, Remove administrative permissions from customer-managed IAM Role, Remove assignments for Identity Center reserved role from IAM Identity Center, Update role configuration in Infrastructure as Code GCP: Google Cloud IAM Service Account - Disable inactive GCP service account
