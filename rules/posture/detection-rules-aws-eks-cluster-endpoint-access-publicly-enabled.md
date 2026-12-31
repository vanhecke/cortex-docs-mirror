# AWS EKS cluster endpoint access publicly enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EKS_CLUSTER
Clouds: AWS
FID: 60000271
FType: AWS EKS cluster endpoint access publicly enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-cluster-endpoint-access-publicly-enabled

## Description

Publicly accessible Amazon EKS cluster endpoints pose a significant security risk, enabling unauthorized access to the Kubernetes API server. This allows attackers to potentially gain control of the cluster and its workloads. The Amazon EKS API server endpoint, by default, is publicly accessible. This misconfiguration exposes the cluster to attacks from untrusted IPs. Without proper access controls, malicious actors could exploit this to deploy malicious containers, exfiltrate sensitive data, or disrupt cluster operations. This weakens the security posture and increases the attack surface of your environment. A compromised EKS cluster can lead to data breaches, service disruptions, and significant financial losses. Restricting access to the EKS cluster endpoint is crucial for maintaining the integrity and confidentiality of your applications and data. Proactive mitigation reduces the likelihood of successful attacks and minimizes the potential impact of breaches. To mitigate this risk, ensure that the EKS cluster endpoint is only accessible from trusted IP addresses or VPCs. Utilize IAM roles and Kubernetes RBAC to enforce least privilege access. Regularly review and update your access control policies. Consider using private link for enhanced security.

## Remediation

Manual steps: Amazon EKS - Manual remediation steps: Enable private access to the Kubernetes API server so that all communication between your worker nodes and the API server stays within your VPC. Disable public access to your API server so that it's inaccessible from the internet. Login to AWS Console Navigate to the Amazon EKS dashboard Choose the name of the cluster to display your cluster information Under Networking, choose 'Manage networking' Select 'Private' radio button Click on 'Save changes'
