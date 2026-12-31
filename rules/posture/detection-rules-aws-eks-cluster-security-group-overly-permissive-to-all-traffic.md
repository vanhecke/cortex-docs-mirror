# AWS EKS cluster security group overly permissive to all traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_SECURITY_GROUP
Clouds: AWS
FID: 60000270
FType: AWS EKS cluster security group overly permissive to all traffic
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-cluster-security-group-overly-permissive-to-all-traffic

## Description

Overly permissive security groups on Amazon EKS clusters allow unauthorized access, potentially leading to a complete network compromise. Amazon EKS clusters rely on security groups to control inbound and outbound traffic. A misconfiguration allowing all traffic exposes the cluster to various attacks, including brute-force attempts targeting the control plane or worker nodes. Attackers could exploit this to gain unauthorized access, potentially leading to data breaches or complete system control. The impact of this misconfiguration is severe, ranging from data breaches to complete system compromise. Restricting access to only trusted sources minimizes the attack surface and limits the potential damage from a successful breach. Implementing a least privilege model is crucial for enhanced security. To mitigate this, restrict inbound and outbound traffic to only necessary sources and ports. Utilize known static IP addresses for trusted access. Regularly review and update security group rules, ensuring that only required traffic is permitted. Prioritize least privilege and regularly audit configurations.

## Remediation

Before making any changes, please check the impact on your applications/services. If the Security Group reported indeed need to restrict all traffic, follow the instructions below: Log in to the AWS console Navigate to the 'VPC' service Select the 'Security Group' reported in the alert Click on 'Inbound Rules' Remove the rule which has the 'Source' value as 0.0.0.0/0 or ::/0
