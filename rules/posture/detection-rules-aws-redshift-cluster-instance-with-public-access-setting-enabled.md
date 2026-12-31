# AWS Redshift cluster instance with public access setting enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: REDSHIFT_CLUSTER
Clouds: AWS
FID: 60000659
FType: AWS Redshift cluster instance with public access setting enabled
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-redshift-cluster-instance-with-public-access-setting-enabled

## Description

Publicly accessible AWS Redshift clusters pose a significant security risk, enabling unauthorized access to sensitive data. This misconfiguration exposes the cluster to potential data breaches and malicious activities. AWS Redshift clusters, by default, should not be publicly accessible. Enabling public access exposes the cluster to the internet, bypassing network security controls and allowing any entity to potentially connect and access sensitive data stored within. Attackers could exploit this misconfiguration to exfiltrate data, perform unauthorized queries, or even compromise the entire cluster. The impact of this misconfiguration could be severe, ranging from data breaches and financial losses to reputational damage and regulatory fines. Maintaining a private network configuration for Redshift clusters is crucial for data protection and integrity. Restricting access ensures only authorized users and applications can connect to the cluster, minimizing the risk of unauthorized access. To mitigate this risk, ensure that AWS Redshift clusters are not publicly accessible. Implement network security controls such as security groups and network ACLs to restrict access to only trusted IP addresses or ranges. Regularly review and update these security settings to maintain optimal protection.

## Remediation

Manual steps: Redshift Cluster - This remediation plan addresses the security issue of an AWS Redshift cluster with public access enabled. Public access allows connections from any IP address, increasing the risk of unauthorized access and data breaches. Disabling public access restricts connections to only authorized sources, enhancing security: Access the AWS Console: Log in to your AWS account and navigate to the AWS console. Select the Region: From the region drop-down menu in the top right corner, choose the region where the affected Redshift cluster is located. Navigate to Redshift: In the AWS console, locate and select the 'Redshift' service. Identify the Cluster: On the Redshift dashboard, click on 'Clusters' in the left navigation pane. From the list of clusters, click on the name of the cluster for which you want to disable public access. Modify Public Access: In the top menu options, click on 'Actions' and select 'Modify publicly accessible setting'. Disable Public Access: Uncheck the box labeled 'Turn on Publicly accessible' in the 'Publicly accessible' section. Save Changes: Click on the 'Save Changes' button to apply the modifications. Note: Carefully review and test the changes before implementing them in a production environment. Disabling public access may impact applications or services that rely on public access to the Redshift cluster. Ensure that any necessary adjustments are made to maintain functionality. CLI code: Redshift Cluster - This command modifies the Redshift cluster identified by ${entity} to disable public access, enhancing security by preventing unauthorized connections: aws redshift modify-cluster --cluster-identifier ${entity} --no-publicly-accessible --region ${entity} Terraform code: Redshift Cluster - This Terraform code snippet modifies the existing Redshift cluster resource to disable public access. It sets the 'publicly_accessible' attribute to 'false', preventing unauthorized access from the public internet: # Modify the existing Redshift cluster to disable public access resource "aws_redshift_cluster" "example" { # ... other configuration ... publicly_accessible = false }
