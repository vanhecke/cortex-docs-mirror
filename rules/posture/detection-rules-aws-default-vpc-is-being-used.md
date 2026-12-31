# AWS Default VPC is being used
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC
Clouds: AWS
FID: 60000854
FType: AWS Default VPC is being used
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-default-vpc-is-being-used

## Description

Default VPC usage presents a significant security risk due to inherent limitations in customization and potential misconfigurations within the default security group and network access control list. These limitations can expose resources to unauthorized access and compromise overall security posture. The AWS default VPC, created automatically upon account creation, offers limited control over network settings and security groups. Untrusted IPs can easily access resources, potentially leading to data breaches or unauthorized resource modification. Shared resources within the default VPC also increase the attack surface, making it easier for malicious actors to exploit common misconfigurations. Exploiting misconfigurations in the default VPC can result in data breaches, unauthorized resource access, and service disruptions. A custom VPC allows for granular control over network segmentation, security group rules, and access controls, significantly reducing the attack surface and improving overall security posture. This proactive approach minimizes the risk of exploitation. To mitigate this risk, replace default VPCs with custom VPCs. Implement strict security group rules, limiting inbound and outbound traffic only to necessary sources and ports. Regularly review and update security group rules and network access control lists. Employ network segmentation techniques to isolate sensitive resources. Finally, monitor network traffic for suspicious activity.

## Remediation

It is recommended to remove association with the default VPC and create a new custom VPC configuration based on your security and networking requirements, and associate the resource back to a newly created custom VPC. To create a new VPC, follow below URL: https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html To remove the default VPC, follow below URL: https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html NOTE: Before any modification identify and analyze the potential results of a change in the environment.
