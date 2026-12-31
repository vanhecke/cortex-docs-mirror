# AWS ECS cluster with container insights feature disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ECS_CLUSTERS
Clouds: AWS
FID: 60000590
FType: AWS ECS cluster with container insights feature disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ecs-cluster-with-container-insights-feature-disabled

## Description

AWS ECS clusters lacking Container Insights present a significant security risk. Without this feature, crucial operational and security metrics from containers are unavailable, hindering threat detection and incident response. Container Insights collects comprehensive data at the cluster, task, and service levels within Amazon ECS. Disabling this feature leaves organizations blind to anomalous container behavior, potential compromises, and resource misuse. Attackers could exploit this lack of visibility to gain unauthorized access or execute malicious activities undetected. The impact of this misconfiguration is a reduced ability to monitor and respond to security incidents within the ECS environment. Real-time monitoring via Container Insights is essential for maintaining a robust security posture. Proactive identification of threats and compromised containers is severely hampered without it. To remediate this, enable Container Insights on all ECS clusters. This provides continuous monitoring of container activity, enabling the timely detection of suspicious behavior and facilitating rapid incident response. Regularly review and audit the collected metrics to ensure the effectiveness of your security monitoring.

## Remediation

Manual steps: ECS Clusters - Manual remediation steps: To enable container insights feature in your existing ECS cluster follow below mentioned URL: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/deploy-container-insights-ECS-cluster.html#deploy-container-insights-ECS-existing
