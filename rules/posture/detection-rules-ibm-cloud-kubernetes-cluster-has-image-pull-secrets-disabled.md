# IBM Cloud Kubernetes cluster has Image pull secrets disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KUBERNETES_CLUSTER
Clouds: IBM_CLOUD
FID: 60000768
FType: IBM Cloud Kubernetes cluster has Image pull secrets disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-kubernetes-cluster-has-image-pull-secrets-disabled

## Description

IBM Cloud Kubernetes Service can apply a set of image pull secrets to the default Kubernetes namespace when a cluster is created. These secrets hold the credentials that let the cluster pull container images from IBM Cloud Container Registry, including the private registry namespaces belonging to the account. The features.pullSecretApplied attribute records whether that configuration was completed for the cluster. This policy identifies Kubernetes clusters in the normal running state where image pull secrets have not been applied. The check reads the cluster type and operational state so that only live Kubernetes clusters are assessed, and then reports those whose pull secret configuration is absent. When pull secrets are missing, workloads cannot retrieve images from the account's private registry and teams routinely work around the failure by moving images to a public registry or by embedding registry credentials directly into deployment manifests and environment variables. Both workarounds are materially worse than the original problem: public images expose internal application code and dependency inventories, and credentials committed into manifests are copied into source control, CI logs and container layers, where they persist long after the deployment that needed them. As a remediation, apply the image pull secrets to the cluster using the ibmcloud ks cluster pull-secret apply command for the affected cluster, then confirm that features.pullSecretApplied reports true. Afterward, audit existing deployments for hardcoded registry credentials and replace them with references to the managed pull secret.

## Remediation

Manual steps: IBM Kubernetes Cluster - Manual remediation steps: To enable image pull secrets feature on a Kubernetes cluster, refer following URLs: https://cloud.ibm.com/docs/containers?topic=containers-registry#imagePullSecret_migrate_api_key https://cloud.ibm.com/docs/containers?topic=containers-registry#update-pull-secret
