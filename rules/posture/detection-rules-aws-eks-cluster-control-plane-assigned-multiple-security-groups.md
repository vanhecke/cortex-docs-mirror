# AWS EKS cluster control plane assigned multiple security groups
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EKS_CLUSTER
Clouds: AWS
FID: 60000274
FType: AWS EKS cluster control plane assigned multiple security groups
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-cluster-control-plane-assigned-multiple-security-groups

## Description

Multiple security groups assigned to an AWS EKS cluster control plane increases the attack surface and weakens security posture. This misconfiguration allows unintended network access to the cluster's control plane, potentially leading to unauthorized access and compromise. The EKS control plane manages the Kubernetes cluster, including worker nodes and pods. Assigning multiple security groups can create conflicting rules, inadvertently opening ports and protocols that shouldn't be accessible. Attackers could exploit these misconfigurations to gain unauthorized access to the cluster, leading to data breaches, service disruption, or complete control of the EKS environment. A compromised EKS control plane can result in the compromise of all resources within the cluster, impacting application availability and data integrity. Best practice dictates a single, well-defined security group for the control plane to minimize the attack surface and precisely control network access. This ensures only necessary traffic reaches the control plane, reducing the risk of unauthorized access. To mitigate this misconfiguration, ensure each EKS cluster control plane is associated with only one security group. Carefully review and refine the security group rules to allow only necessary inbound and outbound traffic. Regularly audit security group configurations and promptly address any deviations from the intended security posture.

## Remediation

Manual steps: Amazon EKS - Manual remediation steps: Create a single dedicated VPC security group for your EKS cluster control plane. From the AWS console a security group cannot be added to, nor removed from, a Kubernetes cluster once it is created. To resolve this alert, create a new cluster with a single dedicated security group as per your requirements, then migrate all required cluster data from the reported cluster to this newly created cluster and delete the reported Kubernetes cluster. Open the Amazon EKS dashboard. Choose Create cluster. On the Create cluster page, fill in the following fields: Cluster name Kubernetes version Role name VPC Subnets Security Groups - Choose your new dedicated control plane security group. Endpoint private access Endpoint public access Logging Choose Create.
