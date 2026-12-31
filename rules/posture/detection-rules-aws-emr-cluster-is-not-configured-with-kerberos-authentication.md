# AWS EMR cluster is not configured with Kerberos Authentication
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000312
FType: AWS EMR cluster is not configured with Kerberos Authentication
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-configured-with-kerberos-authentication

## Description

EMR clusters lacking Kerberos authentication are susceptible to unauthorized access and data breaches. These clusters handle sensitive data during processing, and without Kerberos, communication between cluster components is vulnerable to eavesdropping and manipulation. This lack of strong authentication allows attackers to intercept credentials or impersonate users, potentially leading to data exfiltration or malicious code execution. Amazon EMR offers Kerberos authentication as a security best practice for enhanced cluster security. Disabling this feature exposes the cluster to various attacks, including man-in-the-middle attacks where attackers intercept and modify communication between nodes. Compromised nodes can lead to data breaches and unauthorized access to sensitive information processed by the cluster. The impact of this misconfiguration is significant, potentially resulting in data breaches, unauthorized access to sensitive data, and service disruption. Implementing Kerberos authentication ensures strong authentication, preventing unauthorized access and protecting sensitive data during processing. Data breaches can lead to regulatory fines and reputational damage. To mitigate this, always enable Kerberos authentication during EMR cluster creation. Regularly audit existing clusters to ensure Kerberos is enabled. Employ strong password policies and regularly rotate credentials to further enhance security. Implement robust logging and monitoring to detect and respond to any suspicious activity.

## Remediation

Log in to the AWS Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'EMR' dashboard from 'Services' dropdown Go to 'Security configurations', click 'Create' On the Create security configuration window, In 'Name' box, provide a name for the new EMR security configuration Under the section 'Enable Kerberos authentication' select the check box Follow below link for configuration steps, https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-kerberos.html Click on 'Create' button On the left menu of EMR dashboard Click 'Clusters' Select the EMR cluster for which the alert has been generated and click on the 'Clone' button from the top menu In the Cloning popup, choose 'Yes' and Click 'Clone' On the Create Cluster page, in the Security Options section, click on 'security configuration'. From the 'Security configuration' drop down select the name of the security configuration created at step 4 to step 8, click 'Create Cluster' Once you the new cluster is set up verify its working and terminate the source cluster in order to stop incurring charges for it. On the left menu of EMR dashboard Click 'Clusters', from the list of clusters select the source cluster which is alerted Click on the 'Terminate' button from the top menu On the 'Terminate clusters' pop-up, click 'Terminate'.
