# Feature Enhancements

Path: Cortex XDR 6.x Release Information > Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-6.x-rn/readme/features-introduced-in-2026/november-2026/feature-enhancements
Products: cortex-xdr
Part: 3 of 3
### Endpoint Security

**Agent downgrade for Windows**
- DESCRIPTION: Recover Windows endpoints from a problematic agent version by rolling them back to a version you know is stable. You can downgrade one endpoint at a time, up to 200 endpoints from the Action Center, or up to 2,000 endpoints through the public API.

**Custom YARA file scanning**
- DESCRIPTION: Hunt for threats across your Windows endpoints using the detection logic your team trusts. Import custom YARA rules, run on-demand file system scans from the Action Center or the API, and review every rule match with full file and host detail.

**Protect Tanzu TAS workloads**
- DESCRIPTION: Protect your Tanzu Application Service (TAS) environments with the same threat prevention and response you already use on Linux hosts. Generate a Tanzu tile installer from Cortex XDR, deploy the agent to Diego Cells, and apply your existing Linux profiles and endpoint actions such as malware scans and forensics triage. Cortex XDR captures the TAS application, organization, space, and Diego cell behind each endpoint event, so you can tell which application an activity belongs to instead of reading it as unattributed container data. Each Diego Cell also appears in your asset inventory and is scanned for vulnerabilities, with findings tagged by TAS foundation, organization, and space so you can filter your vulnerability dashboards by those fields.

**Cloud-Optimized Linux agent**
- DESCRIPTION: A new eBPF-based agent type built for cloud workflows - Cortex XDR delivers lightweight runtime security for Linux and Kubernetes.

**Agent Type Selection**
- DESCRIPTION: Match the agent to each workload by choosing the agent type when you build an installer: select Standard, Cloud Optimized (Linux), or Targeted in the installation wizard, and view the agent type for every package in the installers table. Endpoint profiles now display Standard, Cloud Optimized, and Targeted tabs, each listing only the protection modules that apply to that agent type.

**Tabbed policy view**
- DESCRIPTION: Zero in on the policies for one platform at a time. The Policies page now groups rules into tabs by platform with a count on each tab, while keeping policy ordering, filtering, import, and the risky profile indicator.

**Asset filtering improvement**
- DESCRIPTION: Find assets quickly in environments with millions of endpoints. Asset table filters now include "Starts with" as the first option, which returns results much faster than a "Contains " search on large inventories.

**Application control for endpoints**
- DESCRIPTION: Block untrusted applications from running on your Windows and macOS endpoints. The Cortex XDR agent now enforces policies you define to control which applications are allowed to run. Requires the XDR ONE or AES license.

**Extended AIDR Visibility & Control for Unhooked AI Agents**
- DESCRIPTION: On Windows and macOS, Cortex XDR ONE now brings deep AIDR visibility and runtime enforcement to AI agents operating without native hooks.*Requires the XDR ONE license.*

****
- DESCRIPTION: 

**Linux agentic endpoint security**
- DESCRIPTION: Protect your Linux endpoints with the same agentic security you already run on Windows and macOS. Agentic Endpoint Security (AES) now runs on Linux.*Requires the XDR ONE or AES License.*

****
- DESCRIPTION: 

**Enhanced kubernetes and cloud issue metadata**
- DESCRIPTION: Triage issues from Linux workloads with the full cloud and cluster context attached. Issues raised by the Linux agent now carry the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance.

**Linux anti-tampering protection**
- DESCRIPTION: Stop attackers from disabling your Linux endpoint protection. Enable XDR Agent Tampering Protection in the Linux agent settings profile to block attempts to terminate, debug, or modify the agent and its files, with separate controls for each protection type.

**Azure Container Apps runtime protection**
- DESCRIPTION: Extend vulnerability management, compliance, runtime drift detection and real-time protection to Azure Container Apps.

