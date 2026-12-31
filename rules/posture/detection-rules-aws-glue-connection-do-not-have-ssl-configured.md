# AWS Glue connection do not have SSL configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_GLUE_CONNECTION
Clouds: AWS
FID: 60000519
FType: AWS Glue connection do not have SSL configured
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-glue-connection-do-not-have-ssl-configured

## Description

AWS Glue connections lacking SSL encryption expose sensitive data during transmission. Unencrypted communication allows attackers to intercept credentials and data, compromising data integrity and confidentiality. AWS Glue uses connections to access various data sources. Disabling SSL removes the encryption layer protecting data transmitted between the Glue job and the data source. This misconfiguration creates a significant vulnerability to man-in-the-middle attacks, enabling attackers to eavesdrop on, modify, or inject malicious data into the communication stream. The impact of this misconfiguration includes data breaches, unauthorized access, and potential regulatory non-compliance. Enforcing SSL encryption is crucial for protecting sensitive data in transit and maintaining the confidentiality and integrity of data accessed by Glue jobs. To mitigate this risk, ensure all AWS Glue connections utilize SSL encryption. Verify 'SSL' is enabled for each connection, and where possible, enforce hostname verification to prevent certificate-based attacks. Regularly review and update the SSL configurations for all Glue connections.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Navigate to AWS Glue service Click on 'Connections', Click on the reported Connection Click on 'Edit' On the 'Edit connection' page, Select 'Require SSL connection' Click on 'Next' Click on 'Finish'
