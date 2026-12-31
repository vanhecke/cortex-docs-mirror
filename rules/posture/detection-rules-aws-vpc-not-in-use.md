# AWS VPC not in use
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC
Clouds: AWS
FID: 60000228
FType: AWS VPC not in use
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-vpc-not-in-use

## Description

Unused Amazon Virtual Private Clouds (VPCs) represent a security misconfiguration. These idle VPCs consume resources and potentially expose your organization to unnecessary risk. Amazon VPCs, even when inactive, maintain network configurations. Failure to manage unused VPCs increases the attack surface, allowing potential unauthorized access or lateral movement within your AWS environment. Untrusted IPs could potentially scan for and exploit any misconfigurations within these unused VPCs. The impact of this misconfiguration includes wasted cloud resources and increased risk of compromise. Maintaining numerous unused VPCs hinders efficient resource management and increases the likelihood of successful attacks targeting improperly configured or forgotten resources. Proper VPC management improves security posture and reduces operational costs. To mitigate this, regularly review your VPC inventory. Delete any VPCs that are not actively used and do not contain essential resources.

## Remediation

Manual steps: EC2 VPC - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to VPC Dashboard Click on 'Your VPCs' and Choose the reported VPC If you want use reported VPC, Associate subnets to VPC or If you want to delete VPC, Click on 'Actions' and Choose 'Delete VPC' from the dropdown
