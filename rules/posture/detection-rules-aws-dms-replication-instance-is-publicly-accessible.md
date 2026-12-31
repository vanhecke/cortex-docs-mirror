# AWS DMS replication instance is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_DMS_REPLICATION_INSTANCE
Clouds: AWS
FID: 60000611
FType: AWS DMS replication instance is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dms-replication-instance-is-publicly-accessible

## Description

Publicly accessible AWS Database Migration Service (DMS) replication instances pose a significant security risk. These instances, responsible for data transfer between databases, become vulnerable to unauthorized access when exposed to the public internet. AWS DMS replication instances require network configurations to manage inbound and outbound connections. Enabling public accessibility bypasses intended security controls, leaving the instance open to attacks from untrusted IPs. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive data during migration processes, leading to data breaches or service disruption. The impact of this misconfiguration includes data exfiltration, unauthorized database modifications, and potential service disruptions. Maintaining a private network configuration for DMS replication instances significantly reduces the attack surface, protecting sensitive data during migration. Restricting access to only trusted IP addresses is crucial for data security. To mitigate this risk, ensure all DMS replication instances utilize a private subnet within a Virtual Private Cloud (VPC). Configure security groups to allow only necessary inbound and outbound traffic from trusted sources. Regularly review security group rules and network configurations to maintain a strong security posture and prevent unauthorized access.

## Remediation

Manual steps: AWS DMS Replication Instance - Manual remediation steps: Public accessibility can be disabled only at the time of creation, please follow the below steps to create a new DMS replication instance: Sign in to the AWS Management Console and navigate to the AWS DMS console. In the navigation pane, choose 'Replication instances' and then click the 'Create replication instance' button. Under the 'Connectivity and security' section, Leave the 'Publicly accessible' option unchecked to ensure that the replication instance does not have public IP addresses or DNS names. Configure other settings based on your requirements. Click the 'Create replication instance' button to create the replication instance. To delete the reported AWS DMS replication instance, Please follow the below steps: Sign in to the AWS Management Console and navigate to the AWS DMS console. In the navigation pane, choose 'Replication instances' to see a list of your existing replication instances. Select the replication instance that you want to delete from the list. After selecting the replication instance, choose 'Actions' and then 'Delete' from the menu. A confirmation dialog box will appear. Review the details and confirm that you want to delete the replication instance by selecting the 'Delete' button.
