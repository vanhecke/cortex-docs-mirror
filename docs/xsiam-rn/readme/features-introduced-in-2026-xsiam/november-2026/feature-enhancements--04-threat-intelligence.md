# Feature Enhancements

Path: Cortex XSIAM Release Information > Features introduced in 2026 > November 2026 > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-rn/readme/features-introduced-in-2026-xsiam/november-2026/feature-enhancements
Products: cortex-xsiam
Part: 4 of 4
### Threat Intelligence

| FEATURE | DESCRIPTION |
| --- | --- |
| Third-party threat intel support | Build a broader picture of threats by combining your own third-party intelligence feeds with Unit 42 intelligence in a single indicator set. You can now ingest and enrich IP, domain, URL, and file indicators from marketplace feed integrations, and see which source each indicator came from. Requires XSIAM Premium license or the XTI add-on. |
| Retroactive indicator hunting | Uncover attacks that entered your environment before you knew an indicator was malicious. Adding or changing a retrohunt indicator rule triggers a search of your historical event data over a 30-day lookback window, and the resulting issues carry the matching source events as evidence, with event context. Requires XSIAM Premium license or the XTI add-on. |
| XTI threat intelligence automation | Automate threat intelligence workflows against the full Extended Threat Intelligence (XTI) data model. New scripts allow you to look up information on threat actors, malware families, and reports, as well as update indicators. You can integrate these scripts directly into your playbooks to operationalize your XTI data. Additionally, onboarding third-party feed and enrichment integrations will automatically merge external indicators with your existing indicator data. Requires XSIAM Premium license or the XTI add-on. |
| Threat-aware AI case summaries | See which malware may be involved in a case as soon as you open it. AI-generated case summaries now include the malware families associated with indicators in the case, drawn from Extended Threat Intelligence (XTI). Requires XSIAM Premium license or the XTI add-on. |
| Threat context on vulnerabilities | Judge how urgent a vulnerability is by seeing which adversaries actually use it. Open a CVE and a new Associations tab shows the threat actors and malware families linked to it, using the same tables and filters as the Threat Intel Library. Requires XSIAM Premium license or the XTI add-on. |

### Vulnerability Management

| FEATURE | DESCRIPTION |
| --- | --- |
| ServiceNow vulnerability response integration | Track and remediate Cortex XSIAM vulnerability findings inside your existing ServiceNow workflows. Findings now include the container image repository, registry, and digest, plus Kubernetes cluster and namespace, so ServiceNow Vulnerability Response and Container Vulnerability Response can assign and prioritize the right work. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license, or the Exposure Management or ASM add-on. |
| Fix-Oriented Vulnerability Policies | Turn vulnerability findings into more manageable remediation tasks. New policies aggregate CVEs that can be resolved with the same fix into a single issue, reducing ticket volume and helping teams systematically remediate more effectively. Available as a limited GA; contact your account team for access. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license, or the Exposure Management or ASM add-on. |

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
| XQL autocomplete control | Build multi-line queries without fighting the suggestion menu. While the standard behavior remains the default, a new server setting lets you accept Cortex Query Language (XQL) autocomplete suggestions with Tab only, freeing up Enter strictly for new lines. |
| New math functions in XQL | Accelerate your investigations and reduce manual errors with our expanded XQL math toolkit. New functions like max_by and min_by eliminate follow-up searches by returning peak records instantly, while tanh normalizes unbounded counts so outliers cannot dominate rankings. Additionally, tools like atan2 calculate true bearings from two values rather than simple ratios. To enable these advanced calculations directly within your initial query, we have added 13 new math functions to XQL across three categories:• Selection: max_by, min_by• Hyperbolic: sinh, cosh, tanh, coth, sech, csch• Inverse: asinh, acosh, atanh, atan, atan2 |
|  |  |
| XQL Federated Search enhancements | • New native support for querying GZIP files allows you to efficiently search compressed logs, reduce storage footprints, and accelerate data transfer speeds without prior decompression. |
• Full global infrastructure support enables data to be pulled into the tenant’s region. This expansion guarantees a unified search experience wherever your data resides and eliminates the need to consult regional compatibility lists.
                                                                                                                                                                                                                       |
