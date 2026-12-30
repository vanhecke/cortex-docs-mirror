# GCP Dataproc Cluster on GKE is using default network

ID: posture/detection-rules-gcp-dataproc-cluster-on-gke-is-using-default-network
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Dataproc clusters on Google Kubernetes Engine (GKE) using the default network in GCP pose a significant security risk. This misconfiguration allows broad, unrestricted communication between all instances within the default network, bypassing necessary security controls. The default network lacks essential security features like segmentation and fine-grained control over network traffic. It offers no inherent isolation between different workloads, increasing the risk of lateral movement and data breaches. Attackers could exploit this lack of isolation to compromise multiple systems, potentially accessing sensitive data or disrupting operations. The impact of this misconfiguration is far-reaching. It increases the attack surface, exposes sensitive data to unauthorized access, and hinders compliance efforts. A custom Virtual Private Cloud (VPC) provides robust security through subnets, firewall rules, and improved network segmentation, mitigating these risks. Implementing these controls enhances security posture and reduces the likelihood of successful attacks. To remediate this, use a custom VPC network with appropriately configured subnets and firewall rules. Restrict traffic flow between resources based on least privilege principles. Ensure proper segmentation of workloads and implement robust access controls to isolate sensitive data. Regularly review and update network configurations to maintain security.

## Response

VPC Network cannot be changed for existing Dataproc Clusters on GKE. A new Dataproc cluster should be created on GKE cluster with appropriate network. To create a new Dataproc cluster on GKE, please refer to the steps below: Login to the GCP console Navigate to the 'Dataproc' service In side panel, under 'Jobs on Clusters', go to 'Clusters' Click 'CREATE CLUSTER' button Click 'CREATE' for 'Cluster on GKE' Select 'Set up cluster' tab Under 'Kubernetes Cluster' section, click 'BROWSE' Select appropriate GKE from the list which is not using 'default' network Configure rest of the cluster as required Click 'CREATE'
