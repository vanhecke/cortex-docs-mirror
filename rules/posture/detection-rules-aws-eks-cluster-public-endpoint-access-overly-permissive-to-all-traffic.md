# AWS EKS cluster public endpoint access overly permissive to all traffic
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EKS_CLUSTER
Clouds: AWS
FID: 60000698
FType: AWS EKS cluster public endpoint access overly permissive to all traffic
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-cluster-public-endpoint-access-overly-permissive-to-all-traffic

## Description

AWS EKS clusters with public endpoints accepting all traffic pose a significant security risk, enabling unauthorized access and potential compromise of the cluster and connected resources. The Amazon EKS managed Kubernetes API server endpoint, by default, allows all inbound connections. Restricting access only to trusted sources is crucial. Failure to do so exposes the cluster to brute-force attacks, unauthorized API access, and potential lateral movement within the environment, leading to data breaches and service disruption. Unrestricted access to the EKS cluster API server can result in complete control of the cluster, allowing attackers to deploy malicious workloads, steal sensitive data, and disrupt services. Limiting access to known trusted IP addresses significantly reduces the attack surface and mitigates the risk of unauthorized access. Implement network access control lists (ACLs) or security groups to restrict inbound traffic to the EKS cluster's endpoint. Configure these to only allow connections from explicitly defined trusted IP addresses or CIDR blocks. Regularly review and update these rules to reflect changes in trusted sources. Utilize IAM roles and Kubernetes RBAC to further control access to the cluster resources.

## Remediation

Manual steps: Amazon EKS - Manual remediation steps: Either disable public access to your API server so that it's inaccessible from the internet and allow only private access, or restrict traffic solely from known static IP addresses. For more details on Amazon EKS cluster endpoint access control, follow below mentioned URL: https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html
