# GCP Kubernetes Engine Clusters using the default network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000257
FType: GCP Kubernetes Engine Clusters using the default network
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-using-the-default-network

## Description

Google Kubernetes Engine (GKE) clusters utilizing the default network pose a significant security risk. Using the default network leaves clusters vulnerable to unauthorized access and data breaches due to inadequate network segmentation and control. The default network in GKE provides basic networking capabilities but lacks granular control over ingress and egress traffic. This misconfiguration exposes the cluster to potential attacks from untrusted IP addresses. Attackers could exploit this lack of network segmentation to gain unauthorized access, leading to data exfiltration, service disruptions, and potentially complete cluster compromise. The impact of this misconfiguration can be severe, ranging from data breaches and financial losses to reputational damage and regulatory non-compliance. Employing a custom network allows for fine-grained control over network traffic, enabling the implementation of security measures such as firewalls and network access lists to restrict access based on IP addresses, ports, and protocols. This approach significantly reduces the attack surface and strengthens the overall security posture. To mitigate this risk, create and assign a custom Virtual Private Cloud (VPC) network to your GKE clusters. Implement appropriate firewall rules to control inbound and outbound traffic. Regularly review and update these rules to reflect evolving security needs.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: You cannot change the network attached to an existing GKE cluster. To resolve this alert, create a new cluster with a custom network that meets your requirements, then migrate the cluster data from the reported cluster to this newly created GKE cluster and delete the reported GKE cluster. To create new Kubernetes engine cluster with the custom network, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on CREATE CLUSTER button Set new cluster parameters as per your requirement and make sure 'Network' is set to other than 'default' under Networking section. Click on Save To delete reported Kubernetes engine cluster, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on reported Kubernetes cluster Click on the DELETE button On 'Delete a cluster' popup dialog, Click on DELETE to confirm the deletion of the cluster.