**AI-powered script protection**
- DESCRIPTION: Catch malicious scripts that signatures miss by examining them with a Cortex AI language model on the endpoint. Turn on Cortex AI Language Model Examination in your malware profile to analyze PowerShell, JScript, and Visual Basic files on Windows and macOS, or other script types through the new Generic File Types module.

**Suppress disable prevention issues**
- DESCRIPTION: Silence issues for activity you have already vetted. When you create a disable prevention rule, you can now suppress both the issue and the endpoint pop-up for the matched process. A new column in the rules table shows this setting per rule. Requires Cortex XDR agent 9.4 or later.

**Improved blocking capabilities for malicious Android apps**
- DESCRIPTION: Stop users from interacting with Android apps that Cortex XDR agent has detected as malicious. On devices under mobile device management (MDM), the agent hides the app, ending its processes and removing its icon from the launcher; on unmanaged devices, it pushes the app to the background.

**Secure QR code scanning**
- DESCRIPTION: On iOS and Android, avoid phishing sites hidden behind QR codes by checking a link before it opens. Scan a code with the in-app camera or from a saved image, and the app traces the full redirection chain and warns you about malicious or phishing destinations before your browser loads them. You see every redirect the link passes through and whether each one is safe.

**Report false positive detections**
- DESCRIPTION: Android users can now report a false positive from the App Info screen. This sends the app details to an administrator for review. If the administrator allowlists the app, it is unblocked automatically.

### Exposure Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Control effectiveness on findings | Focus remediation on the vulnerabilities that your existing defenses do not already cover. Vulnerability findings now show a Control Effectiveness column, and the finding details list the security and compensating controls that apply, including endpoint protection and any next-generation firewall you register as a control. Control Effectiveness is only available when the Asset is determined to be Internet Exposed.Requires the Exposure Management add-on. |
|  |  |
| NGFW Protection Coverage | Understand which vulnerabilities are already protected by your Palo Alto Networks firewalls. Cortex Exposure Management maps NGFW rules and Threat Prevention profiles to asset and vulnerability findings, validates active exploit protection, and recommends updates where coverage is incomplete.Requires the Exposure Management add-on. |
|  |  |
| Advanced Network Scanning Details | This new view significantly improves visibility into the Network Scanner to help better understand recent scanning activity, host behavior, and credential use.Requires the Exposure Management add-on. |
|  |  |
| XDR Virtual Patching for Exposure Management | Protect vulnerable applications when patching and downtime are not an option. The Cortex XDR agent selectively blocks malicious traffic with high precision and minimal performance impact using active vulnerability data to activate targeted threat prevention signatures. Available in private preview.Requires an Exposure Management add-on. |
|  |  |

### Extended Analytics Detection Coverage

