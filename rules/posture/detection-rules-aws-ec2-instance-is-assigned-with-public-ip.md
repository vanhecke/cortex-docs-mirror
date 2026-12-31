# AWS EC2 instance is assigned with public IP
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60000979
FType: AWS EC2 instance is assigned with public IP
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ec2-instance-is-assigned-with-public-ip

## Description

Publicly accessible AWS EC2 instances increase the risk of unauthorized access and compromise. These instances, assigned public IP addresses, present a larger attack surface than those using private IP addresses. AWS EC2 instances are virtual servers within the AWS cloud. Assigning a public IP address allows direct internet access, bypassing any network security controls. Untrusted actors could exploit this misconfiguration to gain unauthorized access, potentially leading to data breaches, lateral movement within the AWS environment, and further compromise of other resources. The impact of this misconfiguration includes increased risk of data breaches, service disruptions, and financial losses. Restricting public IP address assignment reduces the attack surface, improving the overall security posture. Private IPs, combined with security groups and network ACLs, provide a more secure communication method between EC2 instances. To mitigate this risk, avoid assigning public IP addresses to EC2 instances whenever possible. Utilize private IP addressing for internal communication. Employ security groups to control inbound and outbound network traffic, limiting access only to necessary ports and IPs. Consider using NAT Gateways or NAT Instances for outbound internet access from private instances.

## Remediation

Manual steps: EC2 Instance - Manual remediation steps: In a default VPC, instances get a public IP address. In a non-default VPC, the subnet configuration determines this. You can't manually change an automatically-assigned public IP. To control public IP assignment: To unassign the IP addresses associated with a network interface, follow the instructions here: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#managing-network-interface-ip-addresses Note: If you specify an existing network interface for eth0 (the primary network interface), you can't change its public IP address settings using the auto-assign public IP feature; the subnet settings will take precedence. Modify the subnet's public IP addressing attribute by following these actions: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-ip-addressing.html#subnet-public-ip If you are using an Elastic IP, the instance is internet-reachable. To disassociate an Elastic IP, follow these actions: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-associating-different
