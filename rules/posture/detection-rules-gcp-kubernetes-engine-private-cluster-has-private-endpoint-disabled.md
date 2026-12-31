# GCP Kubernetes Engine private cluster has private endpoint disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000151
FType: GCP Kubernetes Engine private cluster has private endpoint disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-private-cluster-has-private-endpoint-disabled

## Description

GCP Kubernetes Engine private clusters lacking a private endpoint expose their Kubernetes API to the public internet. This misconfiguration allows unauthorized access, potentially leading to cluster compromise and data breaches. The Kubernetes Engine service allows configuring private clusters with either public or private endpoints. Disabling the private endpoint exposes the cluster's API server via a public IP address. Attackers can leverage this to enumerate services, discover vulnerabilities, and potentially gain unauthorized access. This increases the attack surface and weakens the cluster's security posture. A compromised Kubernetes cluster can lead to data exfiltration, application disruption, and complete system control by malicious actors. Enabling the private endpoint and disabling the public endpoint restricts access to the cluster's API server to only authorized internal networks, mitigating the risk of unauthorized external access. To remediate this misconfiguration, enable the private endpoint for all Kubernetes Engine private clusters. Simultaneously, disable the public endpoint to further restrict access.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Once a cluster is created without enabling Private Endpoint, it cannot be remediated. Rather, the cluster must be recreated. To create the private cluster with public access disabled, refer to the below link, https://cloud.google.com/kubernetes-engine/docs/how-to/private-clusters#private_cp To resolve the alert, ensure deletion of the old cluster after the new private cluster is created and is in running state and once all the data has been migrated.
