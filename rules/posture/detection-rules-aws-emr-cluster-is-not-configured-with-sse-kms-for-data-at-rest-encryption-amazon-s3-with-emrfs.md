# AWS EMR cluster is not configured with SSE KMS for data at rest encryption (Amazon S3 with EMRFS)
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000307
FType: AWS EMR cluster is not configured with SSE KMS for data at rest encryption (Amazon S3 with EMRFS)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-configured-with-sse-kms-for-data-at-rest-encryption-amazon-s3-with-emrfs

## Description

Amazon EMR clusters lacking Server-Side Encryption (SSE-KMS) for Amazon S3 data at rest via EMRFS are susceptible to data breaches. This misconfiguration leaves sensitive data stored in S3 buckets accessible to unauthorized individuals or malicious actors if the cluster is compromised. EMRFS, the default file system for EMR, interacts directly with S3. Without SSE-KMS enabled, data stored by the EMR cluster in S3 remains unencrypted. A successful attack against the EMR cluster or an S3 bucket compromise could expose this sensitive data, leading to data leaks, regulatory violations, and reputational damage. Data exposure resulting from this misconfiguration could lead to significant financial and legal consequences. Implementing SSE-KMS ensures data confidentiality even if the underlying infrastructure is compromised, limiting the impact of a breach. This is crucial for maintaining compliance with data privacy regulations and protecting sensitive business information. To mitigate this risk, ensure all new and existing EMR clusters are configured with SSE-KMS for data at rest encryption in their associated S3 buckets via EMRFS. Regularly audit cluster configurations to verify that this setting is properly applied and functioning correctly. Implement monitoring to detect any changes to the encryption settings.

## Remediation

Log in to the AWS Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'EMR' dashboard from 'Services' dropdown Go to 'Security configurations', click 'Create' On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration For encryption At Rest click the checkbox for 'Enable at-rest encryption for EMRFS data in Amazon S3' From the dropdown 'Default encryption mode' select 'SSE-KMS'. Follow below link for configuration steps. https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-encryption-enable.html Click on 'Create' button. On the left menu of EMR dashboard Click 'Clusters'. Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu. In the Cloning popup, choose 'Yes' and Click 'Clone'. On the Create Cluster page, in the Security Options section, click on 'security configuration'. From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster' Once you the new cluster is set up verify its working and terminate the source cluster in order to stop incurring charges for it. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted Click on the 'Terminate' button from the top menu On the 'Terminate clusters' pop-up, click 'Terminate'.
