# AWS MSK cluster encryption in transit is not enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_MSK_CLUSTER
Clouds: AWS
FID: 60000610
FType: AWS MSK cluster encryption in transit is not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-msk-cluster-encryption-in-transit-is-not-enabled

## Description

AWS Managed Streaming for Kafka (MSK) clusters lacking in-transit encryption are vulnerable to data breaches. Data transmitted between brokers is exposed to interception and unauthorized access without encryption. The AWS MSK service allows enabling in-transit encryption for enhanced data security. Disabling this setting exposes sensitive data during transfer between brokers, making it susceptible to eavesdropping and unauthorized access by malicious actors. Attackers could intercept sensitive data, potentially leading to data breaches, regulatory fines, and reputational damage. The impact of this misconfiguration is the exposure of sensitive data transmitted within the MSK cluster. Maintaining data confidentiality and integrity is crucial; enabling in-transit encryption protects against unauthorized access and ensures compliance with data protection regulations. Strong encryption is a fundamental security best practice for protecting data in transit. To mitigate this risk, ensure that in-transit encryption is enabled for all AWS MSK clusters. Regularly audit cluster configurations to verify that this setting remains enabled.

## Remediation

Manual steps: Amazon MSK Cluster - Manual remediation steps: To enable in-transit encryption both within the cluster and client broker communication has to be configured with TLS. To enable TLS encryption for client-broker communication, follow the below steps: Sign in to the AWS Management Console and open the Amazon MSK console at https://console.aws.amazon.com/msk/. On the navigation menu, choose 'Clusters', and select the MSK cluster for which you want to enable or edit in-transit encryption. Under the 'Actions' dropdown, select 'Edit security settings'. Under 'Encryption', please uncheck the 'Plaintext' option and make sure the 'TLS encryption' option is selected for 'Between clients and brokers' encryption configuration. Click on 'Update' to save changes. Enabling TLS encryption for within-cluster communication involves creating a new cluster. To create a new cluster, please follow the below steps: Sign in to the AWS Management Console and open the Amazon MSK console at https://console.aws.amazon.com/msk/. On the navigation menu, choose 'Clusters', then select 'Create cluster'. Under the 'Create Cluster' page, please configure the cluster as per the requirements. At Step 3, under 'Encryption', select 'TLS encryption' for the 'Between clients and brokers' checkbox. Select 'TLS encryption' for the 'Within the cluster' checkbox. After providing the required configuration in the remaining steps, Under step 5, click on 'Create cluster'.
