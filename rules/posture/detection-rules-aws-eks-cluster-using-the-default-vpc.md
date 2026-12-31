# AWS EKS cluster using the default VPC
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EKS_CLUSTER
Clouds: AWS
FID: 60000273
FType: AWS EKS cluster using the default VPC
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-cluster-using-the-default-vpc

## Description

AWS Elastic Kubernetes Service (EKS) clusters utilizing the default VPC represent a significant security misconfiguration. Using the default VPC exposes the cluster to potential network attacks and compromises due to its shared nature and lack of customized security controls. The default VPC lacks granular network segmentation and control, inheriting security settings from the AWS account. This exposes the EKS cluster to threats from other resources within the default VPC, including untrusted applications or compromised instances. Attackers might leverage this to gain unauthorized access to the cluster's nodes and pods, potentially leading to data breaches or complete cluster compromise. Failure to utilize a dedicated VPC for EKS results in reduced visibility and control over network traffic, increasing the attack surface. A dedicated VPC allows for implementation of robust security measures such as Network Access Control Lists (ACLs), Security Groups, and private subnets, enhancing protection against unauthorized access and lateral movement. This mitigates risk and improves overall cluster security posture. To remediate this misconfiguration, create a new VPC specifically for your EKS cluster. Implement appropriate security groups to restrict inbound and outbound traffic to only necessary ports and IP addresses. Utilize private subnets to isolate the EKS cluster from public networks. Employ Network ACLs to further filter network traffic and enhance security. Regularly review and update your network security configuration.

## Remediation

Manual steps: Amazon EKS - Manual remediation steps: An AWS EKS cluster VPC cannot be changed once it is created. To resolve this alert, create a new cluster with the custom VPC as per your requirements, then migrate all required cluster data from the reported cluster to this newly created cluster and delete the reported Kubernetes cluster. To create a new AWS EKS Cluster: Open the Amazon EKS console. In the left navigation pane, select Clusters, then choose Add cluster and select Create. On the Configure cluster page, fill in the following: Name: Enter a name for your cluster. Kubernetes version: Select your desired version. Cluster service role: Select the IAM role for the cluster. Click Next. On the Specify networking page, configure the following: VPC: Choose your new custom VPC. Subnets: Select the desired subnets. Security groups: Assign the necessary security groups. Cluster endpoint access: Choose Private, Public, or Public and Private based on your requirements. Click Next. On the Configure logging page, enable any necessary control plane logs and click Next. Proceed through the remaining Add-on configurations, review your settings on the final page, and choose Create. To delete the reported AWS EKS Cluster: Open the Amazon EKS console. In the left navigation pane, select Clusters. Select the reported cluster you wish to delete. Prerequisite: Go to the Compute tab and delete all associated Managed Node Groups and Fargate Profiles. Note: You cannot delete an EKS cluster until its associated compute resources are deleted. Once all compute resources have been successfully removed, click the Delete button at the top right of the cluster overview page. Type the name of the cluster in the confirmation box and choose Delete.
