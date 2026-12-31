# AWS Lightsail bucket publicly readable
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LIGHTSAIL_STORAGE_BUCKET
Clouds: AWS
FID: 60001534
FType: AWS Lightsail bucket publicly readable
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lightsail-bucket-publicly-readable

## Description

Publicly readable objects in AWS Lightsail buckets expose sensitive data to unauthorized access, increasing the risk of data breaches and reputational harm. AWS Lightsail provides object storage through buckets, enabling data storage and retrieval. A misconfiguration allowing public readability exposes all stored data. Untrusted parties can freely access this information, leading to data exfiltration, intellectual property theft, and financial losses. To mitigate this risk, enforce the principle of least privilege. Restricting bucket access to authorized users is crucial for maintaining data confidentiality and integrity. Configure bucket permissions to be private, only granting access to specific users or groups needing it. Regularly review and audit bucket access controls to detect and address any misconfigurations promptly.

## Remediation

Sign in to the Lightsail console https://lightsail.aws.amazon.com/ In the left navigation pane, choose 'Storage' Under 'Buckets', select the reported bucket Click on the 'Permissions' tab Scroll down to the 'Bucket Access Permissions' section Click on 'Change permissions' to modify the bucket access permissions of the storage bucket Select the option 'All objects are private' and click on 'Save'.
