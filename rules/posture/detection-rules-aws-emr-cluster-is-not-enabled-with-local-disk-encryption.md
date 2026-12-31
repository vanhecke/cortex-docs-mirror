# AWS EMR cluster is not enabled with local disk encryption
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000309
FType: AWS EMR cluster is not enabled with local disk encryption
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-enabled-with-local-disk-encryption

## Description

AWS EMR clusters lacking local disk encryption expose sensitive data stored on instance local disks to unauthorized access. Applications processing data may spill data to disk, creating a risk if the disk is not encrypted. Amazon EMR clusters utilize local disks for temporary data storage during processing. Failure to enable encryption leaves this data vulnerable if an attacker compromises the instance. Data breaches could occur if sensitive information is stored on these unencrypted disks, resulting in significant regulatory and financial repercussions. Unencrypted local disks on EMR clusters risk data exposure, violating data privacy regulations and potentially leading to data theft or manipulation. Encrypting these disks ensures data confidentiality even if an attacker gains access to the instance. This is critical for protecting sensitive data handled by the cluster. Implement local disk encryption on all AWS EMR clusters. Regularly audit cluster configurations to ensure encryption remains enabled. Use strong encryption keys and follow AWS best practices for key management. This ensures data at rest on EMR cluster instances is protected, minimizing the risk of data breaches.

## Remediation

Login to the AWS Console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'EMR' dashboard from 'Services' dropdown. Go to 'Security configurations', click 'Create'. On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration. Under 'Local disk encryption', check the box 'Enable at-rest encryption for local disks'. Select the appropriate Key provider type from the 'Key provider type' dropdown list. Click on 'Create' button. On the left menu of EMR dashboard Click 'Clusters'. Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu. In the Cloning popup, choose 'Yes' and Click 'Clone'. On the Create Cluster page, in the Security Options section, click on 'security configuration'. From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster'. Once the new cluster is set up verify its working and terminate the source cluster. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted. Click on the 'Terminate' button from the top menu. On the 'Terminate clusters' pop-up, click 'Terminate'.
