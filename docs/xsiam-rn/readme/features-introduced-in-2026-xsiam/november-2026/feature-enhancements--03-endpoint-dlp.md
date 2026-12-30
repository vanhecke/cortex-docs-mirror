# Feature Enhancements

Path: Cortex XSIAM Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-rn/readme/features-introduced-in-2026-xsiam/november-2026/feature-enhancements
Products: cortex-xsiam
Part: 3 of 4
### Endpoint DLP

| FEATURE | DESCRIPTION |
| --- | --- |
| Richer DLP file details | Spot suspicious data movement by seeing how recently a sensitive file changed and whether someone disguised its file type. The File section of the DLP issue card now shows the file creation time, the last modification time, and the original file type. |
| Expanded local application coverage | Close data exfiltration gaps across more of the applications your users run every day. Data loss prevention policies now cover Telegram Lite, curl, netcat, Signal, Claude Desktop, Microsoft Copilot, Cursor, and Microsoft Outlook on Windows and macOS. |
| Reliable file evidence retrieval | Investigate data loss incidents with complete evidence, even after someone changes or deletes the original file. You can now retrieve the file involved in a blocked or reported data-in-motion issue, including when multiple copies of that file exist. |
| Minimum pattern occurrence threshold | Focus your data classification on the files that hold sensitive data in volume. You can now require a minimum number of pattern occurrences before a file matches a data profile condition, so a file with only a few matches is not classified. |
| File share data protection | Stop sensitive files from leaving your endpoints when users move them to external network file shares. Select File Share as a destination channel in data-in-motion rules to block, report, or allow transfers from Windows and macOS endpoints. This covers shared folders and mapped network drives hosted on another machine. The File Share channel applies only to outgoing transfers to external file shares. Each issue will record the file share destination path alongside the file evidence. |
| Endpoint DLP executive dashboard | Track sensitive data leaving your endpoints and Endpoint DLP module deployment coverage from a single view. The new Endpoint DLP Dashboard (Data Security > Endpoint DLP Dashboard) shows unresolved DLP issues by severity, DLP module and web extension coverage across endpoints, top data profiles and egress vectors by channels / applications and their issue count and blocked or reported files data volume over time. |
| Per-tab web account visibility | Catch sensitive data leaving through personal accounts in the browser. Endpoint DLP now identifies the signed-in account for each Google Workspace and Microsoft 365 tab, records it on the issue card as the Web User, and applies your enforcement rules to that account. |

### Endpoint Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Agent downgrade for Windows | Recover Windows endpoints from a problematic agent version by rolling them back to a version you know is stable. You can downgrade one endpoint at a time, up to 200 endpoints from the Action Center, or up to 2,000 endpoints through the public API. |
| Suppress disable prevention issues | Silence issues for activity you have already vetted. When you create a disable prevention rule, you can now suppress both the issue and the endpoint pop-up for the matched process. A new column in the rules table shows this setting per rule. Requires Cortex XDR agent 9.4 or later.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Azure Container Apps runtime protection | Extend vulnerability management, compliance, runtime drift detection and real-time protection to Azure Container Apps. |
| Agent AI script examination | Catch malicious scripts on the endpoint even when no signature exists. The Cortex XDR agent examines script files with a local Cortex AI language model on Windows and macOS, and a new Generic File Types module in the Malware profile controls the action taken.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Cloud-Optimized Linux agent | A lightweight eBPF Cortex sensor designed specifically for Linux cloud workloads and Kubernetes deployments.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Agent Type Selection | Match the agent to each workload by choosing the agent type when you build an installer: select Standard, Cloud Optimized (Linux), or Targeted in the installation wizard, and view the agent type for every package in the installers table. Endpoint profiles now display Standard, Cloud Optimized, and Targeted tabs, each listing only the protection modules that apply to that agent type. |
| Tabbed policy view | Zero in on the policies for one platform at a time. The Policies page now groups rules into tabs by platform with a count on each tab, while keeping policy ordering, filtering, import, and the risky profile indicator.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| AI-powered behavioral threat protection | Cortex XSIAM brings AI-powered protection to Windows. By learning from real-world attacks, it monitors active threats to stop malicious behavior across all your devices.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Agentic Endpoint Security pairing | Manage Agentic Endpoint Security from the tenant you already use. If you purchased the standalone AES license, you can now pair your Cortex AES tenant with your Cortex XSIAM tenant. After pairing, the Agentic Endpoint Security module appears in Cortex XSIAM, and you can run AES capabilities on your existing Standard agents.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. Also requires standalone AES license. |
|  |  |
| Cloud context on issues | Triage container threats without pivoting to another tool. Issues raised by the cloud-optimized Linux agent now include an Environment Details section showing the cluster, namespace, pod, container image, and the cloud provider, region, account, and instance behind the workload.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Custom YARA file scanning | Hunt for threats across your Windows endpoints using the detection logic your team trusts. Import custom YARA rules, run on-demand file system scans from the Action Center or the API, and review every rule match with full file and host detail.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Enhanced kubernetes and cloud issue metadata | Triage issues from Linux workloads with the full cloud and cluster context attached. Issues raised by the Linux agent now carry the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance. |
| Suppress disable prevention issues | Silence issues for activity you have already vetted. When you create a disable prevention rule, you can now suppress both the issue and the endpoint pop-up for the matched process. Requires Cortex XDR agent 9.4 or later.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Improved malicious Android apps blocking capabilities | Stop users from interacting with Android apps that Cortex XDR agent has detected as malicious. On devices under mobile device management (MDM), the agent hides the app, ending its processes and removing its icon from the launcher; on unmanaged devices, it pushes the app to the background.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Secure QR code scanning | On iOS and Android, avoid phishing sites hidden behind QR codes by checking a link before it opens. Scan a code with the in-app camera or from a saved image, and the app traces the full redirection chain and warns you about malicious or phishing destinations before your browser loads them. You see every redirect the link passes through and whether each one is safe.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Report false positive detections | Android users can now report a false positive from the App Info screen. This sends the app details to an administrator for review. If the administrator allowlists the app, it is unblocked automatically.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |
| Linux anti-tampering protection | Stop attackers from disabling your Linux endpoint protection. Enable XDR Agent Tampering Protection in the Linux agent settings profile to block attempts to terminate, debug, or modify the agent and its files, with separate controls for each protection type.Requires an Enterprise Runtime Security, Cortex XSIAM Enterprise, or Cortex XSIAM Premium license. |
|  |  |

