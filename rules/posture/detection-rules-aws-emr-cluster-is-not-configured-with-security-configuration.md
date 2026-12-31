# AWS EMR cluster is not configured with security configuration
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000306
FType: AWS EMR cluster is not configured with security configuration
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-configured-with-security-configuration

## Description

EMR clusters lacking security configurations are vulnerable to data breaches and unauthorized access. This misconfiguration exposes sensitive data stored and processed within the cluster. Amazon EMR security configurations enable crucial security settings like data encryption, Kerberos authentication, and S3 authorization for EMRFS. Failure to utilize these settings leaves the cluster susceptible to attacks, potentially leading to data exfiltration, unauthorized modification, or complete cluster compromise by malicious actors exploiting weak authentication or encryption. The impact of this misconfiguration includes data breaches, loss of sensitive information, and disruption of services. Implementing security configurations is crucial to ensure data confidentiality, integrity, and availability. It mitigates risks associated with unauthorized access and data manipulation. To remediate, enforce the use of security configurations when creating or updating EMR clusters. Regularly audit existing clusters to ensure they are correctly configured and updated with the latest security settings. Implement monitoring to detect any deviations from the established security baseline.

## Remediation

Manual steps: EMR Cluster - Manual remediation steps: Log in to the AWS Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'EMR' dashboard from 'Services' dropdown Go to 'Security configurations', click 'Create' On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration Follow below link to configure a security configuration https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-create-security-configuration.html Click on 'Create' button On the left menu of EMR dashboard Click 'Clusters' Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu. In the Cloning popup, choose 'Yes' and Click 'Clone' On the Create Cluster page, in the Security Options section, click on 'security configuration' From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster'. Once the new cluster is set up, verify it's working and terminate the source cluster to stop incurring charges for it On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted Click on the 'Terminate' button from the top menu On the 'Terminate clusters' pop-up, click 'Terminate'
