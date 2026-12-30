# Feature Enhancements

Path: Cortex Cloud Runtime Security Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/features-introduced-in-2026-cloud/november-2026/feature-enhancements
Products: cortex-cloud, cortex-cloud-runtime
Part: 4 of 4
### Endpoint Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Agent downgrade for Windows | Recover Windows endpoints from a problematic agent version by rolling them back to a version you know is stable. You can downgrade one endpoint at a time, up to 200 endpoints from the Action Center, or up to 2,000 endpoints through the public API. |
| Agent Type Selection | Match the agent to each workload by choosing the agent type when you build an installer: select Standard, Cloud Optimized (Linux), or Targeted in the installation wizard, and view the agent type for every package in the installers table. Endpoint profiles now display Standard, Cloud Optimized, and Targeted tabs, each listing only the protection modules that apply to that agent type. |
| Custom YARA file scanning | Hunt for threats across your Windows endpoints using the detection logic your team trusts. Import custom YARA rules, run on-demand file system scans from the Action Center or the API, and review every rule match with full file and host detail. |
| Suppress disable prevention issues | Silence issues for activity you have already vetted. When you create a disable prevention rule, you can now suppress both the issue and the endpoint pop-up for the matched process. A new column in the rules table shows this setting per rule. Requires Cortex XDR agent 9.4 or later. |
| Linux anti-tampering protection | Stop attackers from disabling your Linux endpoint protection. Enable XDR Agent Tampering Protection in the Linux agent settings profile to block attempts to terminate, debug, or modify the agent and its files, with separate controls for each protection type. |
| Enhanced kubernetes and cloud issue metadata | Triage issues from Linux workloads with the full cloud and cluster context attached. Issues raised by the Linux agent now carry the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance. |

### Exposure Management

| FEATURE | DESCRIPTION |
| --- | --- |
| Reachability analysis at scale | Get accurate network exposure analysis across your largest cloud environments. Network reachability now runs on a streamlined engine built to handle high-scale tenants efficiently. |
| NGFW protection coverage | Understand which vulnerabilities are already protected by your Palo Alto Networks firewalls. Cortex Exposure Management maps NGFW rules and Threat Prevention profiles to asset and vulnerability findings, validates active exploit protection, and recommends updates where coverage is incomplete. Requires an Exposure Management add-on. |
| XDR Virtual Patching | Protect vulnerable applications when patching and downtime are not an option. The Cortex XDR agent selectively blocks malicious traffic with high precision and minimal performance impact using active vulnerability data to activate targeted threat prevention signatures. Available in private preview.Requires an Exposure Management add-on. |
|  |  |
| Control effectiveness on findings | Focus remediation on the vulnerabilities that your existing defenses do not already cover. Vulnerability findings now show a Control Effectiveness column, and the finding details list the security and compensating controls that apply, including endpoint protection and any next-generation firewall you register as a control. Requires an Exposure Management add-on. |
| Advanced network scanning details | This new view significantly improves visibility into the Network Scanner to help better understand recent scanning activity, host behavior, and credential use. Requires an Exposure Management add-on. |

### Identity Security

| FEATURE | DESCRIPTION |
| --- | --- |
| AI service permission visibility | Control who can reach the AI services running in your cloud environments. Cortex Cloud now maps AI infrastructure across AWS, Azure, and Google Cloud into the access graph and access table, so you can see which identities can invoke, manage, or read from those resources. |
| Unused permissions metric | Right-size over-privileged identities using evidence rather than guesswork. A new unused permissions percentage shows how much of the access granted to a non-human identity or group went unused over the past 90 days, and you can sort and filter your inventory by it. |
| More cloud secrets tracked | Close the blind spots where long-lived credentials sit unnoticed in your cloud accounts. Your non-human identity inventory now covers Azure Active Directory client secrets, Azure storage account keys, Azure Key Vault secrets, SSH keys in Azure and Google Cloud, and Google Secret Manager versions. |
| Wider SaaS identity coverage | Gain visibility into identities across a far wider software as a service (SaaS) estate. Identity inventory now covers approximately 70 additional SaaS applications, so you can review their accounts and permissions alongside the services you already monitor. |
| Wider AWS resource coverage | See which AWS resources your cloud identities actually use. Cloud audit events now identify the target resource across a wider range of AWS API activity, giving least-privilege reviews more complete last-access data. |
| Okta group relationships | Trace Okta access through group membership when you investigate an identity. You can now see which groups an Okta user belongs to and which users belong to each Okta group, directly on the identity's Relationships tab. |
| Sensitive data access visibility | Prioritize the identities that put your sensitive data at risk. Sensitive data access columns now appear across the human, non-human, group, and policy inventories, and you can sort and filter on them in the Access table. |
| Evidence-backed permission recommendations | Right-size over-permissioned cloud identities with confidence in each recommendation. Least privilege access now draws on AWS IAM Access Advisor alongside observed activity, and a new Source column shows which evidence supports keeping or removing each action. |
| Custom identity correlation rules | You can now create custom rules to define how identities are matched to create Unified Human Identities. You can define them to match on attributes such as username, user principal name, or employee ID, using exact, partial, or regex matching. |

