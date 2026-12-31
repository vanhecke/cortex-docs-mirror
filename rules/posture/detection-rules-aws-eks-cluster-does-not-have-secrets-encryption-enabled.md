# AWS EKS cluster does not have secrets encryption enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EKS_CLUSTER
Clouds: AWS
FID: 60000609
FType: AWS EKS cluster does not have secrets encryption enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-cluster-does-not-have-secrets-encryption-enabled

## Description

AWS EKS clusters lacking secrets encryption expose sensitive data like passwords and API keys stored unencrypted in etcd. This misconfiguration allows unauthorized access to cluster secrets, potentially leading to data breaches and compromised workloads. Amazon EKS clusters, by default, store secrets unencrypted within etcd. Without encryption, attackers with access to etcd or the API server could easily retrieve or modify these sensitive secrets. This significantly increases the risk of data breaches, unauthorized access to applications, and lateral movement within the environment. The impact of this misconfiguration is severe, potentially resulting in complete compromise of the EKS cluster and associated applications. Implementing secrets encryption protects sensitive data at rest, minimizing the impact of potential etcd breaches. Strong encryption significantly reduces the risk of data compromise and ensures compliance with security best practices. To mitigate this risk, enable secrets encryption for all AWS EKS clusters. Configure Kubernetes-native APIs to encrypt secrets at rest. Regularly audit cluster configurations to ensure the encryption remains enabled and effective.

## Remediation

To enable secrets encryption on existing Azure EKS clusters, follow the below URL: https://docs.aws.amazon.com/eks/latest/userguide/enable-kms.html
