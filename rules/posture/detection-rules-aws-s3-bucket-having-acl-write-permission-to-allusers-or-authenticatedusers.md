# AWS S3 bucket having ACL write permission to AllUsers or AuthenticatedUsers
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001511
FType: AWS S3 bucket having ACL write permission to AllUsers or AuthenticatedUsers
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-having-acl-write-permission-to-allusers-or-authenticatedusers

## Description

AWS S3 buckets configured with write access for 'AllUsers' or 'AuthenticatedUsers' represent a critical security misconfiguration, enabling unauthorized data manipulation or deletion by a wide range of actors. AWS S3 buckets store objects, with Access Control Lists (ACLs) managing access. Granting write access to 'AllUsers' or 'AuthenticatedUsers' allows any authenticated AWS user, or potentially anonymous users depending on the setup, to modify or delete bucket contents. This misconfiguration significantly increases the risk of data breaches, data manipulation, and potential ransomware attacks against stored data. The impact of such a misconfiguration includes unauthorized data exfiltration, modification, or deletion, which can lead to severe financial penalties, legal repercussions, and reputational damage. Adhering to the principle of least privilege by restricting access to only authorized entities is crucial for maintaining data confidentiality and integrity. To mitigate this risk, configure S3 bucket policies and ACLs to explicitly grant only necessary permissions to specific users or groups. Avoid using 'AllUsers' or 'AuthenticatedUsers' in ACLs for write operations. Regularly review and audit S3 bucket permissions to ensure that only authorized entities maintain appropriate access levels.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes Note: Make sure updating 'Access Control List' does not affect S3 bucket data access.
