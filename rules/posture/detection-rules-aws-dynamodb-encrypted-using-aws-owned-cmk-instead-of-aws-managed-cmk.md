# AWS DynamoDB encrypted using AWS owned CMK instead of AWS managed CMK
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DYNAMODB_TABLE
Clouds: AWS
FID: 60000259
FType: AWS DynamoDB encrypted using AWS owned CMK instead of AWS managed CMK
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dynamodb-encrypted-using-aws-owned-cmk-instead-of-aws-managed-cmk

## Description

AWS DynamoDB tables encrypted with AWS-owned CMKs are misconfigured. Using AWS-owned CMKs instead of customer-managed CMKs (KMS) presents a significant security risk. DynamoDB encryption uses Customer Master Keys (CMKs) for data protection. AWS-owned CMKs, while seemingly simpler, lack the granular control and auditability of customer-managed keys. Attackers could exploit this lack of control to potentially gain unauthorized access to sensitive data stored in the DynamoDB tables. This misconfiguration hinders the ability to monitor and manage encryption keys effectively. The impact of this misconfiguration is a loss of visibility and control over encryption keys. It reduces the ability to effectively manage key rotation, access policies, and auditing, increasing the risk of data breaches and regulatory non-compliance. Using customer-managed CMKs allows for better management and auditing of the encryption process, improving the overall security posture. To mitigate this risk, enforce the use of customer-managed CMKs for DynamoDB encryption. Regularly rotate these keys and implement strong access control policies. Monitor key usage and audit logs to detect and respond to any unauthorized activity. This proactive approach enhances security and strengthens the protection of sensitive data stored within DynamoDB.

## Remediation

Manual steps: Amazon DynamoDB Table - Manual remediation steps: Sign in to AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'DynamoDB' dashboard Select the reported table from the list of DynamoDB tables In 'Overview' tab, go to 'Table Details' section Click on the 'Manage Encryption' link available for 'Encryption Type' On 'Manage Encryption' pop up window, Select 'KMS' as the encryption type.
