# AWS EMR cluster is not configured with CSE CMK for data at rest encryption (Amazon S3 with EMRFS)
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000308
FType: AWS EMR cluster is not configured with CSE CMK for data at rest encryption (Amazon S3 with EMRFS)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-configured-with-cse-cmk-for-data-at-rest-encryption-amazon-s3-with-emrfs

## Description

Amazon EMR clusters lacking Customer Side Encryption with Customer Master Keys (CSE CMK) for Amazon S3 data at rest via EMRFS are vulnerable to data breaches. This misconfiguration exposes sensitive data stored in S3 buckets accessed by the EMR cluster. EMRFS, the EMR file system, interacts with S3. Without CSE CMK, data stored in S3 by EMR is encrypted using AWS-managed keys, reducing your control and increasing the risk of unauthorized access if AWS keys are compromised. An attacker gaining access to the S3 bucket could exfiltrate sensitive data processed by the EMR cluster. Data breaches resulting from this misconfiguration can lead to significant financial losses, regulatory penalties, and reputational damage. Employing CSE CMK ensures that only you possess the keys to decrypt your data, maintaining full control and minimizing the impact of a potential compromise. Implement CSE CMK for all Amazon S3 buckets used by your EMR clusters. Regularly audit cluster configurations to verify that CSE CMK is properly configured and in use. Ensure that only authorized personnel have access to the CMKs.

## Remediation

Manual steps: EMR Cluster - Manual remediation steps: Log in to the AWS Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'EMR' dashboard from 'Services' dropdown Go to 'Security configurations', click 'Create' On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration. For encryption At Rest click the checkbox for 'Enable at-rest encryption for EMRFS data in Amazon S3'. From the dropdown 'Default encryption mode' select 'CSE-Custom'. Follow below link for configuration steps. https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-encryption-enable.html Click on 'Create' button On the left menu of EMR dashboard Click 'Clusters' Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu In the Cloning popup, choose 'Yes' and Click 'Clone'. On the Create Cluster page, in the Security Options section, click on 'security configuration' From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster' Once the new cluster is set up, verify it's working and terminate the source cluster to stop incurring charges for it. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted Click on the 'Terminate' button from the top menu. On the 'Terminate clusters' pop-up, click 'Terminate'.
