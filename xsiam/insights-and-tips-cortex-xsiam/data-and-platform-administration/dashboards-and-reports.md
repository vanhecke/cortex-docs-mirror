---
description: >-
  Learn how to use Cortex XSIAM dashboards, scheduled reports, compliance
  content, and MITRE ATT&CK coverage to monitor security operations.
tags:
  - cortex-xsiam
---

# Dashboards and reports

### Dashboards

* **Command Center** (where available): an executive-level summary of incoming data, cases, issues, and key metrics, with drill-down. The **Cortex Agentic Assistant** view shows agent plans, user prompts, and open cases.
* **System dashboards:** Predefined dashboards for areas such as data ingestion, agent management, MITRE ATT\&CK coverage, identity, threat intelligence, and cloud security. Availability depends on your license.
* **Custom dashboards:** Build dashboards from XQL-based widgets, and share them by role.

{% hint style="info" %}
Ask an AI agent to create an XQL query, then use the query in a custom dashboard widget.
{% endhint %}

See [System dashboards](../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards).

### Scheduled reports

Create reports from a template, a dashboard, or from scratch. Run them once, or schedule recurring delivery by email or Slack. See [Report basics](../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/overview-of-dashboards-and-reports/report-basics).

### Compliance reporting

* **Compliance content packs** provide dashboards and report templates mapped to frameworks such as PCI DSS, HIPAA, NIST 800-53, NIST 800-171, NIST CSF, and SOX. See [Cortex Compliance](../../cloud-security/monitor-and-track-compliance-adherence).
* **Posture Management** → **Compliance** (with a cloud posture or runtime license, or Cortex XSIAM Premium): run assessments against standards from the compliance catalog.
* **MITRE ATT\&CK coverage:** See [MITRE ATT\&CK mapping and coverage](../../detect-investigate-and-respond-to-threats/threat-management/analytics/review-mitre-att-and-ck-framework-coverage).

{% hint style="info" %}
Compliance dashboards help you monitor controls and gather audit evidence. They don't replace your organization's compliance assessment.
{% endhint %}
