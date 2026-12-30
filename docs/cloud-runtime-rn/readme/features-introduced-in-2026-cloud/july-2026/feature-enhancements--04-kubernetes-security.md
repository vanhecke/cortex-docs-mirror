# Feature Enhancements

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2026 > July 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/july-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-runtime
Part: 4 of 4
### Kubernetes Security

**Streamline onboarding for Kubernetes real-time protection**
- DESCRIPTION: • See your XDR agent version instantly. The K8s Connector now displays your agent version alongside the bundle version.• Skip manual platform selection. The connector automatically detects your node platform type: Standard, Bottlerocket OS, Google Container-Optimized OS, or OpenShift.

****
- DESCRIPTION: 

**Introducing Kubernetes Pods in Cortex Cloud**
- DESCRIPTION: Protect Kubernetes Pods from misconfigurations. Kubernetes Pods deployed directly, or modified by other webhooks after their controller was approved, previously bypassed all compliance and image-trust checks. We now provide complete Kubernetes Pod support across inventory tracking, detailed asset visibility, compliance scanning, admission control prevention, and comprehensive container inspection. This closes critical security gaps identified by customers running workloads directly as pods instead of through controllers.• **Pods in Cortex Cloud inventory**: Cortex Cloud now provides a dedicated asset page for Kubernetes Pods in the inventory. The Kubernetes Pods page includes a relationship graph that shows how a pod connects to related Kubernetes resources. Pods are now available on **Search Graph** as well for discovery and investigation.• **Containers table**: Added a new **Containers** tab for Kubernetes Pod Group assets in Cortex Cloud Inventory, providing complete visibility into pod composition and container details. Use the Kubernetes Pod to investigate the security posture of individual pods and the containers that run in each pod.• **Collection & Modeling**: Implemented pod collection in the inventory with performance optimization for large clusters and pod-to-runtime-image relationships for complete asset tracking. This supports both K8s Connector agent and K8s Agentless deployments.• **Compliance & Rules**: Added Kubernetes Pod support to the compliance views, including system-rule validation for pod-scoped rego rules. This enables compliance checks on pods alongside traditional workload controllers. Custom compliance rules now support pods.• **Prevention & Admission Control**: Kubernetes Pods are now supported as part of CWP rules and policies, enabling the admission controller to block non-compliant pods and prevent misconfigurations at creation time.
A Kubernetes Pod Group asset represents all the identical pod replicas of a Kubernetes workload in a single unique inventory asset. The uniqueness is derived by the Kubernetes workload owner unique identifier.
 |
| Cluster deployment method visibility                      | Understand how your clusters are being connected and scanned by Cortex Cloud. The cluster inventory now displays the deployment method (Agentless, Connector or None) for each cluster, along with connectivity status. This gives you immediate visibility into your scanning infrastructure and helps you identify which clusters are using agentless scanning versus connector-based approaches and which clusters are not connected at all.
|
| Agentless Kubernetes security for GCP and Azure           | Automatically onboard and secure all Kubernetes clusters across your GCP and Azure accounts without manual deployment. Monitor cluster inventory, vulnerabilities, malware, secrets, and misconfigurations, automatically discovering new clusters as they are added to your account.
|

### Marketplace Content Changes

| FEATURE | DESCRIPTION |
| --- | --- |
| Built-in Cortex automation commands | Execute essential playbook commands instantly without manual setup overhead. Built-in commands replace the older Core Investigation and Response and Cortex Platform - Core integrations while maintaining full functionality and improving performance. |
| Unified AWS cloud security automation | Consolidate your AWS cloud security management into a single comprehensive content pack to streamline operations. The updated AWS cloud pack now includes coverage for security services, eliminating the need to deploy multiple separate packs for AWS CloudWatch Logs, Systems Manager, and Network Firewall. |

### Serverless

| FEATURE | DESCRIPTION |
| --- | --- |
| Enhance security visibility for serverless layers | Secure your serverless architecture by gaining full visibility into vulnerabilities hidden within your shared code dependencies. The Vulnerabilities tab in your Lambda function now includes a Layers view, which breaks down security issues present in your reusable component packages. This allows you to quickly identify and update vulnerable Layers, instantly securing all associated functions. |

### Vulnerability Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Active Vulnerability Findings Over Time widget | Track active vulnerability findings over the last 6 months in the new Active Vulnerability Findings Over Time widget on the Vulnerability Management dashboard. |
| AI-powered Remediation Guidance | Turn vulnerability findings into actionable commands with AI-driven, step-by-step guidance. See recommended fixes, verified vendor patch links, and risk-reducing workarounds, so your team can act faster with less manual research. |
| Streamlined Resolution Actions | We’ve updated the Vulnerability Issues side-panel to introduce Resolution Actions, providing a unified and consistent remediation experience across both individual issues and broader cases. When an immediate patch isn’t viable, the side-panel now surfaces approved compensating controls as a valid Resolution Action to help you mitigate risk safely. Speed up your incident response with clear, prescriptive guidance—whether that means launching a dedicated automation playbook or following step-by-step manual instructions.  Recommendations are also provided at the case level, giving you access to full operational context without needing to pivot between screens. |
| Remediate Zero Day threats faster | Enhancements to the Vulnerability Management list view help you isolate and triage global attack surface events and major zero-day events, with greater speed. You can now easily filter vulnerabilities to focus exclusively on high-priority, newly identified emerging threats. For security events associated with multiple vulnerabilities, you can drill down to filter by a single, specific vulnerability, giving you granular visibility. |
| Improved Kubernetes context for Vulnerability Findings | Vulnerability findings for Kubernetes Resource asset types now include dedicated Kubernetes metadata, providing you deeper visibility into containerized environments. You can view and filter by fields such as, Cluster, Namespace, Namespace Label across the UI, XQL, and the Public API (PAPI). This enhancement provides the granular context needed to quickly isolate vulnerabilities by specific environments or microservices. |
| Redesigned Vulnerability Findings side panel | We have redesigned the Vulnerability Findings side-panel to put critical context right at your fingertips. Evidence fields are now front and center, giving you insight into exactly why a vulnerability was detected including additional extraction, normalization, and display of detection evidence from all Cortex scan sources. |
Surfacing the detection logic, allows you to reduce the time spent investigating false positives or searching for root causes. The revamped interface allows you to assess the risk and context of a findings at a glance, accelerating your mean time to remediation (MTTR).
                                                          |

### XDR Collectors

**XDR Collectors 1.5.3:** Windows 1.5.3.2503 and Linux 1.5.3.2371

**XDR Collectors 1.4.3:** Windows 1.4.3.1686

| FEATURE | DESCRIPTION |
| --- | --- |
| XDR Collectors 1.5.3 upgrade | Protect your environment with the latest security enhancements and system stability. Cortex Cloud now supports XDR Collectors version 1.5.3.XXXX for Windows and version 1.5.3.XXXX for Linux. |
| Upgraded Winlogbeat | Cortex Cloud now supports version 9.3.2 Winlogbeat for 64-bit XDR Collectors. Live 64-bit XDR Collectors receive this update automatically, while 32-bit XDR Collectors remain unaffected, as this independent update is not tied to any specific XDR Collectors version. |
