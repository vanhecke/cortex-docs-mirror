# AWS Redshift Cluster not encrypted using Customer Managed Key
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: REDSHIFT_CLUSTER
Clouds: AWS
FID: 60000226
FType: AWS Redshift Cluster not encrypted using Customer Managed Key
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-redshift-cluster-not-encrypted-using-customer-managed-key

## Description

AWS Redshift clusters not encrypted with customer-managed keys (CMKs) are vulnerable to data breaches. Using default KMS keys reduces control over encryption key management. AWS Redshift offers server-side encryption using either AWS-managed keys or customer-managed keys. Default KMS keys lack the granular access controls and audit capabilities offered by CMKs. An attacker gaining unauthorized access to the AWS account could potentially decrypt and exfiltrate sensitive data stored in unencrypted Redshift clusters. Failure to use CMKs increases the risk of data breaches, regulatory non-compliance, and reputational damage. Using CMKs provides stronger control over encryption keys, enabling more robust security posture and better compliance with data protection regulations. Implement a policy mandating the use of CMKs for encrypting all new and existing Redshift clusters. Regularly rotate CMKs to further enhance data protection. Employ strong access controls to restrict 'kms:Decrypt' and other relevant permissions to authorized users and services only.

## Remediation

Manual steps: Redshift Cluster - Manual remediation steps: To enable encryption with Customer Managed Key on your Redshift cluster follow the steps mentioned in below URL: https://docs.aws.amazon.com/redshift/latest/mgmt/changing-cluster-encryption.html
