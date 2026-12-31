# AWS Database Migration Service endpoint do not have SSL configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_DMS_ENDPOINT
Clouds: AWS
FID: 60000439
FType: AWS Database Migration Service endpoint do not have SSL configured
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-database-migration-service-endpoint-do-not-have-ssl-configured

## Description

AWS Database Migration Service (DMS) endpoints lacking SSL encryption are susceptible to man-in-the-middle attacks, exposing sensitive data during migration. Connections between source and target endpoints remain unencrypted, allowing unauthorized interception and modification of data in transit. The AWS DMS service allows configuring SSL encryption for both source and target endpoints. Failure to enable SSL introduces significant security risks. Without encryption, attackers can easily eavesdrop on database traffic, potentially stealing credentials, data, or injecting malicious code. This compromises data integrity and confidentiality during the migration process. A successful attack could result in data breaches, unauthorized access to sensitive information, and regulatory non-compliance. Enabling SSL encryption is crucial for protecting data in transit, ensuring confidentiality, and mitigating the risk of data breaches. It provides a secure channel by encrypting all communication between the DMS endpoint and the source/target databases. To mitigate this misconfiguration, enforce SSL encryption for all AWS DMS endpoints. Configure the DMS endpoint to require SSL connections for both the source and target databases. Regularly audit DMS endpoints to ensure SSL remains enabled and functioning correctly. Refer to AWS documentation for detailed instructions on configuring SSL for specific database types. For more details: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.html#CHAP_Security.SSL

## Remediation

Manual steps: AWS DMS Endpoint - Manual remediation steps: Log in to the AWS Console Navigate to the AWS DMS dashboard In the navigation pane, choose 'Endpoints' Select the reported DMS endpoint Under 'Actions', choose 'Modify' In the 'Endpoint configuration' section, select the 'Secure Socket Layer (SSL) mode' from the dropdown list select suitable SSL mode according to your requirement other than 'none'. Click on 'Save' NOTE: Before modifying the SSL setting, you should be configured with the proper certificate you want to use for SSL connection under the DMS 'Certificate' service.
