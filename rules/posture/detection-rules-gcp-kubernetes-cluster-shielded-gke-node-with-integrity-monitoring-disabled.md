# GCP Kubernetes cluster shielded GKE node with integrity monitoring disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000516
FType: GCP Kubernetes cluster shielded GKE node with integrity monitoring disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-shielded-gke-node-with-integrity-monitoring-disabled

## Description

Shielded GKE nodes in GCP Kubernetes clusters lacking integrity monitoring pose a significant security risk. These nodes, while offering protection against some threats, are vulnerable to undetected compromises if integrity monitoring is disabled. The Shielded GKE node feature enhances security by protecting against rootkit attacks and other forms of tampering. However, disabling integrity monitoring eliminates active alerting for integrity failures. An attacker could compromise a node without detection, potentially gaining unauthorized access to sensitive data or cluster resources. This lack of monitoring increases the dwell time of an attacker, expanding the potential damage. A compromised shielded node without integrity monitoring could lead to data breaches, unauthorized deployments, or complete cluster takeover. Maintaining integrity monitoring ensures timely detection of compromised nodes, enabling rapid remediation and minimizing the impact of potential attacks. The practice aligns with the principle of defense-in-depth, providing an additional layer of protection against sophisticated attacks. To mitigate this risk, ensure integrity monitoring is enabled for all shielded GKE nodes. Regularly review and audit node security configurations to identify and address any misconfigurations promptly. Implement robust logging and monitoring solutions to detect anomalies and react to potential security breaches swiftly.

## Remediation

Note: Once a Node pool is provisioned, it cannot be updated to enable Integrity monitoring. You must create new Node pools within the cluster with Integrity monitoring enabled. You will also need to migrate workloads from existing non-conforming Node pools to the newly created Node pool, then delete the non-conforming pools. To create a node pool with Integrity monitoring enabled follow the below steps, Log in to gcloud console Navigate to service 'Kubernetes Engine' Select the alerted cluster and click 'ADD NODE POOL' Ensure that the 'Enable integrity monitoring' checkbox is checked under the 'Shielded options' in section 'Security' Click on 'CREATE'.
