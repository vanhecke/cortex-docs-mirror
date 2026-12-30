# Case and issue domains

Path: Cortex Cloud Posture Management > Cases and issues > Overview of cases > Case and issue domains
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/overview-of-cases/case-and-issue-domains
Products: cortex-cloud-posture, cortex-cloud
Summary: Learn how domains organize cases and issues by security area.
Depending on the objects identified in a case or issue, each case and issue is assigned to a domain that reflects the root cause and the system areas of operation.

Domains are a contextual boundary that allow you to manage and prioritize each use case and help you to differentiate between your security use cases and non-security use cases. Domains help you to organize and manage your work efforts, streamline the assignment of cases, and enable you to create tailored experiences for each domain.

When an issue is created, Cortex Cloud automatically assigns it to a domain, and the same domain is assigned to the associated case.

> **Note:** Each case and issue is assigned to a single domain. You cannot change the assigned domain, however cases can be linked to issues from different domains.

### Built-in domains

Cortex Cloud provides the following built-in domains:

| Domain | Description |
| --- | --- |
| Security | For cases and issues that are associated with case response activities for detecting, preventing, and blocking threats as they occur in runtime. For example, the identification of malware in a file, a compromised endpoint, or a phishing attempt. These cases can be assigned to a SOC analyst who specializes in blocking and remediating attacks. |
| Posture | For cases and issues that are associated with risk management activities to detect and mitigate risks to assets in the environment before they occur in runtime, and improve resilience. For example, misconfigurations in cloud instances, over-permissive users, or the detection of secrets or shadow data. These cases can be assigned to an analyst who specializes in strengthening the security posture. The Posture domain has subcategories that define the posture issue (Configurations, Vulnerability, Identity, etc). |
| Health | For cases and issues that are associated with health monitoring activities, to ensure optimal platform performance and gain insights into health drifts. For example, disruptions in data ingestion, collector connectivity errors, correlation rule errors, and event forwarding errors. |
| Initiative | For tracking long-term security programs. For more information, see [Case initiatives](case-initiatives.md). |
