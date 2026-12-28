---
description: >-
  Check which Kubernetes distributions Cortex Kubernetes Connector supports
  before deployment.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Supported Kubernetes distributions

The following are the supported Kubernetes platform versions for the Kubernetes connector (Posture Management). The table shows the latest version that is supported. We support n-3 versions of each supported Kubernetes environment.

<table data-header-hidden><thead><tr><th width="222.32421875"></th><th></th></tr></thead><tbody><tr><td>Kubernetes environment</td><td>Notes</td></tr><tr><td>Managed clusters</td><td><ul><li><p>Amazon Elastic Kubernetes Service (EKS)</p><p>Note: Does not include EKS AutoMode.</p></li><li>Microsoft Azure Kubernetes Service (AKS)</li><li><p>Google Kubernetes Engine (GKE)</p><p>Note: Does not include Autopilot.</p></li></ul></td></tr><tr><td>Managed OpenShift</td><td><p>Managed OpenShift clusters are supported:</p><ul><li>Red Hat OpenShift Container Platform (OCP)- Self-hosted: 4.21.8 (Kubernetes 1.34.5)</li><li>Red Hat OpenShift Container Platform (OCP)- ROSA (AWS): 4.20.15 (Kubernetes 1.33.5)</li><li>Red Hat OpenShift Container Platform (OCP)- ARO (Azure): 4.20.15 (Kubernetes 1.33.6)</li></ul></td></tr><tr><td>Self-Managed</td><td><p>We support every CNCF-certified Kubernetes solution. We've tested our solution on:</p><ul><li>Self-managed vanilla/on-premise Kubernetes clusters.</li><li>Self-managed OpenShift Kubernetes clusters.</li><li>Rancher Distributions (RKE and RKE2).</li></ul></td></tr></tbody></table>

Refer to the [Kubernetes-platforms-supported](https://app.gitbook.com/s/fZ8QSMnkjnXpuOeuRcam/readme/kubernetes-platforms-supported) page for the latest versions.
