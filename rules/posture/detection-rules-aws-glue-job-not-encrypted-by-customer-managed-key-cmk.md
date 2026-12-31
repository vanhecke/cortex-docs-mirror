# AWS Glue Job not encrypted by Customer Managed Key (CMK)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_GLUE_JOB
Clouds: AWS
FID: 60000872
FType: AWS Glue Job not encrypted by Customer Managed Key (CMK)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-glue-job-not-encrypted-by-customer-managed-key-cmk

## Description

AWS Glue jobs not encrypted with a Customer Managed Key (CMK) risk data breaches. Unencrypted data processed by these jobs is vulnerable if the default KMS key is compromised. AWS Glue jobs offer encryption options for data stored in locations like Amazon S3. Using the default KMS key instead of a CMK leaves data susceptible to unauthorized access by AWS or anyone with access to the default key. This misconfiguration could lead to data exfiltration or manipulation by malicious actors. The impact of this misconfiguration is the potential exposure of sensitive data processed by the Glue job. Using a CMK provides stronger security and control, ensuring compliance with data protection regulations. It limits the risk of unauthorized data access and maintains data confidentiality. To mitigate this, ensure all AWS Glue jobs utilize a CMK for encryption. Regularly audit Glue job configurations to verify CMK usage and ensure the CMK's enabled status.

## Remediation

To encrypt data processed by AWS Glue jobs, configure encryption settings within the security configuration of the Glue job. Security configurations cannot be edited from the console, so we need to create a new security configuration with the necessary settings and attach it to the existing Glue job. To add a security configuration using the AWS Glue console, Sign in to the AWS Management Console: Go to the AWS Management Console at https://console.aws.amazon.com/. Navigate to the reported resource region by selecting the region from the dropdown in the top right corner. Navigate to AWS Glue: In the "Find Services" search box, type "Glue" and select "AWS Glue" from the search results. To add a security configuration using the AWS Glue console, choose 'Security Configurations' in the navigation pane. Choose 'Add security configuration'. on the Security configuration properties, Enter a unique security configuration name in the name text box. To Enable S3 encryption, select the checkbox under the 'Enable S3 encryption' section. Select the 'SSE-KMS' option in the 'Encryption mode' and choose an AWS KMS CMK key, or choose Enter a key ARN of the CMK and provide the ARN for the key that you are managing according to your business requirements. Click 'Create' to create a security configuration. To add a security configuration to the existing glue job. Sign in to the AWS Management Console: Go to the AWS Management Console at https://console.aws.amazon.com/. Navigate to the reported resource region by selecting the region from the dropdown in the top right corner. Navigate to AWS Glue: In the "Find Services" search box, type "Glue" and select "AWS Glue" from the search results. Choose the ETL jobs in the navigation pane. select the reported job under the Your Jobs section. select the Job details tab. select the newly created security configuration from the dropdown in the 'Security configuration' section under the 'Advance properties' dropdown. Click 'Save'. To enable the KMS CMK key, please refer to the below link. https://docs.aws.amazon.com/kms/latest/developerguide/enabling-keys.html#enabling-keys-console
