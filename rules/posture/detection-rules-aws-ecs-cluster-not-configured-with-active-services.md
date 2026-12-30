# AWS ECS cluster not configured with active services

ID: posture/detection-rules-aws-ecs-cluster-not-configured-with-active-services
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Inactive Amazon ECS clusters present a security risk. An attacker could potentially exploit any misconfigurations within these idle clusters, even if they are not actively running tasks. Amazon ECS services allow managing the desired number of running task instances. Inactive clusters represent a lingering attack surface; untrusted processes or misconfigured applications within stopped tasks could remain vulnerable. An attacker might leverage this to gain unauthorized access or perform lateral movement within the AWS environment. The impact of this misconfiguration is increased exposure to attacks. Maintaining inactive ECS clusters unnecessarily expands the attack surface, increasing the chances of compromise. Removing idle clusters reduces the potential entry points for malicious activity. Best practice dictates active management of ECS resources to limit risk. To mitigate this, regularly review and decommission unused ECS clusters. Ensure all active services are appropriately configured and monitored. Implement automated processes to identify and remove inactive clusters, thereby minimizing the organization's attack surface.

## Response

Manual steps: ECS Clusters - Manual remediation steps: To delete the reported idle ECS Cluster follow below mentioned URL: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/delete_cluster.html To create new container services follow below mentioned URL: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-service.html
