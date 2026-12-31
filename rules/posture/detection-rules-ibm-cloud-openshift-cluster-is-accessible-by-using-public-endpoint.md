# IBM Cloud OpenShift cluster is accessible by using public endpoint
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KUBERNETES_CLUSTER
Clouds: IBM_CLOUD
FID: 60000769
FType: IBM Cloud OpenShift cluster is accessible by using public endpoint
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-openshift-cluster-is-accessible-by-using-public-endpoint

## Description

IBM Cloud Red Hat OpenShift clusters expose their master through service endpoints. A private service endpoint confines master traffic to the IBM Cloud private network, while a public service endpoint publishes the OpenShift API server to the internet so that the oc client and other tools can reach it from any network. A cluster may have either or both enabled. This policy identifies OpenShift clusters in the normal running state whose public service endpoint is enabled. The check reads the cluster type and operational state so that only live OpenShift clusters are assessed, and then reports those where serviceEndpoints.publicServiceEndpointEnabled is true. A publicly reachable OpenShift API server is directly exposed to credential stuffing, token replay and exploitation of any flaw in the API server itself. That API is the control plane for every workload in the cluster, so an attacker who authenticates against it can create privileged pods, read every secret in every project and pivot into the surrounding network. Public exposure also makes the cluster continuously discoverable by internet-wide scanning, removing the attacker's need to first establish a foothold inside the account. As a remediation, enable the private service endpoint for the cluster and then disable the public service endpoint using the ibmcloud oc cluster master private-service-endpoint and public-service-endpoint commands. Refresh the cluster master afterward, and provide operators with VPN or bastion access to the private network so that administrative workflows continue to function.

## Remediation

Manual steps: IBM Kubernetes Cluster - Manual remediation steps: An OpenShift cluster can be made private only at the time of creation. To create a private OpenShift cluster follow below URL: https://cloud.ibm.com/docs/openshift?topic=openshift-cluster-create-vpc-gen2&interface=ui#clusters_vpcg2_ui Please make sure to select 'Private endpoint only' at 'Master service endpoint' section.
