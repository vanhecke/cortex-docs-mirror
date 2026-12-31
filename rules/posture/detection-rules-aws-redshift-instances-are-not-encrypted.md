# AWS Redshift instances are not encrypted
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: REDSHIFT_CLUSTER
Clouds: AWS
FID: 60000038
FType: AWS Redshift instances are not encrypted
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-redshift-instances-are-not-encrypted

## Description

Unencrypted AWS Redshift instances expose sensitive data to unauthorized access, leading to potential data breaches. Redshift clusters lacking encryption at rest leave data vulnerable if the underlying storage is compromised. Attackers could gain access to sensitive information without needing to breach the cluster itself. The Redshift service allows configuring encryption at rest for cluster data using either customer-managed keys ('kms:CreateKey', 'kms:DescribeKey', 'kms:Encrypt', 'kms:Decrypt') or AWS-managed keys. Failure to enable encryption leaves data susceptible to theft or unauthorized modification, violating data privacy regulations and potentially impacting business operations. A successful attack exploiting this misconfiguration could result in significant data loss, financial penalties due to non-compliance, reputational damage, and legal repercussions. Encrypting data at rest is a fundamental security best practice that significantly reduces the risk of data breaches even if the underlying infrastructure is compromised. To mitigate this risk, enable encryption for all Redshift clusters. Utilize either customer-managed keys for greater control or leverage AWS-managed keys for a simpler setup. Regularly audit cluster configurations to ensure encryption remains enabled and that access to encryption keys is appropriately controlled. Implement robust key management practices.

## Remediation

Manual steps: Redshift Cluster - Manual remediation steps: To enable encryption on your Redshift cluster follow the steps mentioned in below URL: https://docs.aws.amazon.com/redshift/latest/mgmt/changing-cluster-encryption.html
