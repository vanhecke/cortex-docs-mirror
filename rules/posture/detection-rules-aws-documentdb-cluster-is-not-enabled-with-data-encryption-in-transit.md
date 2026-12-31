# AWS DocumentDB Cluster is not enabled with data encryption in transit
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DOCUMENT_DB_DATABASE_CLUSTER
Clouds: AWS
FID: 60000686
FType: AWS DocumentDB Cluster is not enabled with data encryption in transit
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-documentdb-cluster-is-not-enabled-with-data-encryption-in-transit

## Description

Amazon DocumentDB clusters lacking encryption in transit are vulnerable to data breaches during network transmission. Data traversing the network between clients and the DocumentDB cluster is exposed to eavesdropping and unauthorized access if encryption is not enabled. The DocumentDB cluster's security relies on the Cluster Parameter Group settings. Disabling encryption in transit leaves sensitive data vulnerable to interception by malicious actors throughout its journey across the network. Attackers can easily capture unencrypted data, potentially leading to data exfiltration and severe security compromises. A misconfiguration of this nature exposes sensitive data to unauthorized access, resulting in data breaches, regulatory non-compliance, and reputational damage. Implementing encryption in transit ensures data confidentiality and integrity, protecting against unauthorized access and maintaining compliance with data protection regulations. To mitigate this risk, enable encryption in transit for all Amazon DocumentDB clusters. Configure the Cluster Parameter Group to enforce encryption. Regularly review and update cluster configurations to maintain the highest security standards. This proactive approach minimizes the risk of data breaches and ensures data remains protected during transit.

## Remediation

Manual steps: Amazon DocumentDB Database Cluster - Manual remediation steps: To modify the Parameter group Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to Amazon DocumentDB Dashboard Click on the 'Parameter groups' (Left panel) Select the db cluster parameter group which is associated with the DocumentDB cluster on which the alert is generated Select the "tls" parameter Click on "Edit" button Set value to "enabled" Click on "Modify cluster parameter" button To restart the Document DB cluster Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to Amazon DocumentDB Dashboard Click on the 'Clusters' (Left panel) Select the db cluster parameter group which is associated with the DocumentDB cluster on which the alert is generated, and choose the button to the left of its name. Choose "Actions", and then "Reboot". Click on "Reboot" button.
