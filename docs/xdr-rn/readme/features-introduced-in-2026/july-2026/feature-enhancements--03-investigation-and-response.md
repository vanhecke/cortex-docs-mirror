# Feature Enhancements

Path: Cortex XDR 6.x Release Information > Release Information > Features introduced in 2026 > July 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-6.x-rn/readme/features-introduced-in-2026/july-2026/feature-enhancements
Products: cortex-xdr
Part: 3 of 3
### Investigation and Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Centralized Identity Security for domain controllers | Simplify your security management with the new Identity Profile to streamline the configuration and enforcement of identity security policies across Windows Domain Controllers. Monitor LDAP protection, dynamic risk-based Conditional Access Policies (CAP), and proactive Active Directory (AD) using the purpose-built unified hub. Requires the ITDR add-on. |
| Manage case team members and access | Gain clear visibility into who is actively working on an investigation and enforce strict access controls for cases containing sensitive context. Security investigations require cross-functional collaboration across multiple teams and users. With this update, you can now capture all participating individuals and user groups while ensuring sensitive context is accessible only to designated team members. |
| Enhanced case SLA tracking and reporting | Elevate your compliance reporting and case prioritization with fully integrated Case SLAs and advanced XQL querying capabilities. You can now track real-time SLA metrics directly from the case header and table views, while utilizing custom fields and out-of-the-box resolution timers to ensure organizational KPIs are met. Additionally, new XQL support allows you to search, filter, and report on SLA data, such as breach status and remaining time, to quickly surface at-risk cases. |
| Enhanced detection logic with rule and policy metadata | Accelerate triage and investigation by instantly tracing detections back to their underlying logic with newly added rule and policy metadata. You can now analyze and filter issues and findings by specific detection sources with direct links to rule and policy details. |
| Case experience improvements | Work cases faster and more effectively with usability enhancements designed to streamline your everyday investigation workflow. You can now expand the grouping graph to full screen, navigate between issues in the issue feed the same way as the issue table, and group issues in the issue feed by data source. Additionally, asset group names and asset tags are now natively exposed for use in cases and XQL searches, while the resolution center automatically opens to the first tab containing tasks to help you jump straight into remediation. |
| Issue export optimization | To ensure fast, reliable downloads, the issues TSV export is now capped at a maximum of 50k issues per export. |
| AI tool visibility in the causality chain | Accelerate your investigations by identifying and highlighting usage of AI tools within the causality chain. The causality chain now features visual indicators for AI-driven processes across Windows and Mac. Beyond a simple visual flag, each indicator provides specific context to identify the exact AI tool detected, giving analysts the immediate clarity needed to triage incidents faster. |
| Filter issues by resolution SLA and resolution timer in XQL | Query and filter issues by their resolution service-level agreement (SLA) and resolution timer values using Cortex Query Language (XQL). We now expose the Resolution SLA and Resolution Timer as filterable XQL fields. The Resolution SLA and Resolution Timer XQL schemas also include derived fields, so you can build queries, correlation rules, and dashboards that track whether issues are resolved within their defined SLA goals. |

### Marketplace Content Changes

| FEATURE | DESCRIPTION |
| --- | --- |
| Built-in Cortex automation commands | Execute essential playbook commands instantly without manual setup overhead. Built-in commands replace the older **Core Investigation and Response** and **Cortex Platform - Core** integrations while maintaining full functionality and improving performance. |

### Vulnerability Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Active Vulnerability Findings Over Time widget | Track active vulnerability findings over the last 6 months in the new Active Vulnerability Findings Over Time widget on the Vulnerability Management dashboard. Requires the Exposure Management add-on. |
| Streamlined Resolution Actions | We’ve updated the Vulnerability Issues side-panel to introduce Resolution Actions, providing a unified and consistent remediation experience across both individual issues and broader cases. When an immediate patch isn’t viable, the side-panel now surfaces approved compensating controls as a valid Resolution Action to help you mitigate risk safely. Speed up your incident response with clear, prescriptive guidance—whether that means launching a dedicated automation playbook or following step-by-step manual instructions.  Recommendations are also provided at the case level, giving you access to full operational context without needing to pivot between screens. Requires the Exposure Management add-on. |
| Remediate Zero Day threats faster | Enhancements to the Vulnerability Management list view help you isolate and triage global attack surface events and major zero-day events, with greater speed. You can now easily filter vulnerabilities to focus exclusively on high-priority, newly identified emerging threats. For security events associated with multiple vulnerabilities, you can drill down to filter by a single, specific vulnerability, giving you granular visibility. Requires the Exposure Management add-on. |
| Improved Kubernetes context for Vulnerability Findings | Vulnerability findings for Kubernetes Resource asset types now include dedicated Kubernetes metadata, providing you deeper visibility into containerized environments. You can view and filter by fields such as, Cluster, Namespace, Namespace Label across the UI, XQL, and the Public API (PAPI). This enhancement provides the granular context needed to quickly isolate vulnerabilities by specific environments or microservices. Requires the Exposure Management add-on. |
| Redesigned Vulnerability Findings side panel | We have redesigned the Vulnerability Findings side-panel to put critical context right at your fingertips. Evidence fields are now front and center, giving you insight into exactly why a vulnerability was detected including additional extraction, normalization, and display of detection evidence from all Cortex scan sources. |
Surfacing the detection logic, allows you to reduce the time spent investigating false positives or searching for root causes. The revamped interface allows you to assess the risk and context of a findings at a glance, accelerating your mean time to remediation (MTTR). Requires the Exposure Management add-on.
                                                          |

### XDR Collectors

**XDR Collectors 1.5.3:** Windows 1.5.3.2503 and Linux 1.5.3.2371

**XDR Collectors 1.4.3:** Windows 1.4.3.1686

| FEATURE | DESCRIPTION |
| --- | --- |
| XDR Collectors 1.5.3 upgrade | Protect your environment with the latest security enhancements and system stability. Cortex XDR now supports XDR Collectors version 1.5.3.XXXX for Windows and version 1.5.3.XXXX for Linux. |
| Upgraded Winlogbeat | Cortex XDR now supports version 9.3.2 Winlogbeat for 64-bit XDR Collectors. Live 64-bit XDR Collectors receive this update automatically, while 32-bit XDR Collectors remain unaffected, as this independent update is not tied to any specific XDR Collectors version. |
