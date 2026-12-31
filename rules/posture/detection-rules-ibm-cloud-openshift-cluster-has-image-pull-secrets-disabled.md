# IBM Cloud OpenShift cluster has Image pull secrets disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_KUBERNETES_CLUSTER
Clouds: IBM_CLOUD
FID: 60000767
FType: IBM Cloud OpenShift cluster has Image pull secrets disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-openshift-cluster-has-image-pull-secrets-disabled

## Description

IBM Cloud Red Hat OpenShift clusters are provisioned with image pull secrets that authenticate the cluster to IBM Cloud Container Registry and to the Red Hat registries supplying the platform images. The features.pullSecretApplied attribute records whether those credentials were successfully installed into the cluster's default namespace when it was created. This policy identifies OpenShift clusters in the normal running state where image pull secrets have not been applied. The check reads the cluster type and operational state so that only live OpenShift clusters are assessed, and then reports those whose pull secret configuration is absent. When pull secrets are missing, workloads cannot retrieve images from the account's private registry and teams routinely work around the failure by publishing images to a public registry or by embedding registry credentials directly into deployment manifests and build configurations. Both workarounds are materially worse than the original problem: public images expose internal application code and dependency inventories, and credentials written into manifests are copied into source control, CI logs and image layers, where they survive long after the deployment that required them. As a remediation, apply the image pull secrets to the cluster using the ibmcloud oc cluster pull-secret apply command for the affected cluster, then confirm that features.pullSecretApplied reports true. Afterward, audit existing deployment and build configurations for hardcoded registry credentials and replace them with references to the managed pull secret.

## Remediation

Manual steps: IBM Kubernetes Cluster - Manual remediation steps: To enable image pull secrets feature on an OpenShift cluster, refer to the following URLs: https://cloud.ibm.com/docs/openshift?topic=openshift-registry#imagePullSecret_migrate_api_key https://cloud.ibm.com/docs/openshift?topic=openshift-registry#update-pull-secret
