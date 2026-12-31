# AWS S3 buckets are accessible to public via ACL
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000028
FType: AWS S3 buckets are accessible to public via ACL
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-buckets-are-accessible-to-public-via-acl

## Description

Publicly accessible AWS S3 buckets due to Access Control Lists (ACLs) pose a significant security risk, potentially exposing sensitive data. Amazon S3 buckets configured with ACLs granting public access allow anyone, including malicious actors, to read, write, or delete data within the bucket. This misconfiguration bypasses intended access controls, enabling unauthorized access and data breaches. Attackers could exploit this to steal sensitive information, disrupt operations, or launch further attacks. The impact of this misconfiguration includes data loss, reputational damage, financial penalties from regulatory non-compliance, and potential legal ramifications. Restricting access to S3 buckets through proper resource-based policies ensures only authorized users and applications can interact with sensitive data, minimizing the risk of data breaches and unauthorized access. To mitigate this risk, implement resource-based policies instead of ACLs to control access to S3 buckets. Regularly audit S3 bucket configurations to identify and remediate any publicly accessible buckets. Employ least privilege access, granting only necessary permissions to users and applications.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Login to the AWS Console Navigate to the 'S3' service Click on the 'S3' resource reported in the alert Click on the 'Permissions' If 'Access Control List' is set to 'Public', follow the steps below Under 'Access Control List', Click on 'Everyone' and uncheck all items Click on Save