| FEATURE | DESCRIPTION |
| --- | --- |
| Kubernetes Sensitive File Access Analytics | Identifies adversaries accessing sensitive files in Kubernetes environments, including service account tokens, secrets, mounted configuration, kubelet credentials, container runtime sockets, host filesystem mounts, and system logs. The suite surfaces uncommon file-access patterns, exposing reconnaissance, credential theft, container escape to the host, and lateral-movement techniques while filtering out routine workload, node, and operator activity. |
| Container Runtime Socket Abuse Analytics | Exposes adversaries abusing exposed container runtime sockets in Kubernetes environments. The suite covers the attack lifecycle through the runtime API: reconnaissance, remote code execution, data exfiltration, and changes to container configuration and state. |
| QR Code | An email tag that indicates the presence of a QR code within a message. This tag strictly highlights its existence and does not imply that the QR code or its destination is malicious. |
| Released From Quarantine | Indicates a message was previously quarantined, then subsequently released for delivery and collected from the recipient’s mailbox. |
| NHI Analytics | Surfaces malicious activity involving Non-Human Identities(NHI). We added NHI Analytics to analyze behavioral baselines and anomalies across different cloud environments and identity providers. |
| Salesforce | Flags attack attempts within Salesforce. The suite uncovers a broad range of different sub-techniques, such as suspicious authentications, application installations, data exfiltration, privileged permissions assignment unauthorized policy modification. The suite uses dynamic baselines and anomaly scoring to provide comprehensive analytics, identifying abnormal user activity patterns. |
| Slack | A novel analytics-based detection suite tailored to Slack Enterprise+. It detects suspicious authentications, data collection, external communication, and external file sharing within Slack Enterprise+ based on advanced behavioral baselines and audit log analysis of user activity. |
| EDR Linux Evasion | Reveals uncommon attempts to evade defenses, impair security controls, execute payloads, and erase traces of malicious activity in Linux environments. Behavioral baselines suppress routine administrative and infrastructure noise while exposing shell-history manipulation, remote process-memory modification through ProcFS, suspicious execution from world-writable directories, and rare changes that flush firewall rules or enable port forwarding. This suite highlights activity associated with sophisticated adversaries, webshells, malicious cron jobs, and scripts attempting fileless execution, unauthorized network access, or artifact removal. |
| NDR FTP Analytics | Monitors baseline FTP traffic to flag anonymous access, massive file uploads, and session anomalies. |
| AI Insight Fusion Analytics | Leveraging AI-driven correlation, this analytics suite combines individually low-fidelity signals into high-confidence threat combinations. When multiple specific insights trace back to a single actor or causality, correlated events will now be escalated into cases. |
| Malicious Package Analytics | Identifies malicious activity stemming from compromised Node.js dependencies, including software supply chain attacks. By monitoring package behavior across process execution, file system access, and network traffic, the suite detects compromised components attempting credential theft, data exfiltration, or unauthorized access. |
| Virtualization Analytics | Spotlights threats targeting VMware ESXi and vCenter environments. This solution highlights anomalous command executions linked to hypervisor-specific ransomware, defense evasion tactics, security control tampering, unauthorized persistent and administrative access, as well as destructive operations directed at virtual machines. |

### Identity Threat Detection & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| macOS Conditional Access pop-ups | Stop risky credential use on Mac endpoints before it succeeds. When a Conditional Access Policy blocks an identity request or requires multifactor authentication, macOS users now see the same interactive Cortex XDR agent pop-up Windows users receive, and can confirm the action or report it as suspicious. |
| Entra ID MFA step-up | Challenge risky authentications with the multi-factor provider you already run. Add Microsoft Entra ID as a data source with the Identity Prevention capability, then select it as the MFA provider when you create a conditional access rule. |

### Investigation & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Cortex initiatives | Track proactive goals alongside your case work. Create initiatives in a new case domain with dedicated experiences that gathers matching Posture issues and updates as new matches arrive. |
| AI causality summary | Understand a complex attack chain in seconds instead of reading the full process tree. Open the AI Causality Summary tab on a causality card to get a plain-language description of what ran, in what order, under which user, and how the product responded, with thumbs-up or thumbs-down feedback on each summary. |
| Agents as Collaborators | Turn AI agents from isolated assistants into active members of the SOC team. Analysts can now work side by side with agents on cases, offloading tasks, and monitoring the agent’s contribution via investigation history and agent activity logs within a seamless collaboration experience. |
| Identity Security dashboard | Prioritize identity risk across your cloud, SaaS, and on-premises environments from a single view. The Identity Security dashboard ranks your highest-risk identities by case severity and shows open case trends alongside conditional access attempt outcomes. |
| External grouping artifact | Group third-party alerts into cases. Correlation rules now accept a External Grouping Artifact ID and Type values that influence case grouping. |

### Managed Services

| FEATURE | DESCRIPTION |
| --- | --- |
| Export managed services data | Take managed service records out of Cortex XDR for your own reporting and review. You can now export the data shown in the Managed Services tab, and each export is captured in the audit log. |

### MSSP/Multi-Tenant

