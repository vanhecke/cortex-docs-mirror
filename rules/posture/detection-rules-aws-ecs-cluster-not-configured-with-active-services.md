# AWS ECS cluster not configured with active services
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_CLUSTERS
Clouds: AWS
FID: 60000553
FType: AWS ECS cluster not configured with active services
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-cluster-not-configured-with-active-services

## Description

Inactive Amazon ECS clusters present a security risk. An attacker could potentially exploit any misconfigurations within these idle clusters, even if they are not actively running tasks. Amazon ECS services allow managing the desired number of running task instances. Inactive clusters represent a lingering attack surface; untrusted processes or misconfigured applications within stopped tasks could remain vulnerable. An attacker might leverage this to gain unauthorized access or perform lateral movement within the AWS environment. The impact of this misconfiguration is increased exposure to attacks. Maintaining inactive ECS clusters unnecessarily expands the attack surface, increasing the chances of compromise. Removing idle clusters reduces the potential entry points for malicious activity. Best practice dictates active management of ECS resources to limit risk. To mitigate this, regularly review and decommission unused ECS clusters. Ensure all active services are appropriately configured and monitored. Implement automated processes to identify and remove inactive clusters, thereby minimizing the organization's attack surface.

## Remediation

Manual steps: ECS Clusters - Manual remediation steps: To delete the reported idle ECS Cluster follow below mentioned URL: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/delete_cluster.html To create new container services follow below mentioned URL: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-service.html