### Identity Threat Detection & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| macOS Conditional Access pop-ups | Stop risky credential use on Mac endpoints before it succeeds. When a Conditional Access Policy blocks an identity request or requires multifactor authentication, macOS users now see the same interactive Cortex XDR agent pop-up Windows users receive, and can confirm the action or report it as suspicious. |
| Entra ID MFA step-up | Challenge risky authentications with the multi-factor provider you already run. Add Microsoft Entra ID as a data source with the Identity Prevention capability, then select it as the MFA provider when you create a conditional access rule. |

### Investigation & Response

| FEATURE | DESCRIPTION |
| --- | --- |
| Cloud and Kubernetes context | Triage issues from Linux workloads with the full cloud and cluster context attached to the issue itself. The issue side panel now includes an Environment Details section showing the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance. |
| Identity Security dashboard | Prioritize identity risk across your cloud, SaaS, and on-premises environments from a single view. The Identity Security dashboard ranks your highest-risk identities by case severity and shows open case trends alongside conditional access attempt outcomes. |

### Kubernetes Security

| FEATURE | DESCRIPTION |
| --- | --- |
| Private cluster posture | Extend posture coverage to private Amazon EKS and Azure AKS clusters that keep their API server closed to the internet. Using agentless disk scanning, Cortex Cloud now discovers the nodes, pods, workloads, and namespaces in these clusters and evaluates them for compliance, including the compliance of each worker node. You can trace each finding to the workload and team that owns it. Worker-node compliance isn't available for EKS nodes running Bottlerocket. |
| Name your private Kubernetes clusters | Recognize each Kubernetes cluster by a name you choose. Set a cluster name in the values.yaml file when you deploy the Kubernetes connector, and the connector builds the cluster identifier from it automatically. |
| Control connector node placement | Decide which cluster nodes run your Kubernetes security workloads. By default, the Kubernetes connector tolerates every node taint, so it runs on all your nodes. You can now override tolerations for each connector workload, so that workload stays off nodes you've tainted and reserved for other uses. |
| Cluster real-time agent coverage | Find the Kubernetes clusters where real-time protection is incomplete. A new Realtime coverage column in the clusters table shows how many nodes in each cluster have a successfully deployed agent, how many agents have deployment errors, and how many nodes have no agent. Open the new Health tab on a cluster to see each error status and how many nodes it affects, including incompatibility errors. From there, you can jump to the affected endpoints. |
| Kubernetes Admission Security | Stop threats before they reach your Kubernetes clusters. The admission controller now checks each request to create or update a Kubernetes resource against threat rules from our security research team, grouped into categories such as container escape and cryptominers. Create an Admission Security policy to choose the clusters, namespaces, and labels it covers, and whether each rule category reports an issue or blocks the request and reports an issue. To allow a legitimate deployment, create an exception from the issue to stop evaluating that rule. |
| Kubernetes cluster risk visibility: | See the true risk of each Kubernetes cluster in one place, and trace it to the resource behind it. A new Risks tab on the cluster asset page adds up vulnerabilities, issues and findings, secrets, malware, misconfigurations, internet exposure, and untrusted images from every resource in the cluster. You can expand the cluster down to individual namespaces and workloads, and select any count to open the findings behind it. Kubernetes dashboard widgets and cluster highlights now open the Risks tab already filtered to what you selected, and the dashboard widgets now show issues by severity. |

### Network Exposure Detection

| FEATURE | DESCRIPTION |
| --- | --- |
| Detect exposed cloud storage | Find the cloud storage buckets that anyone on the internet can reach. Inbound exposure detection now covers Amazon S3, Azure Blob Storage, and GCS. With the new out-of-the-box and the ability to create custom rules that check for cloud storage endpoint exposure over HTTP/HTTPS, any publicly accessible buckets allowing default network access will now appear as exposure findings. |
| Guided internet exposure remediation | Act on internet exposure findings with a prescribed set of remediation steps. Internet exposure issues that Cloud Network Analyzer detects now carry their remediation guidance as a named action, such as Restrict inbound internet exposure, in the issue's Resolution tab. |

### Serverless

| FEATURE | DESCRIPTION |
| --- | --- |
| Serverless scan error details | Resolve serverless scanning problems quickly by seeing exactly what went wrong and where. Scanning errors now give you specific, informative context, including the error type and the affected cloud account, so you can find and fix them easily. |
| On-demand serverless rescan | Check a serverless function for vulnerabilities the moment you need the answer. You can now rescan a serverless function asset on demand from the asset page and refresh its findings immediately. |

### Threat Intelligence

