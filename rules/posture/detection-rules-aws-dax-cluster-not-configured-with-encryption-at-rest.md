# AWS DAX cluster not configured with encryption at rest
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DAX_CLUSTER
Clouds: AWS
FID: 60000608
FType: AWS DAX cluster not configured with encryption at rest
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dax-cluster-not-configured-with-encryption-at-rest

## Description

AWS DynamoDB Accelerator (DAX) clusters lacking encryption at rest are vulnerable to data breaches. Unauthorized access to the underlying storage could expose sensitive data if encryption is not enabled. DAX clusters store data persistently. Disabling encryption at rest leaves this data susceptible to theft or unauthorized modification should physical or logical access to the storage be compromised. Attackers could gain access to sensitive information, leading to data breaches and regulatory violations. A misconfiguration of this nature could result in significant data loss and reputational damage. The confidentiality, integrity, and availability of sensitive data are severely impacted without encryption at rest. Implementing encryption ensures data remains protected even if the storage is compromised. To mitigate this risk, enable encryption at rest for all DAX clusters. Regularly review and audit DAX cluster configurations to ensure encryption remains active. Employ strong key management practices to protect encryption keys.

## Remediation

Manual steps: Amazon DAX Cluster - Manual remediation steps: To enable DAX encryption at rest while creating the new DynamoDB cluster, perform the following actions: Sign in to the AWS Management Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to 'DynamoDB' service under the 'Database' section in 'Services' menu In the navigation pane on the left side of the console, under 'DAX', choose 'Clusters' Choose 'Create cluster' For Cluster name , and other configurations set according to your reported DAX cluster On the 'Configure security' panel, In 'Encryption' section, select the checkbox 'Turn on encryption at rest' and Click 'Next' On the 'Verify advanced settings' set according your reported DAX cluster and click 'Next' On the 'Review and create' click 'Create cluster' Once the new cluster is created, change the cluster endpoint within your DynamoDB application to reference the new resource. To delete the existing DAX cluster where encryption not enabled Sign in to the AWS Management Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to 'DynamoDB' service under the 'Database' section in 'Services' menu In the navigation pane on the left side of the console, under 'DAX', choose Clusters Select the DAX cluster that is reported and required to remove Click 'Delete' to delete the cluster
