# AWS MSK cluster public access is enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_MSK_CLUSTER
Clouds: AWS
FID: 60001486
FType: AWS MSK cluster public access is enabled
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-msk-cluster-public-access-is-enabled

## Description

Publicly accessible Amazon Managed Streaming for Kafka (MSK) clusters risk unauthorized data access. Amazon MSK clusters offer a setting to enable public access to their brokers. Enabling this exposes the cluster to public, potentially leading to data breaches, unauthorized modifications, or denial-of-service attacks. Attackers could leverage this misconfiguration to exfiltrate sensitive data or disrupt operations. The impact of this misconfiguration is significant, exposing sensitive data stored within the MSK cluster to unauthorized access and potential compromise. Maintaining private network access ensures only authorized systems can connect, protecting data confidentiality and integrity. To mitigate this, disable public access for all MSK clusters. Restrict access to authorized IP addresses or VPCs only, using security groups and network ACLs to control inbound and outbound traffic.

## Remediation

Manual steps: Amazon MSK Cluster - This remediation plan addresses the security issue where an Amazon Managed Streaming for Apache Kafka (Amazon MSK) cluster is configured with public access enabled. This configuration exposes the cluster's brokers to the public internet, increasing the risk of unauthorized access and data breaches. Disabling public access restricts access to the cluster to authorized users and networks, enhancing security and compliance: Access the Amazon MSK Console: Sign in to the AWS Management Console and navigate to the Amazon MSK console at https://console.aws.amazon.com/msk/home. Locate the Cluster: In the navigation panel, select 'Clusters' under the 'MSK Clusters' section. Click on the specific cluster that requires remediation. Access Cluster Properties: Choose the 'Properties' tab to view the cluster's configuration details. Edit Network Settings: In the 'Network settings' section, click on the 'Edit' dropdown menu. Disable Public Access: Select 'Edit public access' from the dropdown. In the 'Edit public access' dialog, uncheck the 'Public access' checkbox to disable public access to the cluster. Save Changes: Click 'Save changes' to apply the modifications and disable public access for the Amazon MSK cluster. Note: Carefully review and test the changes before implementing them in a production environment. Disabling public access may impact applications or services that rely on public access to the cluster. Ensure that any necessary adjustments are made to maintain application functionality. Terraform code: Amazon MSK Cluster - This Terraform code snippet modifies the existing 'aws_msk_cluster' resource to disable public access for the MSK cluster. It sets the 'type' attribute of the 'public_access' block within the 'connectivity_info' block to 'DISABLED', preventing the cluster from being accessible from the public internet: # Disable public access for the MSK cluster resource "aws_msk_cluster" "example" { # ... other configurations ... broker_node_group_info { # ... other configurations ... connectivity_info { public_access { type = "DISABLED" } } } }
