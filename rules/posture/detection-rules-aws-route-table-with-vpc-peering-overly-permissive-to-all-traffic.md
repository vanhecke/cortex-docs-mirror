# AWS route table with VPC peering overly permissive to all traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC_ROUTE_TABLE
Clouds: AWS
FID: 60000305
FType: AWS route table with VPC peering overly permissive to all traffic
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-route-table-with-vpc-peering-overly-permissive-to-all-traffic

## Description

Overly permissive AWS route tables with VPC peering connections allow unauthorized network traffic flow between peered Virtual Private Clouds (VPCs), increasing the attack surface. This misconfiguration exposes resources in one VPC to unauthorized access from the peered VPC, potentially leading to data breaches or lateral movement by attackers. The AWS route table manages network traffic routing within a VPC. VPC peering establishes a connection between two VPCs. A misconfigured route table that allows all traffic ('0.0.0.0/0') between peered VPCs bypasses security controls, enabling attackers to access resources they shouldn't. Compromised instances in one VPC can easily pivot to another, expanding the scope of a breach. The impact of this misconfiguration includes unauthorized access to sensitive data and resources across VPCs. Maintaining selective routing tables limits the blast radius of a security incident by restricting access to only necessary resources. This best practice significantly improves the overall security posture and reduces the risk of lateral movement within the cloud environment. Implement strict access control within route tables. Only allow specific IP addresses or subnets necessary for communication between peered VPCs. Regularly review and audit route tables to identify and remediate overly permissive configurations.

## Remediation

Manual steps: EC2 VPC Route Table - Manual remediation steps: Log in to the AWS Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'VPC' dashboard from 'Services' dropdown From left menu, select 'Route Tables' Click on the alerted route table From top click on 'Action' button From the Action menu dropdown, select 'Edit routes' From the list of destination remove the extra permissive destination by clicking the cross symbol available for that destination Add a destination with 'least access' Click on 'Save Routes'.
