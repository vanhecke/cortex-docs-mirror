---
description: >-
  Supported Kubernetes distributions and platform versions for the Kubernetes
  connector.
tags:
  - cortex-cloud
  - kspm
---

# Supported Kubernetes distributions

The following are the supported Kubernetes platform versions for the Kubernetes connector (Posture Management). The table shows the latest version that is supported. We support n-3 versions of each supported Kubernetes environment.

| Kubernetes environment | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Managed clusters       | <ul><li>Amazon Elastic Kubernetes Service (EKS)</li><li>Microsoft Azure Kubernetes Service (AKS)</li><li><p>Google Kubernetes Engine (GKE)</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Does not include Autopilot.</p></div></li></ul>                                                                                                                                                               |
| Managed OpenShift      | Managed Openshift clusters, including ROSA (Red Hat OpenShift on AWS), are supported.                                                                                                                                                                                                                                                                                                                                                                                         |
| Self-Managed           | <p>We support every CNCF-certified Kubernetes solution. We've tested our solution on:</p><ul><li>Self-managed vanilla/on-premise Kubernetes clusters.</li><li>Self-managed OpenShift Kubernetes clusters.</li><li>Rancher Distributions (RKE and RKE2).</li></ul><p>By default, an on-premises Kubernetes or Rancher cluster is named after its API server address. To use a readable name, see <strong>Set a custom name for an on-premises Kubernetes cluster</strong>.</p> |

Refer to [Cortex XDR agents Kubernetes support](https://app.gitbook.com/s/fZ8QSMnkjnXpuOeuRcam/readme/kubernetes-platforms-supported) for the latest supported versions.
