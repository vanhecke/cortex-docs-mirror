# AWS EBS volume region with encryption is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EBS_ENCRYPTION
Clouds: AWS
FID: 60000574
FType: AWS EBS volume region with encryption is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ebs-volume-region-with-encryption-is-disabled

## Description

Unencrypted Elastic Block Storage (EBS) volumes in AWS regions pose a significant data exposure risk. These volumes, if compromised, could lead to sensitive data breaches. The AWS EBS service allows creation of volumes with or without encryption at rest. Disabling encryption for new EBS volumes introduces a misconfiguration, making data vulnerable to theft or unauthorized access if the underlying infrastructure is compromised. Attackers could potentially exploit this to gain access to sensitive information stored on these volumes. Failure to encrypt EBS volumes impacts data confidentiality and compliance, potentially leading to regulatory fines and reputational damage. Encrypting EBS volumes at rest is a crucial security best practice to protect sensitive data from unauthorized access even if the underlying infrastructure is compromised. Implement a regional policy mandating encryption for all new EBS volumes. Use a Customer Managed Key (CMK) for enhanced control and key management. Regularly audit EBS volumes to identify and remediate any unencrypted volumes.

## Remediation

To enable encryption at region level by default, follow below URL: https://docs.aws.amazon.com/ebs/latest/userguide/encryption-by-default.html
