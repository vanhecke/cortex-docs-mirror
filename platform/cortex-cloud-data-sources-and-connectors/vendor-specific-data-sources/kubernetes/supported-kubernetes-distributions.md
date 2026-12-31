# Supported Kubernetes distributions
> Review supported Kubernetes distributions for Cortex.
Applies to: CLOUD-PM CLOUD-RT
Other versions: CLOUD-PM `../../../onboard-and-configure/deployment-steps-and-checklist/onboard-the-kubernetes-connector/supported-kubernetes-distributions.md`; CLOUD-RT `../../../onboard-and-configure/deployment-steps-and-checklist/onboard-the-kubernetes-connector/supported-kubernetes-distributions~cloud-rt.md`; K8S `../../../readme/supported-kubernetes-distributions.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/kubernetes/supported-kubernetes-distributions.md`
src: cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/kubernetes/supported-kubernetes-distributions, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/kubernetes/supported-kubernetes-distributions

The following are the supported Kubernetes platform versions for the Kubernetes connector (Posture Management). The table shows the latest version that is supported. We support n-3 versions of each supported Kubernetes environment.

| Kubernetes environment | Notes |
|---|---|
| Managed clusters |

- Amazon Elastic Kubernetes Service (EKS)
**Note**
Does not include EKS AutoMode.

- Microsoft Azure Kubernetes Service (AKS)

- Google Kubernetes Engine (GKE)
**Note**
Does not include Autopilot.

|
| Managed OpenShift | Managed OpenShift clusters are supported:

- Red Hat OpenShift Container Platform (OCP)- Self-hosted: 4.21.8 (Kubernetes 1.34.5)

- Red Hat OpenShift Container Platform (OCP)- ROSA (AWS): 4.20.15 (Kubernetes 1.33.5)

- Red Hat OpenShift Container Platform (OCP)- ARO (Azure): 4.20.15 (Kubernetes 1.33.6)

|
| Self-Managed | We support every CNCF-certified Kubernetes solution. We've tested our solution on:

- Self-managed vanilla/on-premise Kubernetes clusters.

- Self-managed OpenShift Kubernetes clusters.

- Rancher Distributions (RKE and RKE2).

|

Refer to the [Kubernetes platforms supported](../../../../reference/compatibility/readme/kubernetes-platforms-supported.md) page for the latest versions.
