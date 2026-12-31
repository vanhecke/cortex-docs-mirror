# OCI Kubernetes Engine Cluster endpoint is not configured with Network Security Groups
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_CONTAINERS_ARTIFACTS_KUBERNETES_CLUSTER
Clouds: OCI
FID: 60000709
FType: OCI Kubernetes Engine Cluster endpoint is not configured with Network Security Groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-kubernetes-engine-cluster-endpoint-is-not-configured-with-network-security-groups

## Description

Unsecured OCI Kubernetes Engine Clusters lack Network Security Groups (NSGs), exposing node pools to unauthorized network access. OCI Kubernetes Engine Clusters rely on NSGs for controlling network traffic to their node pools. Without NSGs, attackers can potentially exploit exposed cluster endpoints, leading to unauthorized access, data breaches, and lateral movement within the cloud environment. This misconfiguration severely impacts the security posture of the cluster. The impact of this misconfiguration includes compromised cluster nodes, data exfiltration, and potential disruption of services. Implementing NSGs provides granular control over network access, reducing the attack surface and mitigating the risk of unauthorized access. Best practices dictate restricting access to only necessary IP addresses and ports. To remediate this, configure NSGs on all OCI Kubernetes Engine Cluster endpoints. Define ingress and egress rules to allow only trusted IP addresses and necessary ports. Regularly review and update NSG rules to maintain a secure and controlled network environment. Monitor for any untrusted IP addresses attempting to connect to the cluster.

## Remediation

'Prerequisite:' Ensure a Network Security Group (NSG) has been created with appropriate stateful ingress rules to allow access to the Kubernetes API endpoint (TCP port 6443) from authorized CIDR blocks. Log in to the OCI Console. Navigate to 'Developer Services', then click on 'Kubernetes Clusters (OKE)'. Click on the name of the cluster you wish to modify. On the cluster's details page, click the 'Edit' button. In the 'Edit Cluster' dialog, scroll to the 'Kubernetes API server endpoint' section. Select the radio button for 'Use security rules in Network Security Group (NSG)'. From the 'Network Security Groups' dropdown menu, select the pre-configured NSG. You can assign up to five NSGs. Click the 'Save' button.
