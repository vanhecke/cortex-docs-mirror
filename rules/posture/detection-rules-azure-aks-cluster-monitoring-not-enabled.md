# Azure AKS cluster monitoring not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUBERNETES_CLUSTER
Clouds: AZURE
FID: 60000282
FType: Azure AKS cluster monitoring not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-aks-cluster-monitoring-not-enabled

## Description

Azure Kubernetes Service (AKS) clusters lacking enabled monitoring represent a significant security risk. Without proper monitoring, detecting and responding to threats like unauthorized access, malicious code execution, or performance degradation becomes significantly challenging. Azure Monitor for containers provides crucial insights into the health and performance of AKS clusters. Disabling or neglecting this feature leaves the cluster vulnerable to various attacks, including compromised containers, data breaches, and denial-of-service. Attackers could exploit misconfigurations or vulnerabilities in unmonitored applications and services, leading to a compromised cluster and potential data exfiltration. The impact of this misconfiguration includes compromised application security posture, increased risk of unauthorized access, and difficulty in detecting and responding to security incidents. Proactive monitoring allows for early detection of anomalies, enabling swift remediation and minimizing the potential impact of attacks. Continuous monitoring is vital for maintaining the security and operational integrity of AKS clusters. To mitigate this risk, ensure Azure Monitor for containers is enabled for all AKS clusters. Regularly review monitoring logs and alerts to identify and address potential issues promptly. Implement robust alerting mechanisms to notify security teams of critical events. Furthermore, regularly assess and update security policies and configurations to maintain optimal cluster security.

## Remediation

To enable monitoring for your AKS cluster, follow the below URL: https://learn.microsoft.com/en-us/azure/aks/monitor-aks#configure-monitoring
