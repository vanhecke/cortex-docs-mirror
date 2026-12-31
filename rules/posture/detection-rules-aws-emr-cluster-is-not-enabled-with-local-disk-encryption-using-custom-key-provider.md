# AWS EMR cluster is not enabled with local disk encryption using Custom key provider
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000313
FType: AWS EMR cluster is not enabled with local disk encryption using Custom key provider
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-enabled-with-local-disk-encryption-using-custom-key-provider

## Description

AWS EMR clusters lacking local disk encryption using a custom key provider represent a significant security risk. Applications processing sensitive data on these clusters could leave that data vulnerable if it's written to the local disk. Amazon EMR clusters utilize local disks for temporary data storage during processing. Without encryption using a custom key provider, sensitive data at rest on these disks is susceptible to unauthorized access if a node is compromised. This could lead to data breaches and regulatory non-compliance. A misconfiguration exposing unencrypted data on EMR cluster local disks could result in data theft, regulatory fines, and reputational damage. Encrypting data at rest using a custom key provider ensures that even if a node is compromised, the data remains confidential and integrity is maintained. Implement local disk encryption on all AWS EMR clusters using a custom key provider. Regularly review and audit cluster configurations to ensure encryption remains enabled. Employ strong key management practices to protect the custom keys.

## Remediation

Login to the AWS Console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'EMR' dashboard from 'Services' dropdown. Go to 'Security configurations', click 'Create'. On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration. Under 'Local disk encryption', check the box 'Enable at-rest encryption for local disks'. Select 'Custom' Key provider type from the 'Key provider type' dropdown list. Follow the below link for creating the custom key, https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-data-encryption-options.html Click on 'Create' button. On the left menu of EMR dashboard Click 'Clusters'. Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu. In the Cloning popup, choose 'Yes' and Click 'Clone'. On the Create Cluster page, in the Security Options section, click on 'security configuration'. From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster'. Once the new cluster is set up verify its working and terminate the source cluster. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted. Click on the 'Terminate' button from the top menu. On the 'Terminate clusters' pop-up, click 'Terminate'.
