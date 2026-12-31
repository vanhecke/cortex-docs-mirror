# AWS ECS cluster not configured with a registered instance
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_CLUSTERS
Clouds: AWS
FID: 60000552
FType: AWS ECS cluster not configured with a registered instance
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-cluster-not-configured-with-a-registered-instance

## Description

Unregistered Amazon EC2 instances within AWS ECS clusters present a significant security risk, increasing the attack surface and potentially exposing sensitive data. The Amazon ECS container instance, an EC2 instance running the ECS container agent, must be registered with an ECS cluster to be managed and monitored effectively. Failure to register instances leaves them outside the cluster's security controls, making them vulnerable to unauthorized access, data breaches, and lateral movement within the environment. Untrusted access could easily compromise these unregistered instances. An unregistered ECS instance lacks essential security features like network policies and access controls enforced by the cluster. This misconfiguration exposes the instance and its associated workloads to various threats, including malware infections, data exfiltration, and denial-of-service attacks. The impact could be severe, leading to data loss, system downtime, and significant financial repercussions. To mitigate this, ensure all EC2 instances used for ECS are properly registered with their respective clusters. Regularly review and audit ECS cluster configurations to identify and register any unregistered instances. Implement robust access controls, network segmentation, and intrusion detection systems to further enhance security.

## Remediation

Manual steps: ECS Clusters - Manual remediation steps: To delete the reported idle ECS Cluster follow below mentioned URL: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/delete_cluster.html To register a new instance for reported ECS Cluster follow below mentioned URL: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html
