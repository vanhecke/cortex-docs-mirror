# Supported Kubernetes distributions
> Supported Kubernetes distributions and platform versions for the Kubernetes connector.
Applies to: K8S
Topics: kspm
Other versions: CLOUD-PM CLOUD-RT `../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/kubernetes/supported-kubernetes-distributions.md`; CLOUD-PM `../onboard-and-configure/deployment-steps-and-checklist/onboard-the-kubernetes-connector/supported-kubernetes-distributions.md`; CLOUD-RT `../onboard-and-configure/deployment-steps-and-checklist/onboard-the-kubernetes-connector/supported-kubernetes-distributions~cloud-rt.md`; XSIAM `../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/kubernetes/supported-kubernetes-distributions.md`
src: kubernetes-security/readme/supported-kubernetes-distributions

The following are the supported Kubernetes platform versions for the Kubernetes connector (Posture Management). The table shows the latest version that is supported. We support n-3 versions of each supported Kubernetes environment.

| Kubernetes environment | Notes |
|---|---|
| Managed clusters |

- Amazon Elastic Kubernetes Service (EKS)

- Microsoft Azure Kubernetes Service (AKS)

- Google Kubernetes Engine (GKE)
**Note**
Does not include Autopilot.

|
| Managed OpenShift | Managed Openshift clusters, including ROSA (Red Hat OpenShift on AWS), are supported. |
| Self-Managed | We support every CNCF-certified Kubernetes solution. We've tested our solution on:

- Self-managed vanilla/on-premise Kubernetes clusters.

- Self-managed OpenShift Kubernetes clusters.

- Rancher Distributions (RKE and RKE2).

By default, an on-premises Kubernetes or Rancher cluster is named after its API server address. To use a readable name, see **Set a custom name for an on-premises Kubernetes cluster**.
|

Refer to [Cortex XDR agents Kubernetes support](../../reference/compatibility/readme/kubernetes-platforms-supported.md) for the latest supported versions.
