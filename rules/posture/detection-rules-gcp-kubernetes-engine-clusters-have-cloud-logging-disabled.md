# GCP Kubernetes Engine Clusters have Cloud Logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000106
FType: GCP Kubernetes Engine Clusters have Cloud Logging disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-cloud-logging-disabled

## Description

Kubernetes Engine clusters lacking Cloud Logging are vulnerable to operational issues and security breaches. Disabling this crucial feature prevents the logging of critical container and system events, hindering incident response and threat detection. Cloud Logging provides a centralized repository for Kubernetes Engine logs, enabling monitoring of cluster activity for suspicious behavior. Without it, attackers can exploit misconfigurations or vulnerabilities undetected, potentially leading to data breaches, unauthorized access, or denial-of-service attacks. This lack of visibility significantly impairs security posture and incident response capabilities. The impact of this misconfiguration is a blind spot in security monitoring, hindering the ability to detect and respond to malicious activity promptly. Maintaining comprehensive logging is essential for effective security and operational management. It allows for timely identification of attacks, troubleshooting of issues, and regulatory compliance. To mitigate this risk, ensure Cloud Logging is enabled for all Kubernetes Engine clusters. Regularly review cluster logs for suspicious activity. Implement robust monitoring and alerting systems to proactively identify and respond to potential incidents. This proactive approach significantly strengthens security posture.

## Remediation

Login to GCP Portal Go to 'Kubernetes Engine' (Left Panel) Select 'Clusters' From the list of clusters, click on the reported cluster Under 'Features', click on the edit button (pencil icon) in front of 'Cloud Logging' In the 'Edit Cloud Logging' dialog, enable the 'Enable Cloud Logging' checkbox Select components to be logged Click on 'Save Changes'
