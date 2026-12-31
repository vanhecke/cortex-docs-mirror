# IBM Cloud Kubernetes clusters are accessible by using public endpoint
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KUBERNETES_CLUSTER
Clouds: IBM_CLOUD
FID: 60000747
FType: IBM Cloud Kubernetes clusters are accessible by using public endpoint
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-kubernetes-clusters-are-accessible-by-using-public-endpoint

## Description

IBM Cloud Kubernetes Service exposes the cluster master through service endpoints. A private service endpoint keeps master traffic on the IBM Cloud private network, while a public service endpoint publishes the Kubernetes API server to the internet so that kubectl and other clients can reach it from anywhere. A cluster may have either or both enabled. This policy identifies Kubernetes clusters in the normal running state whose public service endpoint is enabled. The check reads the cluster type and operational state so that only live Kubernetes clusters are assessed, and then reports those where serviceEndpoints.publicServiceEndpointEnabled is true. A publicly reachable Kubernetes API server is directly exposed to credential stuffing, token replay and exploitation of any flaw in the API server itself. The Kubernetes API is the control plane for every workload in the cluster, so an attacker who authenticates against it can create privileged pods, read every secret in every namespace and pivot into the surrounding network. Exposure also means the cluster is continuously discoverable by internet-wide scanning, which removes the attacker's need to first establish a foothold inside the account. As a remediation, enable the private service endpoint for the cluster and then disable the public service endpoint using the ibmcloud ks cluster master private-service-endpoint and public-service-endpoint commands. Refresh the cluster master afterward, and provide operators with VPN or bastion access to the private network so that administrative access continues to work.

## Remediation

Manual steps: IBM Kubernetes Cluster - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'Kubernetes' and then 'Clusters' Select the 'Clusters' reported in the alert Under 'Overview' tab and then 'Networking' section, click the 'Disable' radio button for the public service endpoint. In the next screen, click 'Disable' to confirm. In the next screen, click Refresh to initiate an API server refresh. Click on 'Save'
