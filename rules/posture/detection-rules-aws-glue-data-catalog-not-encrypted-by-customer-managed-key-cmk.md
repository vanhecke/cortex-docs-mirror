# AWS Glue Data Catalog not encrypted by Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_GLUE_DATA_CATALOG
Clouds: AWS
FID: 60000876
FType: AWS Glue Data Catalog not encrypted by Customer Managed Key (CMK)
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-glue-data-catalog-not-encrypted-by-customer-managed-key-cmk

## Description

AWS Glue Data Catalogs not encrypted with a Customer Managed Key (CMK) present a significant security risk. Data stored within the Data Catalog, including sensitive schema information, remains vulnerable if protected only by the default AWS-managed key. The AWS Glue Data Catalog service provides a metadata repository for managing data assets. Using the default KMS key instead of a CMK leaves the encryption key under AWS's control, limiting organizational control and potentially hindering compliance efforts. An attacker gaining unauthorized access to the default key could decrypt and exfiltrate sensitive metadata. A compromised Data Catalog can lead to data breaches, violating data privacy regulations and impacting business operations. Using a CMK provides granular control over encryption keys, ensuring only authorized personnel can access and manage the encryption process, enhancing data security posture. To mitigate this risk, always encrypt the AWS Glue Data Catalog using a CMK. Regularly audit CMK access policies to ensure least privilege. Rotate CMK keys periodically according to best practices to further minimize the impact of any potential compromise.

## Remediation

Manual steps: AWS Glue Data Catalog - Manual remediation steps: To enable the encryption for Glue data catalog Sign in to the AWS Management Console, Go to the AWS Management Console at https://console.aws.amazon.com/. Navigate to the reported resource region by selecting the region from the dropdown in the top right corner. Navigate to AWS Glue: In the 'Find Services' search box, type 'Glue' and select 'AWS Glue' from the search results. Choose the 'Data Catalog' dropdown in the navigation pane and select 'Catalog settings'. On the 'Data catalog settings' page, select the 'Metadata encryption' check box, and choose an AWS KMS CMK key that you are managing according to your business requirements. Note: When you use a customer managed key to encrypt your Data Catalog, the Data Catalog provides an option to register an IAM role to encrypt and decrypt resources. You need to grant your IAM role permissions that AWS Glue can assume on your behalf. This includes AWS KMS permissions to encrypt and decrypt data. To enable an IAM role that AWS Glue can assume to encrypt and decrypt data on your behalf, select the 'Delegate KMS operations to an IAM role' option. Select an IAM role equipped with the necessary permissions to conduct the required KMS operations for AWS Glue to assume. To Encrypt connection passwords, select 'Encrypt connection passwords', and choose an AWS KMS CMK key that you are managing according to your business requirements. And click 'save'.
