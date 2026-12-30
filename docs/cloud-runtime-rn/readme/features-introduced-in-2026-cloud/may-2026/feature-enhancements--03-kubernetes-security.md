# Feature Enhancements

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2026 > May 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/may-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-runtime
Part: 3 of 3
### Kubernetes Security

- Unified Kubernetes cluster management: Manage your infrastructure from a single, streamlined interface. You can now access all controls directly from the Kubernetes Clusters page instead of navigating legacy connectivity screens. We consolidated these tools into a unified view to simplify your workflow and remove unnecessary navigation steps.
- Enhanced security and deployment for Kubernetes Connectors: **Private registry support**: You can now pull images directly from private container registries.
- Enhanced security and deployment for Kubernetes Connectors: **GitOps integration**: The standalone installer now fully supports GitOps workflows.
- Enhanced security and deployment for Kubernetes Connectors: **Least privilege enforcement**: Restrict connector management to specific namespaces rather than the entire cluster. We have narrowed the access scope and removed unnecessary secret creation permissions to better protect your environment.
- Tag Kubernetes endpoints instantly: Automate your security deployment. Our new tag support for Kubernetes lets you seamlessly associate XDR security profiles with specific connectors during configuration.
- Enhanced KSPM Graph: We've introduced several design improvements to the KSPM Graph focused on streamlining your user experience. You can now more intuitively explore the relationships between your workloads, nodes, and cloud resources to seamlessly map and manage your cluster topology and security posture.
- Maintain system availability: Maintain system availability during unexpected disruptions. You can now choose whether to allow or block requests if the admission controller is unreachable. We added a Failure Policy setting to give you full control over your environment's stability.
- On-demand Kubernetes cluster scans: Secure your environment instantly. You no longer have to wait for scheduled cycles to evaluate newly deployed resources, including your inventory, containers, and nodes. We added a Request Scan button and API support so you can trigger on-demand cluster scans and see results in minutes.
- Optimized resource usage: Optimize system performance by eliminating redundant security scans. Your devices run more efficiently because the XDR agent automatically disables Adaptive Vulnerability Assessment (AVA) when a KSPM connector is deployed. The KSPM posture module now handles the AVA scan directly to save local resources.

### XDR Collectors

**XDR Collectors 1.5.2:** Windows 1.5.2.2326 and Linux 1.5.2.2173

**XDR Collectors 1.4.3:** Windows 1.4.3.1686

| FEATURE | DESCRIPTION |
| --- | --- |
| XDR Collectors 1.5.2 and 1.4.3 | This release includes performance improvements and bug fixes. |