| FEATURE | DESCRIPTION |
| --- | --- |
| Cross-tenant role-based access | Limit what a managing parent tenant can do inside each child environment. Child tenants define granular roles and grant the parent only the permissions it needs, replacing the blanket instance admin access previously used across multi-tenant and managed security service provider (MSSP) deployments. |

### Threat Intelligence

| FEATURE | DESCRIPTION |
| --- | --- |
| Third party threat intel support | Build a broader picture of threats by combining your own third-party intelligence feeds with Unit 42 intelligence in a single indicator set. You can now ingest and enrich IP, domain, URL, and file indicators from marketplace feed integrations, and see which source each indicator came from. Requires the XTI add-on. |
| Retroactive indicator hunting | Uncover attacks that entered your environment before you knew an indicator was malicious. Adding or changing a retrohunt indicator rule triggers a search of your historical event data over a 30-day lookback window, and the resulting issues carry the matching source events as evidence, with event context. Requires the XTI add-on. |
| XTI threat intelligence automation | Automate threat intelligence workflows against the full Extended Threat Intelligence (XTI) data model. New scripts allow you to look up information on threat actors, malware families, and reports, as well as update indicators. You can integrate these scripts directly into your playbooks to operationalize your XTI data. Additionally, onboarding third-party feed and enrichment integrations will automatically merge external indicators with your existing indicator data. Requires the XTI add-on. |
| Threat-aware AI case summaries | See which malware may be involved in a case as soon as you open it. AI-generated case summaries now include the malware families associated with indicators in the case, drawn from Extended Threat Intelligence (XTI). Requires the XTI add-on. |
| Threat context on vulnerabilities | Judge how urgent a vulnerability is by seeing which adversaries actually use it. Open a CVE and a new Associations tab shows the threat actors and malware families linked to it, using the same tables and filters as the Threat Intel Library. Requires the XTI add-on. |

### Vulnerability Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Fix-Oriented Vulnerability Policies | Turn vulnerability findings into more manageable remediation tasks. New policies aggregate CVEs that can be resolved with the same fix into a single issue, reducing ticket volume and helping teams systematically remediate more effectively. Available as a limited GA; contact your account team for access. |
| ServiceNow vulnerability response integration | Track and remediate Cortex XDR vulnerability findings inside your existing ServiceNow workflows. Findings now include the container image repository, registry, and digest, plus Kubernetes cluster and namespace, so ServiceNow Vulnerability Response and Container Vulnerability Response can assign and prioritize the right work. |

### XDR Collectors

**XDR Collectors 1.5.3:** Windows 1.5.3.2503 and Linux 1.5.3.2371

**XDR Collectors 1.4.3:** Windows 1.4.3.1686

| FEATURE | DESCRIPTION |
| --- | --- |
| XDR Collectors 1.5.3 and 1.4.3 | This release includes performance improvements and bug fixes. |

### XQL

| FEATURE | DESCRIPTION |
| --- | --- |
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
| XQL export format options | Get query results into your downstream tools without manual conversion. When you export XQL results, you can now choose JSON or TSV output and apply GZIP compression. Very large result sets compress automatically so the download completes reliably. |
| XQL autocomplete control | Build multi-line queries without fighting the suggestion menu. A new server setting lets you accept Cortex Query Language (XQL) autocomplete suggestions with Tab only, so Enter inserts a new line instead of a suggestion. |
| New Math Functions in XQL | Accelerate your investigations and reduce manual errors with our expanded XQL math toolkit. New functions like max_by and min_by eliminate follow-up searches by returning peak records instantly, while tanh normalizes unbounded counts so outliers cannot dominate rankings. Additionally, tools like atan2 calculate true bearings from two values rather than simple ratios. To enable these advanced calculations directly within your initial query, we have added 13 new math functions to XQL across three categories:• Selection: max_by, min_by• Hyperbolic: sinh, cosh, tanh, coth, sech, csch• Inverse: asinh, acosh, atanh, atan, atan2 |
|  |  |
