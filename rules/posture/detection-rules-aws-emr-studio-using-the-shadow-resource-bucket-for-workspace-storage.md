# AWS EMR Studio using the shadow resource bucket for workspace storage
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_EMR_STUDIO
Clouds: AWS
FID: 60001458
FType: AWS EMR Studio using the shadow resource bucket for workspace storage
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-studio-using-the-shadow-resource-bucket-for-workspace-storage

## Description

AWS EMR Studio leveraging an external S3 bucket for workspace storage presents a significant security risk. EMR Studio's automatic S3 bucket creation uses a predictable naming convention. Attackers might preemptively create a similarly named bucket, potentially intercepting data intended for a legitimate EMR Studio. This misconfiguration allows unauthorized access to sensitive data stored within the workspace, potentially enabling data breaches, data exfiltration, or other malicious activities like cross-site scripting (XSS) attacks through compromised notebooks. A compromised bucket could lead to a complete data breach and loss of sensitive business information. Using a controlled and properly managed S3 bucket under the organization's direct control ensures data integrity and confidentiality. This best practice limits the attack surface and mitigates the risk of unauthorized access. To remediate this misconfiguration, explicitly specify an S3 bucket owned and managed by the organization for EMR Studio workspace storage. Verify bucket ownership and implement access controls to restrict access only to authorized users and services. Regularly audit the bucket's access logs and configuration to detect and address potential misconfigurations promptly.

## Remediation

Manual steps: AWS EMR Studio - Manual remediation steps: To update an EMR Studio with the new workspace storage, Follow the below actions: Sign in to the AWS Management Console Move the required script to a new S3 bucket as per your requirements. Open the Amazon EMR console at https://console.aws.amazon.com/emr. Under EMR Studio on the left navigation, choose Studios. Select the reported studio from the Studios list and Click the 'Edit' button on the right corner to edit the Studio details. Verify that the 'Workspace storage' is authorized and managed according to your business requirements. On the Edit studio page, Update 'Workspace storage' by selecting 'Browse S3', and select the 'Encrypt Workspace files with your own AWS KMS key' as per your organisation's requirements. Click 'Save Changes'.
