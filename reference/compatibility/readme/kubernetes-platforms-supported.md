# Kubernetes platforms supported
> View the Kubernetes platforms that are supported with standard Cortex XDR agents, Cloud-optimized XDR Sensor, and the Kubernetes Connector.
Applies to: AGENT XDR
src: compatibility-matrix/readme/kubernetes-platforms-supported

These tables show the Kubernetes platform versions that have been compatibility tested. The table shows the latest version that has been tested. All versions that are not EOL, up to the latest version tested for compatibility are supported.

For installation instructions refer to Cortex XDR Agent for Linux → Install the Cortex XDR Agent for Kubernetes Hosts in the latest [Cortex XDR agent admin guide](../../../platform/readme~k8s.md).

| | LINUX KUBERNETES PLATFORM | VERSION | STANDARD | CLOUD OPTIMIZED |
|---|---|---|---|---|
| Unmanaged Kubernetes (k8s) | Unmanaged Kubernetes (k8s) | 1.30 | ✓ | — |
| Amazon Elastic Kubernetes Service (EKS) | | | | |
| | BottleRocket OS x86_64 User mode agent only | 1.37 | ✓ | ✓ |
| | BottleRocket OS aarch64 User mode agent only | 1.37 | ✓ | ✓ |
| Microsoft Azure Kubernetes Service (AKS) | | | | |
| | CBL-mariner 2 x86_64 | 1.37 | ✓ | ✓ |
| Google Kubernetes Engine (GKE) | | | | |
| | Google Container-Optimized (COS)* x86_64 User mode agent only | 1.37 | ✓ | ✓ |
| | Google Kubernetes Engine (GKE) Autopilot | 1.37 | ✓ | — |
| Oracle Kubernetes Engine (OKE) | Oracle Kubernetes Engine (OKE) | 1.33 | ✓ | — |
| Red Hat Openshift Container Platform (OCP) | | | | |
| | RHCOS* x86_64 User mode agent only | 4.18 | ✓ | — |
| | RHCOS* x86_64 User mode agent only | 4.19 4.20 4.21 | in agent versions 9.1.1 and later | — |
| | RHCOS* x86_64 User mode agent only | 4.22 | ✓ | — |
| SUSE Rancher Kubernetes Engine 2 (RKE2) | SUSE Rancher Kubernetes Engine 2 (RKE2) | 1.28 | ✓ | — |
| Talos | Talos | 1.8.3 | ✓ | — |

**Note:**
* In Google Container-Optimized OS release 100 and earlier, where the FANOTIFY EXEC flag is not supported, the Kernel configuration may be partial for the user mode agent to properly function. In such cases, the agent will fallback to asynchronous mode.
* In RHCOS version 4.12 and earlier, the Kernel configuration may be partial for the user mode agent to properly function. In such cases, the agent will fallback to asynchronous mode.
