# AWS ECS Cluster instance volume encryption for data at rest is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EBS_VOLUME
Clouds: AWS
FID: 60000566
FType: AWS ECS Cluster instance volume encryption for data at rest is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-cluster-instance-volume-encryption-for-data-at-rest-is-disabled

## Description

AWS Elastic Container Service (ECS) clusters launched using EC2 instances may have data at rest on their volumes unencrypted, increasing the risk of data breaches. Unencrypted volumes allow unauthorized access to sensitive information stored within the ECS cluster if the EC2 instance is compromised. ECS clusters utilize EC2 instances to host containers. Disabling encryption for data at rest on these instance volumes leaves sensitive data vulnerable to theft or unauthorized access in the event of a server compromise or data leak. Attackers could exploit this misconfiguration to gain access to sensitive data stored within the containers. The impact of this misconfiguration is the potential exposure of sensitive data stored within the ECS cluster, leading to data breaches, regulatory non-compliance, and reputational damage. Encrypting data at rest provides an essential layer of security, ensuring that even if the underlying infrastructure is compromised, the data remains protected. To mitigate this risk, enable encryption for all ECS cluster instance volumes using an encryption key managed by AWS Key Management Service (KMS). Regularly review and audit the encryption status of your ECS cluster volumes to ensure ongoing protection. Utilize KMS-managed keys to enhance key management and security.

## Remediation

To enable encryption to your ECS Cluster instance volumes, follow below URL: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html NOTE: The existing EBS volumes or snapshots cannot be encrypted, but when you copy unencrypted snapshots, or restore unencrypted volumes, the resulting snapshots or volumes are encrypted.
