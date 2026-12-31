# AWS VPC allows unauthorized peering
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC_PEERING_CONNECTION
Clouds: AWS
FID: 60000214
FType: AWS VPC allows unauthorized peering
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-vpc-allows-unauthorized-peering

## Description

Unauthorized VPC peering connections expose an organization's AWS resources to potential attacks. This misconfiguration allows communication between VPCs from different accounts without proper authorization, bypassing security controls and potentially leading to data breaches or lateral movement within the cloud environment. AWS VPC peering establishes a connection between two Virtual Private Clouds (VPCs). When peering is enabled between VPCs belonging to different AWS accounts without sufficient security controls, it creates a direct path for unauthorized access to resources in the peered VPCs. Attackers could exploit this to gain access to sensitive data or compromise critical systems. The impact of this misconfiguration is significant. Compromised resources could lead to data exfiltration, service disruption, or complete system takeover. Following best practices ensures that all VPC peering connections are explicitly authorized and monitored, minimizing the risk of unauthorized access. To mitigate this risk, enforce strict controls on VPC peering requests. Only allow peering between VPCs within the same AWS account or those explicitly approved and carefully vetted. Regularly review existing peering connections and remove any that are no longer necessary. Implement robust monitoring and alerting to detect unauthorized peering attempts promptly.

## Remediation

Manual steps: EC2 VPC Peering Connection - Manual remediation steps: Sign in to the AWS Console Go to AWS VPC console at https://console.aws.amazon.com/vpc/ In the left navigation panel, select Peering Connection Choose the reported Peering Connection Click on Actions and select 'Delete VPC Peering Connection' click on Yes, Delete
