# AWS RDS instance not in private subnet
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000236
FType: AWS RDS instance not in private subnet
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-instance-not-in-private-subnet

## Description

AWS Relational Database Service (RDS) instances deployed in public subnets are exposed to unauthorized access from the internet. This exposes sensitive data to potential attacks and breaches. AWS RDS instances should reside within private subnets to restrict direct internet access. Publicly accessible RDS instances are vulnerable to unauthorized connections and data exfiltration. Attackers could exploit this misconfiguration to gain access to sensitive database information without traversing any security controls. The impact of this misconfiguration includes data breaches, unauthorized data modification, and potential service disruption. Maintaining RDS instances in private subnets ensures a stronger security posture by limiting direct internet exposure and requiring connections to traverse network security controls, such as firewalls and network access control lists. To mitigate this risk, ensure all AWS RDS instances are deployed within private subnets. Implement appropriate network security controls, such as security groups and network ACLs, to further restrict access to only authorized users and systems. Regularly review and update security configurations to maintain a secure environment.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: To resolve this alert, you should redeploy RDS into a private RDS Subnet group. Note: You can not move an existing RDS instance from one subnet to another. Create a RDS Subnet group: A DB subnet group is a collection of subnets (typically private) that you create for a VPC and that you then designate for your DB instances. Open the Amazon RDS console In the navigation pane, choose 'Subnet groups' Choose 'Create DB Subnet Group' Type the 'Name' of your DB subnet group Add a 'Description' for your DB subnet group Choose your 'VPC' Choose 'Availability Zones' In the Add subnets section, add your Private subnets related to this VPC Choose Create When creating your RDS DB, under Configure advanced settings, choose the Subnet group created above.