### Exposure Management

| FEATURE | DESCRIPTION |
| --- | --- |
| XDR Virtual Patching | Protect vulnerable applications when patching and downtime are not an option. The Cortex XDR agent selectively blocks malicious traffic with high precision and minimal performance impact using active vulnerability data to activate targeted threat prevention signatures. Available in private preview.Requires an Exposure Management add-on. |
|  |  |
| NGFW Protection Coverage | Understand which vulnerabilities are already protected by your Palo Alto Networks firewalls. Cortex Exposure Management maps NGFW rules and Threat Prevention profiles to asset and vulnerability findings, validates active exploit protection, and recommends updates where coverage is incomplete.Requires an Exposure Management add-on. |
|  |  |
| Advanced Network Scanning Details | This new view significantly improves visibility into the Network Scanner to help better understand recent scanning activity, host behavior, and credential use.Requires an Exposure Management add-on. |
|  |  |
| Control effectiveness on findings | Focus remediation on the vulnerabilities that your existing defenses do not already cover. Vulnerability findings now show a Control Effectiveness column, and the finding details list the security and compensating controls that apply, including endpoint protection and any next-generation firewall you register as a control. Control Effectiveness is only available when the Asset is determined to be Internet Exposed.Requires an Exposure Management add-on. |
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

### Federated Search

| FEATURE | DESCRIPTION |
| --- | --- |
| Flexible schema field editing | Correct data model mistakes without rebuilding your dataset from scratch. When you onboard or edit a Federated Search dataset, you can now add, delete, and change schema fields directly, including field types on existing fields. |

### Forensics

| FEATURE | DESCRIPTION |
| --- | --- |
| Dissolvable forensic collection | Collect forensic evidence from endpoints where you cannot install software, including machines already running another vendor's agent. Create a lightweight dissolvable agent for hunt or triage collections; it uploads artifacts to Cortex XSIAM automatically and removes itself from the endpoint within 10 minutes.Requires a Forensics add-on. |
|  |  |

### Identity Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Custom identity correlation rules | You can now create custom rules to define how identities are matched to create Unified Human Identities. You can define them to match on attributes such as username, user principal name, or employee ID, using exact, partial, or regex matching. |

### Identity Threat Detection & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| macOS Conditional Access pop-ups | Stop risky credential use on Mac endpoints before it succeeds. When a Conditional Access Policy blocks an identity request or requires multifactor authentication, macOS users now see the same interactive Cortex XDR agent pop-up Windows users receive, and can confirm the action or report it as suspicious. |
| Entra ID MFA step-up | Challenge risky authentications with the multi-factor provider you already run. Add Microsoft Entra ID as a data source with the Identity Prevention capability, then select it as the MFA provider when you create a conditional access rule. |

### Investigation & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Cortex initiatives | Track proactive goals alongside your case work. Create initiatives in a new case domain with dedicated experiences that gathers matching Posture issues and updates as new matches arrive. |
| Late event correlation coverage | Close a detection gap caused by delayed data. Correlation rules now evaluate events that arrive after their time window has already been queried, so alerts still fire when a data source or the ingestion pipeline lags behind. |
| Conditional layout controls | Give analysts a screen that fits the case in front of them. Administrators can now show or hide layout tabs and sections in issues and cases based on field values or user roles, so investigators see only what is relevant to that case type and phase. |
| External grouping artifact | Group third-party alerts into cases. Correlation rules now accept a External Grouping Artifact ID and Type values that influence case grouping. |
| AI activity in datasets | Hunt for AI-related activity without unpacking raw JSON. The xdr_data dataset carries a dedicated indicator on events involving AI agents, local models, and generative AI applications on Windows and macOS, so you can filter them directly in XQL. |
| AI causality summary | Understand a complex attack chain in seconds instead of reading the full process tree. Open the AI Causality Summary tab on a causality card to get a plain-language description of what ran, in what order, under which user, and how the product responded, with thumbs-up or thumbs-down feedback on each summary. |
| Identity Security dashboard | Prioritize identity risk across your cloud, SaaS, and on-premises environments from a single view. The Identity Security dashboard ranks your highest-risk identities by case severity and shows open case trends alongside conditional access attempt outcomes. |

### Managed Services

| FEATURE | DESCRIPTION |
| --- | --- |
| Export managed services data | Take managed service records out of Cortex XSIAM for your own reporting and review. You can now export the data shown in the Managed Services tab, and each export is captured in the audit log. |

### MSSP/Multi-Tenant

| FEATURE | DESCRIPTION |
| --- | --- |
| Cross-tenant role-based access | Limit what a managing parent tenant can do inside each child environment. Child tenants define granular roles and grant the parent only the permissions it needs, replacing the blanket instance admin access previously used across multi-tenant and managed security service provider (MSSP) deployments. |

### SaaS Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Introducing SaaS Security | Extend cloud security across SaaS configuration, data, identity and AI with support for \~ 100 applications spanning data classification, identity governance, AI agent security and threat detection and response. |