| FEATURE | DESCRIPTION |
| --- | --- |
| Third-party threat intel support | Build a broader picture of threats by combining your own third-party intelligence feeds with Unit 42 intelligence in a single indicator set. You can now ingest and enrich IP, domain, URL, and file indicators from marketplace feed integrations, and see which source each indicator came from. Requires the XTI add-on. |
| Retroactive indicator hunting | Uncover attacks that entered your environment before you knew an indicator was malicious. Adding or changing a retrohunt indicator rule triggers a search of your historical event data over a 30-day lookback window, and the resulting issues carry the matching source events as evidence, with event context. Requires the XTI add-on. |
| XTI threat intelligence automation | Automate threat intelligence workflows against the full Extended Threat Intelligence (XTI) data model. New scripts allow you to look up information on threat actors, malware families, and reports, as well as update indicators. You can integrate these scripts directly into your playbooks to operationalize your XTI data. Additionally, onboarding third-party feed and enrichment integrations will automatically merge external indicators with your existing indicator data. Requires the XTI add-on. |
| Threat-aware AI case summaries | See which malware may be involved in a case as soon as you open it. AI-generated case summaries now include the malware families associated with indicators in the case, drawn from Extended Threat Intelligence (XTI). Requires the XTI add-on. |
| Threat context on vulnerabilities | Judge how urgent a vulnerability is by seeing which adversaries actually use it. Open a CVE and a new Associations tab shows the threat actors and malware families linked to it, using the same tables and filters as the Threat Intel Library. Requires the XTI add-on. |

### Vulnerability Management

**Package URLs in scans**
- DESCRIPTION: Pinpoint the exact package behind every vulnerability finding. Cortex CLI scans can now include Package URLs (pURLs) for packages and vulnerabilities in the scan output, so you can identify affected components consistently across your tools.

**TAS vulnerability filtering**
- DESCRIPTION: Protect your Tanzu Application Service (TAS) environments with the same threat prevention and response you already use on Linux hosts. Generate a Tanzu tile installer from Cortex Cloud, deploy the agent to Diego Cells, and apply your existing Linux profiles and endpoint actions such as malware scans and forensics triage. Cortex Cloud captures the TAS application, organization, space, and Diego cell behind each endpoint event, so you can tell which application an activity belongs to instead of reading it as unattributed container data. Each Diego Cell also appears in your asset inventory and is scanned for vulnerabilities, with findings tagged by TAS foundation, organization, and space so you can filter your vulnerability dashboards by those fields.

**LVM and multi-volume scanning**
- DESCRIPTION: Gain complete visibility into Linux cloud workloads that store data across multiple disks. Agentless scanning now reads Logical Volume Manager (LVM) and multi-volume configurations, so findings cover every volume attached to a virtual machine.

**Alibaba Cloud Linux scanning**
- DESCRIPTION: Secure your Alibaba Cloud workloads with the same depth of coverage you get on other operating systems. Agentless scanning now supports Alibaba Cloud Linux 2 and 3, producing software inventory, vulnerability, malware, secrets, and compliance findings for your ECS instances.

**Fix-Oriented Vulnerability Policies**
- DESCRIPTION: Turn vulnerability findings into more manageable remediation tasks. New policies aggregate CVEs that can be resolved with the same fix into a single issue, reducing ticket volume and helping teams systematically remediate more effectively

**ServiceNow vulnerability response integration**
- DESCRIPTION: Track and remediate Cortex Cloud vulnerability findings inside your existing ServiceNow workflows. Findings now include the container image repository, registry, and digest, plus Kubernetes cluster and namespace, so ServiceNow Vulnerability Response and Container Vulnerability Response can assign and prioritize the right work.

### XDR Collectors

**XDR Collectors 1.5.3:** Windows 1.5.3.2503 and Linux 1.5.3.2371

**XDR Collectors 1.4.3:** Windows 1.4.3.1686

| FEATURE | DESCRIPTION |
| --- | --- |
| XDR Collectors 1.5.3 and 1.4.3 | This release includes performance improvements and bug fixes. |

### XQL

| FEATURE | DESCRIPTION |
| --- | --- |
| XQL export format options | Get query results into your downstream tools without manual conversion. When you export XQL results, you can now choose JSON or TSV output and apply GZIP compression. Very large result sets compress automatically so the download completes reliably. |
| Scheduled query permission | Control who can work with scheduled queries independently of everything else in Query Center. A dedicated role-based access control (RBAC) permission for scheduled queries lets administrators grant or fully restrict that access on its own. |
| XQL autocomplete control | Build multi-line queries without fighting the suggestion menu. A new server setting lets you accept Cortex Query Language (XQL) autocomplete suggestions with Tab only, so Enter inserts a new line instead of a suggestion. |
| New Math Functions in XQL | Accelerate your investigations and reduce manual errors with our expanded XQL math toolkit. New functions like max_by and min_by eliminate follow-up searches by returning peak records instantly, while tanh normalizes unbounded counts so outliers cannot dominate rankings. Additionally, tools like atan2 calculate true bearings from two values rather than simple ratios. To enable these advanced calculations directly within your initial query, we have added 13 new math functions to XQL across three categories:• Selection: max_by, min_by• Hyperbolic: sinh, cosh, tanh, coth, sech, csch• Inverse: asinh, acosh, atanh, atan, atan2 |
|  |  |
