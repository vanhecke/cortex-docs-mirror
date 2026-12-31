# AWS EMR cluster is not enabled with data encryption at rest
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000310
FType: AWS EMR cluster is not enabled with data encryption at rest
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-enabled-with-data-encryption-at-rest

## Description

AWS EMR clusters lacking data encryption at rest are vulnerable to unauthorized data access. This misconfiguration exposes sensitive data stored on the cluster and its associated storage to potential attackers. Amazon EMR clusters store data, including potentially sensitive information, on underlying storage services like Amazon S3. Without data encryption at rest enabled, this data is accessible to anyone with access to the storage, including malicious actors who may exploit a misconfiguration or compromised credentials. This lack of encryption significantly increases the risk of data breaches and non-compliance with data protection regulations. A successful attack could lead to data exfiltration, unauthorized modification, or deletion of sensitive information, resulting in significant financial losses, reputational damage, and legal liabilities. Enabling encryption at rest is crucial for protecting data confidentiality and integrity, minimizing the impact of potential security breaches. Implement data encryption at rest for all AWS EMR clusters. Configure encryption using either server-side encryption with AWS KMS-managed keys or customer-managed keys for stronger control. Regularly audit EMR cluster configurations to ensure encryption remains enabled and properly configured. Consider using CloudTrail to monitor changes to EMR cluster settings and detect unauthorized modifications.

## Remediation

Login to the AWS Console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'EMR' dashboard from 'Services' dropdown. Go to 'Security configurations', click 'Create'. On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration. For encryption At Rest select the required encryption type ('S3 encryption'/'Local disk encryption'/both) and follow below link for enabling the same. https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-encryption-enable.html Click on 'Create' button. On the left menu of EMR dashboard Click 'Clusters'. Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu. In the Cloning popup, choose 'Yes' and Click 'Clone'. On the Create Cluster page, in the Security Options section, click on 'security configuration'. From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster'. Once you the new cluster is set up verify its working and terminate the source cluster in order to stop incurring charges for it. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted. Click on the 'Terminate' button from the top menu. On the 'Terminate clusters' pop-up, click 'Terminate'.
