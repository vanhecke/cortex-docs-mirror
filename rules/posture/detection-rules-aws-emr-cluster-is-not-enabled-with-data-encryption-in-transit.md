# AWS EMR cluster is not enabled with data encryption in transit
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000311
FType: AWS EMR cluster is not enabled with data encryption in transit
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-enabled-with-data-encryption-in-transit

## Description

AWS EMR clusters lacking in-transit data encryption are susceptible to unauthorized data access during network transit. This misconfiguration exposes sensitive data to eavesdropping and interception attacks. Amazon EMR clusters communicate with various services, including storage systems like S3. Without in-transit encryption, data exchanged between the cluster and these services is transmitted in plain text. Attackers could intercept this data, leading to data breaches and potential regulatory violations. Compromised data could expose sensitive business information, customer data, or intellectual property. The lack of encryption violates data privacy regulations and increases the risk of financial losses and reputational damage. Implementing in-transit encryption is crucial for data protection and regulatory compliance. To mitigate this risk, enforce in-transit encryption for all AWS EMR clusters. Configure the clusters to use TLS/SSL for communication with storage services and other network endpoints. Regularly audit cluster configurations to ensure the encryption settings remain active and correctly applied.

## Remediation

1.Login to the AWS Console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'EMR' dashboard from 'Services' dropdown Go to 'Security configurations', click 'Create'. On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration. Under 'Data in transit encryption', check the box 'Enable in-transit encryption'. From the dropdown of 'TLS certificate provider’ select the appropriate certificate provider type and follow below link to create them. Reference: https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-encryption-enable.html Click on 'Create' button. On the left menu of EMR dashboard Click 'Clusters'. Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu. In the Cloning popup, choose 'Yes' and Click 'Clone'. On the Create Cluster page, in the Security Options section, click on 'security configuration'. From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster'. Once you the new cluster is set up verify its working and terminate the source cluster in order to stop incurring charges for it. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted. Click on the 'Terminate' button from the top menu. On the 'Terminate clusters' pop-up, click 'Terminate'.
