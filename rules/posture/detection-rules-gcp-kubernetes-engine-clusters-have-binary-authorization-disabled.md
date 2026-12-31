# GCP Kubernetes Engine Clusters have binary authorization disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000255
FType: GCP Kubernetes Engine Clusters have binary authorization disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-binary-authorization-disabled

## Description

Disabling binary authorization on Google Kubernetes Engine (GKE) clusters allows deployment of untrusted container images, increasing the risk of deploying malicious code. GKE's binary authorization feature verifies container images before deployment, ensuring only trusted images run in your clusters. Disabling this setting bypasses these checks, allowing attackers to deploy malicious images leading to data breaches, system compromise, or denial-of-service attacks. Untrusted images may contain malware or backdoors, giving attackers unauthorized access. The impact of this misconfiguration is significant, potentially resulting in compromised workloads, data exfiltration, and operational disruption. Maintaining binary authorization is crucial for enforcing least privilege and protecting against supply chain attacks. It ensures only verified images are deployed, minimizing the risk of malicious code execution. To remediate this misconfiguration, enable binary authorization on all GKE clusters. Implement a robust image signing and verification process, ensuring all container images used are properly signed and authorized before deployment. Regularly review and update the list of trusted image repositories and maintain a strong security posture.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: To enable Binary authorization for a GKE cluster, please refer to the URL given below: https://cloud.google.com/binary-authorization/docs/enable-cluster#console
