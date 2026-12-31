# AWS S3 bucket accessible to unmonitored cloud accounts
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000051
FType: AWS S3 bucket accessible to unmonitored cloud accounts
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-accessible-to-unmonitored-cloud-accounts

## Description

Unmonitored cloud accounts with read/write access to AWS S3 buckets pose a significant security risk. These accounts could potentially exfiltrate sensitive data or make unauthorized modifications. AWS S3 buckets are cloud storage services. Granting read/write access to unmonitored cloud accounts bypasses security monitoring and control mechanisms. Attackers gaining access to such accounts could exploit this misconfiguration for data breaches or malicious activity. The impact of this misconfiguration could be severe, including data loss, regulatory fines, and reputational damage. Restricting access to only authorized and monitored accounts ensures better control over data access and minimizes the risk of unauthorized actions. To mitigate this risk, regularly review and update access control lists (ACLs) for all S3 buckets. Ensure that only trusted and monitored cloud accounts have necessary permissions. Implement strong authentication and authorization mechanisms and regularly audit access logs for suspicious activities.

## Remediation

Log in to the AWS Console Navigate to the 'S3' service Click on the reported S3 bucket Click on the 'Permissions' tab Navigate to the 'Access control list (ACL)' section and Click on the 'Edit' Under 'Access for other AWS accounts', Add the Cloud Accounts that are monitored by Prisma Cloud Click on 'Save changes'
