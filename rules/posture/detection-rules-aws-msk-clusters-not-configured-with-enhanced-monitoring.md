# AWS MSK clusters not configured with enhanced monitoring
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_MSK_CLUSTER
Clouds: AWS
FID: 60000959
FType: AWS MSK clusters not configured with enhanced monitoring
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-msk-clusters-not-configured-with-enhanced-monitoring

## Description

Amazon Managed Streaming for Kafka (MSK) clusters lacking enhanced monitoring are susceptible to performance degradation and operational issues. This misconfiguration hinders proactive identification of bottlenecks and potential problems within the cluster. MSK's enhanced monitoring, specifically the 'PER_TOPIC_PER_BROKER' level, provides detailed insights into individual topics and brokers. Without this, identifying performance issues, resource utilization problems, or security breaches becomes significantly more difficult, potentially leading to service disruptions and data loss. Attackers could exploit performance limitations or undetected issues to gain unauthorized access or disrupt operations. The impact of this misconfiguration includes delayed problem detection, leading to extended periods of suboptimal performance or complete outages. Resource exhaustion, unnoticed security incidents, and difficulty troubleshooting are likely outcomes. Implementing 'PER_TOPIC_PER_BROKER' monitoring allows for early detection and resolution of issues, optimizing resource allocation, and ensuring the overall health and security of the MSK cluster. To mitigate this risk, ensure all MSK clusters are configured with at least 'PER_TOPIC_PER_BROKER' monitoring. Regularly review cluster monitoring data to identify and address performance anomalies promptly.

## Remediation

Manual steps: Amazon MSK Cluster - Manual remediation steps: To configure MSK clusters with enhanced monitoring: Sign in to the AWS console. Navigate to the Amazon MSK console. In the navigation pane, choose 'Clusters'. Then, select the reported cluster. For 'Action', select 'Edit monitoring'. Select either 'Enhanced partition-level monitoring' or 'Enhanced topic-level monitoring' option. Choose 'Save changes'.
