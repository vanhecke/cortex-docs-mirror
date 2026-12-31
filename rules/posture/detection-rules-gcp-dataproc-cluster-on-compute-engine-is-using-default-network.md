# GCP Dataproc Cluster on Compute Engine is using default network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_DATAPROC_CLUSTERS
Clouds: GCP
FID: 60001523
FType: GCP Dataproc Cluster on Compute Engine is using default network
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-dataproc-cluster-on-compute-engine-is-using-default-network

## Description

GCP Dataproc clusters deployed on the default network pose significant security risks due to its inherent lack of security controls and segmentation. This misconfiguration exposes the cluster to unauthorized access and potential data breaches. The default network in GCP offers minimal security controls, allowing broad access between resources within the network. This lack of isolation increases the attack surface, enabling lateral movement and unauthorized access to sensitive data within the Dataproc cluster. Attackers could exploit this misconfiguration to gain access to the cluster and its underlying resources, potentially leading to data exfiltration or disruption of services. The impact of this misconfiguration could range from unauthorized access to sensitive data and system compromise to complete data loss. Using a custom Virtual Private Cloud (VPC) network with appropriate firewall rules, subnets, and access controls enhances security, promotes better resource organization, and enables compliance with security regulations. Implementing robust network segmentation is crucial for isolating sensitive workloads and minimizing the impact of potential breaches. To mitigate this risk, use a custom VPC network specifically for your Dataproc cluster. Configure appropriate firewall rules to restrict inbound and outbound traffic, allowing only necessary connections. Utilize subnets to isolate resources and apply appropriate Identity and Access Management ('IAM') policies to limit access to authorized users and services only. Regularly review and update network configurations to maintain a strong security posture.

## Remediation

VPC Network cannot be changed for existing Dataproc Clusters on Compute Engine. A new Dataproc cluster should be created with appropriate VPC network. To create a new Dataproc cluster on Compute Engine, please refer to the steps below: Login to the GCP console Navigate to the 'Dataproc' service In side panel, under 'Jobs on Clusters', go to 'Clusters' Click 'CREATE CLUSTER' button Click 'CREATE' for 'Cluster on Compute Engine' Select 'Set up cluster' tab Under 'Network Configuration' section, select 'Networks in this project' radio button Select appropriate 'Primary network' and 'Subnetwork' from drop down (avoid using 'default' network) Configure rest of the cluster as required Click 'CREATE'
