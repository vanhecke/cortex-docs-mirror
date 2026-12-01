---
description: >-
  View the Kubernetes platforms that are supported with standard Cortex XDR
  agents, Cloud-optimized XDR Sensor, and the Kubernetes Connector.
tags:
  - cortex-xdr-agent
  - cortex-xdr
---

# Kubernetes platforms supported

These tables show the Kubernetes platform versions that have been compatibility tested. The table shows the latest version that has been tested. All versions that are not EOL, up to the latest version tested for compatibility are supported.

For installation instructions refer to Cortex XDR Agent for Linux → Install the Cortex XDR Agent for Kubernetes Hosts in the latest [Cortex XDR agent admin guide](https://app.gitbook.com/s/YhAQu4OiCd3X2NZv62G3/).

<table data-search="false"><thead><tr><th width="40"></th><th width="385.91796875">LINUX KUBERNETES PLATFORM</th><th width="120.990234375">VERSION</th><th width="210">STANDARD</th><th width="208.404296875">CLOUD OPTIMIZED</th></tr></thead><tbody><tr><td colspan="2">Unmanaged Kubernetes (k8s)</td><td>1.30</td><td>✓</td><td>—</td></tr><tr><td colspan="5">Amazon Elastic Kubernetes Service (EKS)</td></tr><tr><td rowspan="2"></td><td>BottleRocket OS x86_64<br>User mode agent only</td><td>1.36</td><td>✓</td><td>✓</td></tr><tr><td>BottleRocket OS aarch64<br>User mode agent only</td><td>1.36</td><td>✓</td><td>✓</td></tr><tr><td colspan="5">Microsoft Azure Kubernetes Service (AKS)</td></tr><tr><td></td><td>CBL-mariner 2 x86_64</td><td>1.36</td><td>✓</td><td>✓</td></tr><tr><td colspan="5">Google Kubernetes Engine (GKE)</td></tr><tr><td rowspan="2"></td><td>Google Container-Optimized (COS)<sup>*</sup> x86_64<br>User mode agent only</td><td>1.36</td><td>✓</td><td>✓</td></tr><tr><td>Google Kubernetes Engine (GKE) Autopilot</td><td>1.36</td><td>✓</td><td>—</td></tr><tr><td colspan="2">Oracle Kubernetes Engine (OKE)</td><td>1.33</td><td>✓</td><td>—</td></tr><tr><td colspan="5">Red Hat Openshift Container Platform (OCP)</td></tr><tr><td rowspan="3"></td><td rowspan="3">RHCOS<sup>*</sup> x86_64<br>User mode agent only</td><td>4.18</td><td>✓</td><td>—</td></tr><tr><td><p>4.19</p><p>4.20</p><p>4.21</p></td><td>in agent versions 9.1.1 and later</td><td>—</td></tr><tr><td>4.22</td><td>✓</td><td>—</td></tr><tr><td colspan="2">SUSE Rancher Kubernetes Engine 2 (RKE2)</td><td>1.28</td><td>✓</td><td>—</td></tr><tr><td colspan="2">Talos</td><td>1.8.3</td><td>✓</td><td>—</td></tr></tbody></table>

{% hint style="info" %}
### Notes

* In Google Container-Optimized OS release 100 and earlier, where the FANOTIFY EXEC flag is not supported, the Kernel configuration may be partial for the user mode agent to properly function. In such cases, the agent will fallback to asynchronous mode.
* In RHCOS version 4.12 and earlier, the Kernel configuration may be partial for the user mode agent to properly function. In such cases, the agent will fallback to asynchronous mode.
{% endhint %}
