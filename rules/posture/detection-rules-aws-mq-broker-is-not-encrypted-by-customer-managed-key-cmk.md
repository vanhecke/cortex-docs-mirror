# AWS MQ Broker is not encrypted by Customer Managed Key (CMK)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_MQ_BROKER
Clouds: AWS
FID: 60000734
FType: AWS MQ Broker is not encrypted by Customer Managed Key (CMK)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-mq-broker-is-not-encrypted-by-customer-managed-key-cmk

## Description

AWS MQ Brokers lacking encryption with a Customer Managed Key (CMK) pose a significant security risk. Sensitive data within broker messages could be exposed if only the default AWS-managed key is used. AWS MQ offers encryption using either an AWS-managed key or a customer-managed key (CMK). Using the default AWS-managed key provides basic encryption, but lacks the granular control and compliance advantages of a CMK. Without a CMK, unauthorized access to the AWS-managed key could lead to data breaches, impacting confidentiality and regulatory compliance. A misconfiguration allowing only AWS-managed key encryption for an AWS MQ broker increases the risk of data exposure and unauthorized access to sensitive information. Employing a CMK provides stronger control over encryption keys, aligning with best practices for data protection and fulfilling compliance mandates. To mitigate this risk, enforce the use of CMK for all AWS MQ Brokers. Regularly audit broker configurations to ensure compliance. Implement monitoring and alerting to detect and promptly address any instances where a CMK is not utilized.

## Remediation

AWS MQ Broker encryption option can be done only at the creation of MQ broker. You cannot change the encryption options once it has been created. To resolve this alert create a new MQ broker configuring encryption with CMK key, migrate all data to newly created MQ broker and then delete the reported MQ broker. To create a new AWS MQ broker encryption with CMK key, Log in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to the AWS MQ broker Dashboard Click on 'Create brokers' Select the broker engine type, deployment mode as per your business requirement Under 'Configure settings', In Additional settings section choose Encryption option choose 'Customer managed CMKs are created and managed by you in AWS Key Management Service (KMS).' based on your business requirement. Review and Create the MQ broker. To delete reported MQ broker, refer following URL: For ActiveMQ Broker: https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/getting-started-activemq.html#delete-broker For RabbitMQ Broker: https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/getting-started-rabbitmq.html#rabbitmq-delete-broker
