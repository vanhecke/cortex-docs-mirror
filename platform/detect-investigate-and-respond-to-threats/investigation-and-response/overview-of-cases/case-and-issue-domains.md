# Case and issue domains
> Learn how Cortex assigns case and issue domains to organize response work.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-and-issue-domains, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/overview-of-cases/case-and-issue-domains, cortex-cloud-posture-management/cases-and-issues/overview-of-cases/case-and-issue-domains, cortex-cloud-runtime-security/cases-and-issues/overview-of-cases/case-and-issue-domains, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-and-issue-domains

Depending on the objects identified in a case or issue, each case and issue is assigned to a domain that reflects the root cause and the system areas of operation.

Domains are a contextual boundary that allow you to manage and prioritize each use case and help you to differentiate between your security use cases and non-security use cases. Domains help you to organize and manage your work efforts, streamline the assignment of cases, and enable you to create tailored experiences for each domain.

[only XSIAM AGENTIX]

When an issue is created, Cortex automatically assigns it to a domain, and the same domain is assigned to the associated case. If you create your own case, you can select the domain to which you want to assign it.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

When an issue is created, Cortex automatically assigns it to a domain, and the same domain is assigned to the associated case.

[/only]

[only XSIAM XDR CLOUD-RT AGENTIX]

Each case and issue is assigned to a single domain. You cannot change the assigned domain, however cases can be linked to issues from different domains.

[/only]

[only CLOUD-PM]

**Note:**
Each case and issue is assigned to a single domain. You cannot change the assigned domain, however cases can be linked to issues from different domains.

[/only]

### **Built-in domains**

Cortex provides the following built-in domains:

[only XSIAM XDR]

| Domain | Description |
|---|---|
| Security | For cases and issues that are associated with case response activities for detecting, preventing, and blocking threats as they occur in runtime. For example, the identification of malware in a file, a compromised endpoint, or a phishing attempt. These cases can be assigned to a SOC analyst who specializes in blocking and remediating attacks. |
| Posture | For cases and issues that are associated with risk management activities to detect and mitigate risks to assets in the environment before they occur in runtime, and improve resilience. For example, misconfigurations in cloud instances, over-permissive users, or the detection of secrets or shadow data. These cases can be assigned to an analyst who specializes in strengthening the security posture. The Posture domain has subcategories that define the posture issue (Configurations, Vulnerability, Identity, etc). |
| Health | For cases and issues that are associated with health monitoring activities, to ensure optimal platform performance and gain insights into health drifts. For example, disruptions in data ingestion, collector connectivity errors, correlation rule errors, and event forwarding errors. |
| Hunting | For cases and issues that are associated with identifying and mitigating potential security threats before they cause any damage. For example, monitoring network traffic, analyzing logs, and conducting vulnerability assessments. |
| IT | For cases and issues that are associated with operational activities for ensuring availability and reliability in system performance. For example, server outages, network connectivity issues, application performance problems, or IT tasks. |
| Initiative | For tracking long-term security programs. For more information, see [Case initiatives](case-initiatives.md). |

[/only]

[only XSIAM]

**Note:**
You can create your own custom domains to match specific scenarios in your environment. For more information, see [Create a case domain](../../../configure-cortex-xsiam/customize-cases-and-issues/create-a-case-domain.md).

[/only]

[only CLOUD-PM CLOUD-RT]

| Domain | Description |
|---|---|
| Security | For cases and issues that are associated with case response activities for detecting, preventing, and blocking threats as they occur in runtime. For example, the identification of malware in a file, a compromised endpoint, or a phishing attempt. These cases can be assigned to a SOC analyst who specializes in blocking and remediating attacks. |
| Posture | For cases and issues that are associated with risk management activities to detect and mitigate risks to assets in the environment before they occur in runtime, and improve resilience. For example, misconfigurations in cloud instances, over-permissive users, or the detection of secrets or shadow data. These cases can be assigned to an analyst who specializes in strengthening the security posture. The Posture domain has subcategories that define the posture issue (Configurations, Vulnerability, Identity, etc). |
| Health | For cases and issues that are associated with health monitoring activities, to ensure optimal platform performance and gain insights into health drifts. For example, disruptions in data ingestion, collector connectivity errors, correlation rule errors, and event forwarding errors. |
| Initiative | For tracking long-term security programs. For more information, see [Case initiatives](case-initiatives.md). |

[/only]

[only AGENTIX]

| Domain | Description |
|---|---|
| Security | For cases and issues that are associated with case response activities for detecting, preventing, and blocking threats as they occur in runtime.
For example, the identification of malware in a file, a compromised host, or a phishing attempt. These cases can be assigned to a SOC analyst who specializes in blocking and remediating attacks.
|
| Health | For cases and issues that are associated with health monitoring activities, to ensure optimal platform performance and gain insights into health drifts. For example, disruptions in data ingestion, collector connectivity errors, correlation rule errors, and event forwarding errors. |

[/only]
